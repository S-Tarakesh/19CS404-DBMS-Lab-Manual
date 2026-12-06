# Experiment 8: PL/SQL Cursor Programs

## AIM
To write and execute PL/SQL programs using cursors and exception handling to manage runtime errors effectively and display appropriate messages.

## THEORY

In PL/SQL, cursors are used to handle query result sets row-by-row. 

There are two types of cursors:

- Implicit Cursors: Automatically created by PL/SQL for single-row queries.
- Explicit Cursors: Declared and controlled by the programmer for multi-row queries.

Types of Explicit Cursors:

1. Simple Cursor: Basic cursor to iterate over multiple rows.

2. Parameterized Cursor: Accepts parameters to filter the result dynamically.

3. Cursor FOR Loop: Simplifies cursor operations (open, fetch, close).

4. %ROWTYPE Cursor: Fetches entire row into a record using %ROWTYPE.

5. Cursor with FOR UPDATE: Used for row-level locking and updating the rows while looping.

**Syntax:**
```sql
DECLARE 
   <declarations section> 
BEGIN 
   <executable command(s)>
EXCEPTION 
   <exception handling> 
END;
```

### Basic Components of PL/SQL Block:

- DECLARE: Section to declare variables and constants.
- BEGIN: The execution section that contains PL/SQL statements.
- EXCEPTION: Handles errors or exceptions that occur in the program.
- END: Marks the end of the PL/SQL block.

**Exception Handling**

PL/SQL provides a robust mechanism to handle runtime errors using exception handling blocks. When an error occurs during execution, control is passed to the EXCEPTION section, where specific or general errors can be handled gracefully.

### Components of Exception Handling:
- Predefined Exceptions: Automatically raised by PL/SQL for common errors (e.g., NO_DATA_FOUND, TOO_MANY_ROWS, ZERO_DIVIDE).
- User-defined Exceptions: Declared explicitly in the declaration section using the EXCEPTION keyword.
- WHEN OTHERS: A generic handler for all exceptions not handled explicitly.

```sql
BEGIN
   -- Statements
EXCEPTION
   WHEN exception_name THEN
      -- Handling code
   WHEN OTHERS THEN
      -- Handling for unknown errors
END;
```

### **Question 1: Simple Cursor with Exception Handling**

**Write a PL/SQL program using a simple cursor to fetch employee names and designations from the `employees` table. Implement exception handling for the following cases:**

1. **NO_DATA_FOUND**: When no rows are fetched.
2. **OTHERS**: Any other unexpected errors during execution.

**Steps:**

- Create an `employees` table with fields `emp_id`, `emp_name`, and `designation`.
- Insert some sample data into the table.
- Use a simple cursor to fetch and display employee names and designations.
- Implement exception handling to catch the relevant exceptions and display appropriate messages.

```sql
CREATE TABLE employees (
    emp_id NUMBER PRIMARY KEY,
    emp_name VARCHAR2(50),
    designation VARCHAR2(50)
);
INSERT INTO employees VALUES (1, 'Arun', 'Manager');
INSERT INTO employees VALUES (2, 'Priya', 'Developer');
INSERT INTO employees VALUES (3, 'Kumar', 'Analyst');

COMMIT;

DECLARE
    -- Declare a cursor
    CURSOR emp_cursor IS
        SELECT emp_name, designation
        FROM employees;

    v_name employees.emp_name%TYPE;
    v_designation employees.designation%TYPE;

BEGIN
    -- Open the cursor
    OPEN emp_cursor;

    LOOP
        -- Fetch employee details
        FETCH emp_cursor INTO v_name, v_designation;

        -- Exit when no more rows are available
        EXIT WHEN emp_cursor%NOTFOUND;

        -- Display employee details
        DBMS_OUTPUT.PUT_LINE(
            'Name: ' || v_name ||
            ', Designation: ' || v_designation
        );
    END LOOP;

    -- Close the cursor
    CLOSE emp_cursor;

    -- Check whether the table had any rows
    IF emp_cursor%ROWCOUNT = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employee records found.');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('An unexpected error occurred: ' || SQLERRM);

        -- Close cursor if it is still open
        IF emp_cursor%ISOPEN THEN
            CLOSE emp_cursor;
        END IF;
END;

```

**Output:**  

<img width="1892" height="542" alt="image" src="https://github.com/user-attachments/assets/edd0f2b1-11a0-4cd5-bfe1-ebbe6d916635" />


---

### **Question 2: Parameterized Cursor with Exception Handling**

**Write a PL/SQL program using a parameterized cursor to retrieve and display employees with a salary in a given range. Implement exception handling for the following errors:**

1. **NO_DATA_FOUND**: When no employees meet the salary criteria.
2. **OTHERS**: For any unexpected errors during the execution.

**Steps:**

- Modify the `employees` table by adding a `salary` column.
- Insert sample salary values for the employees.
- Use a parameterized cursor to accept a salary range as input and fetch employees within that range.
- Implement exception handling to catch and display relevant error messages.

```sql
ALTER TABLE employees ADD salary NUMBER(10,2);
UPDATE employees SET salary = 50000 WHERE emp_id = 1;
UPDATE employees SET salary = 35000 WHERE emp_id = 2;
UPDATE employees SET salary = 40000 WHERE emp_id = 3;

COMMIT;
DECLARE
    lower_salary NUMBER := &min_sal;
    upper_salary NUMBER := &max_sal;

    CURSOR emp_cursor (min_sal NUMBER, max_sal NUMBER) IS
        SELECT emp_id, emp_name, designation, salary
        FROM employees
        WHERE salary BETWEEN min_sal AND max_sal;

    v_id employees.emp_id%TYPE;
    v_name employees.emp_name%TYPE;
    v_designation employees.designation%TYPE;
    v_salary employees.salary%TYPE;

    v_count NUMBER := 0;

    -- Set the salary range
   
BEGIN
    -- Open cursor by passing salary range
    OPEN emp_cursor(lower_salary, upper_salary);

    LOOP
        FETCH emp_cursor
        INTO v_id, v_name, v_designation, v_salary;

        EXIT WHEN emp_cursor%NOTFOUND;

        v_count := v_count + 1;

        DBMS_OUTPUT.PUT_LINE(
            'ID: ' || v_id ||
            ', Name: ' || v_name ||
            ', Designation: ' || v_designation ||
            ', Salary: ' || v_salary
        );
    END LOOP;

    CLOSE emp_cursor;

    -- Raise exception if no employees are found
    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE(
            'No employees found within the given salary range.'
        );

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE(
            'Unexpected error: ' || SQLERRM
        );

        IF emp_cursor%ISOPEN THEN
            CLOSE emp_cursor;
        END IF;
END;
```
**Output:**  

<img width="1866" height="516" alt="image" src="https://github.com/user-attachments/assets/d5124026-c917-4ac2-9ced-0a0dc299dc4f" />


---

### **Question 3: Cursor FOR Loop with Exception Handling**

**Write a PL/SQL program using a cursor FOR loop to retrieve and display all employee names and their department numbers from the `employees` table. Implement exception handling for the following cases:**

1. **NO_DATA_FOUND**: If no employees are found in the database.
2. **OTHERS**: For any other unexpected errors.

**Steps:**

- Modify the `employees` table by adding a `dept_no` column.
- Insert sample department numbers for employees.
- Use a cursor FOR loop to fetch and display employee names along with their department numbers.
- Implement exception handling to catch the relevant exceptions.
```sql
ALTER TABLE employees ADD dept_no NUMBER;

UPDATE employees SET dept_no = 10 WHERE emp_id = 1;
UPDATE employees SET dept_no = 20 WHERE emp_id = 2;
UPDATE employees SET dept_no = 30 WHERE emp_id = 3;

COMMIT;
DECLARE
    -- Declare an explicit cursor
    CURSOR emp_cursor IS
        SELECT emp_name, dept_no
        FROM employees;

    v_count NUMBER := 0;

BEGIN
    -- Cursor FOR loop
    FOR emp IN emp_cursor LOOP

        v_count := v_count + 1;

        DBMS_OUTPUT.PUT_LINE(
            'Employee Name: ' || emp.emp_name ||
            ', Department Number: ' || emp.dept_no
        );

    END LOOP;

    -- Check whether any employees were found
    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE(
            'No employee records found.'
        );

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE(
            'Unexpected error: ' || SQLERRM
        );

END;


```

**Output:**  

<img width="1901" height="557" alt="image" src="https://github.com/user-attachments/assets/16fa7f05-577e-4cfd-aaad-607a69152cdd" />


---

### **Question 4: Cursor with `%ROWTYPE` and Exception Handling**

**Write a PL/SQL program that uses a cursor with `%ROWTYPE` to fetch and display complete employee records (emp_id, emp_name, designation, salary). Implement exception handling for the following errors:**

1. **NO_DATA_FOUND**: When no employees are found in the database.
2. **OTHERS**: For any other errors that occur.

**Steps:**

- Modify the `employees` table by adding `emp_id`, `emp_name`, `designation`, and `salary` fields.
- Insert sample data into the `employees` table.
- Declare a cursor using `%ROWTYPE` to fetch complete rows from the `employees` table.
- Implement exception handling to catch the relevant exceptions and display appropriate messages.

```sql
INSERT INTO employees(emp_id, emp_name, designation,salary) VALUES (1, 'Arun', 'Manager', 50000),(2, 'Priya', 'Developer', 35000),(3, 'Kumar', 'Analyst', 40000);

COMMIT;
DECLARE
    -- Declare cursor
    CURSOR emp_cursor IS
        SELECT emp_id, emp_name, designation, salary
        FROM employees;

    -- Declare record using %ROWTYPE
    emp_record emp_cursor%ROWTYPE;

    v_count NUMBER := 0;

BEGIN
    -- Open cursor
    OPEN emp_cursor;

    LOOP
        -- Fetch complete employee record
        FETCH emp_cursor INTO emp_record;

        EXIT WHEN emp_cursor%NOTFOUND;

        v_count := v_count + 1;

        -- Display employee details
        DBMS_OUTPUT.PUT_LINE('Employee ID: ' || emp_record.emp_id);
        DBMS_OUTPUT.PUT_LINE('Employee Name: ' || emp_record.emp_name);
        DBMS_OUTPUT.PUT_LINE('Designation: ' || emp_record.designation);
        DBMS_OUTPUT.PUT_LINE('Salary: ' || emp_record.salary);
        DBMS_OUTPUT.PUT_LINE('--------------------------');

    END LOOP;

    CLOSE emp_cursor;

    -- Check whether records exist
    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employee records found.');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Unexpected error: ' || SQLERRM);

        IF emp_cursor%ISOPEN THEN
            CLOSE emp_cursor;
        END IF;

END;


```
**Output:**  

<img width="1906" height="525" alt="image" src="https://github.com/user-attachments/assets/9b2b33bc-ac03-4837-b468-1ea6947911fb" />


---

### **Question 5: Cursor with FOR UPDATE Clause and Exception Handling**

**Write a PL/SQL program using a cursor with the `FOR UPDATE` clause to update the salary of employees in a specific department. Implement exception handling for the following cases:**

1. **NO_DATA_FOUND**: If no rows are affected by the update.
2. **OTHERS**: For any unexpected errors during execution.

**Steps:**

- Modify the `employees` table to include a `dept_no` and `salary` field.
- Insert sample data into the `employees` table with different department numbers.
- Use a cursor with the `FOR UPDATE` clause to lock the rows of employees in a specific department and update their salary.
- Implement exception handling to handle `NO_DATA_FOUND` or other errors that may occur.
```sql

DECLARE
    -- Input department number
    v_dept_no NUMBER := 10;

    v_count NUMBER := 0;

    -- Declare cursor with FOR UPDATE
    CURSOR emp_cursor IS
        SELECT emp_id, emp_name, salary
        FROM employees
        WHERE dept_no = v_dept_no
        FOR UPDATE OF salary;

BEGIN
    -- Fetch employees and update their salaries
    FOR emp IN emp_cursor LOOP

        UPDATE employees
        SET salary = salary * 1.10
        WHERE CURRENT OF emp_cursor;

        v_count := v_count + 1;

        DBMS_OUTPUT.PUT_LINE(
            'Employee: ' || emp.emp_name ||
            ', Old Salary: ' || emp.salary ||
            ', New Salary: ' || (emp.salary * 1.10)
        );

    END LOOP;

    -- Check whether any employees were updated
    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

    COMMIT;

    DBMS_OUTPUT.PUT_LINE('Salary updated successfully.');

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE(
            'No employees found in department ' || v_dept_no
        );

    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE(
            'Unexpected error: ' || SQLERRM
        );

END;


```
**Output:**  

<img width="1871" height="501" alt="image" src="https://github.com/user-attachments/assets/2f9fc362-268f-4c2e-902f-9fdba445ec11" />

---

## RESULT
Thus, the program successfully executed and displayed employee details using a cursor. 

