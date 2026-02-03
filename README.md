# Task 12: Advanced Constraints & Data Validation

## Tools

* **Primary**: MySQL Workbench
* **Alternatives**: PostgreSQL, BigQuery Sandbox, SQLite

---

## Objective

Ensure strong **data quality, integrity, and validation** at the database level using advanced SQL constraints such as:

* CHECK
* DEFAULT
* UNIQUE
* NOT NULL
* Multiple constraints per column

This task demonstrates how databases can *prevent bad data before it enters the system*.

---

## Database Schema (SQL)

```sql
-- Create database
CREATE DATABASE company_db;
USE company_db;

-- Employees table with advanced constraints
CREATE TABLE employees (
    employee_id INT AUTO_INCREMENT PRIMARY KEY,

    full_name VARCHAR(100) NOT NULL,

    email VARCHAR(100) NOT NULL UNIQUE,

    age INT CHECK (age BETWEEN 18 AND 60),

    salary DECIMAL(10,2) CHECK (salary >= 15000),

    department VARCHAR(50) NOT NULL,

    status VARCHAR(20) DEFAULT 'ACTIVE'
        CHECK (status IN ('ACTIVE', 'INACTIVE')),

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP
);
```

---

## Explanation of Constraints

### 1. CHECK Constraint

```sql
age INT CHECK (age BETWEEN 18 AND 60)
```

✔ Prevents underage or invalid employee entries

```sql
salary DECIMAL(10,2) CHECK (salary >= 15000)
```

✔ Enforces minimum salary rule

---

### 2. UNIQUE Constraint

```sql
email VARCHAR(100) NOT NULL UNIQUE
```

✔ Ensures no duplicate email registrations

---

### 3. DEFAULT Constraint

```sql
status VARCHAR(20) DEFAULT 'ACTIVE'
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

✔ Automatically assigns values when none are provided

---

### 4. Multiple Constraints on One Column

```sql
status VARCHAR(20) DEFAULT 'ACTIVE'
CHECK (status IN ('ACTIVE', 'INACTIVE'))
```

✔ Combines DEFAULT + CHECK

---

## Testing Constraint Violations (Intentional)

### ❌ Invalid Age

```sql
INSERT INTO employees (full_name, email, age, salary, department)
VALUES ('Rahul Sharma', 'rahul@gmail.com', 15, 20000, 'HR');
```

**Result:** CHECK constraint violation

---

### ❌ Duplicate Email

```sql
INSERT INTO employees (full_name, email, age, salary, department)
VALUES ('Amit Verma', 'rahul@gmail.com', 30, 30000, 'IT');
```

**Result:** UNIQUE constraint violation

---

### ❌ Invalid Status

```sql
INSERT INTO employees (full_name, email, age, salary, department, status)
VALUES ('Sneha Patil', 'sneha@gmail.com', 28, 25000, 'Finance', 'PENDING');
```

**Result:** CHECK constraint violation

---

## Valid Insert Example

```sql
INSERT INTO employees (full_name, email, age, salary, department)
VALUES ('Anvesh Bajirao', 'anvesh@gmail.com', 24, 40000, 'Engineering');
```

✔ Successfully inserted

---

## Constraint Enforcement Order (Conceptual)

1. **NOT NULL**
2. **CHECK**
3. **UNIQUE**
4. **DEFAULT**
5. **PRIMARY KEY / FOREIGN KEY**

> Note: Actual enforcement may vary slightly by database engine.

---

## Database-Level vs Application-Level Validation

| Validation Type   | Where           | Example                |
| ----------------- | --------------- | ---------------------- |
| Database-level    | SQL constraints | CHECK, UNIQUE          |
| Application-level | Backend code    | Regex, form validation |

### Best Practice

✔ Use **both** for maximum data safety

---

## Constraint Design Decisions

* Critical business rules enforced at database level
* Prevents invalid data even if application fails
* Improves long-term data consistency
* Reduces debugging and cleanup effort

---

## Final Outcome

✅ Intern understands:

* Advanced constraint usage
* Data validation best practices
* Real-world database protection techniques

✅ Database enforces **strong data quality and integrity** automatically

---

**Status:** Task Completed Successfully 🎯
