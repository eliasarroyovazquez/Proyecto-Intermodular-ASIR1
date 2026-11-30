# 8. Diseño tecnológico

## 8.1 Introducción

En este apartado se describen las tecnologías que se utilizarán para desarrollar el sistema de gestión de préstamos de la biblioteca escolar del IES Ribera del Tajo.

La elección tecnológica tendrá en cuenta la facilidad de desarrollo, la seguridad, el mantenimiento, la compatibilidad y los conocimientos adquiridos durante el ciclo formativo de Administración de Sistemas Informáticos en Red (ASIR).

## 8.2 Arquitectura tecnológica

El sistema seguirá una arquitectura cliente-servidor de tres capas:

- **Capa de presentación:** permitirá a los usuarios interactuar con la aplicación mediante un navegador web.
- **Capa de lógica de negocio:** procesará las operaciones relacionadas con usuarios, recursos, préstamos y devoluciones.
- **Capa de datos:** almacenará la información de usuarios, libros, equipos informáticos, préstamos e incidencias.

Esta separación facilitará el mantenimiento y la ampliación futura de la aplicación.

## 8.3 Tecnologías de desarrollo

Para el desarrollo de la aplicación se propone utilizar las siguientes tecnologías:

- **HTML5:** para definir la estructura de las páginas web.
- **CSS3:** para diseñar la apariencia visual y adaptar la interfaz a diferentes dispositivos.
- **JavaScript:** para incorporar interactividad en la interfaz.
- **PHP:** como lenguaje de programación del lado del servidor para gestionar la lógica de negocio.
- **MySQL:** como sistema gestor de bases de datos para almacenar la información del sistema.

## 8.4 Sistema gestor de bases de datos

Se utilizará MySQL como sistema gestor de bases de datos relacional.

La base de datos permitirá almacenar y relacionar la información correspondiente a:

- Usuarios y sus perfiles.
- Libros registrados en la biblioteca.
- Equipos informáticos del centro.
- Préstamos y devoluciones.
- Incidencias relacionadas con los equipos.

Se utilizarán claves primarias y claves foráneas para mantener la integridad de los datos y establecer relaciones entre las diferentes tablas.

## 8.5 Entorno de servidor

La aplicación necesitará un entorno de servidor capaz de ejecutar PHP y comunicarse con la base de datos MySQL.

Se propone utilizar Apache como servidor web, encargado de recibir las peticiones de los usuarios y entregar las páginas de la aplicación.

El servidor alojará la aplicación y permitirá el acceso desde los equipos conectados a la red del centro educativo.

## 8.6 Herramientas de desarrollo y documentación

Durante el desarrollo del proyecto se utilizarán las siguientes herramientas:

- **GitHub:** para almacenar el código fuente y mantener un historial de cambios.
- **GitHub Pages:** para publicar la documentación del proyecto.
- **Markdown:** para redactar la documentación técnica.
- **MkDocs:** para generar el sitio web de documentación.
- **GitHub Actions:** para automatizar la publicación de la documentación.

## 8.7 Justificación de las tecnologías

La selección de estas tecnologías responde a los siguientes motivos:

- Son tecnologías ampliamente utilizadas en el desarrollo web.
- Permiten construir aplicaciones basadas en arquitectura cliente-servidor.
- MySQL facilita la gestión de información estructurada y relacionada.
- PHP permite desarrollar la lógica de negocio en el servidor.
- Apache proporciona un entorno para alojar la aplicación web.
- GitHub facilita el control de versiones y la organización del proyecto.

## 8.8 Resumen

En este apartado se ha definido una propuesta tecnológica basada en HTML5, CSS3, JavaScript, PHP, MySQL y Apache.

Estas tecnologías servirán como base para desarrollar una aplicación web que permita gestionar de forma organizada los préstamos de libros y equipos informáticos de la biblioteca escolar.

