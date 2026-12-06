# E-Commerce Sales and Customer Order Management System

A comprehensive end-to-end **SQL Data Analyst Mini Project** designed to simulate an e-commerce database, manage customer transactions, and extract actionable business insights using beginner-to-advanced SQL queries.

---

## Project Objective
To design a normalized relational database from scratch, enforce data integrity using SQL constraints, populate realistic transactional data, and solve real-world business analytics problems involving customer behavior, product sales, revenue tracking, and payment performance.

---

## Database Schema
The database (`ecommerce_db`) consists of **5 interconnected tables** linked via Primary and Foreign Keys:

| Table Name | Description | Key Columns |
| :--- | :--- | :--- |
| **`Customers`** | Stores customer profile and location details. | `customer_id` (PK), `customer_name`, `city`, `email` (UNIQUE) |
| **`Products`** | Contains product catalog, categories, pricing, and stock levels. | `product_id` (PK), `product_name`, `category`, `price`, `stock` |
| **`Orders`** | Tracks customer order dates and fulfillment statuses. | `order_id` (PK), `customer_id` (FK), `order_date`, `order_status` |
| **`Order_Items`** | Line-item details linking products and discounts to specific orders. | `item_id` (PK), `order_id` (FK), `product_id` (FK), `quantity`, `discount` |
| **`Payments`** | Records payment methods, transaction amounts, and payment statuses. | `payment_id` (PK), `order_id` (FK), `payment_method`, `amount`, `payment_status` |

---

## Key SQL Concepts Demonstrated
* **DDL & Constraints:** `PRIMARY KEY`, `FOREIGN KEY` (`ON DELETE CASCADE`), `NOT NULL`, `UNIQUE`, `CHECK`, and `DEFAULT`.
* **DML & Basic Operations:** Filtering (`WHERE`, `LIKE`), date extraction, updating inventory (`UPDATE`), and cleaning test records (`DELETE`).
* **Aggregations:** Revenue calculations, averages, order counts, and category-wise sales using `SUM`, `AVG`, `COUNT`, and `GROUP BY`.
* **Joins:** `INNER JOIN` and `LEFT JOIN` across multiple tables to build full order reports and identify inactive customers.
* **Subqueries:** Scalar and nested subqueries to find above-average products, second-highest prices, and unordered inventory.
* **Window Functions:** `RANK()`, `DENSE_RANK()`, `ROW_NUMBER()`, running totals (`SUM() OVER`), and percentage category contributions.
* **Common Table Expressions (CTEs):** Modular `WITH` clauses for top customer rankings, monthly revenue trends, and repeat buyers.
* **Conditional Logic:** `CASE WHEN` statements to segment customers (`Premium`, `Regular`, `Basic`), price tiers, and delivery statuses.
* **Database Objects:** Reusable `VIEW`s for reporting and parameterized `STORED PROCEDURE`s for CRUD operations.

---

## Project Structure
```text
├── ecommerce_sql_project.sql   # Complete SQL script (Schema, Sample Data, & Tasks 1–8)
└── README.md                   # Project documentation
```

---

## How to Run This Project
1. Open **MySQL Workbench** (or any MySQL 8.0+ client).
2. Download or copy the code from `ecommerce_sql_project.sql`.
3. Execute the script section by section—or run the entire file—to create the database, insert the sample records (20 customers, 15 products, 30 orders), and view the query results.
