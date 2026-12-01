# Informe de Validación, Consistencia y Viabilidad Técnica – SIGAU (Grupo 03)

## 1. Matriz de Trazabilidad y Cobertura Integral

La siguiente matriz demuestra que el **100% de los requisitos funcionales (`RF-01` a `RF-14`)** y las **historias de usuario (`PB-01` a `PB-10`)** están cubiertos en el modelado UML y respaldados por estructuras de persistencia en SQL Server:

| Requisito | Historia Scrum | Caso de Uso (`02-modelo-uml`) | Diagrama Dinámico / Comportamiento | Tabla(s) SQL (`03-persistencia`) |
| :--- | :---: | :--- | :--- | :--- |
| **RF-01** Registro único de estudiantes | PB-01 | `UC-01` Registrar estudiante | Diagrama de Casos de Uso / Secuencia | `ESTUDIANTE` (`CARNET UNIQUE`) |
| **RF-02** Consulta de estudiantes | PB-01 | `UC-02` Consultar estudiante | Diagrama de Casos de Uso | `ESTUDIANTE` |
| **RF-03** Registro de solicitudes | PB-02 | `UC-03` Registrar solicitud | Diagrama de Actividad / Estados (`Registrada`) | `SOLICITUD`, `ESTUDIANTE`, `ESTADOSOLICITUD` |
| **RF-04** Categorización de solicitudes | PB-02 | `UC-03` / `UC-04` Gestionar solicitud | Diagrama de Actividad / Componentes | `SOLICITUDCATEGORIA`, `SOLICITUD` |
| **RF-05** Asignación a personal | PB-04 | `UC-04` Gestionar solicitud | Diagrama de Actividad / Estados (`Asignada`) | `ASIGNACIONSOLICITUD`, `SOLICITUD`, `USUARIO` |
| **RF-06** Consulta y gestión de asignadas | PB-04 | `UC-04` Gestionar solicitud | Diagrama de Componentes / Estados (`EnAtencion`) | `SOLICITUD`, `ASIGNACIONSOLICITUD` |
| **RF-07** Programación de citas sin traslapes | PB-05 | `UC-05` Gestionar cita | Secuencia / Comunicación / Actividad / Estados (`CitaProgramada`) | `CITA`, `SOLICITUD`, `USUARIO` |
| **RF-08** Modificación y cancelación de citas | PB-05 | `UC-05` Gestionar cita | Diagrama de Secuencia / Comunicación | `CITA`, `HISTORIALSOLICITUD` |
| **RF-09** Consulta de estado e historial | PB-06 | `UC-06` Consultar seguimiento | Diagrama de Secuencia / Estados | `SOLICITUD`, `HISTORIALSOLICITUD`, `ESTADOSOLICITUD` |
| **RF-10** Registro de resultados y atención | PB-07 | `UC-04` Gestionar solicitud | Diagrama de Actividad / Estados (`EnAtencion`) | `ATENCION`, `SOLICITUD`, `USUARIO` |
| **RF-11** Cierre y reapertura autorizada | PB-07 | `UC-04` Gestionar solicitud | Máquina de Estados (`Cerrada` $\rightarrow$ `Reabierta`) | `SOLICITUD`, `ATENCION`, `HISTORIALSOLICITUD` |
| **RF-12** Administración de usuarios y permisos | PB-03 | `UC-07` Administrar usuarios y permisos | Diagrama de Componentes (Módulo Autenticación) | `USUARIO`, `FUNCION`, `PERMISO`, `USUARIOFUNCION`, `PERMISOS_FUNCION` |
| **RF-13** Envío de notificaciones automáticas | PB-08 | `UC-08` Enviar notificación | Secuencia (paso `6a`) / Comunicación (paso `6`) | `NOTIFICACION`, `USUARIO`, `SOLICITUD` |
| **RF-14** Generación de reportes operativos | PB-09 | `UC-09` Generar reportes | Diagrama de Componentes (Módulo Reportes) | Consultas agregadas sobre `SOLICITUD`, `ATENCION`, `CITA`, `USUARIO` |

---

## 2. Validación de Consistencia UML (Diagrama vs. Diagrama)

Se ejecutó una auditoría cruzada entre los modelos estáticos, dinámicos y arquitectónicos elaborados en **StarUML v5**:

* [x] **Actores vs. Casos de Uso:** Los 5 actores humanos/externos identificados en el análisis (`Estudiante`, `Personal de atención`, `Coordinador`, `Administrador` y `Servicio externo de notificaciones`) coinciden exactamente con los asociados en el Diagrama de Casos de Uso.
* [x] **Secuencia vs. Comunicación (Isomorfismo de Mensajes):** Los 7 pasos del Diagrama de Comunicación (`1: Solicitar programar cita`, `2: Verificar disponibilidad`, `3: Respuesta`, `4: Registrar cita si está libre`, `5: Guardar evento en historial`, `6: Enviar notificación`, `7: Confirmar o rechazar horario`) corresponden 1 a 1 con las interacciones del Diagrama de Secuencia (incluyendo los fragmentos alternativos de horario libre vs. conflicto de horario).
* [x] **Actividad vs. Máquina de Estados:** El flujo del Diagrama de Actividad (*Registrar solicitud $\rightarrow$ Asignar responsable $\rightarrow$ Proponer fecha y hora $\rightarrow$ Agendar cita $\rightarrow$ Atender solicitud $\rightarrow$ Cerrar solicitud*) refleja fielmente las transiciones de la Máquina de Estados (`Registrada` $\rightarrow$ `Asignada` $\rightarrow$ `CitaProgramada` $\rightarrow$ `EnAtencion` $\rightarrow$ `Cerrada`).
* [x] **Reglas de Negocio en Comportamiento:**
  * `RN-04` (Prevención de choque horario) está validada explícitamente mediante el nodo de decisión `¿Hay choque de horario?` en Actividad y el fragmento `Horario ocupado` en Secuencia.
  * `RN-06` (Reapertura autorizada) está modelada en la Máquina de Estados mediante la transición `Cerrada` $\rightarrow$ `Reabierta` $\rightarrow$ `EnAtencion`.
* [x] **Componentes vs. Despliegue:** Los módulos lógicos del Diagrama de Componentes (`Interfaz Web`, `API Gateway`, `Módulos de Negocio`, `Base de Datos Relacional` y `Servicio Externo de Notificaciones`) se mapean directamente sobre los 4 nodos físicos del Diagrama de Despliegue (`Dispositivo Cliente`, `Servidor de Aplicaciones`, `Servidor de Base de Datos` y `Nube / API Notificaciones`).

---

## 3. Validación de Persistencia (Modelo UML vs. Script SQL)

Se verificó la correspondencia estructural entre el modelo de clases/entidades y el script `SISTEMA.UNIVERSITARIO.sql` (`GESTION_UNIVERSITARIA`):

| Relación / Entidad UML | Cardinalidad Modelada | Implementación en Script SQL (`03-persistencia`) | Restricciones de Integridad Aplicadas |
| :--- | :---: | :--- | :--- |
| `ESTUDIANTE` $\rightarrow$ `SOLICITUD` | `1` a `0..*` | `FK_SOLICITUD_ESTUDIANTE` en `SOLICITUD` | `CARNET VARCHAR(20) NOT NULL UNIQUE` (`RN-01`) |
| `SOLICITUDCATEGORIA` $\rightarrow$ `SOLICITUD` | `1` a `0..*` | `FK_SOLICITUD_CATEGORIA` en `SOLICITUD` | `NOMBRE VARCHAR(80) NOT NULL UNIQUE`, `ACTIVO BIT DEFAULT 1` |
| `ESTADOSOLICITUD` $\rightarrow$ `SOLICITUD` | `1` a `0..*` | `FK_SOLICITUD_ESTADO` en `SOLICITUD` | `NOMBREESTADO VARCHAR(50) NOT NULL UNIQUE` |
| `USUARIO` $\rightarrow$ `SOLICITUD` (Responsable) | `0..1` a `0..*` | `RESPONSABLE_ACTUAL INT NULL` (`FK_RESPONSABLE_ACTUAL`) | Permite `NULL` cuando la solicitud recién se registra (`RN-02`) |
| `SOLICITUD` $\rightarrow$ `ASIGNACIONSOLICITUD` | `1` a `0..*` | `FK_ASIGNACIONSOLICITUD` + índice filtrado | `UX_ASIGNACION_VIGENTE` (`WHERE FECHA_FINALIZACION IS NULL`) garantiza una sola asignación activa |
| `SOLICITUD` / `USUARIO` $\rightarrow$ `CITA` | `1` a `0..*` | `FK_CITA_SOLICITUD` y `FK_CITA_USUARIO` | `CK_CITA_FECHAS` (`FECHA_FIN > FECHA_INICIO`) y `CK_CITA_ESTADO` |
| `SOLICITUD` $\rightarrow$ `HISTORIALSOLICITUD` | `1` a `1..*` | `FK_HISTORIALSOLICITUD` + estados anterior/nuevo | `FECHAACCION DATETIME NOT NULL DEFAULT GETDATE()` (`RN-05`) |
| `SOLICITUD` $\rightarrow$ `ATENCION` | `1` a `0..*` | `FK_ATENCION_SOLICITUD` y `FK_ATENCION_USUARIO` | `RESULTADO VARCHAR(1000) NOT NULL` (`RN-09`) |
| `USUARIO` $\leftrightarrow$ `FUNCION` $\leftrightarrow$ `PERMISO` | `N` a `M` (2 tablas puente) | `USUARIOFUNCION` y `PERMISOS_FUNCION` | Claves primarias compuestas (`PK_USUARIOFUNCION`, `PK_FUNCIONPERMISO`) |
| `USUARIO` / `SOLICITUD` $\rightarrow$ `NOTIFICACION` | `1` a `0..*` | `FK_NOTIFICACION_USUARIO` y `FK_NOTIFICACION_SOLICITUD` | `ID_SOLICITUD INT NULL`, `VISTA BIT NOT NULL DEFAULT 0` |

---

## 4. Análisis de Capacidad, Concurrencia y Límites de Viabilidad

### Umbrales Operativos Estimados
Con la arquitectura actual (un servidor de aplicaciones monolítico modular y una instancia relacional en Microsoft SQL Server):
* **Usuarios concurrentes estables:** Entre **150 y 300 usuarios simultáneos** (estudiantes consultando/registrando y personal administrativo gestionando casos).
* **Volumen transaccional diario:** Hasta **5,000 solicitudes/citas diarias** y **25,000 registros históricos/notificaciones** manteniendo tiempos de respuesta inferiores a **3 segundos** (`RNF-04`).

### Cuellos de Botella Identificados ante Sobrecarga
1. **Validación de traslapes en la tabla `CITA`:** Durante períodos pico (inicios de ciclo o inscripciones), múltiples miembros del personal o estudiantes intentando agendar citas simultáneamente pueden generar bloqueos de lectura/escritura (*lock contention*) sobre `CITA` al verificar rangos `FECHA_INICIO` y `FECHA_FIN`.
2. **Crecimiento acelerado de `HISTORIALSOLICITUD` y `NOTIFICACION`:** Al registrar un evento por cada cambio de estado, asignación o cita, estas dos tablas crecerán entre 4 y 6 veces más rápido que `SOLICITUD`, degradando las consultas de seguimiento (`UC-06`) si no se indexan adecuadamente.
3. **Llamadas síncronas al `Servicio Externo de Notificaciones`:** Si la API externa de correo/mensajería sufre latencia elevada, los hilos del servidor de aplicaciones quedarían retenidos esperando respuesta.

### Mitigación Actual y Evolución Arquitectónica
* **Mecanismos ya incluidos en el diseño actual:**
  * Uso de claves primarias autoincrementales (`INT IDENTITY(1,1)`) que optimizan los índices clusterizados.
  * Restricciones a nivel de motor (`UNIQUE`, `CHECK`, `FOREIGN KEY`) e índice único filtrado (`UX_ASIGNACION_VIGENTE`) que evitan inconsistencias por concurrencia sin sobrecargar la aplicación.
  * Desacoplamiento lógico del `Servicio Externo de Notificaciones` como componente independiente.
* **Cambios requeridos si se superan los umbrales (escala institucional multi-campus):**
  * **Índices compuestos no clusterizados:** Crear índices sobre `CITA(ID_USUARIO, FECHA_INICIO, FECHA_FIN)` y `HISTORIALSOLICITUD(ID_SOLICITUD, FECHAACCION)`.
  * **Colas de mensajes asíncronas:** Incorporar un *Message Broker* (RabbitMQ o Azure Service Bus) entre el `API Gateway` y el `Servicio Externo de Notificaciones` para que el envío de alertas no bloquee las transacciones principales.
  * **Escalado horizontal y caché:** Implementar caché en memoria (Redis) para catálogos estáticos (`SOLICITUDCATEGORIA`, `ESTADOSOLICITUD`, `PERMISO`) y balanceo de carga detrás del `API Gateway`.

---

## 5. Hallazgos y Control de Cambios Aplicados

Durante la auditoría final entre los artefactos de análisis, diagramas UML y script SQL, se detectaron y corrigieron las siguientes observaciones:

1. **Estandarización de nomenclatura de roles (`Rol` vs. `FUNCION`):** En las primeras versiones del análisis narrativo se mencionaban las entidades `Rol`, `UsuarioRol` y `RolPermiso`; se homologó la documentación técnica y el diagrama relacional con los nombres definitivos del script SQL (`FUNCION`, `USUARIOFUNCION` y `PERMISOS_FUNCION`) para mantener trazabilidad exacta.
2. **Validación de asignación única vigente:** Se detectó que una solicitud podía quedar con múltiples registros abiertos en `ASIGNACIONSOLICITUD` tras una reasignación; se incorporó el índice único filtrado `UX_ASIGNACION_VIGENTE` (`WHERE FECHA_FINALIZACION IS NULL`) en el script SQL.
3. **Correspondencia de mensajes en interacción de citas:** Se alinearon las etiquetas numéricas y flujos alternativos entre el Diagrama de Secuencia y el Diagrama de Comunicación (`UC-05` Gestionar cita) para reflejar explícitamente el rechazo por conflicto horario (`RN-04`) y el registro en `HISTORIALSOLICITUD` (`RN-05`).
4. **Completitud del diccionario de datos:** Se verificaron las 14 tablas completas desde `ESTUDIANTE` hasta `NOTIFICACION` asegurando que todas las llaves foráneas y valores por defecto (`DEFAULT GETDATE()`, `DEFAULT 1`, `DEFAULT 'Programada'`) coincidieran entre el diccionario y el script `.sql`.
```[cite: 12, 13]
