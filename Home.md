# RESTfulWS wiki

## Acerca de
RESTfulWS es la evidencia final para la materia de Computación Avanzada en Java. Consiste en una API REST utilizando Spring MVC, Maven y Tomcat.
## Proyecto
#### Dependencias Maven
```
+- org.aspectj:aspectjrt:jar:1.6.10:compile
+- org.apache.commons:commons-lang3:jar:3.3.2:compile
+- org.apache.logging.log4j:log4j-api:jar:2.0.2:compile
+- org.apache.logging.log4j:log4j-core:jar:2.0.2:runtime
+- org.apache.logging.log4j:log4j-jcl:jar:2.0.2:runtime
|  \- commons-logging:commons-logging:jar:1.2:compile
+- org.apache.logging.log4j:log4j-slf4j-impl:jar:2.0.2:runtime
|  \- org.slf4j:slf4j-api:jar:1.7.7:runtime
+- javax.inject:javax.inject:jar:1:compile
+- javax.validation:validation-api:jar:1.0.0.GA:compile
+- com.fasterxml.jackson.core:jackson-core:jar:2.4.2:compile
+- com.fasterxml.jackson.core:jackson-annotations:jar:2.4.2:compile
+- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:jar:2.4.2:compile
|  \- com.fasterxml.jackson.core:jackson-databind:jar:2.4.2:compile
+- javax.servlet:javax.servlet-api:jar:3.1.0:provided
+- javax.servlet.jsp:javax.servlet.jsp-api:jar:2.3.1:provided
+- javax.el:javax.el-api:jar:3.0.0:provided
+- javax.servlet.jsp.jstl:javax.servlet.jsp.jstl-api:jar:1.2.1:compile
+- javax.mail:mail:jar:1.4.5:compile
|  \- javax.activation:activation:jar:1.1:compile
+- javax.annotation:javax.annotation-api:jar:1.2:compile
+- junit:junit:jar:4.7:test
+- org.glassfish.web:javax.servlet.jsp.jstl:jar:1.2.2:compile
+- org.springframework:spring-context:jar:4.2.5.RELEASE:compile
|  +- org.springframework:spring-aop:jar:4.2.5.RELEASE:compile
|  |  \- aopalliance:aopalliance:jar:1.0:compile
|  +- org.springframework:spring-beans:jar:4.2.5.RELEASE:compile
|  +- org.springframework:spring-core:jar:4.2.5.RELEASE:compile
|  \- org.springframework:spring-expression:jar:4.2.5.RELEASE:compile
+- org.springframework:spring-webmvc:jar:4.2.5.RELEASE:compile
|  \- org.springframework:spring-web:jar:4.2.5.RELEASE:compile
+- org.springframework:spring-oxm:jar:4.2.5.RELEASE:compile
\- org.springframework:spring-context-support:jar:4.2.5.RELEASE:compile
```
#### Paquetes
| Paquete | Descripción |
| - | - |
| me.jmll.utm.* | Contiene los paquetes y clases originales del proyecto base. |
| me.rrf.utm.* | Contiene todo el nuevo contenido que conforma el proyecto. |
| me.rrf.utm.config | Contiene todas las clases de configuración y se realiza la adaptación con el paquete de 'me.jmll.utm'.|
| me.rrf.utm.rest | Contiene todos los controladores para los distintos endpoints. |

#### Controladores
| Clase | Endpoint | Descripción |
| - | - | - |
| FileRest | /api/v1/file/ | Manipulación de archivos. |
| DirectoryRest | /api/v1/directory/ | Lista los archivos de un directorio de forma recursiva. |
| NotificationRest | /api/v1/notify/ | Permite leer notificaciones y mandar correos electrónicos (en caso de estar activado). |
| UserRest | /api/v1/user/ | Manipulación de archivos. |
| IndexRest | /api/v1/ | Lista los endpoints disponibles. |


## Guías

#### Habilitar correo electrónico (Gmail)
Para poder habilitar el correo electrónico se debe modificar el archivo _JmllAdapter.java_ ubicado en el paquete me.rrf.utm.config, se deberán ubicar las siguientes líneas de código:
```
mailSender.setUsername("SECRET GMAIL ADDRESS");
mailSender.setPassword("SECRET PASSWORD");
```
Se deberá cambiar `SECRET GMAIL ADDRESS` por un correo electrónico válido de Gmail, al igual que `SECRET PASSWORD` deberá cambiarse por la respectiva contraseña de la cuenta.
**Nota:** por motivos de seguridad no se puede publicar el proyecto con estos datos, por eso se debe cambiar manualmente. **Se recomienda** [generar una contraseña de aplicacón para gmail.](https://support.google.com/accounts/answer/185833?hl=es) En el enlace se cuenta con más información.

Una vez configurado se podrán mandar correos electrónicos haciendo solicitudes POST:
```
http://localhost:8080/RESTfulWS/api/v1/notify?subject=ASUNTO&message=Hello&toAddress=aMail@gmail.com&ccAddress=anotherMail@gmail.com
```

#### Instalación y uso

| Entorno recomendado | |
| - | - |
| Java JDK 1.8 | [Link](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) |
| Tomcat 8.5 | `brew install tomcat@8` ó [Link](https://tomcat.apache.org/download-80.cgi) |
| Eclipse JEE | `brew cask install eclipse-jee` ó [Link](https://www.eclipse.org/downloads/packages/release/2019-03/r/eclipse-ide-enterprise-java-developers) |
| Postman | `brew cask install postman` ó [Postman](https://www.getpostman.com/) |

1. Clonar este repositorio:
```
git clone https://github.com/ricardo2728814/RESTfulWS.git
```
2. Abrir el proyecto utilizando alguna IDE compatible, los siguientes pasos darán detalles específicos para Eclipse JEE.
3. Configurar proyecto: se asegurará que en el _build path_ estén las dependencias de Maven, Java (este proyecto está hecho para Java 1.8) y las librerías del servidor (este proyecto está hecho para Tomcat 8.5).
4. Validar la faceta del proyecto y asegurarse que cumpla con:
```
<?xml version="1.0" encoding="UTF-8"?>
<faceted-project>
  <runtime name="Apache Tomcat v8.5"/>
  <fixed facet="java"/>
  <fixed facet="jst.web"/>
  <fixed facet="wst.jsdt.web"/>
  <installed facet="java" version="1.8"/>
  <installed facet="wst.jsdt.web" version="1.0"/>
  <installed facet="jst.web" version="3.1"/>
</faceted-project>
```
Se puede modificar directamente en eclipse o en el archivo `.settings/org.eclipse.wst.common.project.facet.core.xml` ubicado en la base del proyecto. (En Windows puede ser distinto).

5. Bajar todas las dependencias de Maven:
```
[Click derecho en el proyecto] > Maven > Update Project
```

Ahora el proyecto debería estar listo de usar:
* Correr desde eclipse (El servidor debe estar previamente configurado):
```
[Click derecho en el proyecto] > Run As > Run on Server
```
* Para generar WAR correr:
```
mvn install
mvn package
```
* Generar WAR en Eclipse:
```
[Click derecho en el proyecto] > Run As > Maven install
```

Los archivos WAR deberían aparecer en la carpeta `target`, para esto es recomendable usar el explorador de archivos ya que no siempre aparece en Eclipse.

Para probar este proyecto es recomendable utilizar [Postman](https://www.getpostman.com/) para realizar las solicitudes HTTP.

#### Postman
Los endpoints pueden ser probados utilizando Postman, en el repositorio existe un archivo `rrf_RESTfulWS.postman_collection.json` el cual es una colección de solicitudes HTTP de Postman que funcionarán con el proyecto.