
-- Create Database
CREATE DATABASE EcommerceDB;
USE EcommerceDB;

-- Customer Table
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_name VARCHAR(100),
    email VARCHAR(100),
    city VARCHAR(50)
);

-- Products Table
CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100),
    price DECIMAL(10,2),
    stock INT
);

-- Orders Table
CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    order_date DATE,
    FOREIGN KEY (customer_id)
    REFERENCES Customers(customer_id)
);

-- Order Details Table
CREATE TABLE OrderDetails (
    detail_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    product_id INT,
    quantity INT,
    FOREIGN KEY (order_id)
    REFERENCES Orders(order_id),
    FOREIGN KEY (product_id)
    REFERENCES Products(product_id)
);

-- Payment Table
CREATE TABLE Payments (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    amount DECIMAL(10,2),
    payment_status VARCHAR(30),
    FOREIGN KEY (order_id)
    REFERENCES Orders(order_id)
);

-- Insert Customers
INSERT INTO Customers
(customer_name, email, city)
VALUES
('Rahul', 'rahul@gmail.com', 'Hyderabad'),
('Priya', 'priya@gmail.com', 'Khammam'),
('Arjun', 'arjun@gmail.com', 'Warangal');

-- Insert Products
INSERT INTO Products
(product_name, price, stock)
VALUES
('Laptop', 55000, 10),
('Mobile', 20000, 15),
('Headphones', 1500, 30);

-- Insert Orders
INSERT INTO Orders (customer_id, order_date)
VALUES
(1, '2026-12-01'),
(2, '2026-12-02'),
(3, '2026-12-03');

-- Insert Order Details
INSERT INTO OrderDetails
(order_id, product_id, quantity)
VALUES
(1, 1, 1),
(2, 2, 2),
(3, 3, 3);

-- Insert Payments
INSERT INTO Payments
(order_id, amount, payment_status)
VALUES
(1, 55000, 'Paid'),
(2, 40000, 'Paid'),
(3, 4500, 'Pending');

-- Display Customer Details
SELECT * FROM Customers;

-- Display Product Details
SELECT * FROM Products;

-- Display Total Sales
SELECT SUM(amount) AS Total_Revenue
FROM Payments
WHERE payment_status = 'Paid';

-- Customer Order Details
SELECT c.customer_name,
       o.order_id,
       o.order_date
FROM Customers c
JOIN Orders o
ON c.customer_id = o.customer_id;

-- Product Sales Report
SELECT p.product_name,
       SUM(od.quantity) AS Total_Quantity_Sold
FROM Products p
JOIN OrderDetails od
ON p.product_id = od.product_id
GROUP BY p.product_name;

-- Highest Priced Product
SELECT * FROM Products
ORDER BY price DESC
LIMIT 1;
