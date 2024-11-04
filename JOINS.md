CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50)
);

CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(50),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

 Inserting new departments
INSERT INTO Departments (DeptID, DeptName) VALUES 
    (1, 'Human Resources'), 
    (2, 'Engineering'), 
    (3, 'Marketing'),
    (4, 'Sales');  -- Added a new department

 Inserting new employees
INSERT INTO Employees (EmpID, Name, DeptID) VALUES 
    (1, 'Ananya', 1), 
    (2, 'Rohit', 2), 
    (3, 'Priya', NULL),  -- Employee without a department
    (4, 'Karan', 3),
    (5, 'Leela', 4);  -- New employee in Sales

 Selecting all employees
SELECT * FROM Employees ORDER BY Name;

 Selecting all departments
SELECT * FROM Departments ORDER BY DeptName;

OUTPUT

![{A1882E6E-E7F1-4EC7-A9EF-30354A0D12A5}](https://github.com/user-attachments/assets/a8de0d73-8888-4afe-98c2-56f0ca81d463)

INNER JOIN 
    Departments 
ON 
    Employees.DeptID = Departments.DeptID;

 LEFT JOIN example
SELECT 
    Employees.Name AS EmployeeName, 
    Departments.DeptName AS DepartmentName 

INNER JOIN OUTPUT 

![{FA403442-E4D4-461E-92D1-A8D589384A00}](https://github.com/user-attachments/assets/48914ab6-18a0-472c-a8b4-f02d9be24ad5)

LEFT JOIN 
    Departments 
ON 
    Employees.DeptID = Departments.DeptID;

![{ED560ABA-573A-4A78-80AE-E0D30DE35513}](https://github.com/user-attachments/assets/c32eeb3b-20c9-4c38-b8ac-306df1dea543)

RIGHT JOIN example
SELECT 
    Employees.Name AS EmployeeName, 
    Departments.DeptName AS DepartmentName 

RIGHT JOIN 
    Departments 
ON 
    Employees.DeptID = Departments.DeptID;

![{AD7D61CA-605B-4E75-BFB6-4E9CD5F8C05A}](https://github.com/user-attachments/assets/ddf16ff8-0883-4c00-845f-5b89d5cc7531)

Explanation of Joins
INNER JOIN: Returns only the rows with matching values in both tables. In this case, it shows employees with valid department assignments.

LEFT JOIN: Returns all rows from the left table (Employees) and the matched rows from the right table (Departments). If there is no match, NULL values are returned for the right side.

RIGHT JOIN: Returns all rows from the right table (Departments) and the matched rows from the left table (Employees). If there is no match, NULL values are returned for the left side.