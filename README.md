# UNIVERSIDAD TECNOLÓGICA DE EL SALVADOR
## FACULTAD DE INFORMÁTICA Y CIENCIAS APLICADAS
## ESCUELA DE INFORMÁTICA “ING. JULIO CÉSAR ORANTES”
<img width="208" height="164" alt="image" src="https://github.com/user-attachments/assets/25d1fda3-a04b-472b-88fe-1cb48795315c" />

**Asignatura:** Lenguaje Unificado Modelado (UML)  
**Sección:** 01  
**Práctica:** Modelado Dinámico con Diagramas de Máquinas de Estado UML en StarUML  
**Proyecto:** Equipo_03_LogiFlow360_AnalisisEstados  
**Fecha de Entrega:** San Salvador, 22 de octubre  

---

## 1. Descripción del Proyecto
El **Sistema Integral de Gestión de Atención Universitaria (SIGAU)** es una solución diseñada para centralizar, organizar y dar seguimiento eficiente a las solicitudes de atención estudiantil dentro de una institución de educación superior. El sistema resuelve la dispersión de información, la dependencia de registros manuales, los conflictos en la programación de citas y la falta de trazabilidad histórica, proporcionando además reportes clave para la toma de decisiones administrativas y académicas.

---

## 2. Objetivo y Alcance

### Objetivo General
Analizar, modelar y diseñar mediante UML una solución integral para la gestión centralizada de solicitudes, citas y seguimiento de la atención estudiantil, garantizando trazabilidad histórica, integridad de datos y soporte para la toma de decisiones.

### Alcance Funcional
* Registro y consulta de información única de estudiantes.
* Registro, categorización y asignación de solicitudes de atención a personal responsable.
* Programación, modificación y cancelación de citas con prevención de conflictos de horario.
* Consulta en tiempo real de estados e historial de cambios y atenciones.
* Registro de resultados, observaciones y cierre de atención (con reapertura controlada).
* Administración de usuarios, roles y permisos del sistema.
* Emisión de notificaciones sobre cambios relevantes mediante servicio externo.
* Generación de reportes operativos (volumen de solicitudes, tiempos de atención y carga de trabajo).

---

## 3. Integrantes y Roles Laborales

| Integrante | Carnet | Rol Laboral | Responsabilidades Principales |
| :--- | :--- | :--- | :--- |
| `[Nombre Completo 1]` | `[Carnet]` | Analista de Sistemas y Requisitos | Definición de problema, alcance, requisitos, reglas de negocio, criterios de aceptación y matriz de trazabilidad. |
| `[Nombre Completo 2]` | `[Carnet]` | Arquitecto de Software y Modelador UML | Diseño de estructura estática, paquetes, componentes, despliegue y coherencia arquitectónica. |
| `[Nombre Completo 3]` | `[Carnet]` | Analista de Procesos e Interacciones | Modelado de casos de uso, actividad, secuencia, comunicación y máquina de estados. |
| `[Nombre Completo 4]` | `[Carnet]` | Diseñador de Datos y Persistencia | Diseño del modelo lógico de datos, diccionario de datos, normalización y script SQL. |
| `[Nombre Completo 5]` | `[Carnet]` | Scrum Master y Coordinador | Gestión de Product Backlog, Sprint Backlogs, seguimiento de avances, impedimentos y retrospectiva. |
| `[Nombre Completo 6]` | `[Carnet]` | Responsable de Calidad, Integración y Documentación | Validación de consistencia, aplicación de norma APA 7ma Edición, integración del repositorio y README. |

*(Nota: Ajustar filas si algún integrante asume roles combinados).*

---

## 4. Herramientas Utilizadas
* **Modelado UML:** StarUML versión 5.x (`.mdj`)
* **Control de Versiones y Entrega:** Git & GitHub
* **Documentación:** `[Microsoft Word / Google Docs / LaTeX]` (Norma APA 7ma Edición)
* **Base de Datos (Diseño/Script):** `[PostgreSQL / MySQL / SQL Server]`

---

## 5. Estructura del Repositorio e Índice de Entregables

```text
proyecto-integrador-uml-[nombreGrupo]/
├── README.md
├── 01-analisis/          # Documento de análisis (APA 7), requisitos, reglas y trazabilidad
├── 02-modelo-uml/        # Archivo editable StarUML (.mdj) y diagramas exportados (PNG/SVG)
├── 03-persistencia/      # Modelo lógico de datos, diccionario de datos y script SQL
├── 04-scrum/             # Product Backlog, Sprint Backlogs (1-5) y Retrospectiva
├── 05-validacion/        # Informe de validación de modelos y decisiones de calidad
├── 06-video/             # Video explicativo obligatorio de 2 minutos (MP4)
└── 07-presentacion/      # Diapositivas para la defensa técnica en Microsoft Teams
