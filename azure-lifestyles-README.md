# 🗄️ Azure Lifestyles Database

> MySQL relational database with 10 tables, 44 rows, 8 SQL queries, and full EER diagram for Azure Lifestyles company

![MySQL](https://img.shields.io/badge/MySQL-Workbench-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-orange?style=flat-square)
![Tables](https://img.shields.io/badge/Tables-10-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

---

## 📌 Overview

This project implements a fully normalized relational database for **Azure Lifestyles** — a fictional lifestyle company — using MySQL Workbench. The database includes 10 interrelated tables, 44 data rows, 8 SQL queries, and a complete EER (Enhanced Entity-Relationship) diagram.

---

## 🎯 Objectives

- Design a normalized relational database from scratch
- Build an EER diagram to model entities and relationships
- Implement 10 tables with proper primary and foreign keys
- Insert 44 rows of realistic sample data
- Write 8 SQL queries covering SELECT, JOIN, GROUP BY, and aggregate functions

---

## 🗂️ Database Structure

### Tables

| # | Table Name | Description |
|---|-----------|-------------|
| 1 | Customer | Customer personal information |
| 2 | Employee | Staff details and roles |
| 3 | Department | Company departments |
| 4 | Product | Product catalogue |
| 5 | Category | Product categories |
| 6 | Order | Customer orders |
| 7 | Order_Item | Items within each order |
| 8 | Supplier | Product suppliers |
| 9 | Payment | Payment records |
| 10 | Delivery | Delivery tracking |

### Key Relationships

- Customer → Order (one-to-many)
- Order → Order_Item (one-to-many)
- Product → Category (many-to-one)
- Product → Supplier (many-to-one)
- Order → Payment (one-to-one)
- Order → Delivery (one-to-one)

---

## 📊 SQL Queries

| # | Query | Purpose |
|---|-------|---------|
| 1 | SELECT with WHERE | Filter customers by city |
| 2 | INNER JOIN | Link orders with customer names |
| 3 | LEFT JOIN | Show all products including unsold |
| 4 | GROUP BY + COUNT | Orders per customer |
| 5 | GROUP BY + SUM | Total revenue per product |
| 6 | ORDER BY | Products sorted by price |
| 7 | Subquery | Customers with above-average orders |
| 8 | Aggregate (AVG/MAX) | Payment statistics |

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| MySQL Workbench | Database design and management |
| SQL | Query language |
| EER Diagram | Entity-relationship modelling |

---

## 🔗 EER Diagram

The EER diagram models all 10 entities with:
- Primary keys (PK) for each table
- Foreign keys (FK) linking related tables
- One-to-many and many-to-many relationships
- Cardinality notations

---

## 📋 Sample Queries

### Query 1 — List all customers with their orders

```sql
SELECT c.CustomerName, o.OrderID, o.OrderDate
FROM Customer c
INNER JOIN Order o ON c.CustomerID = o.CustomerID
ORDER BY o.OrderDate DESC;
```

### Query 2 — Total revenue per product

```sql
SELECT p.ProductName, SUM(oi.Quantity * oi.UnitPrice) AS TotalRevenue
FROM Product p
INNER JOIN Order_Item oi ON p.ProductID = oi.ProductID
GROUP BY p.ProductName
ORDER BY TotalRevenue DESC;
```

### Query 3 — Customers with above-average number of orders

```sql
SELECT CustomerName
FROM Customer
WHERE CustomerID IN (
    SELECT CustomerID
    FROM Order
    GROUP BY CustomerID
    HAVING COUNT(*) > (SELECT AVG(order_count)
                       FROM (SELECT COUNT(*) AS order_count
                             FROM Order GROUP BY CustomerID) AS avg_table)
);
```

---

## 📊 Database Statistics

| Metric | Value |
|--------|-------|
| Total Tables | 10 |
| Total Rows | 44 |
| SQL Queries | 8 |
| Relationships | 6 |
| Normalization Level | 3NF |

---

## 📁 Project Structure

```
azure-lifestyles-db/
├── README.md                        # Project documentation
├── azure_lifestyles.sql             # Full database dump
├── report/
│   └── Azure_Lifestyles_Report.pdf  # Full project report
└── diagrams/
    └── EER_Diagram.png              # Entity-Relationship diagram
```

---

## 📜 Academic Context

| Detail | Info |
|--------|------|
| Module | Advanced Database Management Systems |
| Institution | UCLan / NCC Education |
| Level | Undergraduate |
| Year | 2025–2026 |

---

## ⚠️ Disclaimer

This project was developed for academic purposes. All data used is fictional and for demonstration only.

---

## 👤 Author

**Ahmad Mourad** — Cybersecurity & Networking Student

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmad-mourad-775384381)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Ahmad-Cyber8)
