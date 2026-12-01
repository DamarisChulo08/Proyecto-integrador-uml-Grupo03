
# Análisis de Sistemas y Requisitos
## Sistema Integral de Gestión de Atención Universitaria

**Proyecto:** Proyecto Integrador Grupal – Lenguaje Unificado de Modelado (AYDS-I)  
**Rol responsable:** Analista de Sistemas y Requisitos  
**Herramienta de modelado:** StarUML 5  
**Metodología del equipo:** Scrum  

---

## 1. Descripción del problema

Actualmente, la institución de educación superior recibe solicitudes de atención estudiantil por distintos medios, lo que provoca que la información se encuentre dispersa y que el seguimiento de cada caso dependa, en gran medida, de registros manuales. Esta situación dificulta identificar con rapidez a la persona responsable de atender una solicitud, consultar su estado y recuperar los antecedentes de una atención.

También se presentan inconvenientes al coordinar citas, conservar el historial de las solicitudes y preparar reportes que permitan conocer el comportamiento de la atención estudiantil. Como consecuencia, el personal puede invertir tiempo adicional en localizar información y los estudiantes no siempre cuentan con una forma centralizada de consultar el avance de sus gestiones.

El problema principal es la falta de una herramienta centralizada que permita administrar de manera ordenada las solicitudes de atención universitaria desde su registro hasta su resolución.

## 2. Justificación

Se propone desarrollar un Sistema Integral de Gestión de Atención Universitaria que reúna en una plataforma la información relacionada con estudiantes, solicitudes, responsables, citas y resultados de atención.

La implementación de este sistema permitiría mejorar la organización de los casos, facilitar el seguimiento, reducir los conflictos al programar citas y mantener un historial consultable de las acciones realizadas. Además, ofrecería información para que los coordinadores puedan supervisar la carga de trabajo y tomar decisiones con base en reportes.

La propuesta busca mejorar la experiencia de los estudiantes y apoyar al personal administrativo mediante procesos más claros, trazables y consistentes.

## 3. Objetivos

### 3.1 Objetivo general

Analizar y definir los requisitos de un sistema de información que centralice la gestión de solicitudes de atención universitaria, facilitando su registro, asignación, seguimiento, programación de citas, documentación de resultados y generación de reportes.

### 3.2 Objetivos específicos

- Identificar las necesidades de los estudiantes y del personal involucrado en la atención universitaria.
- Definir el alcance y las funcionalidades que deberá ofrecer el sistema.
- Establecer requisitos funcionales y no funcionales claros, identificables y verificables.
- Documentar reglas de negocio que regulen el registro, asignación, atención y cierre de solicitudes.
- Definir criterios de aceptación que permitan comprobar el cumplimiento de los requisitos.
- Relacionar los requisitos con los casos de uso para mantener la trazabilidad durante el modelado UML.

## 4. Alcance del sistema

### 4.1 Dentro del alcance

El sistema contemplará las siguientes funcionalidades:

1. Registro y consulta de estudiantes.
2. Registro y categorización de solicitudes de atención.
3. Asignación de solicitudes a personal responsable.
4. Consulta del estado de las solicitudes.
5. Programación, modificación y cancelación de citas.
6. Registro de observaciones, resultados y acciones de atención.
7. Conservación del historial de solicitudes y cambios relevantes.
8. Cierre y reapertura autorizada de solicitudes.
9. Administración de usuarios, roles, permisos y parámetros.
10. Notificaciones de cambios relevantes.
11. Generación de reportes de solicitudes, tiempos de atención y carga de trabajo.

### 4.2 Fuera del alcance

Para delimitar el proyecto y evitar agregar funcionalidades que no están contempladas en el planteamiento inicial, se consideran fuera del alcance:

- Gestión de matrícula, inscripción de asignaturas y notas académicas.
- Procesamiento de pagos, cobros o trámites financieros.
- Gestión de recursos humanos, planillas o contratación de personal.
- Videollamadas o atención remota integrada dentro de la plataforma.
- Aplicación móvil nativa independiente.
- Integración con sistemas externos institucionales que no hayan sido especificados.
- Automatización de decisiones académicas; el sistema servirá para gestionar y dar seguimiento a la atención, no para sustituir decisiones del personal autorizado.

Estas exclusiones son propuestas para delimitar el proyecto y podrán ajustarse si el equipo acuerda incorporar alguna de ellas.

## 5. Interesados y actores

| Interesado / actor | Descripción | Necesidad o responsabilidad |
|---|---|---|
| Estudiante | Persona que solicita atención en la institución | Registrar solicitudes, consultar su estado, revisar citas y resultados |
| Personal de atención | Usuario encargado de gestionar los casos asignados | Revisar solicitudes, atenderlas, programar citas y documentar resultados |
| Coordinador | Responsable de supervisar la operación | Distribuir la carga de trabajo, dar seguimiento y consultar reportes |
| Administrador del sistema | Responsable de la administración funcional de la plataforma | Gestionar usuarios, roles, permisos y parámetros |
| Servicio externo de notificaciones | Servicio que apoya el envío de avisos | Entregar notificaciones cuando el sistema solicite su envío |
| Institución universitaria | Organización beneficiaria del sistema | Mejorar la organización, trazabilidad y control de la atención |

## 6. Requisitos funcionales

Los requisitos funcionales describen las acciones que el sistema deberá permitir realizar.

| Código | Requisito funcional | Prioridad |
|---|---|---|
| RF-01 | El sistema deberá permitir registrar estudiantes con un identificador institucional único y sus datos básicos de contacto. | Alta |
| RF-02 | El sistema deberá permitir consultar la información de un estudiante registrado. | Alta |
| RF-03 | El sistema deberá permitir registrar solicitudes de atención asociadas a un estudiante, incluyendo fecha, categoría, descripción y estado inicial. | Alta |
| RF-04 | El sistema deberá permitir categorizar las solicitudes de atención de acuerdo con los tipos definidos por la institución. | Alta |
| RF-05 | El sistema deberá permitir asignar una solicitud a un miembro autorizado del personal de atención. | Alta |
| RF-06 | El sistema deberá permitir que el personal autorizado consulte y gestione las solicitudes que tenga asignadas. | Alta |
| RF-07 | El sistema deberá permitir programar citas relacionadas con una solicitud, indicando responsable, fecha, hora y detalles necesarios. | Alta |
| RF-08 | El sistema deberá permitir modificar o cancelar citas previamente registradas, conservando la información del cambio. | Alta |
| RF-09 | El sistema deberá permitir consultar el estado actual y el historial de una solicitud, incluyendo sus cambios relevantes. | Alta |
| RF-10 | El sistema deberá permitir al personal autorizado registrar observaciones, acciones realizadas y resultados de la atención. | Alta |
| RF-11 | El sistema deberá permitir cerrar solicitudes atendidas y gestionar su reapertura cuando exista autorización. | Alta |
| RF-12 | El sistema deberá permitir administrar usuarios, roles y permisos de acceso. | Alta |
| RF-13 | El sistema deberá emitir o solicitar el envío de notificaciones ante cambios relevantes, como asignaciones, citas o actualizaciones de estado. | Media |
| RF-14 | El sistema deberá generar reportes sobre solicitudes registradas, tiempos de atención y carga de trabajo del personal. | Media |

## 7. Requisitos no funcionales

Los requisitos no funcionales establecen condiciones de calidad y funcionamiento.

| Código | Requisito no funcional | Forma de verificación |
|---|---|---|
| RNF-01 Seguridad | El acceso a las funciones deberá estar controlado mediante autenticación y permisos asociados al rol del usuario. | Comprobar que usuarios no autorizados no puedan acceder a funciones restringidas. |
| RNF-02 Privacidad | Los datos personales y el historial de atención solo deberán estar disponibles para usuarios autorizados según sus responsabilidades. | Realizar pruebas de acceso con diferentes roles. |
| RNF-03 Usabilidad | Las funciones principales deberán presentarse mediante una interfaz clara, con nombres comprensibles y navegación consistente. | Prueba de uso con escenarios de registro, consulta y gestión de solicitudes. |
| RNF-04 Rendimiento | En condiciones normales de operación, las consultas habituales deberán responder en un tiempo objetivo máximo de 3 segundos. | Medir el tiempo de respuesta en pruebas con datos representativos. |
| RNF-05 Disponibilidad | El sistema deberá estar disponible durante el horario de operación institucional, exceptuando mantenimientos previamente planificados. | Revisar registros de disponibilidad y mantenimientos. |
| RNF-06 Integridad | El sistema deberá validar los datos requeridos y evitar registros inconsistentes, como estudiantes duplicados por identificador institucional. | Ejecutar pruebas con datos incompletos, duplicados y relaciones inválidas. |
| RNF-07 Mantenibilidad | La solución deberá organizarse en módulos con responsabilidades definidas y documentación de los elementos principales. | Revisar la organización del diseño, documentación y dependencias. |
| RNF-08 Compatibilidad | La interfaz web deberá poder utilizarse en versiones actuales de navegadores comunes de escritorio. | Ejecutar pruebas básicas en navegadores seleccionados por el equipo. |

**Nota:** Los tiempos y condiciones anteriores son valores propuestos para hacer verificables los requisitos; el equipo debe confirmar si son adecuados para su diseño.

## 8. Reglas de negocio

| Código | Regla |
|---|---|
| RN-01 | Cada estudiante deberá identificarse de manera única dentro del sistema. |
| RN-02 | Toda solicitud deberá estar asociada a un estudiante y contener fecha de registro, categoría y estado. |
| RN-03 | Solo el personal autorizado podrá gestionar las solicitudes que le correspondan. |
| RN-04 | El sistema deberá prevenir citas incompatibles para un mismo responsable en el mismo horario. |
| RN-05 | Los cambios relevantes y las acciones realizadas durante la atención deberán conservarse en el historial. |
| RN-06 | Una solicitud cerrada conservará su información histórica; su reapertura deberá ser autorizada. |
| RN-07 | Las funciones disponibles dependerán del rol y de los permisos asignados al usuario. |
| RN-08 | Una cita deberá estar relacionada con una solicitud de atención y contar con responsable, fecha y hora. |
| RN-09 | El cierre de una solicitud deberá registrar el resultado o la información de cierre correspondiente. |

Las reglas RN-01 a RN-07 provienen del planteamiento del proyecto; RN-08 y RN-09 son precisiones propuestas para mantener la consistencia del proceso y deberán ser validadas por el equipo.

## 9. Criterios de aceptación

Los criterios siguientes permitirán comprobar que las funcionalidades principales se comportan como se espera.

| Código | Criterio de aceptación |
|---|---|
| CA-01 | Al registrar un estudiante con un identificador institucional ya existente, el sistema deberá rechazar el duplicado y mostrar un mensaje que explique el motivo. |
| CA-02 | Al registrar una solicitud con los datos obligatorios completos y un estudiante existente, el sistema deberá guardarla y asignarle un identificador y estado inicial. |
| CA-03 | Al intentar registrar una solicitud sin estudiante, categoría o descripción requerida, el sistema deberá indicar los campos pendientes y no guardar el registro incompleto. |
| CA-04 | Un coordinador o usuario autorizado deberá poder asignar una solicitud a un miembro del personal habilitado; la asignación deberá quedar registrada. |
| CA-05 | Un usuario sin permiso de gestión no deberá poder modificar una solicitud asignada a otro responsable. |
| CA-06 | Si se intenta programar una cita en un horario ocupado por el mismo responsable, el sistema deberá impedir la reserva y solicitar otro horario. |
| CA-07 | Al modificar o cancelar una cita, el sistema deberá reflejar el cambio y conservar su registro histórico. |
| CA-08 | Al consultar una solicitud, un usuario autorizado deberá visualizar su estado actual y los eventos históricos disponibles. |
| CA-09 | Al registrar el resultado de una atención, el sistema deberá guardar las observaciones y asociarlas a la solicitud correspondiente. |
| CA-10 | Una solicitud cerrada no deberá modificarse ni reabrirse por un usuario sin autorización. |
| CA-11 | Al cambiar un estado o asignación que genere una notificación, el sistema deberá registrar la solicitud de envío o el resultado de la notificación, según la integración disponible. |
| CA-12 | Los reportes deberán mostrar datos acordes con los filtros seleccionados y permitir consultar solicitudes, tiempos de atención y carga de trabajo. |

## 10. Supuestos

- La institución proporcionará o definirá los datos necesarios para identificar a los estudiantes.
- Existirá personal responsable de atender las solicitudes y un coordinador que supervise el proceso.
- La institución definirá las categorías de solicitudes, los estados permitidos y los permisos por rol.
- Los usuarios contarán con dispositivos y conexión a la red necesarios para acceder al sistema.
- La institución definirá el horario de atención y las reglas para programar citas.
- El servicio externo de notificaciones estará disponible o se definirá una alternativa si no se logra integrarlo.
- El proyecto académico modelará una solución propuesta; no necesariamente desarrollará ni desplegará un sistema productivo real.

## 11. Restricciones

- El modelado UML deberá realizarse con StarUML versión 5.
- Los diagramas y documentos deberán incorporarse al repositorio público de GitHub del equipo.
- Los diagramas deberán mantener coherencia entre requisitos, casos de uso y modelos elaborados por los demás integrantes.
- La solución deberá respetar los roles y responsabilidades definidos en el planteamiento.
- El alcance académico y el tiempo disponible limitan la implementación de integraciones externas y funcionalidades adicionales.
- El repositorio deberá incluir fuentes editables y exportaciones legibles de los diagramas, según las instrucciones del proyecto.

## 12. Matriz de trazabilidad

Esta matriz relaciona los requisitos funcionales con los casos de uso propuestos. Los códigos de caso de uso servirán para mantener consistencia al elaborar el diagrama UML y los demás modelos.

| Requisito | Caso(s) de uso relacionado(s) |
|---|---|
| RF-01 | UC-01 Registrar estudiante |
| RF-02 | UC-02 Consultar estudiante |
| RF-03 | UC-03 Registrar solicitud |
| RF-04 | UC-03 Registrar solicitud / UC-04 Gestionar solicitud |
| RF-05 | UC-04 Gestionar solicitud |
| RF-06 | UC-04 Gestionar solicitud |
| RF-07 | UC-05 Gestionar cita |
| RF-08 | UC-05 Gestionar cita |
| RF-09 | UC-06 Consultar seguimiento |
| RF-10 | UC-04 Gestionar solicitud |
| RF-11 | UC-04 Gestionar solicitud |
| RF-12 | UC-07 Administrar usuarios y permisos |
| RF-13 | UC-08 Enviar notificación |
| RF-14 | UC-09 Generar reportes |

## 13. Casos de uso identificados

| Código | Caso de uso | Actor principal | Descripción breve |
|---|---|---|---|
| UC-01 | Registrar estudiante | Personal de atención / Administrador | Registra los datos de un estudiante y valida que su identificador sea único. |
| UC-02 | Consultar estudiante | Personal de atención / Coordinador | Busca y consulta información del estudiante. |
| UC-03 | Registrar solicitud | Estudiante | Registra una nueva solicitud de atención asociada a su información. |
| UC-04 | Gestionar solicitud | Personal de atención / Coordinador | Revisa, asigna, actualiza, atiende, registra resultados y cierra una solicitud según permisos. |
| UC-05 | Gestionar cita | Estudiante / Personal de atención | Programa, modifica o cancela citas relacionadas con solicitudes. |
| UC-06 | Consultar seguimiento | Estudiante / Personal de atención / Coordinador | Consulta el estado y el historial de una solicitud según los permisos del actor. |
| UC-07 | Administrar usuarios y permisos | Administrador | Gestiona cuentas, roles, permisos y parámetros. |
| UC-08 | Enviar notificación | Sistema / Servicio externo de notificaciones | Solicita el envío de avisos por eventos relevantes del sistema. |
| UC-09 | Generar reportes | Coordinador | Obtiene reportes de solicitudes, tiempos de atención y carga de trabajo. |

## 14. Consideraciones para el diagrama UML de casos de uso

- El límite del sistema debe identificarse con el nombre **Sistema Integral de Gestión de Atención Universitaria**.
- Los actores deben ubicarse fuera del límite del sistema.
- Los casos de uso deben representarse con verbos y nombres claros.
- Las asociaciones actor–caso de uso deben reflejar quién participa en cada función.
- Las relaciones `<<include>>` y `<<extend>>` solo se deben utilizar cuando exista una dependencia o comportamiento opcional real; no se deben agregar únicamente para adornar el diagrama.
- El servicio externo de notificaciones se representa como actor externo si la solución contempla su integración.
- El diagrama debe ser consistente con los requisitos funcionales y con las reglas de negocio documentadas.

## 15. Validación del análisis

Antes de integrar esta sección al repositorio, el equipo deberá revisar y confirmar:

- Que los requisitos reflejen las funciones acordadas para el sistema.
- Que no existan requisitos repetidos, contradictorios o fuera del alcance.
- Que los actores tengan responsabilidades claras.
- Que las reglas de negocio sean compatibles con los casos de uso.
- Que cada requisito funcional pueda relacionarse con uno o más casos de uso.
- Que los criterios de aceptación permitan comprobar el comportamiento esperado.
- Que las decisiones propuestas (por ejemplo, tiempo objetivo de respuesta) sean aceptadas por el equipo.
- Que el diagrama de casos de uso sea consistente con el resto de los modelos UML.

---

## Referencia del proyecto

Documento base: *Proyecto Integrador Grupal – Análisis, modelado y diseño de un sistema de información utilizando UML*, AYDS-I, 2026. El análisis se elaboró a partir del problema, alcance funcional, actores, reglas de negocio y entregables definidos en la guía del proyecto.
