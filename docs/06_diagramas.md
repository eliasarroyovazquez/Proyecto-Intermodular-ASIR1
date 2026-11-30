# 6. Diagramas del sistema

## 6.1. Introducción

En este apartado se presentan los diagramas que permitirán representar gráficamente la estructura y el funcionamiento del Sistema de Gestión de Préstamos y Digitalización de la Biblioteca Escolar del IES Ribera del Tajo.

Los diagramas facilitarán la comprensión de los diferentes componentes del sistema, las relaciones entre los datos y las interacciones entre los usuarios y la aplicación.

## 6.2. Objetivos de los diagramas

Los principales objetivos son:

- Representar gráficamente la estructura de la base de datos.
- Identificar las relaciones entre usuarios, libros, equipos y préstamos.
- Mostrar las interacciones de los diferentes perfiles con la aplicación.
- Facilitar la comprensión del funcionamiento general del sistema.
- Servir como referencia durante las fases posteriores de desarrollo.

## 6.3. Diagrama entidad-relación

El diagrama entidad-relación representa la estructura de la base de datos y las relaciones existentes entre sus entidades principales.

Las entidades identificadas son:

- **USUARIOS:** almacena los datos y perfiles de las personas que utilizan la aplicación.
- **LIBROS:** contiene la información de los recursos bibliográficos.
- **EQUIPOS:** registra los ordenadores portátiles y su estado.
- **PRESTAMOS:** almacena las operaciones de préstamo y devolución.
- **INCIDENCIAS:** registra las averías y problemas técnicos de los equipos.

Las relaciones principales son:

- Un usuario puede realizar varios préstamos.
- Un libro puede aparecer en distintos préstamos a lo largo del tiempo.
- Un equipo puede aparecer en distintos préstamos a lo largo del tiempo.
- Un equipo puede tener varias incidencias.
- Un usuario puede comunicar varias incidencias.

### 6.3.1. Representación gráfica de las entidades

El siguiente esquema muestra las relaciones principales de la base de datos:

```text
USUARIOS (1) -------- (N) PRESTAMOS
                           |
                           |
                    (N)    |    (0..1)
                     LIBROS / EQUIPOS

EQUIPOS (1) -------- (N) INCIDENCIAS

USUARIOS (1) ------- (0..N) INCIDENCIAS
```

La relación entre préstamos y recursos permitirá identificar qué libro o equipo se ha prestado en cada operación.

La cardinalidad 1:N indica que un registro de una entidad puede estar relacionado con varios registros de otra entidad.

## 6.4. Diagrama de casos de uso

El diagrama de casos de uso representa las interacciones entre los usuarios y las funcionalidades de la aplicación.

Se identifican tres actores principales:

- **Alumnado:** podrá iniciar sesión, consultar libros y equipos disponibles y revisar sus préstamos e historial.
- **Profesorado:** podrá iniciar sesión, consultar los recursos de la biblioteca y revisar sus propios préstamos.
- **Administrador o bibliotecario:** podrá gestionar usuarios, libros, equipos, préstamos, devoluciones e incidencias.

Cada actor tendrá acceso únicamente a las operaciones permitidas según su perfil.

### 6.4.1. Representación gráfica de los casos de uso

El siguiente esquema resume las principales funcionalidades disponibles para cada actor:

```text
                  SISTEMA DE BIBLIOTECA
        +------------------------------------------+
        |                                          |
        |  CONSULTAR CATÁLOGO DE LIBROS            |
        |  CONSULTAR EQUIPOS DISPONIBLES           |
ALUMNADO|  CONSULTAR PRÉSTAMOS PROPIOS             |
        |  CONSULTAR HISTORIAL                     |
        |                                          |
        |  CONSULTAR RECURSOS                      |
PROFESOR|  CONSULTAR PRÉSTAMOS PROPIOS             |
        |  CONSULTAR HISTORIAL                     |
        |                                          |
ADMIN   |  GESTIONAR USUARIOS                     |
        |  GESTIONAR LIBROS                       |
        |  GESTIONAR EQUIPOS                      |
        |  REGISTRAR PRÉSTAMOS Y DEVOLUCIONES     |
        |  GESTIONAR INCIDENCIAS                  |
        |  CONSULTAR HISTORIAL GENERAL            |
        +------------------------------------------+
```

Este esquema permite identificar las funcionalidades principales asociadas a cada perfil.

## 6.5. Diagrama de arquitectura

El diagrama de arquitectura representa los componentes principales de la aplicación y la comunicación entre ellos.

El sistema estará organizado en tres capas:

- **Presentación:** interfaz web utilizada por el alumnado, el profesorado y el administrador.
- **Lógica de aplicación:** procesa las solicitudes y aplica las reglas de negocio.
- **Datos:** almacena la información en la base de datos.

### 6.5.1. Representación gráfica de la arquitectura

```text
+----------------------------------+
|          USUARIOS                |
|                                  |
| Alumnado | Profesorado | Admin   |
+----------------+-----------------+
                 |
                 v
+----------------------------------+
|       CAPA DE PRESENTACIÓN       |
|          Interfaz web            |
+----------------+-----------------+
                 |
                 v
+----------------------------------+
|       CAPA DE APLICACIÓN         |
|                                  |
| Autenticación y permisos         |
| Gestión de préstamos             |
| Gestión de devoluciones          |
| Gestión de incidencias           |
+----------------+-----------------+
                 |
                 v
+----------------------------------+
|           CAPA DE DATOS          |
|                                  |
|          Base de datos           |
|                                  |
| Usuarios | Libros | Equipos      |
| Préstamos | Incidencias          |
+----------------------------------+
```

La separación en capas permitirá mantener una estructura organizada y facilitará el mantenimiento y la ampliación futura del sistema.

## 6.6. Resumen

En este documento se han identificado y representado los principales diagramas del Sistema de Gestión de Préstamos y Digitalización de la Biblioteca Escolar del IES Ribera del Tajo.

Los diagramas permiten comprender:

- La estructura de la base de datos y las relaciones entre sus entidades.
- Las funcionalidades disponibles para cada tipo de usuario.
- La organización técnica de la aplicación mediante una arquitectura de tres capas.

Estos esquemas servirán como referencia para las siguientes fases del proyecto, especialmente durante el diseño y la implementación de la aplicación.

