En esta página, se encuentra una guía para instalar y configurar PostgreSQL en un entorno GNU/Linux.

# Instalación

En ubuntu:

`$ sudo apt-get install postgresql`

En Ret Hat/CentOS:

```
# yum install postgresql-server 
# postgresql-setup initdb
# systemctl enable postgresql.service
```

# Iniciando sesión con el usuario postgres

Para iniciar sesión con el usuario postgres (en Ubuntu), desde la terminal debe ejecutar el programa psql utilizando el usuario postgres:

`$ sudo -u postgres psql`

El objetivo de que funcione así, es que por defecto el usuario postgres está desbloqueado, y cambiarle la contraseña para hacer un login con este usuario, lo desbloquearía, causando problemas de seguridad. Para más información, ver: [What's the default superuser username/password for postgres after a new install?](https://serverfault.com/questions/110154/whats-the-default-superuser-username-password-for-postgres-after-a-new-install)

En otros sistemas, se utilizara `$ su - postgres`

Luego, iniciar el programa psql:

```
$ psql
psql (9.5.8)
Type "help" for help.
```

# Métodos de autenticación

Los métodos de autenticación se definen en el archivo de configuración **pg_hba.conf**. Para obtener la ruta de este archivo de configuración, una vez ingresado en el programa psql, ejecutar la sentencia SQL:

`SELECT name, setting FROM pg_settings WHERE category = 'File Locations' AND setting LIKE '%pg_hba.conf%';`

Existen 5 métodos de autenticación:

* **trust**: Este método valida dirección IP, usuario y el nombre de la base de datos. No toma en cuenta la contraseña y se recomienda únicamente para conexiones locales o privadas.
* **ident**: En este método se mapean las cuentas del sistema operativo con las de PostgreSQL, de manera que las contraseñas no se verifican. El mapeo se hace mediante el archivo de configuración **pg_ident.conf**.
* **password**: En este método se utilizan las contraseñas sin encriptar.
* **md5**: Este método utiliza contraseñas encriptadas para realizar la conexión. Es el más utilizado.
* **reject**: Método que niega la conexión.

Para ver los métodos habilitados, se abre el archivo pg_hba.conf, la instalación inicial en ubuntu contiene lo siguiente:

```
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
# IPv6 local connections:
host    all             all             ::1/128                 md5
# Allow replication connections from localhost, by a user with the
# replication privilege.
#local   replication     postgres                                peer
#host    replication     postgres        127.0.0.1/32            md5
#host    replication     postgres        ::1/128                 md5

```

En esta configuración, están habilitados los métodos md5 para localhost (en ipv4 e ipv6).

# Roles
El comando psql para listar los roles es:

`postgres=# \du`

Una instalación de PostgreSQL nueva, en Ubuntu, muestra lo siguiente:
```
postgres=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of 
-----------+------------------------------------------------------------+-----------
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
```

## Crear un rol

Para crear un rol, se puede utilizar la siguiente sentencia SQL:

```
CREATE ROLE prueba PASSWORD 'test' CREATEDB VALID UNTIL 'infinity';
```

Para asignarle otra contraseña, se puede utilizar el comando '\password' o bien:

'''
postgres=# ALTER ROLE prueba WITH PASSWORD 'otracontraseña';
'''

Finalmente, para que se pueda hacer login con el usuario, es necesario modificar el **atributo** LOGIN, de la siguiente manera:

`ALTER ROLE prueba WITH LOGIN;`

Una vez asignada la contraseña, y el atributo LOGIN, se pueden listar los roles utilizando la sentecia SQL:

```
postgres=# SELECT * FROM pg_user;
 usename  | usesysid | usecreatedb | usesuper | userepl | usebypassrls |  passwd  | valuntil | useconfig 
----------+----------+-------------+----------+---------+--------------+----------+----------+-----------
 postgres |       10 | t           | t        | t       | t            | ******** |          | 
 prueba   |    16384 | t           | f        | f       | f            | ******** | infinity | 
(2 rows)
```
## Crear una base de datos y darle permisos a un rol

Una base de datos se puede crear mediante la sentencia SQL:

`CREATE DATABASE nombre_base;`

Una vez creada, podemos listar las bases de datos de la siguiente manera:

```
postgres=# \l
                                   List of databases
    Name     |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-------------+----------+----------+-------------+-------------+-----------------------
 base_prueba | postgres | UTF8     | es_CR.UTF-8 | es_CR.UTF-8 | 
 postgres    | postgres | UTF8     | es_CR.UTF-8 | es_CR.UTF-8 | 
 template0   | postgres | UTF8     | es_CR.UTF-8 | es_CR.UTF-8 | =c/postgres          +
             |          |          |             |             | postgres=CTc/postgres
 template1   | postgres | UTF8     | es_CR.UTF-8 | es_CR.UTF-8 | =c/postgres          +
             |          |          |             |             | postgres=CTc/postgres
(4 rows)
```

Para asignarle privilegios a un usuario, se puede hacer mediante la siguiente sentencia SQL:

`postgres=# GRANT ALL PRIVILEGES ON DATABASE nombre_base to rol;`

En este caso se asignan todos los privilegios.  Para más información sobre los privilegios, puede visitar: [5.6. Privileges - en la documentación oficial de PostgreSQL](https://www.postgresql.org/docs/current/static/ddl-priv.html)

# Instalando pgadmin3 en Ubuntu y configurando la conexión con el usuario postgres

Para instalar pgadmin3 en Ubuntu:

`sudo apt-get install pgadmin3`

Una vez abierto el programa, si se intenta ingresar utilizando el usuario postgres, el sistema no lo permitirá, pues utiliza un método que trabaje por TCP/IP (password o md5 preferiblemente), el cuál requiere contraseña, y el usuario postgres no la tiene después de la instalación inicial. Para asignarle una contraseña a este usuario (esta contraseña será únicamente para el motor de base de datos, no para el sistema operativo, como se discutió en una sección anterior):

`postgres=# \password  postgres`

El sistema preguntará la contraseña de manera interactiva.

Otra manera de hacerlo, sería mediante la sentencia SQL:

`ALTER ROLE postgres WITH PASSWORD 'password';`

Una vez hecho esto, podemos utilizar pgadmin3 para hacer una conexión local.

Para hacer una conexión remota, por ejemplo desde un equipo con la ip 10.52.12.7, es necesario modificar el archivo pg_hba.conf, para agregar una configuración de conexión md5, por ejemplo:

```
# IPv4 conexión remota
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host    all             all             10.52.12.7/26           md5
```

También es necesario modificar el archivo postresql.conf, para agregar la o las direcciones de escucha de las interfaces, donde *, es en todas las interfaces conectadas, mientras que localhost es únicamente a las conexiones tcp a la interfaz loopback.

```
#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

listen_addresses = '*'                  # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
                                        # (change requires restart)

```

Es necesario reiniciar el servicio para que los cambios tengan efecto. Algunas maneras de reiniciar o recargar el servicio son:
```
sudo service postgres restart
invoke-rc.d postgresql restart
invoke-rc.d postgresql reload
```

# Archivos de configuración

Para obtener las rutas de los archivos de configuración, una vez iniciado el programa psql, ejecutar la siguiente sentencia:

```
SELECT name, setting FROM pg_settings WHERE category = 'File Locations';
```

Las rutas por defecto, en Ubuntu, utilizando PostgreSQL 9.5 son:

```
postgres=# SELECT name, setting FROM pg_settings WHERE category = 'File Locations';
       name        |                 setting                  
-------------------+------------------------------------------
 config_file       | /etc/postgresql/9.5/main/postgresql.conf
 data_directory    | /var/lib/postgresql/9.5/main
 external_pid_file | /var/run/postgresql/9.5-main.pid
 hba_file          | /etc/postgresql/9.5/main/pg_hba.conf
 ident_file        | /etc/postgresql/9.5/main/pg_ident.conf
(5 rows)
```
## Notas para integrar Hibernate con PostgreSQL

Hibernate transforma todo a minúsculas al momento de hacer las sentencias, y al momento de usar las herramientas para generar los POJOs, por lo que tiene problemas si las tablas o las columnas tienen letras mayúsculas, por lo que hay que poner los nombre en minúsculas.