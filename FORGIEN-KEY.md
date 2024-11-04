CREATE TABLE project (
    project_id INT PRIMARY KEY,
    project_name VARCHAR(50) NOT NULL,
    start_date DATE,
    end_date DATE
);

CREATE TABLE EMP (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(30) NOT NULL,
    job_title VARCHAR(20) DEFAULT 'unassigned',
    project_id INT,
    FOREIGN KEY (project_id) REFERENCES project(project_id)
);

INSERT INTO project (project_id, project_name, start_date, end_date) VALUES
    (1, 'App Development', '2024-03-01', '2024-09-30'),
    (2, 'Data Migration', '2024-04-15', '2024-10-15');

INSERT INTO EMP (emp_id, emp_name, job_title, project_id) VALUES
    (1, 'Anita', 'Developer', 1),
    (2, 'Rahul', 'Project Manager', 2),
    (3, 'Sneha', 'Designer', 1),
    (4, 'Karan', 'Data Analyst', 2);

SELECT * FROM project
ORDER BY project_name;

SELECT * FROM EMP
ORDER BY emp_name;


![{E94545BE-8903-4E5E-A6D3-9DA27AA8897F}](https://github.com/user-attachments/assets/9f3a09ab-2b65-45b4-8bf3-ec932fa0a5bf)


![{C7D9D758-E461-458C-90D7-F6A93AF07A12}](https://github.com/user-attachments/assets/ff46c5f1-f206-4c6d-be3c-d25c3efe8993)

Explanation:
Project Table:
New Project Names: App Development, Data Migration
Start and End Dates: Adjusted for new projects
EMP Table:
New Employee Names: Anita, Rahul, Sneha, Karan
Job Titles: Developer, Project Manager, Designer, Data Analyst
Employee IDs: Sequential from 1 to 4, each assigned to a project
