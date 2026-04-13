# Instalación

En esta sección se describen los pasos necesarios para instalar y ejecutar el sistema Agrométrica System en un entorno local.

## Clonar repositorio

Clonar el repositorio en el equipo local:

git clone https://github.com/jealgaam-ux/agrometrics-system.git

Acceder al directorio del proyecto:

cd agrometrica-system

## Requisitos previos

Antes de ejecutar el sistema, se debe contar con:

- Java 17 o superior instalado
- Maven instalado
- PostgreSQL instalado o acceso a una base de datos en la nube (Railway)

## Configurar la base de datos

Editar el archivo `application.properties` ubicado en `src/main/resources` con los datos de conexión:

spring.datasource.url=jdbc:postgresql://HOST:PUERTO/NOMBRE_DB
spring.datasource.username=USUARIO
spring.datasource.password=CONTRASEÑA

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

## Compilar el proyecto

Ejecutar el siguiente comando para compilar:

mvn clean install

## Ejecutar la aplicación

Iniciar el servidor con:

mvn spring-boot:run

## Acceso al sistema

Una vez iniciado, acceder desde el navegador:

http://localhost:8080

## Pruebas manuales

Para validar el funcionamiento del sistema:

- Iniciar sesión con un usuario registrado
- Registrar un ciclo porcino
- Verificar que los datos se guarden correctamente
- Consultar registros desde la sección correspondiente
- Validar filtros por nombre de granja o fecha

## Consideraciones

- Verificar que la base de datos esté activa antes de ejecutar el sistema
- Confirmar que las credenciales de conexión sean correctas
- Revisar la consola para detectar posibles errores durante la ejecución