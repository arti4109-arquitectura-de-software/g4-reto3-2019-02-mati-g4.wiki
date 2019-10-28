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

El tiempo  en el que se puede agregar un nueva forma de autenticación ,es la forma en que se demore configurar el Json que no toma mas de 5 minutos , luego de haber generado pruebas y validaciones necesarias sobre el nuevo servicio, si tiene fallas es muy facil de ajustar sin necesidad de generar un despliegue nuevo en la aplicación si no únicamente en el servicio agregado , al igual para hacer mantenimiento a los servicios que ya se encuentran funcionando.

## 2. Interoperabilidad

Acceder a cualquier servidor de HL7  y traer información de clientes.Los servidores que se piensan probar , se piensa acceder a un promedio de 59 servidores de todo tipo.

Los servidores en los que se piensan generar las pruebas son los siguientes.

*                 "http://test.fhir.org/r3",
*                 "http://test.fhir.org/r4",
*                 "http://sandbox.hspconsortium.org/",
*                 "http://hspconsortium.org/#/",
*                 "https://healthservices.atlassian.net/wiki/display/HSPC/Healthcare+Services+Platform+Consortium",
*                 "http://hapifhir.io/",
*                 "http://hapi.fhir.org/baseDstu2",
*                 "http://hapi.fhir.org/baseDstu3",
*                 "http://hapi.fhir.org/baseR4",
*                 "http://hapi.fhir.org/baseR5/",
*                 "http://spark.furore.com/fhir",
*                 "http://nprogram.azurewebsites.net/",
*                 "http://fhir-dstu2-nprogram.azurewebsites.net/",
*                 "http://fhir.oridashi.com.au/",
*                 "http://demo.oridashi.com.au:8304/",
*                 "http://demo.oridashi.com.au:8305/",
*                 "http://demo.oridashi.com.au:8297/",
*                 "http://demo.oridashi.com.au:8298/",
*                 "http://demo.oridashi.com.au:8290/",
*                 "http://demo.oridashi.com.au:8290/",
*                 "https://pyrohealth.net/",
*                 "https://stu3.test.pyrohealth.net/fhir",
*                 "https://r4.test.pyrohealth.net/fhir",
*                 "https://fhir.smartplatforms.org/",
*                 "https://fhir-api.smartplatforms.org/",
*                 "https://fhir-open-api.smartplatforms.org/",
*                 "https://fhir.smartplatforms.org/",
*                 "http://worden.globalgold.co.uk:8080/FHIR_a/hosted_demo.html",
*                 "https://www.health-samurai.io/aidbox",
*                 "https://www.health-samurai.io/fhirbase",
*                 "http://fhir.cerner.com/",
*                 "https://fhir-myrecord.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca",
*                 "https://fhir-ehr.sandboxcerner.com/dstu2/0b8a0111-e8e6-4c26-a91c-5069cbc6b1ca",
*                 "http://open.epic.com/Interface/FHIR",
*                 "https://fhir-terminology-demo.e-imo.com/api/swagger/ui/index",
*                 "http://wildfhir4.aegis.net/fhir4-0-0",​
*                 "http://wildfhir3.aegis.net/fhir3-5-0",​
*                 "http://wildfhir3.aegis.net/fhir3-2-0",​
*                 "http://wildfhir2.aegis.net/fhir1-8-0",​
*                 "http://wildfhir2.aegis.net/fhir1-6-0",​
*                 "http://wildfhir2.aegis.net/fhir1-4-0",​
*                 "http://wildfhir2.aegis.net/fhir1-0-2",​
*                 "http://sqlonfhir-dstu2.azurewebsites.net/fhir",​
*                 "http://sqlonfhir-stu3.azurewebsites.net/fhir",​
*                 "http://health.gnusolidario.org:5000/",​
*                 "https://en.wikibooks.org/w/index.php?title=GNU_Health/Using_the_FHIR_REST_server",​
*                 "https://stu3.ontoserver.csiro.au/fhir",​
*                 "https://r4.ontoserver.csiro.au/fhir",​
*                 "http://fhir.i2b2.org/",​
*                 "https://www.i2b2.org/webclient/",​
*                 "https://tw171.open.allscripts.com/FHIR",​
*                 "https://pro171.open.allscripts.com/FHIR",​
*                 "https://scm163cu3.open.allscripts.com/FHIR",​
*                 "http://twdev.open.allscripts.com/FHIR",​
*                 "http://52.72.172.54:8080/fhir/home",​
*                 "https://fhir.careevolution.com/Master.Adapter1.WebClient/fhir",​
*                 "https://fhir.careevolution.com/Master.Adapter1.WebClient/api/fhir",​
*                 "https://fhir.careevolution.com/Master.Adapter1.WebClient/api/fhir-stu3",​
*                 "https://fhir.careevolution.com/Master.Adapter1.WebClient/api/fhir-r4"​

### Experimento

Generar una conexión básica a servidor HL7 Versión 2 y Versión 3 especificada anteriormente , traer el dato del primer cliente que se encuentre , para esto se hizo un estudio y se apoyo en la librería  https://github.com/FirelyTeam/fhir-net-api y revisar si es lo suficiente para poder ser totalmente interoperable.

![](https://github.com/arti4109-arquitectura-de-software/g4-reto3-2019-02-mati-g4/blob/master/Images/emr-hl7-integration-diagram.png)

### Resultado

Al probar con 59 servidores de HL7 , 6 respondieron sin ningun tipo de problema , 17 toca realizar configuración de los canonicos de los datos para generar el mapeo , 20 requieren autenticación y 16 no se optuvo respuesta de la solicitud.

Revisar como es posible manejar el tema de los canónicos de los servidores HL7 y como lograr ajustar para que logren generar resultados , ademas no se logro validar de una forma coherente si los servidores de prueba son los suficiente efectivos para realizar las pruebas.

También el tema de autenticación con los servidores es un tema que falta revisar y diseñar ya que también las fallas fueron muy grandes en este ámbito y toca revisar la arquitectura para revisar esa autorización.

Falta aun mas investigación y revisión para poder ajustar todo lo que la norma ,pero es un buen inicio para poder continuar con la adecuación del diseño.






 
