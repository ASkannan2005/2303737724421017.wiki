CREATE TABLE Studentattendance (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    attendance_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(10)
);

INSERT INTO Studentattendance (student_id, student_name, status) VALUES
    (1, 'Ananya', 'Present'),
    (2, 'Rahul', 'Absent'),
    (3, 'Priya', 'Present'),
    (4, 'Vikram', 'Late');

SELECT * FROM Studentattendance;


![{4BB4C2D4-42C5-47CA-8B22-E6F2F0943B68}](https://github.com/user-attachments/assets/93dfb2a5-397f-41e0-9c68-3271989a2232)
