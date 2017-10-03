# Guía rápida de hibernate en un proyecto Maven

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

# Una clase guía que abstrae las acciones obtener lista e insertar:

```java
import java.util.List;

import org.hibernate.Session;
import org.hibernate.SessionFactory;

import cr.ac.ucr.phc.db.HibernateUtil;
import cr.ac.ucr.phc.db.entidades.Usuario;
import cr.ac.ucr.phc.respuesta.Respuesta;
import cr.ac.ucr.phc.respuesta.RespuestaLista;

/**
 * Esta clase abstrae los métodos repetitivos de acceso a datos.
 * @author Ing. Adrián Alvarado Ramírez.
 *
 * @param <T> La entidad con que se está trabajando.
 */
public class Acceso<T> {
	
	private final String MENSAJE_ERROR_CONEXION = "Error de conexión con la base de datos";
	
	
	public RespuestaLista<T> obtenerLista(String query, Class<T> clazz, Mensajes mensajes) {
		RespuestaLista<T> respuesta = null;

		SessionFactory sessionFactoy = HibernateUtil.getSessionFactory();

		if (sessionFactoy != null) {
			Session session;
			session = HibernateUtil.getSessionFactory().openSession();

			List<T> lista = null;

			try {
				lista = session.createQuery(query, clazz).getResultList();
				respuesta = new RespuestaLista<>(mensajes.getAccionCorrecta(), null, true, lista);
			} catch (Exception e) {
				System.err.println(e.toString());

				respuesta = new RespuestaLista<>(mensajes.getAccionFallida(), e.toString(), false, null);
			} finally {
				if (session.isOpen()) {
					session.close();
				}
			}

		} else {
			respuesta = new RespuestaLista<>(MENSAJE_ERROR_CONEXION, null, false, null);
		}

		return respuesta;
	}
	
	public Respuesta insertar(T entidad, Mensajes mensajes) {
		Respuesta respuesta = null;
		
		SessionFactory sessionFactoy = HibernateUtil.getSessionFactory();
		
		if (sessionFactoy != null) {
			Session session;
			session = HibernateUtil.getSessionFactory().openSession();			
			session.beginTransaction();
			
			try {
				session.save(entidad);	
				session.getTransaction().commit();
				respuesta = new Respuesta(mensajes.getAccionCorrecta(),null,true);
			}catch (Exception e) {								
				session.getTransaction().rollback();
				respuesta = new Respuesta(mensajes.getAccionFallida(),e.toString(),false);
			}finally {
				if(session.isOpen()) {
					session.close();
				}				
			}
			
		}else {
			respuesta = new Respuesta(MENSAJE_ERROR_CONEXION,null,false);			
		}

		return respuesta;
	}
	
}
```

Un ejemplo de uso de esta clase:
```java
import java.util.List;

import org.hibernate.Session;
import org.hibernate.SessionFactory;

import cr.ac.ucr.phc.db.HibernateUtil;
import cr.ac.ucr.phc.db.entidades.Usuario;
import cr.ac.ucr.phc.respuesta.Respuesta;
import cr.ac.ucr.phc.respuesta.RespuestaLista;

public class AccesoUsuarios {

	public RespuestaLista<Usuario> obtenerAutores() {
		Mensajes mensajes = new Mensajes("Lista de usuario cargada", "Error al obtener la lista");
		return new Acceso<Usuario>().obtenerLista("from Usuario", Usuario.class, mensajes);				
	}

	public Respuesta insertarUsuario(Usuario usuario) {
		Mensajes mensajes = new Mensajes("Usuario guardado correctamente", "Error al insertar el usuario");
		return new Acceso<Usuario>().insertar(usuario, mensajes);		
	}

}
```
Las definiciones de Respuesta y RespuestaLista

```java
/**
 * Respuesta de una operación.
 * @author Ing. Adrián Alvarado Ramírez.
 *
 */
public class Respuesta {
	public String getMensaje() {
		return mensaje;
	}
	public void setMensaje(String mensaje) {
		this.mensaje = mensaje;
	}
	public String getMensajeBitacora() {
		return mensajeBitacora;
	}
	public void setMensajeBitacora(String mensajeBitacora) {
		this.mensajeBitacora = mensajeBitacora;
	}
	public boolean isResultado() {
		return resultado;
	}
	public void setResultado(boolean resultado) {
		this.resultado = resultado;
	}
	
	public Respuesta(String mensaje, String mensajeBitacora, boolean resultado) {
		super();
		this.mensaje = mensaje;
		this.mensajeBitacora = mensajeBitacora;
		this.resultado = resultado;
	}

	private String mensaje;
	private String mensajeBitacora;
	private boolean resultado;
}
```
```java
import java.util.List;

public class RespuestaLista<T> extends Respuesta {

	
	public RespuestaLista(String mensaje, String mensajeBitacora, boolean resultado, List<T> pLista) {
		super(mensaje, mensajeBitacora, resultado);
		lista = pLista;
	}
	
	public List<T> getLista() {
		return lista;
	}

	public void setLista(List<T> lista) {
		this.lista = lista;
	}

	private List<T> lista;

}
```

# Más información

Para más información: [Hibernate ORM 5.2.11.Final User Guide](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html)