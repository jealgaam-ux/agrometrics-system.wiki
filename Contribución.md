# Requerimientos

En esta sección se describen los requerimientos técnicos necesarios para el funcionamiento del sistema Agrométrica System.

## Software requerido

- Java 17 o superior
- Maven
- PostgreSQL
- Navegador web moderno
- Entorno de desarrollo como IntelliJ IDEA o NetBeans

## Servidor de aplicación

El sistema utiliza Spring Boot como servidor de aplicación, ejecutándose con un servidor embebido.

## Servidor web

El servidor web se encuentra integrado en Spring Boot, por lo que no es necesario configurar un servidor externo adicional para la ejecución local.

## Base de datos

El sistema utiliza PostgreSQL como gestor de base de datos para almacenar usuarios, registros porcinos y resultados de cálculo.

La base de datos puede ejecutarse en:

- Entorno local con PostgreSQL instalado
- Entorno remoto utilizando Railway

## Paquetes y dependencias principales

- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- Thymeleaf
- PostgreSQL Driver

## Versión de Java

El proyecto se encuentra configurado para trabajar con Java 17.

## Requerimientos funcionales principales

- Inicio de sesión de usuarios
- Registro de ciclos porcinos
- Cálculo automático de indicadores productivos y económicos
- Almacenamiento de registros en base de datos
- Consulta de registros mediante filtros
- Visualización de detalle completo por registro

## Consideraciones

- La conexión a base de datos debe estar correctamente configurada
- El sistema requiere acceso a internet si se utiliza Railway como proveedor de base de datos
- Las credenciales de usuario deben existir previamente en la base de datos para iniciar sesión