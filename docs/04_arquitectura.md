# 4. Diseño de la arquitectura del sistema

## 4.1. Introducción

En este apartado se describe la arquitectura propuesta para el Sistema de Gestión de Préstamos y Digitalización de la Biblioteca Escolar del IES Ribera del Tajo.

La arquitectura define la organización de los diferentes componentes de la aplicación, la comunicación entre ellos y la forma en la que se almacenará y gestionará la información.

Se propone desarrollar una aplicación web que permita al alumnado, al profesorado y al administrador acceder al sistema desde un navegador, sin necesidad de instalar programas adicionales en sus dispositivos.

## 4.2. Objetivos de la arquitectura

Los principales objetivos de la arquitectura propuesta son:

- Facilitar el acceso al sistema desde diferentes dispositivos mediante un navegador web.
- Centralizar la información de los usuarios, libros, equipos informáticos y préstamos.
- Garantizar que cada usuario pueda acceder únicamente a las funciones permitidas según su perfil.
- Mantener organizada la información y evitar pérdidas o inconsistencias en los datos.
- Facilitar el mantenimiento y las futuras ampliaciones de la aplicación.
- Proporcionar una estructura segura y sencilla de administrar.

## 4.3. Arquitectura por capas

Se propone utilizar una arquitectura de tres capas para separar las responsabilidades de la aplicación y facilitar su desarrollo y mantenimiento.

### 4.3.1. Capa de presentación

Es la parte de la aplicación con la que interactúan los usuarios desde el navegador web.

Permitirá:

- Iniciar y cerrar sesión.
- Consultar el catálogo de libros.
- Consultar los equipos informáticos disponibles.
- Consultar los préstamos activos y sus fechas de devolución.
- Acceder a las funciones de administración según los permisos del usuario.

### 4.3.2. Capa lógica o de aplicación

Es la encargada de procesar las operaciones y aplicar las reglas de negocio del sistema.

Sus funciones principales serán:

- Comprobar las credenciales de los usuarios.
- Gestionar los permisos según el perfil.
- Registrar préstamos y devoluciones.
- Comprobar la disponibilidad de libros y equipos.
- Controlar las fechas de devolución.
- Gestionar las incidencias relacionadas con los equipos.

### 4.3.3. Capa de datos

Es la encargada de almacenar y recuperar la información del sistema mediante una base de datos.

Almacenará información relacionada con:

- Usuarios y sus perfiles.
- Libros y sus características.
- Equipos informáticos y su estado.
- Préstamos y devoluciones.
- Incidencias e historial de operaciones.

## 4.4. Funcionamiento general del sistema

El funcionamiento general de la aplicación seguirá el siguiente proceso:

1. El usuario accede a la aplicación desde un navegador web.
2. Introduce sus credenciales personales para iniciar sesión.
3. El sistema comprueba sus datos y determina qué permisos tiene asignados.
4. El usuario accede a las opciones disponibles según su perfil.
5. Cuando realiza una operación, la capa lógica procesa la solicitud y aplica las reglas de negocio.
6. Si la operación requiere consultar o modificar información, la aplicación accede a la base de datos.
7. El sistema devuelve el resultado y muestra la información correspondiente al usuario.

## 4.5. Perfiles de acceso

La aplicación contará con tres perfiles principales:

### Alumnado

Podrá consultar el catálogo de libros, los equipos informáticos disponibles y sus propios préstamos, incluyendo las fechas de devolución y el tiempo restante.

### Profesorado

Podrá consultar los recursos disponibles y gestionar las consultas relacionadas con sus propios préstamos y devoluciones.

## 4.6. Componentes tecnológicos

Para desarrollar el sistema se plantea utilizar una arquitectura web basada en los siguientes componentes:

### Navegador web

Será el medio de acceso de los usuarios a la aplicación. Permitirá utilizar el sistema desde ordenadores y otros dispositivos compatibles.

### Servidor web y aplicación

Se encargará de recibir las solicitudes de los usuarios, procesar las operaciones y devolver las respuestas correspondientes.

### Sistema gestor de bases de datos

Almacenará de forma organizada la información de usuarios, libros, equipos informáticos, préstamos, devoluciones e incidencias.

### Comunicación entre componentes

La comunicación entre el navegador y el servidor se realizará mediante protocolos web. El servidor accederá a la base de datos cuando necesite consultar o actualizar información.

### Administrador o bibliotecario

Dispondrá de permisos de gestión para administrar usuarios, libros, equipos informáticos, préstamos, devoluciones e incidencias.

## 4.7. Seguridad de la arquitectura

La seguridad será un aspecto fundamental del sistema, ya que se almacenará información de usuarios y datos relacionados con los préstamos de la biblioteca.

Se aplicarán las siguientes medidas:

- **Autenticación:** cada usuario tendrá que identificarse mediante sus credenciales personales.
- **Control de acceso:** cada perfil tendrá permisos diferentes según sus responsabilidades.
- **Protección de contraseñas:** las contraseñas no deberán almacenarse en texto plano, sino mediante mecanismos seguros de hash.
- **Protección de datos:** se limitará el acceso a la información personal de los usuarios.
- **Validación de operaciones:** el sistema comprobará que los préstamos y devoluciones cumplen las reglas establecidas.
- **Copias de seguridad:** se deberán realizar copias periódicas de la base de datos para facilitar la recuperación de la información.
- **Comunicaciones seguras:** se utilizará HTTPS para proteger la comunicación entre el navegador y el servidor.

## 4.8. Resumen

La arquitectura propuesta se basa en una aplicación web organizada en tres capas: presentación, lógica de aplicación y datos.

Esta estructura permitirá centralizar la gestión de los recursos de la biblioteca, controlar los permisos de los usuarios y mantener organizada la información de libros, equipos informáticos, préstamos, devoluciones e incidencias.

La arquitectura también facilitará el mantenimiento y la ampliación futura del sistema.
El sistema limitará el acceso a las operaciones administrativas para evitar que los usuarios sin permisos puedan modificar información del inventario o de otros usuarios.
