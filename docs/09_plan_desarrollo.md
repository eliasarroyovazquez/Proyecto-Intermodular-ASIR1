# 9. Plan de desarrollo

## 9.1 Introducción

En este apartado se describe la planificación prevista para desarrollar el sistema de gestión de préstamos de la biblioteca escolar del IES Ribera del Tajo.

El desarrollo se organizará en diferentes etapas para facilitar el trabajo, controlar el avance del proyecto y comprobar que cada funcionalidad cumple los requisitos establecidos.

## 9.2 Objetivos del desarrollo

Los principales objetivos de esta fase son:

- Construir una aplicación web funcional.
- Implementar el sistema de autenticación de usuarios.
- Gestionar los diferentes perfiles y permisos.
- Desarrollar el catálogo de libros.
- Gestionar el inventario de equipos informáticos.
- Implementar los préstamos y las devoluciones.
- Permitir consultar los préstamos activos y el historial.
- Incorporar herramientas de administración.
- Comprobar el correcto funcionamiento de la aplicación.

## 9.3 Metodología de trabajo

El proyecto se desarrollará de forma incremental, implementando las funcionalidades por etapas.

Cada etapa incluirá el diseño de la funcionalidad, su desarrollo y las comprobaciones necesarias para verificar su funcionamiento.

Se utilizará GitHub para mantener el código fuente y registrar los cambios realizados durante el desarrollo.

## 9.4 Fases de desarrollo

El desarrollo de la aplicación se dividirá en las siguientes fases:

### Fase 1. Preparación del entorno

- Organizar la estructura del proyecto.
- Preparar el entorno de servidor.
- Configurar la conexión con la base de datos.
- Crear la estructura inicial de la aplicación.

### Fase 2. Desarrollo de la base de datos

- Crear las tablas de usuarios.
- Crear las tablas de libros y equipos.
- Crear las tablas de préstamos e incidencias.
- Establecer las relaciones entre las tablas.
- Definir las restricciones de integridad.

### Fase 3. Autenticación y usuarios

- Implementar el inicio de sesión.
- Gestionar las cuentas de usuario.
- Establecer los perfiles de alumnado, profesorado y administrador.
- Aplicar los permisos correspondientes a cada perfil.

### Fase 4. Gestión de recursos

- Implementar el catálogo de libros.
- Implementar el inventario de equipos informáticos.
- Permitir consultar la disponibilidad de los recursos.
- Incorporar las funciones de administración del inventario.

### Fase 5. Gestión de préstamos

- Implementar el registro de préstamos.
- Gestionar las devoluciones.
- Controlar las fechas previstas de devolución.
- Consultar los préstamos activos y el historial.
- Actualizar automáticamente la disponibilidad de los recursos.

### Fase 6. Pruebas y correcciones

- Comprobar el inicio de sesión.
- Verificar los permisos de cada perfil.
- Probar los préstamos y las devoluciones.
- Comprobar la integridad de los datos.
- Corregir los errores detectados.

## 9.5 Planificación de las pruebas

Durante el desarrollo se realizarán pruebas para comprobar que las funcionalidades cumplen los requisitos establecidos.

Se contemplan los siguientes tipos de pruebas:

- **Pruebas funcionales:** verificar que cada función realiza correctamente su tarea.
- **Pruebas de autenticación:** comprobar el acceso de los usuarios mediante sus credenciales.
- **Pruebas de permisos:** verificar que cada perfil solamente puede acceder a las funciones autorizadas.
- **Pruebas de base de datos:** comprobar que la información se almacena y relaciona correctamente.
- **Pruebas de préstamos:** verificar el registro, la devolución y la actualización de la disponibilidad.
- **Pruebas de interfaz:** comprobar que las pantallas son claras y fáciles de utilizar.

## 9.6 Control de versiones

Se utilizará GitHub para mantener un historial de los cambios realizados durante el desarrollo.

Los cambios se registrarán mediante commits, permitiendo identificar las modificaciones y mantener organizado el trabajo.

La rama principal del proyecto será `main`.

## 9.7 Resultado esperado

Al finalizar el desarrollo se espera disponer de una aplicación web que permita gestionar los libros y equipos informáticos de la biblioteca escolar.

El sistema deberá permitir identificar a los usuarios, controlar los préstamos y devoluciones, consultar la disponibilidad de los recursos y facilitar las tareas administrativas.

## 9.8 Resumen

El plan de desarrollo establece las etapas necesarias para construir la aplicación, desde la preparación del entorno hasta las pruebas finales.

La organización por fases permitirá desarrollar el proyecto de forma progresiva y comprobar el funcionamiento de cada una de sus partes.

