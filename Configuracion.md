# Configuración

En esta sección se describen los parámetros necesarios para el correcto funcionamiento del sistema Agrométrica System.

## Base de datos

El sistema utiliza PostgreSQL. La conexión se define en el archivo `application.properties` ubicado en `src/main/resources`.

Parámetros de conexión:

spring.datasource.url=jdbc:postgresql://HOST:PUERTO/NOMBRE_DB
spring.datasource.username=USUARIO
spring.datasource.password=CONTRASEÑA

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

Descripción:

- spring.datasource.url: dirección de la base de datos
- spring.datasource.username: usuario de acceso
- spring.datasource.password: contraseña de acceso
- spring.jpa.hibernate.ddl-auto: controla la creación/actualización de tablas
- spring.jpa.show-sql: muestra consultas SQL en consola

## Seguridad

El sistema utiliza Spring Security para autenticación.

Configuración aplicada:

- autenticación mediante formulario de login
- validación de usuarios desde la base de datos
- contraseñas encriptadas con BCrypt
- protección de rutas privadas

## Servidor

El servidor es embebido mediante Spring Boot.

Configuración por defecto:

server.port=8080

El sistema se ejecuta en:

http://localhost:8080

## Entorno

El sistema puede ejecutarse en dos configuraciones:

- entorno local con PostgreSQL instalado
- entorno remoto utilizando Railway como proveedor de base de datos

## Consideraciones

- verificar que la base de datos esté activa antes de iniciar el sistema
- confirmar que las credenciales sean correctas
- validar compatibilidad de versiones de Java y dependencias