## 2. Sprint Backlogs, Incrementos y Seguimiento

### Sprint 1: Requisitos y Alcance
* **Objetivo:** Comprender el problema organizacional, delimitar alcance, definir requisitos y modelar casos de uso.
* **Tareas realizadas:**
  * Levantamiento de situación problemática, objetivos, alcance y exclusiones (`Jose Francisco Martinez Ramos`).
  * Redacción de requisitos funcionales, no funcionales, reglas de negocio y criterios de aceptación (`Jose Francisco Martinez Ramos`).
  * Modelado del Diagrama de Casos de Uso en StarUML v5 (`Oscar Josue Pleitez Lopez`).
* **Incremento:** Documento base de análisis y diagrama de casos de uso validado.
* **Seguimiento:** Sin bloqueos mayores; se precisó la regla de negocio sobre reapertura controlada de solicitudes cerradas.

### Sprint 2: Comportamiento Dinámico
* **Objetivo:** Representar procesos, interacciones entre objetos y ciclo de vida de la solicitud.
* **Tareas realizadas:**
  * Elaboración de Diagramas de Actividad para registro, asignación y atención (`Oscar Josue Pleitez Lopez`).
  * Elaboración de Diagramas de Secuencia y Comunicación para programación de citas y notificaciones (`Oscar Josue Pleitez Lopez` / `Victor Daniel Escobar Morán`).
  * Diseño de la Máquina de Estados de la entidad `SOLICITUD` (`Oscar Josue Pleitez Lopez`).
* **Incremento:** Modelos dinámicos completos y consistentes con los casos de uso.
* **Seguimiento:** Se acordó estandarizar los nombres de mensajes entre secuencia y comunicación para mantener consistencia.

### Sprint 3: Estructura y Arquitectura
* **Objetivo:** Definir la arquitectura lógica, modular y física del sistema.
* **Tareas realizadas:**
  * Construcción del Diagrama de Clases integrado con atributos, visibilidades, operaciones y multiplicidades (`Victor Daniel Escobar Morán`).
  * Diseño de Diagramas de Paquetes, Componentes y Despliegue (`Victor Daniel Escobar Morán`).
* **Incremento:** Arquitectura completa en archivo editable `.mdj` y exportaciones PNG.
* **Seguimiento:** Se desacopló el `Servicio Externo de Notificaciones` como componente independiente para reducir el acoplamiento.

### Sprint 4: Persistencia e Integración
* **Objetivo:** Traducir el modelo de clases a un esquema relacional normalizado y asegurar trazabilidad.
* **Tareas realizadas:**
  * Diseño del Modelo Lógico de Datos en 3FN y Diccionario de Datos de las 13 tablas (`Oscar Josue Pleitez Lopez`).
  * Elaboración de Matriz de Trazabilidad entre requisitos, UML y tablas (`Jose Francisco Martinez Ramos` / `Axel Rodrigo Rodas Serrano`).
* **Incremento:** Modelo de persistencia, diccionario de datos completo y trazabilidad verificada.
* **Seguimiento:** Se verificó correspondencia 1 a 1 entre las clases del dominio y las tablas relacionales (`ESTUDIANTE`, `USUARIO`, `SOLICITUD`, `CITA`, `HISTORIALSOLICITUD`, `ATENCION`, `NOTIFICACION`).

### Sprint 5: Validación y Presentación
* **Objetivo:** Auditar la calidad integral, documentar decisiones de diseño y preparar los entregables finales en GitHub.
* **Tareas realizadas:**
  * Documentación de decisiones de calidad, escalabilidad y mantenibilidad (`Victor Daniel Escobar Morán` / `Axel Rodrigo Rodas Serrano`).
  * Revisión de formato APA 7ma Edición, estructura del repositorio y `README.md` (`Axel Rodrigo Rodas Serrano` / `Julia Damaris Ruiz Chulo`).
  * Producción del video explicativo de 2 minutos y presentación para defensa (`Todo el equipo`).
* **Incremento:** Repositorio público completo, video MP4 y presentación final lista para Microsoft Teams.
* **Seguimiento:** Integración final completada y verificada en modo incógnito antes de la fecha límite.
