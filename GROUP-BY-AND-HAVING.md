CREATE TABLE SalesData (
    sale_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    sale_amount DECIMAL(10, 2),
    sale_date DATE
);

INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES
    (1, 'Smartwatch', 250.00, '2024-10-05'),
    (2, 'Headphones', 150.00, '2024-10-07'),
    (3, 'Gaming Console', 400.00, '2024-10-08'),
    (4, 'Laptop', 1200.00, '2024-10-10'),
    (5, 'Desktop', 1600.00, '2024-10-12');

SELECT * FROM SalesData
ORDER BY sale_amount DESC;

![{F3090BEF-AC54-4A2B-8837-A5DE1380F248}](https://github.com/user-attachments/assets/037270a6-7e66-4d2e-a5e1-dd3b797d1886)


GROUP BY AND HAVING

![{2689FA4A-B3AC-4562-A55F-5F4DD6D983BF}](https://github.com/user-attachments/assets/1f255751-a5a9-43f9-ac7d-8b61244795f9)

Explanation:
The GROUP BY clause groups the sales data by product_name, and the SUM(sale_amount) calculates the total sales amount for each product.
The HAVING clause filters the results to only include products where the total sales exceed 500.
