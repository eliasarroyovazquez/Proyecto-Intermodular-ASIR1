
# 2. Análisis y especificación de requisitos

## 2.1. Introducción

Este documento recoge los requisitos funcionales y no funcionales del Sistema de Gestión de Préstamos y Digitalización de la Biblioteca Escolar del IES Ribera del Tajo.

Su finalidad es establecer las funcionalidades que deberá ofrecer el sistema, los usuarios que podrán utilizarlo y las condiciones técnicas y de seguridad que deberá cumplir.

## 2.2. Alcance del sistema

El sistema permitirá gestionar los préstamos de libros y equipos informáticos portátiles de la biblioteca escolar.

La aplicación contará con diferentes perfiles de usuario: alumnado, profesorado y administrador o bibliotecario.

El alumnado y el profesorado podrán consultar los recursos disponibles y gestionar la información relacionada con sus préstamos. El administrador será responsable de gestionar los usuarios, los recursos del inventario y las operaciones de préstamo y devolución.

## 2.3. Tipos de usuarios

- **Alumnado:** podrá consultar el catálogo de libros y los equipos disponibles, así como consultar sus préstamos activos y las fechas previstas de devolución.
- **Profesorado:** podrá consultar los recursos disponibles y gestionar sus préstamos de acuerdo con las normas establecidas por el centro.
- **Administrador o bibliotecario:** tendrá permisos para gestionar usuarios, libros, equipos informáticos, préstamos y devoluciones.


## 2.4. Requisitos funcionales

Los requisitos funcionales describen las operaciones que deberá permitir realizar el sistema.

**RF-01. Registro de usuarios:** el sistema permitirá registrar cuentas personales para el alumnado y el profesorado.

**RF-02. Autenticación:** los usuarios podrán iniciar y cerrar sesión mediante sus credenciales.

**RF-03. Gestión de roles:** el sistema diferenciará entre alumnado, profesorado y administrador, asignando permisos según el perfil.

**RF-04. Gestión de equipos informáticos:** el administrador podrá registrar, modificar y eliminar equipos portátiles del inventario.

**RF-05. Consulta de disponibilidad:** los usuarios podrán consultar qué equipos informáticos están disponibles para préstamo.

**RF-06. Gestión de préstamos de equipos:** el administrador podrá registrar los préstamos de portátiles, identificando al usuario responsable y la fecha prevista de devolución.

**RF-07. Gestión de devoluciones de equipos:** el administrador podrá registrar la devolución de los equipos y actualizar su disponibilidad y estado.

**RF-08. Gestión del catálogo de libros:** el administrador podrá añadir, modificar y eliminar libros del catálogo.

**RF-09. Préstamo y devolución de libros:** el sistema permitirá registrar las operaciones de préstamo y devolución de libros.

**RF-10. Consulta de préstamos:** cada usuario podrá consultar sus préstamos activos, su historial y el tiempo restante hasta la fecha de devolución.

**RF-11. Control de incidencias:** el administrador podrá registrar el estado de los equipos y las incidencias o desperfectos detectados.

**RF-12. Gestión administrativa:** el administrador podrá consultar y supervisar los usuarios, recursos y operaciones realizadas en el sistema.


## 2.5. Requisitos no funcionales

Los requisitos no funcionales establecen las características de calidad y las condiciones técnicas que deberá cumplir el sistema.

**RNF-01. Seguridad:** el acceso al sistema estará protegido mediante autenticación de usuarios.

**RNF-02. Control de acceso:** cada usuario únicamente podrá realizar las operaciones permitidas por su rol.

**RNF-03. Protección de datos:** la información personal de los usuarios y el historial de préstamos deberán almacenarse y gestionarse de forma segura.

**RNF-04. Usabilidad:** la aplicación tendrá una interfaz sencilla, clara e intuitiva para facilitar su utilización.

**RNF-05. Disponibilidad:** el sistema deberá estar disponible para los usuarios durante el horario de funcionamiento establecido por el centro.

**RNF-06. Rendimiento:** las consultas de usuarios, recursos y préstamos deberán realizarse en un tiempo de respuesta adecuado.

**RNF-07. Compatibilidad:** la aplicación deberá poder utilizarse desde los navegadores web habituales y adaptarse a diferentes tamaños de pantalla.

**RNF-08. Mantenimiento:** el sistema deberá estar organizado de forma que facilite futuras modificaciones, mejoras y correcciones.

**RNF-09. Integridad de la información:** el sistema deberá evitar registros inconsistentes, como préstamos de equipos que ya estén prestados o devoluciones duplicadas.

**RNF-10. Trazabilidad:** las operaciones administrativas importantes deberán quedar registradas para facilitar su supervisión.


## 2.6. Reglas de negocio

Las reglas de negocio establecen las condiciones que deberán cumplirse para garantizar una gestión correcta de los recursos de la biblioteca.

**RN-01. Identificación del usuario:** todo préstamo deberá estar asociado a un usuario registrado en el sistema.

**RN-02. Disponibilidad de recursos:** únicamente podrán prestarse libros y equipos informáticos que estén disponibles.

**RN-03. Responsabilidad del préstamo:** cada préstamo tendrá asociado un usuario responsable y una fecha prevista de devolución.

**RN-04. Control de devoluciones:** cuando se registre la devolución de un recurso, el sistema actualizará su disponibilidad.

**RN-05. Estado de los equipos:** los equipos informáticos que presenten averías o desperfectos no podrán prestarse hasta que se encuentren en condiciones adecuadas.

**RN-06. Permisos administrativos:** solamente los usuarios con perfil de administrador podrán gestionar el inventario y supervisar las operaciones de préstamo y devolución.

**RN-07. Consulta personal:** cada usuario únicamente podrá consultar la información de sus propios préstamos.

**RN-08. Historial:** las operaciones de préstamo y devolución deberán conservarse para mantener un historial de los movimientos de los recursos.

## 2.7. Resumen

El sistema deberá proporcionar una solución organizada y segura para gestionar los préstamos de libros y equipos informáticos de la biblioteca escolar.

La aplicación dará prioridad al control de los equipos portátiles, facilitando su disponibilidad para el alumnado que no disponga de un dispositivo propio, sin dejar de ofrecer las funcionalidades necesarias para la gestión del catálogo bibliográfico.
