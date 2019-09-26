These are the steps I followed to run the app in development without Docker-- i.e. just running the Flask and frontend development servers in my userspace. If you'd like to do the same, this may be helpful.

Note that I'm running Ubuntu, if you're using a different OS, the steps may be different. You're welcome to update this page with corrections or variations for different OSs. 

## How to get the backend started outside of Docker

First, `cd` to 

(env) recordexpungPDX/src/backend/expungeservice$ flask run

[Check if Postgres is installed](https://stackoverflow.com/a/15824014/1067145). If it's not, install it.

but need to get postgres working

1. install it
2. see this error:

psycopg2.OperationalError: FATAL:  password authentication failed for user "postgres"
FATAL:  password authentication failed for user "postgres"




(env) mkw@M4600:~/Documents/repos/re-pdx/recordexpungPDX/src/backend/expungeservice$ sudo -u postgres psql
psql (10.10 (Ubuntu 10.10-0ubuntu0.18.04.1))
Type "help" for help.

postgres=# \u
Invalid command \u. Try \? for help.
postgres=#
postgres=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of
-----------+------------------------------------------------------------+-----------
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS | {}




(env) mkw@M4600:~/Documents/repos/re-pdx/recordexpungPDX/src/backend/expungeservice$ sudo -u postgres psql
psql (10.10 (Ubuntu 10.10-0ubuntu0.18.04.1))
Type "help" for help.

postgres=# create user expungeservice with CREATEDB password 'password';
CREATE ROLE
postgres=# \du
                                      List of roles
   Role name    |                         Attributes                         | Member of
----------------+------------------------------------------------------------+-----------
 expungeservice | Create DB                                                  | {}
 postgres       | Superuser, Create role, Create DB, Replication, Bypass RLS | {}

postgres=#



sudo -u postgres psql
\du # list existing users

create user expungeservice with CREATEDB password 'password'



next see this error:


  File "/home/mkw/Documents/repos/re-pdx/recordexpungPDX/env/lib/python3.6/site-packages/psycopg2/__init__.py", line 126, in connect
    conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
psycopg2.OperationalError: FATAL:  database "record_expunge" does not exist



mkw@M4600:~/Documents/repos/re-pdx/recordexpungPDX$ sudo -u postgres psql
psql (10.10 (Ubuntu 10.10-0ubuntu0.18.04.1))
Type "help" for help.

postgres=# create database record_expunge;
CREATE DATABASE



paste in recordexpungPDX/config/postgres/initdb/scripts/create-tables-and-functions.sql
