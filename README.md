 OmniRetail Global Commerce Ecosystem  

OmniRetail Global Commerce Ecosystem
### Database Management Systems Lab – Phase 1

**OmniRetail Global Commerce Ecosystem** is a relational database project developed using **Microsoft SQL Server**. It is designed to manage an online retail business operating across South Asian countries.

The project focuses on database design, ER modeling, normalization, SQL constraints, data insertion, and database operations.

## 🎯 Project Objectives

- Design a structured relational database.
- Create an Entity Relationship Diagram (ERD).
- Normalize data from UNF to 3NF.
- Implement primary keys and foreign keys.
- Apply SQL constraints to maintain data integrity.
- Manage customers, orders, payments, shipments, returns, and inventory.
- Insert and identify six intentional data anomalies.
- Perform READ, UPDATE, and DELETE operations.

## 🛠️ Technologies Used

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- SQL
- ER Diagram (Crow's Foot Notation)
- Relational Database Design

## 🗂️ Database Modules

The project includes the following entities:

1. Users
2. Addresses
3. Orders
4. Order_Items
5. Payments
6. Shipments
7. Returns
8. Inventory
9. Currencies
10. Individual_Customers
11. Business_Customers
12. Products
13. Warehouses

## 📚 Project Implementation

### Step 1 – Database Creation
Created the project database `omniretail_g03`.

### Step 2 – ER Diagram
Designed the database structure using Crow's Foot notation and identified relationships between entities.

### Step 3 – Normalization
Converted the original unnormalized data into:
- First Normal Form (1NF)
- Second Normal Form (2NF)
- Third Normal Form (3NF)

### Step 4 – Tables and Constraints
Implemented database tables, primary keys, foreign keys, unique constraints, check constraints, and default values.

### Step 5 – Data Insertion
Inserted sample retail data, including orders, payments, shipments, returns, and intentional anomaly records.

### Step 6 – Database Operations
Performed:
- READ – Retrieve payment records above the defined threshold.
- UPDATE – Restock inventory with low quantities.
- DELETE – Remove selected inactive addresses.
- Individual READ – Retrieve orders using individual Member Keys.

## ⚠️ Six Intentional Database Anomalies

The project includes six deliberate anomalies for testing and future detection:

| Code | Anomaly | Description |
|---|---|---|
| A1 | Orphan Payments | Payments without existing orders |
| A2 | Backdated Payments | Payments recorded before order dates |
| A3 | Cancelled Order Shipments | Shipments associated with cancelled orders |
| A4 | Inventory Drift | Incorrect inventory quantities |
| A5 | Excess Returns | Returned quantity greater than ordered quantity |
| A6 | Multiple Active Addresses | Users having multiple active addresses |

These records are intentionally included for database testing and Phase 2 anomaly detection.

## 👨‍💻 My Contribution

**Muhammad Khan (Registration ID: 70281)**

My assigned responsibilities included:

- Implementing the Currencies table.
- Adding currency-related constraints and foreign key relationships.
- Implementing the Users ISA hierarchy (Individual and Business Customers).
- Defining database rules for intentional anomalies.
- Inserting orders, order items, payments, shipments, and returns.
- Adding intentional anomaly records.
- Developing an individual SQL READ query using Member Key 8.

## 📊 Database Implementation Results

| Table | Records |
|---|---:|
| Users | 22 |
| Addresses | 29 |
| Orders | 45 |
| Order_Items | 73 |
| Payments | 51 |
| Shipments | 39 |
| Inventory | 24 |
| Returns | 11 |
| Currencies | 6 |

## 🚀 How to Run the Project

1. Install Microsoft SQL Server.
2. Install SQL Server Management Studio (SSMS).
3. Clone or download this repository.
4. Open SSMS and connect to your SQL Server instance.
5. Execute the SQL scripts in the correct sequence.
6. Select the `omniretail_g03` database.
7. Run the verification and individual READ queries.

**Important:** Execute the scripts in dependency order so that referenced tables and records exist before dependent data is inserted.

## 🎓 Academic Information

**Project:** OmniRetail Global Commerce Ecosystem  
**Course:** Database Management Systems Lab  
**Project Phase:** Phase 1  
**Group:** 03  
**Institution:** Iqra University

## 👥 Team Members

- Muhammad Khan
- Abdulmalik Shafique
- Madan Kumar
- Arsalan Ali

## 🔮 Future Scope

- Advanced anomaly detection.
- Database triggers and stored procedures.
- Improved transaction management.
- Advanced reporting and analytics.
- Further database integrity improvements.

---

**Developed as an academic Database Management Systems Lab project.**

⭐ If you find this project useful, consider giving the repository a star!
