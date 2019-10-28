# Reto 2
# Agregar un estándar de autorización en el sistema.

###  Descripción 

Medir el impacto al agregar un nuevo estándar de autorización , la prueba consiste en generar un acceso con usuario y contraseña ,para 3 tipos de autenticación que ya existen LDAP ,Outh y una autenticación validada contra la aplicación y agregar uno nuevo , el cual no genere efecto domino ,solo haya un despliegue del nuevo microservicio y una configuración sencilla.

### Estilo de arquitectura 

Una arquitectura basada en micro servicios , enfocándose en 3 sectores , uno de Client App , Un Gateway para autenticación y un sector de micro servicios de autorización.

![](https://github.com/arti4109-arquitectura-de-software/g4-reto3-2019-02-mati-g4/blob/master/Images/Componentes%20Autenticaci%C3%B3n.png)
