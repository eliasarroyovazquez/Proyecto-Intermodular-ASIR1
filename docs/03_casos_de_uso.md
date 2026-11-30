
# 3. Análisis de casos de uso

## 3.1. Introducción

Este documento describe las interacciones entre los usuarios y el Sistema de Gestión de Préstamos y Digitalización de la Biblioteca Escolar del IES Ribera del Tajo.

Los casos de uso permiten identificar las operaciones que podrá realizar cada tipo de usuario y cómo interactuará con las diferentes funcionalidades de la aplicación.

## 3.2. Actores del sistema

Se identifican tres actores principales:

### Alumnado

El alumnado podrá acceder a su cuenta personal, consultar el catálogo de libros y los equipos informáticos disponibles, así como revisar sus préstamos activos, fechas de devolución e historial.

### Profesorado

El profesorado podrá acceder a su cuenta, consultar los recursos disponibles y revisar sus préstamos y devoluciones.

### Administrador o bibliotecario

El administrador tendrá acceso a las funciones de gestión del sistema. Podrá administrar usuarios, libros, equipos informáticos, préstamos, devoluciones e incidencias.


## 3.3. Casos de uso del alumnado

El alumnado podrá realizar las siguientes operaciones:

**CU-01. Iniciar sesión:** acceder a la aplicación mediante sus credenciales personales.

**CU-02. Consultar catálogo de libros:** visualizar los libros registrados en la biblioteca y consultar su disponibilidad.

**CU-03. Consultar equipos informáticos:** visualizar los equipos portátiles disponibles para préstamo.

**CU-04. Consultar préstamos activos:** revisar los libros y equipos que tiene actualmente en préstamo.

**CU-05. Consultar fechas de devolución:** comprobar la fecha prevista de devolución y el tiempo restante de cada préstamo.

**CU-06. Consultar historial:** visualizar los préstamos y devoluciones realizados anteriormente.

**CU-07. Cerrar sesión:** finalizar el acceso a su cuenta personal.


## 3.4. Casos de uso del profesorado

El profesorado podrá realizar las siguientes operaciones:

**CU-08. Iniciar sesión:** acceder a la aplicación mediante sus credenciales personales.

**CU-09. Consultar catálogo de libros:** visualizar los libros disponibles y consultar sus características.

**CU-10. Consultar equipos informáticos:** comprobar la disponibilidad de los equipos portátiles.

**CU-11. Consultar préstamos activos:** revisar los recursos que tiene actualmente en préstamo.

**CU-12. Consultar fechas de devolución:** comprobar los plazos de devolución y el tiempo restante de sus préstamos.

**CU-13. Consultar historial:** visualizar sus operaciones anteriores de préstamo y devolución.

**CU-14. Cerrar sesión:** finalizar el acceso a su cuenta personal.


## 3.5. Casos de uso del administrador o bibliotecario

El administrador podrá realizar las siguientes operaciones:

**CU-15. Iniciar sesión:** acceder al sistema mediante sus credenciales de administrador.

**CU-16. Registrar usuarios:** crear cuentas para nuevos alumnos y profesores.

**CU-17. Modificar usuarios:** actualizar los datos de las cuentas o desactivar usuarios cuando sea necesario.

**CU-18. Gestionar catálogo de libros:** añadir nuevos libros, modificar sus datos y actualizar su disponibilidad.

**CU-19. Gestionar inventario de equipos:** registrar nuevos portátiles, modificar sus características y actualizar su estado.

**CU-20. Registrar préstamos:** asignar un libro o equipo informático a un usuario, indicando la fecha del préstamo y la fecha prevista de devolución.

**CU-21. Registrar devoluciones:** registrar la devolución de libros y equipos y actualizar su disponibilidad.

**CU-22. Gestionar incidencias:** registrar averías o problemas en los equipos y modificar su estado para impedir préstamos cuando no estén disponibles.

**CU-23. Consultar préstamos activos:** revisar los préstamos en curso y detectar aquellos cuya fecha de devolución haya vencido.

**CU-24. Consultar historial general:** consultar los préstamos y devoluciones realizados por los usuarios.

**CU-25. Cerrar sesión:** finalizar el acceso a la cuenta de administrador.


## 3.6. Escenarios principales

### Préstamo de un equipo informático

1. El usuario accede al sistema con su cuenta personal.
2. Consulta los equipos informáticos disponibles.
3. Solicita el préstamo de un equipo.
4. El administrador comprueba que el equipo está disponible.
5. El administrador registra el préstamo, asociándolo al usuario y estableciendo una fecha de devolución.
6. El sistema actualiza el estado del equipo para indicar que está prestado.

### Devolución de un equipo informático

1. El usuario entrega el equipo al administrador.
2. El administrador localiza el préstamo correspondiente.
3. Comprueba el estado del equipo.
4. Registra la devolución en el sistema.
5. El sistema actualiza la disponibilidad del equipo.
6. Si el equipo presenta alguna avería, se registra una incidencia y no se marca como disponible.

### Consulta de préstamos personales

1. El usuario accede a su cuenta.
2. Entra en el apartado de sus préstamos.
3. El sistema muestra los libros y equipos que tiene prestados.
4. El usuario consulta las fechas previstas de devolución y el tiempo restante.
5. También puede consultar su historial de préstamos anteriores.

