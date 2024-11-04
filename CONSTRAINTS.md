CREATE TABLE em (
    emp_id INT PRIMARY KEY,
    ename VARCHAR(30) NOT NULL,
    job_desc VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    pan VARCHAR(10) UNIQUE
);

INSERT INTO em (emp_id, ename, job_desc, salary, pan) VALUES
    (1, 'Rohit', 'Analyst', 125000, 'PQRS1234T'),
    (2, 'Maya', 'Designer', 135000, 'UVWX5678Y'),
    (3, 'Ravi', 'unassigned', 100000, 'ZABC9876Q');



![{72776E5E-E0D8-4F70-933A-57D523963E98}](https://github.com/user-attachments/assets/63c90105-1f02-4c0d-a6c3-2502aac9cf7f)
