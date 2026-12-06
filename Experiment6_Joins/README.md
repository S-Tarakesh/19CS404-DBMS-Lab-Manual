# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
Write the SQL query that achieves the selection of all columns from the "nurses" table (aliased as "n") and the "department_name" column from the "departments" table, with an inner join on the "department_id" column.

NURSES TABLE:

ATTRIBUTES - nurse_id, first_name, last_name, department_id

DEPARTMENTS TABLE:

ATTRIBUTES - department_id, department_name
```sql
select n.*,d.department_name from nurses as n inner join departments as d on n.department_id=d.department_id; 
```

**Output:**

<img width="1342" height="451" alt="image" src="https://github.com/user-attachments/assets/40437a39-5d49-4ae1-9d7d-58bcb0d98cfb" />


**Question 2**
---
Write the SQL query that achieves the selection of all columns from the "customer" table (aliased as "c"), with a left join on the "salesman_id" column and a condition filtering for salesman with the name 'Mc Lyon'.

Customer Table: (customer_id, cust_name, city, grade, salesman_id)

Salesman Table: (salesman_id, name, city, commission)

customer_id    |  cust_name      |  city          |   grade           | salesman_id|
--------------- | --------------- | ---------------|  --------------- | -----------|
3004             |Fabian Johns    | Paris           | 300              |5006|

```sql
select c.* from customer as c left join salesman as s on c.salesman_id=s.salesman_id where s.name="Mc Lyon";
```

**Output:**

<img width="1242" height="335" alt="image" src="https://github.com/user-attachments/assets/735f899f-9a7c-4655-9770-22425cb4f157" />


**Question 3**
---
SQL statement to generate a report with customer name, city, order number, order date, order amount, salesperson name, and commission to determine if any of the existing customers have not placed orders or if they have placed orders through their salesman or by themselves.

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id |
-------------|----------------|------------|-------|-------------|
        3002 | Nick Rimando   | New York   |   100 |        5001|
        3007 | Brad Davis     | New York   |   200 |        5001|
        3005 | Graham Zusi    | California |   200 |        5002|
        3008 | Julian Green   | London     |   300 |        5002|
        3004 | Fabian Johnson | Paris      |   300 |        5006|
        3009 | Geoff Cameron  | Berlin     |   100 |        5003|
        3003 | Jozy Altidor   | Moscow     |   200 |        5007|
        3001 | Brad Guzan     | London     |       |        5005|

Sample table: orders

ord_no      |purch_amt   |ord_date    |customer_id  |salesman_id|
----------  |----------  |----------  |-----------  |-----------|
70001       |150.5       |2012-10-05  |3005         |5002|
70009       |270.65      |2012-09-10  |3001         |5005|
70002      |65.26       |2012-10-05  |3002         |5001|
70004       |110.5       |2012-08-17  |3009         |5003|
70007       |948.5       |2012-09-10  |3005         |5002|
70005       |2400.6      |2012-07-27  |3007         |5001|
70008       |5760        |2012-09-10  |3002         |5001|
70010       |1983.43     |2012-10-10  |3004         |5006|
70003       |2480.4      |2012-10-10  |3009         |5003|
70012       |250.45      |2012-06-27  |3008         |5002|
70011       |75.29       |2012-08-17  |3003         |5007|
70013       |3045.6      |2012-04-25  |3002         |5001|
Sample table: salesman

 salesman_id |    name    |   city   | commission |
-------------|------------|----------|------------|
        5001 | James Hoog | New York |       0.15|
        5002 | Nail Knite | Paris    |       0.13|
        5005 | Pit Alex   | London   |       0.11|
        5006 | Mc Lyon    | Paris    |       0.14|
        5007 | Paul Adam  | Rome     |       0.13|
        5003 | Lauson Hen | San Jose |       0.12|

```sql
SELECT
    c.cust_name,
    c.city,
    o.ord_no,
    o.ord_date,
    o.purch_amt as 'Order Amount',
    s.name,
    s.commission
FROM customer AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
LEFT JOIN salesman AS s
    ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1350" height="842" alt="image" src="https://github.com/user-attachments/assets/43ef2588-9d5f-412c-8ca6-bcaafa009d1a" />


**Question 4**
---
Write a SQL statement to make a report with customer name, city, order number, order date, and order amount in ascending order according to the order date to determine whether any of the existing customers have placed an order or not.

Sample table: orders

ord_no    |  purch_amt  | ord_date   | customer_id | salesman_id|
---------- | ---------- | ---------- | ----------- | -----------|
70001       |150.5      | 2012-10-05 | 3005        | 5002|
70009       |270.65     | 2012-09-10 | 3001        | 5005|
70002       |65.26      | 2012-10-05 | 3002        | 5001|
70004       |110.5      | 2012-08-17 | 3009        | 5003|
70007       |948.5      | 2012-09-10 | 3005        | 5002|
70005       |2400.6     | 2012-07-27 | 3007        | 5001|
70008       |5760       | 2012-09-10 | 3002        | 5001|
70010       |1983.43    | 2012-10-10 | 3004        | 5006|
70003       |2480.4     | 2012-10-10 | 3009        | 5003|
70012       |250.45     | 2012-06-27 | 3008        | 5002|
70011       |75.29      | 2012-08-17 | 3003        | 5007|
70013       |3045.6     | 2012-04-25 | 3002        | 5001|

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id |
-------------|----------------|------------|-------|-------------|
        3002 | Nick Rimando   | New York   |   100 |        5001|
        3007 | Brad Davis     | New York   |   200 |        5001|
        3005 | Graham Zusi    | California |   200 |        5002|
        3008 | Julian Green   | London     |   300 |        5002|
        3004 | Fabian Johnson | Paris      |   300 |        5006|
        3009 | Geoff Cameron  | Berlin     |   100 |        5003|
        3003 | Jozy Altidor   | Moscow     |   200 |        5007|

```sql
SELECT
    c.cust_name,
    c.city,
    o.ord_no,
    o.ord_date,
    o.purch_amt AS 'Order Amount'
FROM customer AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;
```

**Output:**

<img width="1257" height="867" alt="image" src="https://github.com/user-attachments/assets/440ab8ac-5525-464b-b85b-3ebe184ef375" />


**Question 5**
---
Write the SQL query that achieves the selection of the "name" column from the "salesman" table (aliased as "salesman_name") and the "cust_name" column from the "customer" table (aliased as "customer_name"), with a left join on the "salesman_id" column.

Customer Table: (customer_id, cust_name, city, grade, salesman_id)

Salesman Table: (salesman_id, name, city, commission)

salesman_name  |  customer_name|
--------------- | ---------------|
Bob Emily       | Brad Davis|
Bob Emily        |Nick Rimando|
Nail Knite      | Graham Zusi|
Nail Knite       |Julian Green|
Pit Alex         |Brad Guzan|
Mc Lyon          |Fabian Johns|
Paul Adam        |Jozy Altidore|
Lauson Hen       |Geoff Cameron|


```sql
select s.name as salesman_name,cust_name as customer_name from salesman as s left join customer as c on s.salesman_id=c.salesman_id;
```

**Output:**

<img width="802" height="672" alt="image" src="https://github.com/user-attachments/assets/8d17fbb2-2f7c-49a8-8c43-e63359fc89d1" />


**Question 6**
---
 From the following tables write a SQL query to find the salesperson(s) and the customer(s) he represents. Return Customer Name, city, Salesman, commission.

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id |
-------------|----------------|------------|-------|-------------|
        3002 | Nick Rimando   | New York   |   100 |        5001|
        3007 | Brad Davis     | New York   |   200 |        5001|
        3005 | Graham Zusi    | California |   200 |        5002|
        3008 | Julian Green   | London     |   300 |        5002|
        3004 | Fabian Johnson | Paris      |   300 |        5006|
        3009 | Geoff Cameron  | Berlin     |   100 |        5003|
        3003 | Jozy Altidor   | Moscow     |   200 |        5007|
        3001 | Brad Guzan     | London     |       |        5005|
Sample table: salesman

 salesman_id |    name    |   city   | commission |
-------------|------------|----------|------------|
        5001 | James Hoog | New York |       0.15|
        5002 | Nail Knite | Paris    |       0.13|
        5005 | Pit Alex   | London   |       0.11|
        5006 | Mc Lyon    | Paris    |       0.14|
        5007 | Paul Adam  | Rome     |       0.13|
        5003 | Lauson Hen | San Jose |       0.12|

```sql
select c.cust_name as 'Customer Name',c.city,s.name as 'Salesman', s.commission from customer as c inner join salesman as s on s.salesman_id=c.salesman_id;
```

**Output:**

<img width="1182" height="752" alt="image" src="https://github.com/user-attachments/assets/8b9d8959-4c51-4bca-ba84-d0ec5b159ea8" />


**Question 7**
---
Write the SQL query that achieves the selection of the date of birth from the "patients" table (aliased as "p") and all columns from the "appointments" table (aliased as "a"), with an inner join on the "patient_id" column and a condition filtering for patients with the first name 'Alice'.

PATIENTS TABLE:

ATTRIBUTES - patient_id, first_name, last_name, date_of_birth, admission_date, discharge_date, doctor_id



APPOINTMENTS TABLE:

ATTRIBUTES - appointment_id, patient_id, doctor_id, appointment_date

```sql
SELECT p.date_of_birth, a.*
FROM patients AS p
INNER JOIN appointments AS a
ON p.patient_id = a.patient_id
WHERE p.first_name = 'Alice';
```

**Output:**

<img width="1362" height="352" alt="image" src="https://github.com/user-attachments/assets/f54f3844-1d0d-497c-8a0f-31710719ae77" />


**Question 8**
---
From the following tables write a SQL query to find those customers with a grade less than 300. Return cust_name, customer city, grade, Salesman, salesmancity. The result should be ordered by ascending customer_id. 

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id |
-------------|----------------|------------|-------|-------------|
        3002 | Nick Rimando   | New York   |   100 |        5001|
        3007 | Brad Davis     | New York   |   200 |        5001|
        3005 | Graham Zusi    | California |   200 |        5002|
        3008 | Julian Green   | London     |   300 |        5002|
        3004 | Fabian Johnson | Paris      |   300 |        5006|
        3009 | Geoff Cameron  | Berlin     |   100 |        5003|
        3003 | Jozy Altidor   | Moscow     |   200 |        5007|
        3001 | Brad Guzan     | London     |       |        5005|

Sample table: salesman

 salesman_id |    name    |   city   | commission |
-------------|------------|----------|------------|
        5001 | James Hoog | New York |       0.15|
        5002 | Nail Knite | Paris    |       0.13|
        5005 | Pit Alex   | London   |       0.11|
        5006 | Mc Lyon    | Paris    |       0.14|
        5007 | Paul Adam  | Rome     |       0.13|
        5003 | Lauson Hen | San Jose |       0.12|

```sql
SELECT
    c.cust_name,
    c.city,
    c.grade,
    s.name AS Salesman,
    s.city AS city
FROM customer AS c
INNER JOIN salesman AS s
ON c.salesman_id = s.salesman_id
WHERE c.grade < 300
ORDER BY c.customer_id ASC;
```

**Output:**

<img width="1221" height="637" alt="image" src="https://github.com/user-attachments/assets/661d3e94-66e9-486f-b98d-ee1003700c1c" />


**Question 9**
---
Write the SQL query that achieves the selection of all columns from the "patients" table (aliased as "p"), with an inner join on the "patient_id" column and a condition filtering for test results with a test date between '2024-03-01' and '2024-03-31'.

PATIENTS TABLE:

ATTRIBUTES - patient_id, first_name, last_name, date_of_birth, admission_date, discharge_date, doctor_id

TEST_RESULT TABLES:

ATTRIBUTES - result_id, patient_id, test_name, result, test_date

```sql
SELECT p.*
FROM patients AS p
INNER JOIN test_results AS t
ON p.patient_id = t.patient_id
WHERE t.test_date BETWEEN '2024-03-01' AND '2024-03-31';
```

**Output:**

<img width="1452" height="400" alt="image" src="https://github.com/user-attachments/assets/f044b7ad-6471-4cc3-846d-d62d6bc41486" />


**Question 10**
---
 From the following tables write a SQL query to find salespeople who received commissions of more than 12 percent from the company. Return Customer Name, customer city, Salesman, commission.  

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id |
-------------|----------------|------------|-------|-------------|
        3002 | Nick Rimando   | New York   |   100 |        5001|
        3007 | Brad Davis     | New York   |   200 |        5001|
        3005 | Graham Zusi    | California |   200 |        5002|
        3008 | Julian Green   | London     |   300 |        5002|
        3004 | Fabian Johnson | Paris      |   300 |        5006|
        3009 | Geoff Cameron  | Berlin     |   100 |        5003|
        3003 | Jozy Altidor   | Moscow     |   200 |        5007|
        3001 | Brad Guzan     | London     |       |        5005|

Sample table: salesman

 salesman_id |    name    |   city   | commission |
-------------|------------|----------|------------|
        5001 | James Hoog | New York |       0.15|
        5002 | Nail Knite | Paris    |       0.13|
        5005 | Pit Alex   | London   |       0.11|
        5006 | Mc Lyon    | Paris    |       0.14|
        5007 | Paul Adam  | Rome     |       0.13|
        5003 | Lauson Hen | San Jose |       0.12|

```sql
SELECT
    c.cust_name AS 'Customer Name',
    c.city,
    s.name AS 'Salesman',
    s.commission
FROM customer AS c
INNER JOIN salesman AS s
ON c.salesman_id = s.salesman_id
WHERE s.commission > 0.12;
```

**Output:**

<img width="1102" height="635" alt="image" src="https://github.com/user-attachments/assets/e488ec3a-9cdb-4c01-b05e-7877b2cb6364" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
