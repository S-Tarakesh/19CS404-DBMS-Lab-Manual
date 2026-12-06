# Experiment 10: PL/SQL – Triggers

## AIM
To write and execute PL/SQL trigger programs for automating actions in response to specific table events like INSERT, UPDATE, or DELETE.

---

## THEORY

A **trigger** is a stored PL/SQL block that is automatically executed or fired when a specified event occurs on a table or view. Triggers can be used for enforcing business rules, auditing changes, or automatic updates.

### Types of Triggers:
- **Before Trigger**: Executes before the operation (INSERT, UPDATE, DELETE).
- **After Trigger**: Executes after the operation.
- **Row-level Trigger**: Executes for each affected row.
- **Statement-level Trigger**: Executes once for the triggering statement.

**Basic Syntax:**
```sql
CREATE OR REPLACE TRIGGER trigger_name
BEFORE|AFTER INSERT|UPDATE|DELETE ON table_name
[FOR EACH ROW]
BEGIN
   -- trigger logic
END;
```

## 1. Write a trigger to log every insertion into a table.
**Steps:**
- Create two tables: `employees` (for storing data) and `employee_log` (for logging the inserts).
- Write an **AFTER INSERT** trigger on the `employees` table to log the new data into the `employee_log` table.
```sql
CREATE TABLE employees (
    emp_id NUMBER PRIMARY KEY,
    emp_name VARCHAR2(50),
    designation VARCHAR2(50),
    salary NUMBER(10,2)
);
CREATE TABLE employee_log (
    log_id NUMBER GENERATED ALWAYS AS IDENTITY,
    emp_id NUMBER,
    emp_name VARCHAR2(50),
    designation VARCHAR2(50),
    salary NUMBER(10,2),
    log_date DATE
);
CREATE OR REPLACE TRIGGER emp_insert_trigger
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_log (
        emp_id,
        emp_name,
        designation,
        salary,
        log_date
    )
    VALUES (
        :NEW.emp_id,
        :NEW.emp_name,
        :NEW.designation,
        :NEW.salary,
        SYSDATE
    );
END;
INSERT INTO employees
VALUES (1, 'Arun', 'Manager', 50000);

INSERT INTO employees
VALUES (2, 'Priya', 'Developer', 35000);

COMMIT;
SELECT * FROM employees;
SELECT * FROM employee_log;
```
**Expected Output:**
- A new entry is added to the `employee_log` table each time a new record is inserted into the `employees` table.
## OUTPUT

<img width="1467" height="417" alt="image" src="https://github.com/user-attachments/assets/e2cabb6b-5203-4005-a0a1-aca6bf84fd62" />

---

## 2. Write a trigger to prevent deletion of records from a sensitive table.
**Steps:**
- Write a **BEFORE DELETE** trigger on the `sensitive_data` table.
- Use `RAISE_APPLICATION_ERROR` to prevent deletion and issue a custom error message.
```sql
CREATE TABLE sensitive_data (
    data_id NUMBER PRIMARY KEY,
    data_name VARCHAR2(50),
    data_value VARCHAR2(100)
);
INSERT INTO sensitive_data
VALUES (1, 'Account Details', 'ABC123');

INSERT INTO sensitive_data
VALUES (2, 'Personal Information', 'Private');

COMMIT;
CREATE OR REPLACE TRIGGER prevent_delete
BEFORE DELETE ON sensitive_data
FOR EACH ROW
BEGIN
    RAISE_APPLICATION_ERROR(
        -20001,
        'Deletion is not allowed from the sensitive_data table!'
    );
END;
DELETE FROM sensitive_data
WHERE data_id = 1;
```
**Expected Output:**
- If an attempt is made to delete a record from `sensitive_data`, an error message is raised, e.g., `ERROR: Deletion not allowed on this table.`

## OUTPUT
<img width="1497" height="412" alt="image" src="https://github.com/user-attachments/assets/0e0849ba-6c34-4baf-b1de-0a6e040fc21c" />


---

## 3. Write a trigger to automatically update a `last_modified` timestamp.
**Steps:**
- Add a `last_modified` column to the `products` table.
- Write a **BEFORE UPDATE** trigger on the `products` table to set the `last_modified` column to the current timestamp whenever an update occurs.
```sql
CREATE TABLE products (
    product_id NUMBER PRIMARY KEY,
    product_name VARCHAR2(50),
    price NUMBER(10,2)
);
ALTER TABLE products
ADD last_modified TIMESTAMP;
CREATE OR REPLACE TRIGGER update_product_timestamp
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    :NEW.last_modified := SYSTIMESTAMP;
END;
INSERT INTO products (product_id, product_name, price)
VALUES (1, 'Laptop', 50000);

INSERT INTO products (product_id, product_name, price)
VALUES (2, 'Mobile', 20000);

COMMIT;
UPDATE products
SET price = 55000
WHERE product_id = 1;

COMMIT;
SELECT * FROM products;
```
**Expected Output:**
- The `last_modified` column in the `products` table is updated automatically to the current date and time when any record is updated.

## OUTPUT

<img width="1491" height="540" alt="image" src="https://github.com/user-attachments/assets/7ce6d57a-c459-488a-a3e2-36722133c582" />

---

## 4. Write a trigger to keep track of the number of updates made to a table.
**Steps:**
- Create an `audit_log` table with a counter column.
- Write an **AFTER UPDATE** trigger on the `customer_orders` table to increment the counter in the `audit_log` table every time a record is updated.
```sql
CREATE TABLE customer_orders (
    order_id NUMBER PRIMARY KEY,
    customer_name VARCHAR2(50),
    order_amount NUMBER(10,2)
);
CREATE TABLE audit_log (
    log_id NUMBER PRIMARY KEY,
    update_count NUMBER DEFAULT 0
);
INSERT INTO audit_log (log_id, update_count)
VALUES (1, 0);

COMMIT;
CREATE OR REPLACE TRIGGER order_update_trigger
AFTER UPDATE ON customer_orders
FOR EACH ROW
BEGIN
    UPDATE audit_log
    SET update_count = update_count + 1
    WHERE log_id = 1;
END;
INSERT INTO customer_orders
VALUES (101, 'Arun', 5000);

INSERT INTO customer_orders
VALUES (102, 'Priya', 3000);

COMMIT;
UPDATE customer_orders
SET order_amount = 6000
WHERE order_id = 101;

COMMIT;
```
**Expected Output:**
- The `audit_log` table will maintain a count of how many updates have been made to the `customer_orders` table.
## OUTPUT 

<img width="1472" height="512" alt="image" src="https://github.com/user-attachments/assets/959d4058-3fdc-44b0-8f72-2ec7a62f27df" />

---

## 5. Write a trigger that checks a condition before allowing insertion into a table.
**Steps:**
- Write a **BEFORE INSERT** trigger on the `employees` table to check if the inserted salary meets a specific condition (e.g., salary must be greater than 3000).
- If the condition is not met, raise an error to prevent the insert.
```sql
CREATE OR REPLACE TRIGGER check_employee_salary
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    IF :NEW.salary <= 3000 THEN
        RAISE_APPLICATION_ERROR(
            -20001,
            'Salary below minimum threshold'
        );
    END IF;
END;
INSERT INTO employees
VALUES (5, 'Riya', 'Developer', 2500);
```
**Expected Output:**
- If the inserted salary in the `employees` table is below the condition (e.g., salary < 3000), the insert operation is blocked, and an error message is raised, such as: `ERROR: Salary below minimum threshold.`
## OUTPUT

<img width="1426" height="242" alt="image" src="https://github.com/user-attachments/assets/3b13e9bc-15c1-440b-a5db-deb751c61de4" />


## RESULT
Thus, the PL/SQL trigger programs were written and executed successfully.
