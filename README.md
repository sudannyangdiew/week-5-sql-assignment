# Week 5 Database Assignment: Database Indexing and Optimization

## Overview
This repository contains the SQL solutions for the **Week 5 Database Assignment**, covering index removal and MySQL user/privilege management.

## Project Structure
```text
week-5-sql-assignment/
├── README.md
└── answers.sql
```

## Queries Covered
1. **Drop Index (`IdxPhone`):** Removes the `IdxPhone` index from the `customers` table using `DROP INDEX IdxPhone ON customers;`.
2. **Create User (`bob`):** Creates `'bob'@'localhost'` with password `'S$cu3r3!'`.
3. **Grant Privilege:** Grants `INSERT` on `salesDB.*` to `'bob'@'localhost'`.
4. **Update Password:** Updates `'bob'@'localhost'` password to `'P$55!23'` using `ALTER USER`.

## How to Run
1. Connect to your MySQL server (an account with sufficient privileges is required for user and grant statements).
2. Execute the script in MySQL Workbench or via the terminal:
   ```bash
   mysql -u root -p < answers.sql
   ```
