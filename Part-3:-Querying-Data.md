Now that you've had some practice creating tables and inserting data, let's have some fun with querying 🤯. In this section, you'll learn how to query the data you need from a table of sales data using SQL.

## Create the `sales` Table
Create the `sales` table with the following statement:
```sql
CREATE TABLE sales (
    sale_id SERIAL PRIMARY KEY,          -- Unique ID for each sale (auto-incremented)
    customer_name VARCHAR(100),          -- Name of the customer
    product_name VARCHAR(100),           -- Name of the product
    quantity INT,                        -- Number of products sold
    price DECIMAL(10, 2),                -- Price per unit
    sale_date DATE,                      -- Date of the sale
    total_amount DECIMAL(10, 2)          -- Total sale amount (quantity * price)
);
```

Populate the table with the following statement:
```sql
INSERT INTO sales (customer_name, product_name, quantity, price, sale_date, total_amount)
VALUES
    ('Alice Johnson', 'Laptop', 1, 1000.00, '2024-10-01', 1000.00),
    ('Bob Smith', 'Phone', 2, 500.00, '2024-10-02', 1000.00),
    ('Bob Smith', 'Tablet', 1, 300.00, '2024-10-03', 300.00),
    ('David Williams', 'Laptop', 1, 1000.00, '2024-10-04', 1000.00),
    ('Eve Davis', 'Headphones', 2, 50.00, '2024-10-05', 100.00),
    ('Frank Harris', 'Phone', 1, 500.00, '2024-10-06', 500.00),
    ('Grace Lee', 'Laptop', 3, 950.00, '2024-10-07', 2850.00),
    ('Alice Johnson', 'Tablet', 2, 300.00, '2024-10-08', 600.00),
    ('Ivy Clark', 'Headphones', 1, 50.00, '2024-10-09', 50.00),
    ('Eve Davis', 'Phone', 1, 500.00, '2024-10-10', 500.00),
    ('Karen Scott', 'Laptop', 2, 1000.00, '2024-10-11', 2000.00),
    ('Leo Evans', 'Tablet', 1, 300.00, '2024-10-12', 300.00),
    ('Alice Johnson', 'Headphones', 3, 50.00, '2024-10-13', 150.00),
    ('Nina Carter', 'Phone', 1, 500.00, '2024-10-14', 500.00),
    ('Oscar Harris', 'Laptop', 1, 1000.00, '2024-10-15', 1000.00),
    ('Paul Adams', 'Tablet', 2, 300.00, '2024-10-16', 600.00),
    ('Eve Davis', 'Headphones', 1, 50.00, '2024-10-17', 50.00),
    ('Rita Collins', 'Phone', 2, 500.00, '2024-10-18', 1000.00),
    ('Bob Smith', 'Laptop', 1, 1000.00, '2024-10-19', 1000.00),
    ('Tina Perez', 'Tablet', 1, 300.00, '2024-10-20', 300.00);
```
## Specifying Columns

In Part 2, you used `SELECT * FROM customers;` to see the entire customers table. The `*` in this query means _all columns_. You can replace the `*` with comma separated column names to select only the columns you need. For example:
```sql
SELECT first_name, last_name FROM customers;
```
The query above will select only the first name and last name of the customers in the table, leaving out their `id` and their `email`. Give it a try!

## The `WHERE` clause

The where clause is used to filter for rows that meet a certain condition. For example, the following query would select all columns of all purchases made by `Alice Johnson`:
```sql
SELECT * FROM sales WHERE customer_name='Alice Johnson';
```
You can uses `AND` and `OR` to join multiple conditions.

**On your own:**

Write and run some queries to retrieve the following information:
- Customer name and date for all laptop purchases.
- Customer name and product name for all purchases before October 13, 2024 and greater than or equal to $1000.

## The `DISTINCT` Keyword

Querying with `DISTINCT` returns all occurrences of a value in a column with no duplicates. Read more on it [here](https://www.w3schools.com/postgresql/postgresql_select_distinct.php).

**On your own:**

Write and run some queries to retrieve the following information:
- Names of all of the customers who have made a purchase.
- Number of different products being sold.

## Aggregations

Aggregations in PostgreSQL include `COUNT()`, `SUM()`, `MIN()`, `MAX()`, and `AVG()`. You can find docs for them [here](https://www.w3schools.com/postgresql/postgresql_count.php).

**On your own:**

Write and run some queries to retrieve the following information:
- Total cost of purchases made by Bob Smith.
- Average cost of purchases before October 14, 2024.
- Total number of purchases made on of after October 14, 2024.
- Minimum cost of a purchase made by Eve Davis.
- Maximum cost of a purchase made by Alice Johnson.