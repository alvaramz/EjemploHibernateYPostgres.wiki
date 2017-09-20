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

Para iniciar sesión con el usuario postgres, desde la terminal debe cambiar a el usuario postgres:

`$ su - postgres`

Luego, iniciar el programa psql:

```
$ psql

```