# Reto 3
# Agregar un estándar de autorización en el sistema.

###  Descripción 

Medir el impacto al agregar un nuevo estándar de autorización , la prueba consiste en generar un acceso con usuario y contraseña ,para 3 tipos de autenticación que ya existen LDAP ,Outh y una autenticación validada contra la aplicación y agregar uno nuevo , el cual no genere efecto domino ,solo haya un despliegue del nuevo microservicio y una configuración sencilla.

### Estilo de arquitectura 

Una arquitectura basada en micro servicios , enfocándose en 3 sectores , uno de Client App , Un Gateway para autenticación y un sector de micro servicios de autorización.

![](https://github.com/arti4109-arquitectura-de-software/g4-reto3-2019-02-mati-g4/blob/master/Images/Componentes%20Autenticaci%C3%B3n.png)

## 1. Flexibilidad

Poder implementar un nuevo tipo de autorización sin generar efectos domino ,sin detener en producción la ejecución , sencillo de mantener ,con costos en implementación bajos y fácil de generar diagnósticos.


### Experimento 

Se implementa un inicio de sesión básico de usuario y contraseña ,si no responde de manera efectiva genera un mensaje de error y si responde de manera correcta genera un token JWT con los datos de autenticación , luego se ingresan unos servicios predefinidos uno por uno sin necesidad de detener la ejecución.


Se crean 4 servicios de autenticación los cuales son:

* Nativo: Una atenticación basica ,genera de usuario y contraseña (Login) contra una base de datos en el servicio , si el 
  Login corresponde a la data genera un token , de lo contrario devuelve error.

* Directorio Activo: El Login se valida contra una configuración de la empresa para generar configuración y arrojarlo 
  contra un directorio activo para validar , si es satisfactorio devolverá un token.
 
* LDAP :  El Login se valida contra una configuración de la empresa para generar configuración y arrojarlo 
  contra un LDAP para validar , si es satisfactorio devolverá un token.

* OAuth:  El Login se valida contra una configuración de la empresa para generar configuración y arrojarlo 
  contra un gmail, facebook y hotmail para validar , si es satisfactorio devolverá un token.

La idea es poder poner en funcionamiento estos servicios , ir agregando de 1 en 1 , hasta tenerlos todos funcionando empezando con el sitio sin ningún servicio.

### Resultado

El tiempo  en el que se puede agregar un nueva forma de autenticación ,es la forma en que se demore configurar el Json que no toma mas de 5 minutos , luego de haber generado pruebas y validaciones necesarias sobre el nuevo servicio, si tiene fallas es muy facil de ajustar sin necesidad de generar un despleigue nuevo en la aplicación si no unicamente en el servicio agregado , al igual para hacer mantenimiento a los servicios que ya se encuentran funcionando.


 
