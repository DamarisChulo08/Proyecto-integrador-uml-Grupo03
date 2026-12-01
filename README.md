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
1. Descripción del Proyecto
El Sistema Integral de Gestión de Atención Universitaria (SIGAU) es una solución de análisis y diseño de software concebida para resolver la dispersión de información, el seguimiento manual y los conflictos de programación en la atención estudiantil de una institución de educación superior.
El sistema centraliza las solicitudes de atención académica y administrativa, automatiza la asignación de responsables, gestiona agendas sin traslapes de horario, mantiene una bitácora histórica inalterable de cada caso y provee reportes estratégicos para la toma de decisiones institucionales.
---
2. Objetivo y Alcance
Objetivo General
Analizar, modelar y diseñar la arquitectura y persistencia de un sistema de información integral mediante el Lenguaje Unificado de Modelado (UML) y la metodología Scrum, que permita centralizar, dar trazabilidad y optimizar la gestión de solicitudes y citas de atención estudiantil.
Alcance Funcional Principal
El diseño del sistema contempla las siguientes capacidades mínimas garantizadas:
Gestión de Estudiantes y Usuarios: Registro, consulta y administración de perfiles, roles y permisos (Estudiante, Personal de Atención, Coordinador, Administrador).
Gestión de Solicitudes: Registro, categorización, consulta de estados y trazabilidad completa del historial de atención.
Asignación y Agenda: Asignación de solicitudes a responsables y programación, modificación o cancelación de citas validando disponibilidad horaria.
Cierre y Auditoría: Registro de resultados, observaciones, cierre formal de casos y reapertura controlada bajo autorización.
Notificaciones y Reportes: Emisión de avisos automatizados ante cambios de estado y generación de reportes de tiempos de atención y carga laboral.
(Para ver los elementos explícitamente fuera de alcance, consultar el documento de análisis en la carpeta `01-analisis/`).
---
3. Equipo de Trabajo y Roles Laborales
Integrante	Carné / ID	Rol Laboral Asignado	Responsabilidades Principales
[Nombre Completo 1]	`[ID-001]`	Analista de Sistemas y Requisitos	Definición de problema, alcance, requisitos (RF/RNF), reglas de negocio y matriz de trazabilidad.
[Nombre Completo 2]	`[ID-002]`	Arquitecto de Software y Modelador UML	Diseño estructural y arquitectónico (clases, paquetes, componentes y despliegue) y decisiones de calidad.
[Nombre Completo 3]	`[ID-003]`	Analista de Procesos e Interacciones	Modelado de comportamiento (casos de uso, actividad, secuencia, comunicación y máquina de estados).
[Nombre Completo 4]	`[ID-004]`	Diseñador de Datos y Persistencia	Modelo lógico de datos, normalización, diccionario de datos, script SQL y coherencia con clases.
[Nombre Completo 5]	`[ID-005]`	Scrum Master y Coordinador	Gestión de Product Backlog, Sprint Backlogs, seguimiento de impedimentos y retrospectiva.
[Nombre Completo 6]	`[ID-006]`	Responsable de Calidad, Integración y Documentación	Validación cruzada de modelos, nomenclatura, normas APA 7.ª ed., integración de repositorio y video.
(Nota: Si el equipo tiene menos de 6 integrantes, indicar aquí la combinación de roles asumida por cada miembro).
---
4. Herramientas Utilizadas
Modelado UML: StarUML versión 5 (`.mdj`)
Control de Versiones y Entrega: Git & GitHub
Documentación: Microsoft Word / Google Docs (Formato APA 7.ª Edición)
Base de Datos (Diseño y Script): [Ej. PostgreSQL / MySQL / SQL Server]
Gestión Ágil (Scrum): [Ej. Trello / GitHub Projects / Notion]
Edición Multimedia (Video): [Ej. OBS Studio / CapCut / Clipchamp]
---
5. Estructura del Repositorio e Índice de Entregables
El repositorio está organizado siguiendo las directrices establecidas para la evaluación:
📂 `01-analisis/`
Documento de Análisis y Diseño (APA 7ma Ed.) — Problema, objetivos, alcance, 10+ RF, 5+ RNF, reglas de negocio y decisiones de calidad.
Matriz de Trazabilidad — Vinculación entre requisitos, casos de uso, diagramas y persistencia.
📂 `02-modelo-uml/`
Archivo Fuente Editable StarUML v5 (`.mdj`)
Diagramas Exportados (PNG/SVG):
`01_Diagrama_Casos_de_Uso.png`
`02_Diagrama_Actividad.png`
`03_Diagrama_Secuencia.png`
`04_Diagrama_Comunicacion.png`
`05_Diagrama_Maquina_Estados.png`
`06_Diagrama_Clases.png`
`07_Diagrama_Paquetes.png`
`08_Diagrama_Componentes.png`
`09_Diagrama_Despliegue.png`
📂 `03-persistencia/`
Modelo Lógico de Datos y Diccionario
Script SQL de Creación de Tablas
📂 `04-scrum/`
Artefactos Scrum (Product Backlog, Sprint Backlogs 1-5 y Retrospectiva)
📂 `05-validacion/`
Informe de Validación Cruzada y Consistencia
📂 `06-video/`
Video Explicativo de la Solución (2:00 min)
📂 `07-presentacion/`
Presentación Final para Defensa en Teams
---
6. Instrucciones para Abrir el Modelo Editable (`.mdj`)
Descargar o clonar este repositorio en su equipo local:
```bash
   git clone https://github.com/[tu-usuario]/[nombre-del-repositorio].git
   ```
Asegurarse de tener instalado StarUML versión 5 (o superior compatible).
Abrir StarUML, dirigirse al menú superior `File > Open...` (o presionar `Ctrl + O`).
Navegar hacia la carpeta `02-modelo-uml/` y seleccionar el archivo `SIGAU_Modelo_Integral.mdj`.
En el panel derecho (Model Explorer), desplegar los paquetes para navegar por cada uno de los 9 diagramas solicitados.
---
7. Descripción Breve del Modelo de Datos
El diseño de persistencia sigue un enfoque relacional normalizado hasta la Tercera Forma Normal (3FN), manteniendo una correspondencia directa con las entidades del Diagrama de Clases:
Núcleo de Usuarios y Seguridad: Tablas `USUARIO`, `ROL`, `PERMISO` y la tabla intermedia `ROL_PERMISO` (resolviendo la relación muchos a muchos). La entidad `ESTUDIANTE` y `PERSONAL_ATENCION` extienden o se vinculan al perfil base de usuario.
Gestión de Atención: Tabla `SOLICITUD` (con clave única de seguimiento, estado actual, categoría y claves foráneas hacia estudiante y responsable asignado) y `CATEGORIA_SOLICITUD`.
Agenda y Trazabilidad: Tabla `CITA` (con restricciones de unicidad por fecha/hora y responsable para evitar traslapes), `HISTORIAL_SOLICITUD` (bitácora de auditoría de cambios de estado y reaperturas) y `NOTIFICACION`.
---
8. Video Explicativo (2 Minutos)
Archivo local en repositorio: `06-video/solucion-2-minutos.mp4`
Enlace alternativo de respaldo (YouTube / Drive público): `[Pegar aquí enlace público si aplica]`
---
9. Resumen de Aplicación de Scrum y Conclusiones
Resumen de Sprints
El proyecto se ejecutó en 5 Sprints iterativos con revisiones cruzadas al cierre de cada incremento:
Sprint 1: Levantamiento de requisitos, definición de reglas de negocio y Diagrama de Casos de Uso.
Sprint 2: Modelado dinámico y de procesos (Actividad, Secuencia, Comunicación y Máquina de Estados).
Sprint 3: Diseño estructural y arquitectónico (Clases, Paquetes, Componentes y Despliegue).
Sprint 4: Diseño de persistencia, diccionario de datos, script SQL y matriz de trazabilidad.
Sprint 5: Validación de consistencia integral, formato APA 7.ª ed., grabación de video y preparación de defensa.
Conclusiones
La integración de UML con Scrum permitió abordar la problemática universitaria de forma incremental y verificable, asegurando que cada requisito funcional tuviera respaldo tanto en el comportamiento dinámico como en la estructura estática y el modelo de base de datos. La validación cruzada entre roles garantizó la coherencia de nomenclatura y multiplicidades, entregando una arquitectura modular, escalable y lista para su implementación.
