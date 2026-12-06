# Experiment 9: PL/SQL – Procedures and Functions

## AIM
To understand and implement procedures and functions in PL/SQL for performing various operations such as calculations, decision-making, and looping.

---

## THEORY

PL/SQL (Procedural Language/SQL) extends SQL by adding procedural constructs like variables, conditions, loops, procedures, and functions. Procedures and functions are subprograms that help modularize the code and improve reusability.

### **Procedure**
A PL/SQL **procedure** is a subprogram that performs a specific action. It does not return a value directly but can return values using `OUT` parameters.

**Syntax:**
```sql
CREATE OR REPLACE PROCEDURE procedure_name (parameters)
IS
BEGIN
   -- statements
END;
```

To call the procedure

```sql
EXEC procedure_name(arguments);
```

### **Function**
A PL/SQL **function** is a subprogram that returns a single value using the RETURN keyword.

```sql
CREATE OR REPLACE FUNCTION function_name (parameters)
RETURN datatype
IS
BEGIN
   -- statements
   RETURN value;
END;
```

To call the function:

```sql
SELECT function_name(arguments) FROM DUAL;
```

Key Differences:

-A procedure does not return a value, whereas a function must return a value.
-Functions can be called from SQL queries, procedures cannot (in most cases).

## 1. Write a PL/SQL Procedure to Find the Square of a Number

### Steps:
- Create a procedure named `find_square`.
- Declare a parameter to accept a number.
- Inside the procedure, compute the square of the input number.
- Use `DBMS_OUTPUT.PUT_LINE` to display the result.
- Call the procedure with a number as input.

```sql
CREATE OR REPLACE PROCEDURE find_square (
    num IN NUMBER
)
IS
    result NUMBER;
BEGIN
    result := num * num;

    DBMS_OUTPUT.PUT_LINE(
        'Square of ' || num || ' is: ' || result
    );
END;


BEGIN
    find_square(5);
END;
/
```
**Expected Output:**  
Square of 6 is 36

## OUTPUT

<img width="1892" height="587" alt="image" src="https://github.com/user-attachments/assets/3ac1d8a0-1753-42e0-bb8d-b4bb65573895" />

---

## 2. Write a PL/SQL Function to Return the Factorial of a Number

### Steps:
- Create a function named `get_factorial`.
- Declare a parameter to accept a number.
- Use a loop to calculate the factorial.
- Return the result using the `RETURN` statement.
- Call the function using a `SELECT` statement or in an anonymous block.

```sql
CREATE OR REPLACE FUNCTION get_factorial (
    num IN NUMBER
)
RETURN NUMBER
IS
    fact NUMBER := 1;
BEGIN
    FOR i IN 1..num LOOP
        fact := fact * i;
    END LOOP;

    RETURN fact;
END;

DECLARE
    result NUMBER;
BEGIN
    result := get_factorial(5);

    DBMS_OUTPUT.PUT_LINE('Factorial is: ' || result);
END;

```
**Expected Output:**  
Factorial of 5 is 120

## OUTPUT

<img width="1517" height="530" alt="image" src="https://github.com/user-attachments/assets/5bc5d876-b5a0-41ba-bf17-38c6cc9bddfb" />

---

## 3. Write a PL/SQL Procedure to Check Whether a Number is Even or Odd

### Steps:
- Create a procedure named `check_even_odd`.
- Accept an input parameter.
- Use the `MOD` function to check if the number is divisible by 2.
- Display whether it is Even or Odd using `DBMS_OUTPUT.PUT_LINE`.
```sql
CREATE OR REPLACE PROCEDURE check_even_odd (
    num IN NUMBER
)
IS
BEGIN
    IF MOD(num, 2) = 0 THEN
        DBMS_OUTPUT.PUT_LINE(num || ' is Even');
    ELSE
        DBMS_OUTPUT.PUT_LINE(num || ' is Odd');
    END IF;
END;


BEGIN
    check_even_odd(10);
END;

```
**Expected Output:**  
12 is Even

## OUTPUT

<img width="1497" height="491" alt="image" src="https://github.com/user-attachments/assets/16d19731-be71-4b53-88ad-8abe8c6013d6" />

---

## 4. Write a PL/SQL Function to Return the Reverse of a Number

### Steps:
- Create a function named `reverse_number`.
- Accept an input number as parameter.
- Use a loop to reverse the digits of the number.
- Return the reversed number.
- Call the function and display the output.
```sql
CREATE OR REPLACE FUNCTION reverse_number (
    num IN NUMBER
)
RETURN NUMBER
IS
    n NUMBER := num;
    rem NUMBER;
    reversed NUMBER := 0;
BEGIN
    WHILE n > 0 LOOP
        rem := MOD(n, 10);

        reversed := (reversed * 10) + rem;

        n := TRUNC(n / 10);
    END LOOP;

    RETURN reversed;
END;
DECLARE
    result NUMBER;
BEGIN
    result := reverse_number(1234);

    DBMS_OUTPUT.PUT_LINE(
        'Reversed number of 1234 is ' || result
    );
END;

```
**Expected Output:**  
Reversed number of 1234 is 4321

## OUTPUT

<img width="1507" height="507" alt="image" src="https://github.com/user-attachments/assets/97c728ae-2115-4889-9b42-c261fba6b942" />

---

## 5. Write a PL/SQL Procedure to Display the Multiplication Table of a Number

### Steps:
- Create a procedure named `print_table`.
- Accept an input number.
- Use a loop from 1 to 10 to multiply the input number.
- Display the multiplication results using `DBMS_OUTPUT.PUT_LINE`.

```sql
CREATE OR REPLACE PROCEDURE print_table (
    num IN NUMBER
)
IS
BEGIN
    FOR i IN 1..10 LOOP
        DBMS_OUTPUT.PUT_LINE(
            num || ' x ' || i || ' = ' || (num * i)
        );
    END LOOP;
END;

```
**Expected Output:**  
Multiplication table of 5:  
5 x 1 = 5  
5 x 2 = 10  
5 x 3 = 15  
...  
5 x 10 = 50

## OUTPUT

<img width="1522" height="500" alt="image" src="https://github.com/user-attachments/assets/9a2f8f09-8a4b-4e5a-95c5-dda3a965b910" />


## RESULT
Thus, the PL/SQL programs using procedures and functions were written, compiled, and executed successfully.
