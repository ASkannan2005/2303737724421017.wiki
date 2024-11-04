CREATE TABLE home (
    id INT PRIMARY KEY,
    column1 VARCHAR(50),
    column2 VARCHAR(50),
    status VARCHAR(10)
);

Inserting new data into the home table
INSERT INTO home (id, column1, column2, status) VALUES 
    (1, 'Ananya', 'San Francisco', 'active'), 
    (2, 'Rohit', 'Seattle', 'inactive'), 
    (3, 'Priya', 'Boston', 'active'),
    (4, 'Karan', 'Miami', 'inactive');  -- Added an additional entry

Selecting all data from home
SELECT * FROM home;

VIEW OUTPUT:

![{A60F68C9-9518-4A5B-B8F3-C19C1569210B}](https://github.com/user-attachments/assets/b8dcf5ad-40b1-4c14-9ff0-1c7a5ff04bbe)

EXPLANTION:
 An integer that uniquely identifies each row (marked as the primary key).
 A string representing a name or identifier.
 A string representing a city.
 A string indicating the status (either 'active' or 'inactive').
 The INSERT INTO statement populates the table with four different entries.

Data Retrieval: The SELECT * FROM home; statement retrieves all rows from the home table, displaying the contents.
