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
## Configuración
El archivo hibernate.cfg.xml define la configuración de la conexón con la base de datos. En el caso de un proyecto Maven en Netbeans, este archivo debe colocarse en la carpeta src/main/resources. A la hora de crear el jar, los archivos contenidos en esta carpeta, se colocan en la raiz del jar.

A continuación, se observa un ejemplo de archivo de configuración. Se observan las propiedades asociadas al nombre de usuario, contraseña, el nombre del driver, la hilera de conexión y el dialecto SQL que se utilizará. El último nodo xml, define un archivo de mapping, el cuál contiene información de una tabla y su mapeo con una entidad.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-configuration PUBLIC
		"-//Hibernate/Hibernate Configuration DTD 3.0//EN"
		"http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
    <session-factory>
        <property name="hibernate.connection.driver_class">org.postgresql.Driver</property>
        <property name="hibernate.connection.username">prueba</property>
        <property name="hibernate.connection.password">test</property>
        <property name="hibernate.connection.url">jdbc:postgresql://10.52.12.29:5432/base_prueba</property>        
        <property name="hibernate.dialect">org.hibernate.dialect.PostgreSQLDialect</property>
        <!-- Esto es para desarrollo, en producción debe eliminarse -->
        <property name="show_sql">true</property>
        
        <!--<mapping resource="com/mudracr/hiberpostgre/db/entidades/Parametro.hbm.xml"/>-->
        <mapping resource="Parametro.hbm.xml"/>
    </session-factory>
</hibernate-configuration>
```

# Más información

Para más información: [Hibernate ORM 5.2.11.Final User Guide](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html)