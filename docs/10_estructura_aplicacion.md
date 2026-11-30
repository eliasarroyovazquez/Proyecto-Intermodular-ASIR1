# 10. Estructura de la aplicación

## 10.1 Introducción

En este apartado se define la organización de los archivos y directorios que formarán parte de la aplicación web de gestión de préstamos de la biblioteca escolar del IES Ribera del Tajo.

La estructura se organizará de forma modular para facilitar el desarrollo, el mantenimiento y la ampliación futura del sistema.

## 10.2 Organización general

La aplicación estará organizada en diferentes directorios, cada uno destinado a una función específica.

Se propone separar los archivos de interfaz, la lógica de negocio, la configuración y los recursos estáticos.

Esta organización permitirá mantener el código ordenado y facilitará la localización de los archivos durante el desarrollo.

## 10.3 Directorios principales

Los principales directorios previstos serán:

- **config:** contendrá los archivos de configuración y conexión con la base de datos.
- **public:** contendrá los archivos accesibles desde el navegador.
- **assets:** almacenará los archivos CSS, JavaScript e imágenes.
- **includes:** contendrá componentes reutilizables de PHP.
- **modules:** agrupará las funcionalidades principales del sistema.
- **database:** contendrá los archivos relacionados con la estructura y configuración de la base de datos.

- ## 10.4 Organización de los módulos

El directorio `modules` contendrá las diferentes funcionalidades de la aplicación:

- **usuarios:** gestión de cuentas, perfiles y permisos.
- **libros:** consulta y administración del catálogo de libros.
- **equipos:** gestión del inventario de ordenadores portátiles.
- **prestamos:** registro, consulta y devolución de recursos.
- **incidencias:** registro y seguimiento de problemas relacionados con los equipos.

Cada módulo tendrá sus propios archivos para organizar las operaciones correspondientes.

## 10.5 Archivos principales

La aplicación contará con los siguientes archivos principales:

- **index.php:** será el punto de entrada de la aplicación.
- **login.php:** permitirá iniciar sesión.
- **logout.php:** permitirá cerrar la sesión.
- **config/database.php:** contendrá la configuración necesaria para conectar con la base de datos.
- **includes/header.php:** contendrá la cabecera común de las páginas.
- **includes/footer.php:** contendrá el pie de página común.

## 10.6 Seguridad de la estructura

La organización de los archivos tendrá en cuenta los siguientes aspectos de seguridad:

- Los archivos de configuración no deberán ser accesibles directamente desde el navegador.
- Las contraseñas se almacenarán mediante funciones seguras de hash.
- Las operaciones de acceso a la base de datos utilizarán consultas preparadas.
- Las páginas privadas comprobarán que el usuario ha iniciado sesión.
- Se comprobarán los permisos antes de realizar operaciones administrativas.

## 10.7 Mantenimiento y ampliación

La estructura modular permitirá incorporar nuevas funcionalidades sin tener que modificar toda la aplicación.

También facilitará la corrección de errores, la actualización de componentes y el mantenimiento del sistema.

## 10.8 Resumen

La estructura propuesta organiza la aplicación en directorios y módulos independientes.

Esta organización permitirá desarrollar un sistema ordenado, seguro y preparado para futuras ampliaciones.

