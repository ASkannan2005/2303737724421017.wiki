CREATE TABLE college (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    department VARCHAR(50),
    age INT,
    marks INT
);

INSERT INTO college (student_id, student_name, department, age, marks) VALUES
    (1, 'Ananya', 'ECE', 20, 88),
    (2, 'Rohit', 'ME', 22, 78),
    (3, 'Maya', 'CS', 19, 91),
    (4, 'Kiran', 'IT', 21, 84),
    (5, 'Leela', 'CS', 20, 95);

SELECT * FROM college
ORDER BY marks DESC;

![{F8642B5A-7A6D-4D6E-AC4B-786AA1605750}](https://github.com/user-attachments/assets/8f5ce445-f4a7-46a0-b709-e12dacc4dd0a)

![{499CE32D-1D24-4331-8D46-E4665ABB1494}](https://github.com/user-attachments/assets/d93f34cb-0987-48fa-961c-d11192ba4653)

Explanation of Values Used
New Student Names: Ananya, Rohit, Maya, Kiran, Leela
Departments: ECE, ME, CS, IT
Ages: Varying values from 19 to 22
Marks: Different values to allow sorting
