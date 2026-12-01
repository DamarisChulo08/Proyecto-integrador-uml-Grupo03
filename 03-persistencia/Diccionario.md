[Base de datos proyecto 5 ev.xlsx](https://github.com/user-attachments/files/35656776/Base.de.datos.proyecto.5.ev.xlsx)
# Diccionario de Datos - Sistema Integral de Gestión de Atención Universitaria (SIGAU)

| Tabla | Columna | Tipo de Dato | Nulo | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| **ESTUDIANTE** | `ID_ESTUDIANTE` | `INT IDENTITY(1,1)` | PK | Identificador único del estudiante |
| **ESTUDIANTE** | `CARNET` | `VARCHAR(20)` | No | Carnet del estudiante |
| **ESTUDIANTE** | `NOMBRES_ESTUDIANTE` | `VARCHAR(100)` | No | Nombres del estudiante |
| **ESTUDIANTE** | `APELLIDO_ESTUDIANTE` | `VARCHAR(100)` | No | Apellidos del estudiante |
| **ESTUDIANTE** | `CORREO_ESTUDIANTE` | `VARCHAR(120)` | No | Correo electrónico del estudiante |
| **ESTUDIANTE** | `TELEFONO_ESTUDIANTE` | `VARCHAR(20)` | Sí | Teléfono del estudiante |
| **ESTUDIANTE** | `CARRERA` | `VARCHAR(100)` | No | Carrera del estudiante |
| **ESTUDIANTE** | `FECHA_REGISTRO` | `DATETIME2` | No | Fecha en que se generó la solicitud |
| **USUARIO** | `ID_USUARIO` | `INT IDENTITY(1,1)` | PK | Identificador único del usuario |
| **USUARIO** | `NOMBRE_USUARIO` | `VARCHAR(100)` | No | Nombre del usuario |
| **USUARIO** | `APELLIDO_USUARIO` | `VARCHAR(100)` | No | Apellido del usuario |
| **USUARIO** | `CORREO` | `VARCHAR(120)` | No | Correo para login |
| **USUARIO** | `CONTRASEÑA` | `VARCHAR(255)` | No | Contraseña del login |
| **USUARIO** | `ACTIVO` | `BIT` | No | Si está activo (`DEFAULT 1`) |
| **USUARIO** | `CREACION_FECHA` | `DATETIME` | No | Fecha de creación |
| **FUNCION** | `ID_FUNCION` | `INT IDENTITY(1,1)` | PK | Identificador de la función |
| **FUNCION** | `NOMBRE_FUNCION` | `VARCHAR(50)` | No | Nombre de la función |
| **FUNCION** | `DESCRIPCION` | `VARCHAR(200)` | Sí | Descripción de la función |
| **PERMISO** | `ID_PERMISO` | `INT IDENTITY(1,1)` | PK | Número identificador del permiso |
| **PERMISO** | `PERMISO_NOMBRE` | `VARCHAR(80)` | No | Nombre del permiso |
| **PERMISO** | `DESC_PERMISO` | `VARCHAR(200)` | Sí | Descripción del permiso |
| **USUARIOFUNCION** | `ID_USUARIO` | `INT` | No | Identificador del usuario al que se le asigna la función |
| **USUARIOFUNCION** | `ID_FUNCION` | `INT` | No | Identificador de la función asignada al usuario |
| **PERMISOS_FUNCION** | `ID_FUNCION` | `INT` | No | Identificador de la función a la que se le otorgan los permisos |
| **PERMISOS_FUNCION** | `ID_PERMISO` | `INT` | No | Identificador del permiso otorgado a la función |
| **SOLICITUDCATEGORIA** | `ID_CATEGORIA` | `INT IDENTITY(1,1)` | PK | Identificador de la categoría |
| **SOLICITUDCATEGORIA** | `NOMBRE` | `VARCHAR(80)` | No | Nombre de la categoría |
| **SOLICITUDCATEGORIA** | `DESCRIPCION` | `VARCHAR(200)` | Sí | Descripción de la categoría |
| **SOLICITUDCATEGORIA** | `ACTIVO` | `BIT` | No | Si está activa (`DEFAULT 1`) |
| **ESTADOSOLICITUD** | `ID_ESTADO` | `INT IDENTITY(1,1)` | PK | Identificador del estado |
| **ESTADOSOLICITUD** | `NOMBREESTADO` | `VARCHAR(50)` | No | Nombre del estado |
| **ESTADOSOLICITUD** | `DESCESTADO` | `VARCHAR(200)` | Sí | Descripción del estado |
| **SOLICITUD** | `ID_SOLICITUD` | `INT IDENTITY(1,1)` | PK | Identificador de la solicitud |
| **SOLICITUD** | `ID_ESTUDIANTE` | `INT` | No | Identificador del estudiante que realiza la solicitud |
| **SOLICITUD** | `ID_CATEGORIA` | `INT` | No | Identificador de la categoría a la que pertenece la solicitud |
| **SOLICITUD** | `ID_ESTADO` | `INT` | No | Identificador del estado actual de la solicitud |
| **SOLICITUD** | `RESPONSABLE_ACTUAL` | `INT` | Sí | Identificador del usuario responsable de atender actualmente la solicitud |
| **SOLICITUD** | `ASUNTO` | `VARCHAR(150)` | No | Asunto de la solicitud |
| **SOLICITUD** | `DESCRIPCION` | `NVARCHAR(1000)` | No | Descripción detallada |
| **SOLICITUD** | `FECHASOLICITUD` | `DATETIME` | No | Fecha de creación |
| **SOLICITUD** | `FECHACIERRE` | `DATETIME` | Sí | Fecha de cierre |
| **ASIGNACIONSOLICITUD** | `ID_ASIGNACION` | `INT IDENTITY(1,1)` | PK | Identificador de la asignación |
| **ASIGNACIONSOLICITUD** | `ID_SOLICITUD` | `INT` | No | Identificador de la solicitud a la que se le realiza la asignación |
| **ASIGNACIONSOLICITUD** | `ID_USUARIO` | `INT` | No | Usuario que asigna |
| **ASIGNACIONSOLICITUD** | `ID_USUARIO_ASIGNADO` | `INT` | No | Usuario asignado |
| **ASIGNACIONSOLICITUD** | `FECHA_ASIGNACION` | `DATETIME` | No | Fecha de asignación |
| **ASIGNACIONSOLICITUD** | `FECHA_FINALIZACION` | `DATETIME` | Sí | Fecha de finalización |
| **ASIGNACIONSOLICITUD** | `OBSERVACION` | `VARCHAR(300)` | Sí | Observaciones a la solicitud |
| **CITA** | `ID_CITA` | `INT IDENTITY(1,1)` | PK | Identificador de la cita |
| **CITA** | `ID_SOLICITUD` | `INT` | No | Identificador de la solicitud a la que pertenece la cita |
| **CITA** | `ID_USUARIO` | `INT` | No | Identificador del usuario que programa o atiende la cita |
| **CITA** | `FECHA_INICIO` | `DATETIME` | No | Fecha de inicio |
| **CITA** | `FECHA_FIN` | `DATETIME` | No | Fecha de fin |
| **CITA** | `ESTADO` | `VARCHAR(30)` | No | Estado (`DEFAULT 'Programada'`) |
| **CITA** | `OBSERVACION` | `VARCHAR(300)` | Sí | Observación de la cita |
| **HISTORIALSOLICITUD** | `ID_HISTORIAL` | `INT IDENTITY(1,1)` | PK | Identificador del historial |
| **HISTORIALSOLICITUD** | `ID_SOLICITUD` | `INT` | No | Identificador de la solicitud a la que pertenece el registro del historial |
| **HISTORIALSOLICITUD** | `ID_USUARIO` | `INT` | No | Usuario que hizo el cambio |
| **HISTORIALSOLICITUD** | `ID_ESTADO_ANTERIOR` | `INT` | Sí | Estado anterior |
| **HISTORIALSOLICITUD** | `ID_ESTADO_NUEVO` | `INT` | Sí | Estado nuevo |
| **HISTORIALSOLICITUD** | `ACCION` | `VARCHAR(100)` | No | Acción realizada para la solicitud |
| **HISTORIALSOLICITUD** | `DETALLE` | `NVARCHAR(1000)` | Sí | Detalle de la acción realizada |
| **HISTORIALSOLICITUD** | `FECHAACCION` | `DATETIME` | No | Fecha de la acción |
| **ATENCION** | `ID_ATENCION` | `INT IDENTITY(1,1)` | PK | Identificador de la atención que se dio |
| **ATENCION** | `ID_SOLICITUD` | `INT` | No | Identificador de la solicitud a la que pertenece la atención |
| **ATENCION** | `ID_USUARIO` | `INT` | No | Usuario que la atendió |
| **ATENCION** | `RESULTADO` | `VARCHAR(1000)` | No | Resultado de la atención |
| **ATENCION** | `OBSERVACIONES` | `VARCHAR(1000)` | Sí | Observaciones adicionales |
| **ATENCION** | `FECHA_ATENCION` | `DATETIME` | No | Fecha de la atención |
| **ATENCION** | `TIPO_CIERRE` | `VARCHAR(50)` | Sí | Tipo de cierre |
| **NOTIFICACION** | `ID_NOTIFICACION` | `INT IDENTITY(1,1)` | PK | Identificador de la notificación generada |
| **NOTIFICACION** | `ID_USUARIO` | `INT` | No | Identificador del usuario destinatario de la notificación |
| **NOTIFICACION** | `ID_SOLICITUD` | `INT` | Sí | Identificador de la solicitud asociada a la notificación |
| **NOTIFICACION** | `MENSAJE` | `NVARCHAR(500)` | No | Mensaje de la notificación |
| **NOTIFICACION** | `FECHA_ENVIO` | `DATETIME` | No | Fecha de envío |
| **NOTIFICACION** | `VISTA` | `BIT` | No | Si fue vista (`DEFAULT 0`) |
```[cite: 18, 19]
