# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
---
Write a SQL query that retrieve all the columns from the table "Grades", where the grade is equal to the maximum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)

```sql
SELECT Grades.*
FROM Grades 
JOIN (
    SELECT subject, MAX(grade) AS max_grade
    FROM Grades
    GROUP BY subject
) m
ON Grades.subject = m.subject
AND Grades.grade = m.max_grade;
```

**Output:**

<img width="1321" height="416" alt="image" src="https://github.com/user-attachments/assets/b09aed45-3075-4730-b8cf-e286ef4a0287" />


**Question 2**
---
From the following tables, write a SQL query to determine the commission of the salespeople in Paris. Return commission.

salesman table

name           |  type|
--------------- | ---------------|
salesman_id     | numeric(5)|
name            |     varchar(30)|
city            |        varchar(15)|
commission      | decimal(5,2)|

customer table

name        | type|
----------- | ----------|
customer_id | int|
cust_name   | text|
city        | text|
grade       | int|
salesman_id | int|

```sql
select commission from salesman where salesman_id in (select salesman_id from customer where city="Paris");
```

**Output:**

<img width="1177" height="385" alt="image" src="https://github.com/user-attachments/assets/282be3a6-250b-477d-837b-d4b15be56396" />


**Question 3**
---
From the following tables write a SQL query to find the order values greater than the average order value of 10th October 2012. Return ord_no, purch_amt, ord_date, customer_id, salesman_id.

Note: date should be yyyy-mm-dd format

ORDERS TABLE

name        |    type|
----------  |   ----------|
ord_no      |    int|
purch_amt   | real|
ord_date    |   text|
customer_id | int|
salesman_id | int|



```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE purch_amt > (
    SELECT AVG(purch_amt)
    FROM orders
    WHERE ord_date = '2012-10-10'
);
```

**Output:**

<img width="1472" height="417" alt="image" src="https://github.com/user-attachments/assets/a7e888d0-6780-4c84-9b70-856cc12c0798" />


**Question 4**
---
Write a SQL query to List departments with names longer than the average length

Departments Table (attributes: department_id, department_name)

```sql
select department_id as depar, department_name from departments where length(department_name)>(select avg(length(department_name)) from departments);
```

**Output:**

<img width="972" height="432" alt="image" src="https://github.com/user-attachments/assets/548b8770-4ad3-40d4-97c0-03209cca0bd2" />


**Question 5**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is EQUAL TO $1500.

Sample table: CUSTOMERS

ID       |   NAME       |AGE |        ADDRESS |    SALARY|
----------|  ----------  |----------|  ----------|  ----------|
1         | Ramesh     |32     |         Ahmedabad   |  2000|
2         | Khilan       | 25   |           Delhi     |            1500|
3         | Kaushik     | 23     |         Kota        |          2000|
4         | Chaitali   |    25    |         Mumbai     |       6500|
5         | Hardik    |    27      |        Bhopal     |         8500|
6         | Komal    |     22       |       Hyderabad  |     4500|
7         |  Muffy  |        24     |         Indore   |         10000|

```sql
select * from customers where salary=1500;
```

**Output:**

<img width="1185" height="322" alt="image" src="https://github.com/user-attachments/assets/d8c4666c-4f25-4560-bb2d-27e77665a8f4" />


**Question 6**
---
Write a query to display all the customers whose ID is the difference between the salesperson ID of Mc Lyon and 2001.

salesman table

name            | type|
---------------  |---------------|
salesman_id      |numeric(5)|
name              |   varchar(30)|
city               |     varchar(15)|
commission       |decimal(5,2)|

customer table

name       |  type|
----------- | ----------|
customer_id  |int|
cust_name    |text|
city         |text|
grade        |int|
salesman_id  |int|
 

```sql
select * from customer where customer_id=(select salesman_id-2001 from salesman where name like "%Mc Lyon%" );
```

**Output:**

<img width="1146" height="307" alt="image" src="https://github.com/user-attachments/assets/f9d5ac01-4f3c-4b03-94ae-1012d273df6e" />


**Question 7**
---
Write a SQL query to Retrieve the names of customers who have a phone number that is not shared with any other customer.

SAMPLE TABLE: customer

name            | type
--------------- | ---------------|
id              | INTEGER|
name            | TEXT|
city            | TEXT|
email           | TEXT|
phone           | INTEGER|

```sql
SELECT name FROM customer WHERE phone IN (SELECT phone
    FROM customer
    GROUP BY phone
    HAVING COUNT(*) = 1
);
```

**Output:**

<img width="1026" height="431" alt="image" src="https://github.com/user-attachments/assets/2df56cf0-c8ed-4cc2-86db-f29d5292c745" />


**Question 8**
---
Write a SQL query to Retrieve the medications with dosages equal to the highest dosage

Table Name: Medications (attributes: medication_id, medication_name, dosage)

```sql
SELECT *
FROM Medications
WHERE dosage = (
    SELECT MAX(dosage)
    FROM Medications
);
```

**Output:**

<img width="912" height="382" alt="image" src="https://github.com/user-attachments/assets/c152d88a-23e3-46d6-91d2-0e91a1d9f78e" />


**Question 9**
---
Write a SQL query that retrieves the names of students and their corresponding grades, where the grade is equal to the maximum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)

```sql
SELECT Grades.student_name, Grades.grade
FROM GRADES
JOIN (
    SELECT subject, MAX(grade) AS max_grade
    FROM GRADES
    GROUP BY subject
) AS maximum
ON Grades.subject = maximum.subject
AND Grades.grade = maximum.max_grade;
```

**Output:**

<img width="956" height="407" alt="image" src="https://github.com/user-attachments/assets/699ab04c-398a-4450-8cfb-92cd239958de" />


**Question 10**
---
Write a SQL query that retrieves the all the columns from the Table Grades, where the grade is equal to the minimum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)


```sql
SELECT Grades.*
FROM GRADES 
JOIN (
    SELECT subject, MIN(grade) AS min_grade
    FROM GRADES
    GROUP BY subject
) AS m
ON Grades.subject = m.subject
AND Grades.grade = m.min_grade;
```

**Output:**

<img width="1225" height="421" alt="image" src="https://github.com/user-attachments/assets/6710389f-c8bc-47cc-8bb1-5ff692f0ffce" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
