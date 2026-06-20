# Arquitectura — SGA Desktop

> Documento de **alto nivel**. Describe la estructura y los principios de SGA Desktop.
> La implementación interna del kernel de transformaciones y de los motores de
> conversión/extracción es **propietaria** y no se documenta aquí.

## Principios

SGA Desktop sigue **Clean / Hexagonal Architecture** (puertos y adaptadores), con una
regla de dependencia estricta: las capas externas dependen de las internas, nunca al revés.

- **El dominio no conoce el mundo exterior.** No depende de WPF, del sistema de archivos ni de librerías de terceros.
- **La infraestructura implementa puertos del dominio.** El acceso a disco, índices y conversiones se exponen como interfaces en el dominio y se implementan afuera.
- **La UI es un detalle.** La presentación (WPF/MVVM) consume casos de uso; no contiene lógica de negocio.
- **Simulación primero.** El núcleo razona sobre un *plan de ejecución* antes de tocar un solo archivo.

## Capas

```
┌─────────────────────────────────────────────────────────────┐
│  App (WPF · MVVM)        ShellIntegration        Api (loopback)│  ← Adaptadores de entrada
├─────────────────────────────────────────────────────────────┤
│  Application — casos de uso, interfaces, orquestación          │
├─────────────────────────────────────────────────────────────┤
│  Domain — entidades, enums, reglas, contratos (puertos)        │  ← Núcleo, sin dependencias externas
├─────────────────────────────────────────────────────────────┤
│  Infrastructure — disco, índices, providers de transformación  │  ← Adaptadores de salida
├─────────────────────────────────────────────────────────────┤
│  Workers — colas y ejecución en segundo plano                  │
└─────────────────────────────────────────────────────────────┘
```

| Capa | Responsabilidad | Depende de |
|------|----------------|-----------|
| **Domain** | Entidades (`FileItem`, `ExecutionPlan`, `BatchJob`), enums de estado, reglas IF…THEN y contratos del kernel | — (nada) |
| **Application** | Casos de uso e interfaces de aplicación; orquesta el dominio | Domain |
| **Infrastructure** | Implementación de los puertos: acceso a disco, índice de duplicados, providers de transformación | Domain |
| **App (WPF)** | UI de 3 columnas, ViewModels (MVVM), configuración y temas | Application |
| **Workers** | Colas de trabajo y ejecución asíncrona de jobs | Application |
| **ShellIntegration** | Registro/desregistro del menú contextual de Windows (HKCU) | Application |
| **Api** | Superficie SaaS local sobre loopback con API key, rate limiting y auditoría | Application |

## Flujo operativo

El ciclo central de SGA es **simular → revisar → ejecutar → deshacer**:

1. **Carga.** Los archivos entran a la tabla central como `FileItem`.
2. **Configuración.** El usuario define acciones (renombrar, mover, convertir, comprimir…) o aplica reglas/presets.
3. **Simulación.** El dominio construye un `ExecutionPlan` que describe el resultado previsto por archivo, **sin modificar nada**, detectando conflictos.
4. **Ejecución.** Se aplica el plan; cada `FileItem` cambia de estado en tiempo real y se registra en un diario.
5. **Deshacer.** El diario permite revertir el último lote con los respaldos generados.

## Kernel de transformaciones (visión externa)

El kernel expone *capacidades* de conversión como contratos del dominio. Cada capacidad
publica metadatos: **nivel de riesgo** (Safe / Review) y **modo de ejecución** (Sync / Async Job).
La UI y los workers consumen estas capacidades a través de interfaces; **la lógica concreta de
cada provider es propietaria** y vive fuera de este repositorio.

## Calidad

- Suite de pruebas **unitarias e integración** sobre el dominio, las reglas IF…THEN y los servicios.
- Versión centralizada para toda la solución.
- Sin telemetría: todo el procesamiento ocurre localmente.
