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
* USER = _MYUSER_
* PASSWORD = _MYPASSWORD_
* sudo -u postgres 
* psql
* postgres=# CREATE USER _MYUSER_;
* postgres=# ALTER ROLE _MYUSER_ with CREATEDB;
* postgres=# ALTER USER _MYUSER_ WITH ENCRYPTED PASSWORD _MYPASSWORD_;
* postgres=# CREATE DATABASE _MYDATABASE_ WITH OWNER MYUSER ENCODING 'UTF8' LC_COLLATE = 'fr_FR.UTF-8' LC_CTYPE= 'fr_FR.UTF-8' TEMPLATE= "template0";
* postgres-# \c 'DATABASE';
* phenology=# CREATE EXTENSION postgis;
* phenology=# CREATE EXTENSION postgis_topology;
* phenology=# CREATE EXTENSION fuzzystrmatch;

### DataBase connection
* cp phenology/settings_local.py.in phenology/settings_local.py
* Add database connection in settings_local.py

### Restore DB phenology
xzcat /tmp/<my_dump>.sql.xz | pg_restore -d <DATABASE>

### Run server 
* source ./phenology-backend/bin/activate
* cd phenology
* ./manage.py runserver 0.0.0.0:8000
Run with nohup
* nohup ./manage.py runserver 0.0.0.0:8000 &
_cmd ‘fg’ to get it back_

### Urls
1. ^admin/
2. ^api/
3. ^api-auth/
4. ^user_settings [name='user_settings']
5. ^user_surveys/(?P<pk>\d+) [name='survey-detail']
6. ^user_surveys [name='user_surveys']
7. ^user_snowcover/(?P<pk>\d+) [name='snowcover-detail']
8. ^user_snowcover [name='user_snowcover']
9. ^portail/
10. ^select2/
11. ^static\/(?P<path>.*)$
12. ^media\/(?P<path>.*)$