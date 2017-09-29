# Guía rápida de hibernate

La presente página muestra una guía rápida de hibernate.

## Instalación

Para instalar las bibliotecas necesarias, en proyecto Maven, basta con agregar la información de la dependencia en el archivo pom.xml:

```xml
<dependency>
     <groupId>org.hibernate</groupId>
     <artifactId>hibernate-core</artifactId>
     <version>5.2.11.Final</version>
</dependency>
```
También es necesario instalar el driver JDBC que utilizará Hibernate para la conexión, en este caso, el de PostgreSQL:
```xml
<dependency>
     <groupId>org.postgresql</groupId>
     <artifactId>postgresql</artifactId>
     <version>42.1.4</version>
     </dependency>
```


# Más información

Para más información: [Hibernate ORM 5.2.11.Final User Guide](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html)