Databases store data for applications. Many of these applications model their data in an object-oriented fashion, so it's good to understand how to translate between SQL and OOP.

Say we're modeling customers for a business, each with a first name, last name, and email address. In Java, that would look something like this:
```java
import java.util.Date;

public class Customer {
    private String firstName;
    private String lastName;
    private String email;
}
```

If you had a lot of customers, you may want to give them some sort of ID to differentiate them, like so:
```java
import java.util.Date;

public class Customer {
    private Integer id;
    private String firstName;
    private String lastName;
    private String email;
}
```
## Creating a Table

Imagine you have an a Java application that models customers with the model above. In order to store that data in a database, the database would need a way to model the same data with it's own schema. Luckily, this is pretty straightforward in SQL, and you can achieve it using a `CREATE TABLE` statement:
```sql
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,        -- Integer type for customer ID, auto-incrementing
    first_name VARCHAR(50),       -- String for the first name
    last_name VARCHAR(50),        -- String for the last name
    email VARCHAR(100)            -- String for the email address
);
```
This snippet creates a table called `customers` that has four columns: `id`, `first_name`, `last_name`, and `email`. Each field is followed by its type. `SERIAL PRIMARY KEY` tells PostgreSQL that the `id` should be unique for all entries in the table, and that it should auto-increment by one for each new entry. `VARCHAR(n)` represents a string with a max length of `n`.

Run the snippet above in your CrunchyData instance. You should get the following output:
```
CREATE TABLE
```
This means that the table was successfully created. If you get any other output, something went wrong.

Now run `\d` again. You should get the following output:
```
                List of relations
 Schema |       Name       |   Type   |  Owner   
--------+------------------+----------+----------
 public | customers        | table    | postgres
 public | customers_id_seq | sequence | postgres
(2 rows)
```
Awesome, now you have the table `customers` that you just created, as well as a sequence `customers_id_seq` that allows PostgreSQL to autoincrement the `id`s in the `customers` table.

When given a relation name as an argument, `\d` will tell you more about that relation. Run `\d customers` and inspect the output:
```
                                      Table "public.customers"
   Column   |          Type          | Collation | Nullable |                Default                
------------+------------------------+-----------+----------+---------------------------------------
 id         | integer                |           | not null | nextval('customers_id_seq'::regclass)
 first_name | character varying(50)  |           |          | 
 last_name  | character varying(50)  |           |          | 
 email      | character varying(100) |           |          | 
Indexes:
    "customers_pkey" PRIMARY KEY, btree (id)
```

## Inserting Data

Now that you have a table created, let's run some commands to insert data into the table. You can find a tutorial for this [here](https://www.w3schools.com/postgresql/postgresql_insert_into.php).

Write 10 `INSERT` statements to insert 10 different customers into your customers table. This much easier if you write your queries in a text editor and copy them in, as opposed to typing the queries directly into your shell. After running each `INSERT` statement, you should get the following output:
```
INSERT 0 1
```
If you get something different, something went wrong.

To see what's in your table, you can periodically run:
```sql
SELECT * FROM customers;
```

