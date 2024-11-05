## CrunchyData's PostgreSQL Playground

CrunchyData has a PostgreSQL Playground that you can access [here](https://www.crunchydata.com/developers/playground). When deploying SQL databases for an application, you would probably use something like NeonDB for small projects or Amazon RDS for a larger project. However, for learning purposes, CrunchyData's playground is more than enough.

## Poking Around

Click the link in the previous section to open up a PostgreSQL Playground instance. You should see the following on your screen:
```
postgres=# 
```
What you're seeing is similar to your terminal on your local machine - it's a command line interface that you'll use to interact with your PostgreSQL instance.

Type in `\l` and press enter. You should see the following:
```
                              List of databases
   Name    |  Owner   | Encoding | Collate |  Ctype  |   Access privileges   
-----------+----------+----------+---------+---------+-----------------------
 postgres  | postgres | UTF8     | C       | C.UTF-8 | 
 template0 | postgres | UTF8     | C       | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
 template1 | postgres | UTF8     | C       | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
(3 rows)
```
This is a listing of all of the databases that you have access to. You use `\c` to connect to another database. In the Playground, template0 and template1 don't accept connections, but we can still test out the functionality by connecting to `postgres`.

Type in `\c doesntexist` and press enter. The connection should fail:
```
connection to server on socket "/tmp/.s.PGSQL.5432" failed: FATAL:  database "doesntexist" does not exist
Previous connection kept
```

Type in `\c postgres` and press enter. The connection should succeed:
```
You are now connected to database "postgres" as user "postgres".
```

Now that you're connected to the databse `postgres`, you can use `\d` to list the tables in the database. Give it a go. You should get the following message:
```
Did not find any relations.
```
This is because you have not created any tables yet. In the next section, we'll create some tables and store some data.


