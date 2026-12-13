# ExpenseTrackerAPP

A desktop expense tracking application built in Python using **PyQt5** for the graphical user interface and **QtSql (`QSqlDatabase` / `QSqlQuery`)** with **SQLite** to store and manage live expense data.

## Tech Stack
- **Language:** Python
- **GUI Framework:** PyQt5 (`QWidget`, `QTableWidget`, `QLineEdit`, `QComboBox`, `QDateEdit`, `QPushButton`, `QMessageBox`)
- **Database & SQL:** SQLite via `PyQt5.QtSql` (`QSqlDatabase`, `QSqlQuery`)

## Goals
- Add new expenses with date, category, amount, and description
- Delete selected expenses with a confirmation prompt
- Persist and reload expense records in a SQLite database

## How It Works

### SQL & QtSql Basics
- **SQL (Structured Query Language):** Used to manage structured data stored in relational database tables.
- **Core SQL Clauses Used:**
  - `SELECT` & `FROM`: Retrieve records from the `expenses` table (such as loading rows into the table widget).
  - `WHERE`: Filter rows by a specific condition (such as targeting a record by `id` when deleting).
- **SQLite Connection & Queries (`QtSql`):**
  - `QSqlDatabase.addDatabase("QSQLITE")` establishes a connection using the SQLite driver.
  - `setDatabaseName(...)` and `open()` configure and open the database file.
  - `QSqlQuery` sends SQL commands to create tables, insert rows, select records, and delete entries.

### Core Workflows
- **Loading the Expense Table (`load_table`):**
  1. Clears existing rows in the table using `setRowCount(0)`.
  2. Runs a `SELECT * FROM expenses` query via `QSqlQuery`.
  3. Loops through matching records with `.next()`.
  4. Reads column values by index using `.value(...)`.
  5. Inserts a new row with `.insertRow(...)` and populates each cell with `QTableWidgetItem`.
  6. Increments the row counter.

- **Adding an Expense (`add_expense`):**
  1. Collects input values from the date, category, amount, and description fields.
  2. Inserts the new record into `expenses` using a parameterized `QSqlQuery` (`INSERT INTO ... VALUES (...)`).
  3. Resets the input fields for the next entry.
  4. Refreshes the table view from the database.

- **Deleting an Expense (`delete_expense`):**
  1. Reads the currently selected row index via `.currentRow()`.
  2. Checks that a row is actually selected before proceeding.
  3. Grabs the record's `id` from the selected row.
  4. Prompts for confirmation with `QMessageBox.question(...)` (`Yes` / `No`).
  5. If confirmed, runs a parameterized `DELETE FROM expenses WHERE id = ?` query.
  6. Reloads the table to reflect the updated database state.
