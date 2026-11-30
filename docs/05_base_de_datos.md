# 5. Diseño de la base de datos

## 5.1. Introducción

En este apartado se describe el diseño de la base de datos del Sistema de Gestión de Préstamos y Digitalización de la Biblioteca Escolar del IES Ribera del Tajo.

La base de datos permitirá almacenar y organizar toda la información necesaria para el funcionamiento de la aplicación, incluyendo los usuarios, los libros, los equipos informáticos, los préstamos, las devoluciones y las incidencias.

Se utilizará una estructura organizada mediante tablas relacionadas entre sí, con el objetivo de mantener la integridad y evitar duplicidades en la información.

## 5.2. Objetivos de la base de datos

Los principales objetivos del diseño de la base de datos son:

- Almacenar la información personal y los perfiles de los usuarios.
- Mantener un catálogo organizado de los libros de la biblioteca.
- Registrar los equipos informáticos disponibles para préstamo.
- Controlar los préstamos y las devoluciones de libros y equipos.
- Consultar las fechas de devolución y el tiempo restante de cada préstamo.
- Registrar las incidencias y el estado de los equipos.
- Mantener un historial de las operaciones realizadas.
- Garantizar la integridad y coherencia de los datos.

## 5.3. Tabla de usuarios

La tabla `usuarios` almacenará los datos de las personas que podrán acceder al sistema.

| Campo | Tipo de dato | Descripción |
|---|---|---|
| id_usuario | INT | Identificador único del usuario |
| nombre | VARCHAR(100) | Nombre del usuario |
| apellidos | VARCHAR(150) | Apellidos del usuario |
| email | VARCHAR(150) | Correo electrónico |
| password_hash | VARCHAR(255) | Contraseña almacenada mediante hash |
| rol | VARCHAR(20) | Perfil: alumnado, profesorado o administrador |
| activo | BOOLEAN | Indica si la cuenta está activa |

El campo `id_usuario` será la clave primaria de la tabla y permitirá identificar de forma única a cada usuario.

## 5.4. Tabla de libros

La tabla `libros` almacenará la información de los recursos bibliográficos disponibles en la biblioteca escolar.

| Campo | Tipo de dato | Descripción |
|---|---|---|
| id_libro | INT | Identificador único del libro |
| titulo | VARCHAR(200) | Título del libro |
| autor | VARCHAR(150) | Autor del libro |
| editorial | VARCHAR(100) | Editorial |
| isbn | VARCHAR(20) | Código ISBN del libro |
| categoria | VARCHAR(100) | Categoría o temática |
| disponible | BOOLEAN | Indica si el libro está disponible para préstamo |

El campo `id_libro` será la clave primaria de la tabla. Permitirá identificar cada libro de forma única dentro del catálogo.

## 5.5. Tabla de equipos informáticos

La tabla `equipos` almacenará la información de los ordenadores portátiles y otros dispositivos informáticos disponibles para préstamo.

| Campo | Tipo de dato | Descripción |
|---|---|---|
| id_equipo | INT | Identificador único del equipo |
| codigo_inventario | VARCHAR(50) | Código identificativo del inventario |
| marca | VARCHAR(100) | Fabricante del equipo |
| modelo | VARCHAR(100) | Modelo del dispositivo |
| numero_serie | VARCHAR(100) | Número de serie |
| estado | VARCHAR(30) | Estado: disponible, prestado, averiado o mantenimiento |
| observaciones | TEXT | Información adicional sobre el equipo |

El campo `id_equipo` será la clave primaria de la tabla. El campo `codigo_inventario` permitirá identificar el dispositivo dentro del inventario de la biblioteca.

El estado del equipo permitirá conocer si puede prestarse o si necesita reparación o mantenimiento.

## 5.6. Tabla de préstamos

La tabla `prestamos` almacenará las operaciones de préstamo realizadas por el alumnado y el profesorado. Permitirá controlar quién tiene cada recurso y cuándo debe devolverlo.

| Campo | Tipo de dato | Descripción |
|---|---|---|
| id_prestamo | INT | Identificador único del préstamo |
| id_usuario | INT | Usuario que realiza el préstamo |
| tipo_recurso | VARCHAR(20) | Tipo de recurso: libro o equipo |
| id_libro | INT | Identificador del libro, si corresponde |
| id_equipo | INT | Identificador del equipo, si corresponde |
| fecha_prestamo | DATE | Fecha en la que se realiza el préstamo |
| fecha_devolucion_prevista | DATE | Fecha límite para devolver el recurso |
| fecha_devolucion_real | DATE | Fecha en la que se devuelve realmente |
| estado | VARCHAR(20) | Estado del préstamo: activo o devuelto |

El campo `id_prestamo` será la clave primaria de la tabla.

El campo `id_usuario` permitirá relacionar cada préstamo con el usuario responsable. Los campos `id_libro` e `id_equipo` identificarán el recurso prestado.

Cada préstamo corresponderá a un único recurso: un libro o un equipo informático. La fecha de devolución real permanecerá vacía mientras el recurso siga prestado.

## 5.7. Tabla de incidencias

La tabla `incidencias` almacenará los problemas, averías y necesidades de mantenimiento detectados en los equipos informáticos.

| Campo | Tipo de dato | Descripción |
|---|---|---|
| id_incidencia | INT | Identificador único de la incidencia |
| id_equipo | INT | Equipo informático afectado |
| id_usuario | INT | Usuario que comunica la incidencia, si procede |
| descripcion | TEXT | Descripción del problema detectado |
| fecha_incidencia | DATE | Fecha en la que se registra la incidencia |
| estado | VARCHAR(30) | Estado: pendiente, en reparación o resuelta |

El campo `id_incidencia` será la clave primaria de la tabla.

El campo `id_equipo` permitirá identificar el dispositivo afectado. De esta forma, el administrador podrá consultar las averías y controlar qué equipos necesitan reparación o mantenimiento.

## 5.8. Relaciones entre las tablas

Las tablas de la base de datos estarán relacionadas mediante claves primarias y claves foráneas.

Las principales relaciones serán las siguientes:

- **Usuarios y préstamos:** un usuario podrá tener varios préstamos, pero cada préstamo pertenecerá a un único usuario.
- **Libros y préstamos:** un libro podrá aparecer en diferentes préstamos a lo largo del tiempo, pero cada préstamo de tipo libro corresponderá a un único libro.
- **Equipos y préstamos:** un equipo informático podrá aparecer en diferentes préstamos a lo largo del tiempo, pero cada préstamo de tipo equipo corresponderá a un único equipo.
- **Equipos e incidencias:** un equipo podrá tener varias incidencias registradas, pero cada incidencia estará asociada a un único equipo.
- **Usuarios e incidencias:** un usuario podrá comunicar varias incidencias. La relación será opcional porque algunas incidencias podrán ser registradas directamente por el administrador.

Estas relaciones permitirán mantener la información organizada y consultar el historial de préstamos e incidencias de cada recurso.

## 5.9. Restricciones de integridad

Para garantizar la coherencia de la información almacenada, se establecerán las siguientes restricciones:

- **Identificadores únicos:** cada usuario, libro, equipo, préstamo e incidencia tendrá un identificador único.
- **Claves primarias:** todas las tablas tendrán una clave primaria que permitirá identificar cada registro.
- **Claves foráneas:** los préstamos estarán relacionados con usuarios y recursos existentes. Las incidencias estarán relacionadas con equipos registrados.
- **Recurso obligatorio:** cada préstamo deberá corresponder a un libro o a un equipo informático, pero nunca a ambos simultáneamente.
- **Disponibilidad:** no se podrá prestar un libro o equipo que ya esté prestado o no se encuentre disponible.
- **Devoluciones:** la fecha de devolución real no podrá ser anterior a la fecha del préstamo.
- **Integridad del inventario:** los equipos averiados o en mantenimiento no podrán prestarse.
- **Historial:** los préstamos devueltos se conservarán para poder consultar las operaciones anteriores.

Estas restricciones ayudarán a evitar errores y garantizarán que la información de la biblioteca sea fiable.

## 5.10. Resumen del diseño

La base de datos estará formada inicialmente por cinco tablas principales:

1. **usuarios:** almacenará las cuentas y los perfiles de acceso.
2. **libros:** contendrá el catálogo de recursos bibliográficos.
3. **equipos:** registrará los ordenadores portátiles y su estado.
4. **prestamos:** permitirá controlar los préstamos y las devoluciones.
5. **incidencias:** almacenará las averías y los problemas técnicos.

Las tablas estarán relacionadas mediante claves primarias y foráneas para mantener la integridad de la información.

Este diseño permitirá gestionar de forma centralizada los recursos de la biblioteca, controlar los préstamos y consultar el historial de cada usuario y recurso.

