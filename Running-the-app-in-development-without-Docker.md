These are the steps I followed to run the app in development without Docker-- i.e. just running the Flask and frontend development servers in my userspace. If you'd like to do the same, this may be helpful.

Note that I'm running Ubuntu, if you're using a different OS, the steps may be different. You're welcome to update this page with corrections or variations for different OSs. 

## How to get the backend started outside of Docker

First, follow the [normal install instructions](https://github.com/codeforpdx/recordexpungPDX/blob/master/README.md) if you haven't already done so. In particular, you'll need to have a [pip virtual environment](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/) set up to use python libraries without having to use the system python. You should have Postgres installed as well, which is covered in the README, and `pipenv install` in the root directory should succeed.

Once you've completed these steps and you're in your virtual environment, `cd` so your terminal looks like:

```
(env) recordexpungPDX/src/backend/expungeservice$
```

I don't know precisely what the difference is between running Flask in the expungeservice directory versus the root directory. But I got it working with this directory, so that's what I'll use here. In theory, they should be the same, but I wanted to limit the amount of variables possibly introduced by having the production, deployment, and Docker-specific files present in the root directory.

Next, attempt to run the server with `flask run`. I saw this error:

```
psycopg2.OperationalError: FATAL:  password authentication failed for user "postgres"
FATAL:  password authentication failed for user "postgres"
```

When booting, the app is attempting to log in to your local Postgres DB server with the "postgres" user based on the config in `.env` in the project root.

To fix this, we need to create a new user in the local Postgres DB server and edit the `.env` file so the credentials match. Trying to login as the "postgres" user in development isn't a good approach but the explanation is a bit too long to get into here.

Here's what I did next:

```
(env) mkw@M4600:~/Documents/repos/re-pdx/recordexpungPDX/src/backend/expungeservice$ sudo -u postgres psql
psql (10.10 (Ubuntu 10.10-0ubuntu0.18.04.1))
Type "help" for help.

postgres=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of
-----------+------------------------------------------------------------+-----------
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
```

Here's the list of current users. We want to add a new user (don't forget the semicolon at the end! I always do):

```
postgres=# create user expungeservice with CREATEDB password 'password';
CREATE ROLE
postgres=# \du
                                      List of roles
   Role name    |                         Attributes                         | Member of
----------------+------------------------------------------------------------+-----------
 expungeservice | Create DB                                                  | {}
 postgres       | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
```

Next, try `flask run` again. I saw this error:

```
  File "/home/mkw/Documents/repos/re-pdx/recordexpungPDX/env/lib/python3.6/site-packages/psycopg2/__init__.py", line 126, in connect
    conn = _connect(dsn, connection_factory=connection_factory, **kwasync)
psycopg2.OperationalError: FATAL:  database "record_expunge" does not exist
```

So now we need to create the record_expunge database:

```
you@comp:$ sudo -u postgres psql
psql (10.10 (Ubuntu 10.10-0ubuntu0.18.04.1))
Type "help" for help.

postgres=# create database record_expunge;
CREATE DATABASE
```

When you're done, don't exit Postgres; there's more to do here. The app expects certain tables and functions to be defined in the database:

```
postgres=# \c record_expunge
You are now connected to database "record_expunge" as user "postgres".
```

You can list the current tables with `\dt`. There should be no tables.

Next, copy `recordexpungPDX/config/postgres/initdb/scripts/create-tables.sql` into your Postgres terminal, hit enter, and make sure it executes. Do the same with `recordexpungPDX/config/postgres/initdb/scripts/create-functions.sql`.

When you're done, things should look like:

```
record_expunge=# \dt
            List of relations
 Schema |     Name     | Type  |  Owner   
--------+--------------+-------+----------
 public | analyses     | table | postgres
 public | auth         | table | postgres
 public | clients      | table | postgres
 public | result_codes | table | postgres
 public | rules        | table | postgres
 public | users        | table | postgres
(6 rows)
```

Next, we need to create a user in the database, so you can login when you use the app. Here's how to create a user with email "f@f.com" and password "passwordpa". 

```
SELECT * FROM users_create('f@f.com', 'pbkdf2:sha256:150000$ezuRDjMP$93de2676d6e7d908edaa7faf557f420759265dead3e63f073188ff5b139c4a96', 'First Last', 'group name goes here', true);
```

(See config/postgres/initdb/scripts/initial_credentials.dev.sql)

At this point, you should be able to run `npm start` in `/recordexpungPDX/src/frontend` and `flask run` in and see this:

```
(env) recordexpungPDX/src/backend/expungeservice$ flask run
 * Serving Flask app "expungeservice:create_app('development')"
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
2019-09-25 20:24:35,001 - recordexpunge - DEBUG - Flask app created! (app.py:33)
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
2019-09-25 20:24:56,570 - recordexpunge - ERROR - Exception on /api/auth_token [POST] (app.py:1891)
Traceback (most recent call last):

...

File "/home/mkw/Documents/repos/re-pdx/recordexpungPDX/src/backend/expungeservice/database/user.py", line 32, in identify_by_email
    ;""", {"email": email})
  File "/home/mkw/Documents/repos/re-pdx/recordexpungPDX/env/lib/python3.6/site-packages/psycopg2/extras.py", line 319, in execute
    return super(NamedTupleCursor, self).execute(query, vars)
psycopg2.errors.InsufficientPrivilege: permission denied for relation users

127.0.0.1 - - [25/Sep/2019 20:24:56] "POST /api/auth_token HTTP/1.1" 500 -
```

By default, the doesn't have permission to access the tables. Here's how to fix that:

```
record_expunge=# GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO expungeservice;
GRANT
record_expunge=# GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO expungeservice;
GRANT
record_expunge=# GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public TO expungeservice;
GRANT
```

At this point, I was able to login.
