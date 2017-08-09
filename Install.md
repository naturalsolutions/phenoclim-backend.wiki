# Linux Ubuntu/Debian 
_Install with Debian Jessie, python 2.7 and Postgres 9.4_

## INSTALL project 
* ~~git clone https://github.com/makinacorpus/phenology-backend.git~~
* git clone https://github.com/NaturalSolutions/phenoclim-backend
* cd phenoclim-backend
* virtualenv --python=/usr/bin/python2.7 phenoclim-backend
* source ./phenoclim-backend/bin/activate
* pip install -r requirements.txt


### Install postgis (source : https://dogeo.fr/installation-de-postgis/)
* sudo apt-get update
* sudo apt-get install postgis 

### Create db postgres
* USER = <USER>
* PASSWORD = <PASSWORD>
* sudo -u postgres psql
* postgres=# CREATE USER <USER>;
* postgres=# ALTER ROLE <USER> with CREATEDB;
* postgres=# ALTER USER <USER> WITH ENCRYPTED PASSWORD '<PASSWORD>';
* postgres=# CREATE DATABASE "<DATABASE>" WITH OWNER "<USER>" ENCODING 'UTF8' LC_COLLATE = 'fr_FR.UTF-8' LC_CTYPE= 'fr_FR.UTF-8' TEMPLATE= "template0";
* postgres-# \c <DATABASE>;
* phenology=# CREATE EXTENSION postgis;
* phenology=# CREATE EXTENSION postgis_topology;
* phenology=# CREATE EXTENSION fuzzystrmatch;

### DataBase connection
* cp phenology/settings_local.py.in phenology/settings_local.py
* Add database connection in settings_local.py

### Restore DB phenology
xzcat /tmp/<my_dump>.sql.xz | pg_restore -d <DATABASE>

### Run server 
./manage.py runserver 0.0.0.0:8000
