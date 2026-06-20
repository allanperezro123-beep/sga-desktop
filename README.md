<p align="center">
  <img src="assets/sga-logo.png" alt="SGA Desktop" width="140"/>
</p>

<p align="center">
  <strong>SGA Desktop 3.1</strong><br/>
  Sistema de Gestión Avanzada de Archivos
</p>

<p align="center">
  Simulación · Ejecución · Deshacer · Presets · Automatización · Reglas IF…THEN · Conversión · Compresión · Pipeline
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Plataforma-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Plataforma"/>
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white" alt=".NET 8"/>
  <img src="https://img.shields.io/badge/UI-WPF%20%2F%20MVVM-512BD4" alt="WPF"/>
  <img src="https://img.shields.io/badge/versi%C3%B3n-3.1.0-1C49A8" alt="Versión"/>
  <img src="https://img.shields.io/badge/licencia-Propietaria-red" alt="Licencia"/>
</p>

---

> [!NOTE]
> **Este es un repositorio de presentación (showcase).** Documenta el producto SGA Desktop a alto nivel.
> El código fuente, el kernel de transformaciones y los motores propietarios **no se incluyen**: son propiedad intelectual privada. Consulta la sección [Licencia](#licencia).

---

## ¿Qué es SGA?

**SGA Desktop** es una aplicación de escritorio profesional para **Windows** construida con **.NET 8 y WPF** que permite gestionar, transformar y organizar **grandes volúmenes de archivos** de forma masiva, segura y controlada.

A diferencia de un explorador de archivos convencional, SGA opera como una **mesa de trabajo operativa**: primero **simulas** los cambios, revisas el plan, y solo después **ejecutas**. Si algo sale mal, puedes **deshacer** con respaldo automático.

### Filosofía de diseño

| Principio | Descripción |
|-----------|-------------|
| **Simulación antes de ejecución** | Ningún archivo se modifica sin que primero veas exactamente qué va a pasar |
| **Deshacer con diario** | Cada operación genera un respaldo que permite revertir el lote completo |
| **Acciones rápidas** | Presets y tiles para operaciones frecuentes sin configuración manual |
| **Workflows con reglas** | Motor IF…THEN para evaluar condiciones y planear acciones automáticas |
| **Automatización de carpetas** | Vigilancia automática de carpetas con reglas predefinidas |
| **Privacidad local** | Sin telemetría, sin envío de archivos a internet; todo se almacena localmente |

---

## Capturas

<p align="center">
  <img src="docs/screenshots/01-ventana-principal.png" alt="Ventana principal de SGA Desktop" width="820"/>
</p>

<p align="center">
  <img src="docs/screenshots/02-inspector.png" alt="Panel inspector con acciones rápidas y presets" width="260"/>
  &nbsp;&nbsp;
  <img src="docs/screenshots/03-pipeline.png" alt="Pipeline y automatización con reglas encadenadas" width="540"/>
</p>

<p align="center"><em>Layout de 3 columnas: barra lateral · tabla central tipo Excel · inspector contextual. Abajo, el pipeline de automatización.</em></p>

---

## Características principales

### 1. Tabla central de archivos
Un **grid profesional tipo Excel** donde se cargan, visualizan y operan los archivos: selección múltiple, ordenamiento, filtrado, alternancia de filas y resultado previsto por archivo.

### 2. Acciones sobre archivos
Seis tipos de acción combinables en un plan de ejecución:

| Acción | Descripción |
|--------|-------------|
| **Renombrar** | Cambio masivo con patrones, prefijos, sufijos, numeración |
| **Mover / Copiar** | Traslado o duplicación a carpetas destino |
| **Eliminar** | Borrado controlado con confirmación y respaldo |
| **Convertir** | Transformación de formato (imagen→PDF, Office→PDF, CSV, transcodificación) |
| **Comprimir** | Creación de ZIP o extracción de comprimidos |
| **Recuperar** | Restauración desde el diario de deshacer |

### 3. Motor de conversión y transformaciones
Un **Kernel de Transformaciones** gobierna las capacidades de conversión con metadatos de **riesgo** (Safe / Review) y **modo de ejecución** (Sync / Async Job):

| Capacidad | Entrada | Salida |
|-----------|---------|--------|
| Imagen a PDF | .jpg, .png, .bmp, .gif, .tif, .webp | .pdf |
| Office a PDF | .doc, .docx, .xls, .xlsx, .ppt, .pptx | .pdf |
| Texto a PDF | .txt, .md, .csv, .json, .xml, .html, .log | .pdf |
| Hoja de cálculo a CSV | .xls, .xlsx, .xlsm | .csv |
| Transcodificación de imagen | .jpg, .png, .bmp, .gif, .tif, .webp | Formato elegido |
| Reformateo de texto | .txt, .md, .csv, .json, .xml | Formato elegido |
| Crear / Extraer ZIP | Cualquier archivo / .zip | .zip / contenido |
| Fusión / Compresión de PDF | .pdf (múltiples) / .pdf | .pdf único / .pdf reducido |

### 4. Simulación y ejecución
```
Cargar archivos → Configurar acciones → F5 Simular → Revisar plan → F6 Ejecutar → Ctrl+Z Deshacer
```
- **Simular (F5):** genera un plan detallado sin modificar nada
- **Ejecutar (F6):** aplica el plan; cada archivo cambia de estado en tiempo real
- **Deshacer (Ctrl+Z):** revierte el último lote con los respaldos del diario

### 5. Creador de workflows (motor IF…THEN)
Motor de reglas para construir workflows sin acoplar la UI al dominio:
- Condiciones: tipo, extensión, rango de tamaño, texto en ruta/nombre, fechas, tags y combinadores `MatchAll` / `MatchAny` / `Not`
- Acciones: renombrar, mover/copiar, agregar/quitar tag, eliminar
- Simulación con detección de conflictos y serialización JSON de reglas

### 6. Más capacidades
- **Presets y tiles** de acción rápida y de conversión
- **Automatización de carpetas** (vigilancia y reglas desatendidas)
- **Inspector contextual** con vista previa, metadatos y resultado simulado
- **Indexación de duplicados** por hash
- **Integración con el Explorador de Windows** (menú contextual en HKCU, sin elevación)
- **Modos simple / experto** y **temas claro / oscuro**
- **Resolución de conflictos** (preguntar, renombrar automático, omitir)

---

## Arquitectura

SGA está construido sobre **Clean / Hexagonal Architecture**, con separación estricta entre dominio, aplicación, infraestructura y presentación.

| Capa | Responsabilidad |
|------|----------------|
| **Domain** | Entidades, enums de estado, reglas y contratos del kernel de transformaciones |
| **Application** | Casos de uso, interfaces y modelos de aplicación |
| **Infrastructure** | Servicios de acceso a disco y sistema (implementación de los puertos del dominio) |
| **App (WPF)** | UI con layout de 3 columnas, ViewModels (MVVM), servicios de configuración y temas |
| **Workers** | Colas y servicios de ejecución en segundo plano |
| **ShellIntegration** | Registro del menú contextual de Windows vía HKCU |
| **Api** | Gateway SaaS local (loopback) con API key, rate limiting y auditoría |

> Para una descripción más detallada de las capas y los principios aplicados, consulta **[ARCHITECTURE.md](ARCHITECTURE.md)**.
>
> La implementación interna del kernel de transformaciones y de los motores de extracción es **propietaria** y no forma parte de este repositorio.

---

## Requisitos del sistema

| Requisito | Detalle |
|-----------|---------|
| Sistema operativo | Windows 10 / 11 (x64) |
| Runtime | [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (si la build es framework-dependent) |
| RAM | 4 GB mínimo recomendado |
| Disco | ~100 MB para la aplicación + espacio para respaldos de deshacer |

---

## Atajos de teclado

| Atajo | Acción | | Atajo | Acción |
|-------|--------|-|-------|--------|
| **Ctrl+O** | Agregar archivos | | **F5** | Simular plan |
| **Ctrl+Mayús+O** | Agregar carpeta | | **F6** | Ejecutar plan |
| **Ctrl+Mayús+S** | Guardar sesión | | **Ctrl+Z** | Deshacer último lote |
| **Ctrl+Mayús+P** | Guardar preset | | **Ctrl+1 … Ctrl+4** | Cambiar pestaña |
| **Ctrl+Mayús+I** | Refrescar duplicados | | **F1** | Acerca de SGA |

---

## Privacidad y datos locales

- **Sin telemetría:** SGA no envía el contenido de tus archivos a ningún servidor
- **Almacenamiento local:** configuración, registros y respaldos en `%LocalAppData%\SGA`
- **Diagnóstico:** informe de texto exportable (versión, ajustes, log) para soporte

---

## Estándares y cumplimiento

SGA se alinea con: **ISO 9001** (calidad), **ISO/IEC 27001** (seguridad de la información), **ISO/IEC 22301** (continuidad del negocio) e **ISO 32000** (PDF).

---

## Estado del proyecto

- **Versión actual:** 3.1.0 — *SGA Desktop, Edición completa*
- **Plataforma:** Windows · .NET 8 · WPF (MVVM)
- **Arquitectura:** Clean / Hexagonal, con suite de pruebas unitarias e integración

---

## Autor

**Allan Perez Robles** — diseño, arquitectura y desarrollo.

---

## Licencia

**Licencia propietaria — Todos los derechos reservados.**

Todos los derechos sobre SGA, su kernel de transformaciones, sus motores de conversión/extracción y su proyección SaaS quedan reservados a **Allan Perez Robles**. Este repositorio se publica únicamente con fines de **presentación y documentación**; no concede ninguna licencia de uso, copia, modificación o distribución del software ni de su código fuente. Consulta el archivo [LICENSE](LICENSE).

© 2024–2026 Allan Perez Robles
