# UNIVERSIDAD TECNOLÓGICA DE EL SALVADOR
## FACULTAD DE INFORMÁTICA Y CIENCIAS APLICADAS
## ESCUELA DE INFORMÁTICA “ING. JULIO CÉSAR ORANTES”
<img width="208" height="164" alt="image" src="https://github.com/user-attachments/assets/25d1fda3-a04b-472b-88fe-1cb48795315c" />

* **Asignatura:** Lenguaje Unificado Modelado (UML)
* **Sección:** 01
* **Práctica:** Proyecto Integrador Grupal
* **Proyecto:** Sistema Integral de Gestión de Atención Universitaria (SIGAU)
* **Grupo:** 03
* **Fecha de Entrega:** San Salvador, 30 de noviembre de 2026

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

## 6. Instrucciones para Abrir el Proyecto UML (`.mdj`)
1. Descargue o clone este repositorio:
   ```bash
   git clone [https://github.com/](https://github.com/)[usuario]/proyecto-integrador-uml-[nombreGrupo].git

## 7. Descripción Breve del Modelo de Datos
La capa de persistencia sigue un modelo relacional normalizado en Tercera Forma Normal (3FN), derivado directamente del diagrama de clases integrado para garantizar coherencia estructural. Las entidades principales son `USUARIO`, `ROL`, `ESTUDIANTE`, `PERSONAL_ATENCION`, `CATEGORIA_SOLICITUD`, `SOLICITUD`, `CITA`, `HISTORIAL_SOLICITUD` y `NOTIFICACION`. Se asegura la integridad referencial y de dominio mediante claves primarias (PK), claves foráneas (FK), restricciones `UNIQUE` (como el carnet estudiantil y correo institucional) y registro automático en el historial ante cualquier cambio de estado o asignación.

---

## 8. Resumen de Metodología Scrum
El trabajo colaborativo se organizó mediante el marco de trabajo **Scrum**, distribuido en **5 Sprints iterativos** con entregas incrementales y trazables:
* **Sprint 1 (Requisitos y Alcance):** Análisis del problema, identificación de actores, definición de requisitos funcionales y no funcionales, reglas de negocio y casos de uso.
* **Sprint 2 (Comportamiento):** Modelado dinámico del sistema mediante diagramas de actividad, secuencia, comunicación y máquina de estados.
* **Sprint 3 (Estructura y Arquitectura):** Construcción del diagrama de clases integrado, organización modular en paquetes, componentes y despliegue.
* **Sprint 4 (Persistencia e Integración):** Diseño del modelo lógico de datos, diccionario de datos, script SQL y matriz de trazabilidad.
* **Sprint 5 (Validación y Presentación):** Auditoría de consistencia entre artefactos, documentación de decisiones de calidad (APA 7ma Ed.), grabación del mini video de 2 minutos y preparación de la defensa técnica.

---

## 9. Conclusiones
La aplicación conjunta de UML y Scrum permitió estructurar una solución sólida, modular y completamente trazable frente a la problemática de atención estudiantil. La alineación estricta entre los requisitos funcionales, el comportamiento dinámico, el diseño de clases y el modelo de datos garantiza la integridad de la información histórica, evita conflictos operativos en la gestión de citas y provee indicadores confiables para la toma de decisiones institucionales.
