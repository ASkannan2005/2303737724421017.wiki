CREATE TABLE home (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    city VARCHAR(50)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    home_id INT,
    amount DECIMAL(10, 2),
    FOREIGN KEY (home_id) REFERENCES home(id)
);

Inserting new data into the home table
INSERT INTO home (id, name, city) VALUES 
    (1, 'Alice', 'Toronto'), 
    (2, 'Bob', 'Chennai'), 
    (3, 'Charlie', 'New York');

Inserting new data into the orders table
INSERT INTO orders (order_id, home_id, amount) VALUES 
    (1, 1, 700), 
    (2, 1, 1200), 
    (3, 2, 300), 
    (4, 3, 1000), 
    (5, 2, 150);  -- Additional order for Bob

Selecting all data from home
SELECT * FROM home ORDER BY id;

Selecting all data from orders
SELECT * FROM orders ORDER BY order_id;

ANY:
SELECT * FROM home 
WHERE id = ANY (SELECT home_id FROM orders WHERE amount > 500);

![{F59C65CD-0367-4926-A89F-B2BF114EF80B}](https://github.com/user-attachments/assets/ad2dbeeb-67a7-4154-9350-195c3bd6ab59)

ALL:
SELECT * FROM home 
WHERE id = ALL (SELECT home_id FROM orders WHERE amount < 1500);
![{66CFBFDD-459A-4CFE-B179-F01B32A76181}](https://github.com/user-attachments/assets/eb8a3e4b-609b-484f-8910-c6ed19491a44)

EXISTS:
SELECT * FROM home h
WHERE EXISTS (SELECT * FROM orders o WHERE o.home_id = h.id AND o.amount > 900);
![{4CD7786C-4596-4A02-9F17-CEA211ACFAEF}](https://github.com/user-attachments/assets/478b8556-0ec0-4714-b84f-6e926d4d48ca)

EXPLANATION
ANY allows for matching against any row in the subquery.
ALL requires matching all rows returned by the subquery, which may yield no results if not all conditions are met.
EXISTS checks for the existence of rows in the subquery that satisfy the condition, returning results if any matches are found.

