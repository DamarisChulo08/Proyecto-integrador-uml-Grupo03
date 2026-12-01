[SISTEMA UNIVERSITARIO.sql](https://github.com/user-attachments/files/35655437/SISTEMA.UNIVERSITARIO.sql)

<img width="1433" height="987" alt="Modelo logico 5 ev" src="https://github.com/user-attachments/assets/1719b522-2042-4dda-a4d6-9866a414d7b7" />

De acuerdo con los requerimientos, se identifican las siguientes entidades:
N.º	Entidad	Descripción
1	Estudiante	Almacena la información de los estudiantes.
2	Usuario	Registra al personal autorizado que utiliza el sistema.
3	Funcion	Define los roles de los usuarios.
4	Permiso	Almacena las acciones que pueden realizarse en el sistema.
5	UsuarioRol	Relaciona usuarios con sus roles.
6	RolPermiso	Relaciona roles con sus permisos.
7	CategoriaSolicitud	Clasifica las solicitudes de atención.
8	EstadoSolicitud	Define los estados de las solicitudes.
9	Solicitud	Registra las solicitudes realizadas por los estudiantes.
10	AsignacionSolicitud	Registra el personal responsable de cada solicitud y sus cambios.
11	Cita	Administra la programación de citas.
12	HistorialSolicitud	Conserva los cambios y acciones realizados sobre cada solicitud.
13	Atencion	Registra los resultados, observaciones y cierres de atención.
14	Notificacion	Registra las notificaciones enviadas a los usuarios.
Justificación: Estas entidades permiten cubrir las funcionalidades principales: registro de estudiantes, recepción y clasificación de solicitudes, asignación de responsables, administración de citas, seguimiento histórico, control de acceso, registro de resultados y generación de información para reportes.
Los reportes no necesitan una tabla independiente, ya que pueden obtenerse mediante consultas SQL sobre las tablas anteriores.

Cada entidad identificada se transforma en una tabla dentro de la base de datos. Los atributos representan las características o datos que se necesitan almacenar.
A continuación, se presentan los atributos principales de cada tabla.





Tabla Estudiante: Almacena la información personal y académica de los estudiantes.
•	id_estudiante (PK)
•	carnet
•	nombres
•	apellidos
•	correo
•	telefono
•	carrera
•	fecha_registro
Tabla Usuario: Almacena los datos de las personas que tienen acceso al sistema.
•	id_usuario (PK)
•	nombres
•	apellidos
•	correo
•	contrasena_hash
•	activo
•	fecha_creacion
Tabla Rol: Define los diferentes perfiles de usuario.
•	id_rol (PK)
•	nombre
•	descripcion
Tabla Permiso: Registra los permisos disponibles para controlar las acciones dentro del sistema.
•	id_permiso (PK)
•	nombre
•	descripcion
 Tabla UsuarioRol: Permite relacionar los usuarios con los roles asignados.
•	id_usuario (PK, FK)
•	id_rol (PK, FK)
Tabla RolPermiso: Relaciona los roles con los permisos correspondientes.
•	id_rol (PK, FK)
•	id_permiso (PK, FK)

Tabla CategoriaSolicitud: Almacena las categorías utilizadas para clasificar las solicitudes.
•	id_categoria (PK)
•	nombre
•	descripcion
•	activo
Tabla EstadoSolicitud: Almacena los diferentes estados que puede tener una solicitud.
•	id_estado (PK)
•	nombre
•	descripcion
 Tabla Solicitud: Es una de las tablas centrales del sistema, ya que registra las solicitudes realizadas por los estudiantes.
•	id_solicitud (PK)
•	id_estudiante (FK)
•	id_categoria (FK)
•	id_estado (FK)
•	id_responsable_actual (FK, permite NULL)
•	asunto
•	descripcion
•	fecha_solicitud
•	fecha_cierre
Tabla AsignacionSolicitud: Registra las asignaciones realizadas a los usuarios responsables de atender las solicitudes.
•	id_asignacion (PK)
•	id_solicitud (FK)
•	id_usuario (FK)
•	id_usuario_asignador (FK)
•	fecha_asignacion
•	fecha_finalizacion
•	observación




 Tabla Cita: Permite almacenar las citas programadas para atender las solicitudes.
•	id_cita (PK)
•	id_solicitud (FK)
•	id_usuario (FK)
•	fecha_inicio
•	fecha_fin
•	estado
•	observacion
Tabla HistorialSolicitud
Registra las acciones y modificaciones realizadas durante el proceso de una solicitud.
•	id_historial (PK)
•	id_solicitud (FK)
•	id_usuario (FK)
•	id_estado_anterior (FK, permite NULL)
•	id_estado_nuevo (FK, permite NULL)
•	accion
•	detalle
•	fecha_accion
Tabla Atencion
Almacena la información de las atenciones realizadas sobre las solicitudes.
•	id_atencion (PK)
•	id_solicitud (FK)
•	id_usuario (FK)
•	resultado
•	observaciones
•	fecha_atencion
•	tipo_cierre
Tabla Notificacion
Registra las notificaciones enviadas a los usuarios.
•	id_notificacion (PK)
•	id_usuario (FK)
•	id_solicitud (FK, permite NULL)
•	mensaje
•	fecha_envio
•	leida
Definición de tipos de datos
Para la implementación en Microsoft SQL Server se seleccionaron tipos de datos de acuerdo con la naturaleza de la información que se almacenará.
Los tipos principales utilizados son:

INT: Identificadores numéricos de las entidades.
VARCHAR: Nombres, apellidos, correos, carnets y otros textos de longitud definida.
DATE: Nombres, apellidos, correos, carnets y otros textos de longitud definida.
DATETIME: Fechas y horas de registros, citas y acciones.

BIT: Valores booleanos, como activo y leida.

La selección de estos tipos permite almacenar la información de forma apropiada y evitar utilizar tipos de datos innecesariamente grandes o inadecuados.
Claves primarias y claves foráneas
Claves primarias (PK)
Las claves primarias permiten identificar de manera única cada registro de una tabla.
En el diseño se utiliza un identificador numérico para cada entidad principal. Por ejemplo:
•	Estudiante: id_estudiante.
•	Usuario: id_usuario.
•	Solicitud: id_solicitud.
•	Cita: id_cita.
•	Notificacion: id_notificacion.
En las tablas UsuarioFuncion y PermisosFuncion se utiliza una clave primaria compuesta por dos campos, debido a que cada registro representa una combinación entre dos entidades.


Claves foráneas (FK)
Las claves foráneas permiten establecer relaciones entre las tablas y mantener la integridad referencial.
Algunos ejemplos son:
•	id_estudiante en Solicitud, que identifica al estudiante que realizó la solicitud.
•	id_categoria en Solicitud, que identifica la categoría correspondiente.
•	id_estado en Solicitud, que identifica el estado actual.
•	id_usuario en Notificacion, que identifica al usuario que recibe la notificación.
•	id_solicitud en Cita, que identifica la solicitud relacionada con la cita.
De esta manera se evita que existan relaciones con registros que no estén previamente registrados en las tablas correspondientes.
