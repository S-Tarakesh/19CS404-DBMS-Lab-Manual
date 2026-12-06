# Experiment 7: PL/SQL – Variables, Control Structures and Loops

## AIM
To write and execute simple PL/SQL programs using variables, loops, and conditional statements.


## THEORY

PL/SQL, which stands for Procedural Language extensions to the Structured Query Language (SQL). It is a combination of SQL along with the procedural features of programming languages.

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

# PL/SQL Programs – Steps and Expected Output

## 1. Write a PL/SQL program to find the Greatest of Two Numbers

### Steps:
- Declare two numeric variables and initialize them.
- Use an `IF` statement to compare the values.
- Display the greater number using `DBMS_OUTPUT.PUT_LINE`.

**Expected Output:**  
Greater number is: 80

```sql
DECLARE
    num1 NUMBER := 25;
    num2 NUMBER := 40;
BEGIN
    IF num1 > num2 THEN
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || num1);
    ELSE
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || num2);
    END IF;
END;
/
```

## OUTPUT

<img width="1896" height="392" alt="image" src="https://github.com/user-attachments/assets/f617140f-b31a-4e66-94da-06ccd21033a4" />


---

## 2. Write a PL/SQL program to Calculate Sum of First N Natural Numbers

### Steps:
- Declare a variable `n` and assign a value (e.g., 10).
- Initialize a `sum` variable to 0.
- Use a `WHILE` loop to iterate from 1 to `n`, adding each number to the sum.
- Display the result using `DBMS_OUTPUT.PUT_LINE`.

**Expected Output:**  
Sum of first 10 natural numbers is: 55

```sql
DECLARE
    n NUMBER := 10;
    i NUMBER := 1;
    total NUMBER := 0;
BEGIN
    WHILE i <= n LOOP
        total := total + i;
        i := i + 1;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Sum of numbers is: ' || total);
END;

```

## OUTPUT

<img width="1877" height="385" alt="image" src="https://github.com/user-attachments/assets/cf6d0034-3c8d-4ed9-a2b9-bc72dfe66752" />

---

## 3. Write a PL/SQL program to generate Fibonacci series

### Steps:
- Declare the variable `n` to indicate how many terms to generate.
- Initialize the first two Fibonacci numbers (0 and 1).
- Use a loop to generate the next terms using the formula `c = a + b`.
- Print each term in the series.

**Expected Output:**  
n = 7  
Fibonacci sequence: 0, 1, 1, 2, 3, 5, 8

```sql
DECLARE
    n NUMBER := 7;
    a NUMBER := 0;
    b NUMBER := 1;
    c NUMBER;
BEGIN
    DBMS_OUTPUT.PUT_LINE('n = '||n);
    DBMS_OUTPUT.PUT_LINE('Fibonacci sequence:');

    FOR i IN 1..n LOOP
        DBMS_OUTPUT.PUT(a || ', ');

        c := a + b;
        a := b;
        b := c;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('');
END;
/
```

## OUTPUT

<img width="1865" height="450" alt="image" src="https://github.com/user-attachments/assets/3d05de7c-f01a-4541-92cd-d065bfc06618" />

---

## 4. Write a PL/SQL Program to display the number in Reverse Order

### Steps:
- Declare a variable `n` and assign a value (e.g., 1535).
- Use a loop to extract each digit using modulo and reverse the number.
- Display the reversed number.

**Expected Output:**  
n = 1535  
Reversed number is 5351

```sql
DECLARE
    n NUMBER := 1535;
    rem NUMBER;
    reversed NUMBER := 0;
BEGIN
    DBMS_OUTPUT.PUT_LINE('n = '||n);
    WHILE n > 0 LOOP
        rem := MOD(n, 10);
        reversed := (reversed * 10) + rem;
        n := TRUNC(n / 10);
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Reversed number is: ' || reversed);
END;
/
```
## OUTPUT

<img width="1867" height="382" alt="image" src="https://github.com/user-attachments/assets/88b359fe-feee-4ea5-9b8d-0d1664666b3a" />


---

## 5. Write a PL/SQL program to find the largest of three numbers

### Steps:
- Declare three numeric variables `a`, `b`, and `c`.
- Use nested `IF-ELSIF-ELSE` conditions to find the largest among the three.
- Display the largest number.

**Expected Output:**  
a = 10, b = 9, c = 15  
Largest of three number is 15
```sql
DECLARE
    a NUMBER := 10;
    b NUMBER := 9;
    c NUMBER := 15;
BEGIN
    DBMS_OUTPUT.PUT_LINE('a = '||a|| ',b = '||b|| ',c = '|| c);
    IF a > b AND a > c THEN
        DBMS_OUTPUT.PUT_LINE('Largest number is: ' || a);

    ELSIF b > a AND b > c THEN
        DBMS_OUTPUT.PUT_LINE('Largest number is: ' || b);

    ELSE
        DBMS_OUTPUT.PUT_LINE('Largest number is: ' || c);
    END IF;
END;
/
```

## OUTPUT

<img width="1850" height="385" alt="image" src="https://github.com/user-attachments/assets/b1331391-3a9c-4dfa-b008-4d54e2641e23" />


## RESULT
Thus, the PL/SQL programs using variables, conditionals, and loops were executed successfully.
