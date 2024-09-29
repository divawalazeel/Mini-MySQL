# Mini MySQL (Java)

A lightweight, educational SQL engine implemented in Java that supports basic DDL/DML operations, transactions, and a simple UI/CLI. Ideal for learning database internals and SQL parsing/execution basics.

- Java 11+
- Console application with screenshots

## Features
- Authentication (login + captcha)
- Databases: `CREATE DATABASE`, `USE database`
- Tables: `CREATE TABLE`
- DML: `INSERT`, `SELECT` (with columns and `WHERE`), `UPDATE`, `DELETE`
- Transactions with commit/rollback
- Execution logs

## Quick Start
1. Clone the repo
   - `git clone https://github.com/divyapatil711/Mini-MySQL`
   - `cd Mini-MySQL`
2. Build and Run
   - From an IDE: run the main class in `src/`
   - Or compile via command line:
     ```bash
     javac -d out src/**/*.java
     java -cp out Main
     ```

## Screenshots
<div align="center">

![Main](images/main.png)

![Login](images/login.png)
![Login Success](images/login-success.png)
![Login Failed](images/login-failed.png)
![Captcha](images/captcha.png)

![Create Database](images/create-database.png)
![Use Database](images/use-database.png)
![Create Table](images/create-table.png)

![Insert](images/insert.png)
![Select](images/select.png)
![Select With Column](images/select-with-column.png)
![Select With Where](images/select-with-where.png)

![Update](images/update.png)
![Delete](images/delete.png)

![Transaction](images/transaction.png)
![Transaction Rollback](images/transaction-rollback.png)

![Log](images/log.png)

</div>

## Notes
- Commands and syntax are intentionally simplified for learning.
- See code in `src/` for supported grammar and limitations.
