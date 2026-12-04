# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**

How many patients have insurance coverage valid in each year?

Sample table:Insurance Table

name               |type
-----------------  |----------
InsuranceID       | INTEGER
PatientID          |INTEGER
InsuranceCompany   |TEXT
PolicyNumber       |TEXT
PolicyHolder       |TEXT
ValidityPeriod     |TEXT


```sql
select strftime("%Y",ValidityPeriod) as ValidityYear, count(ValidityPeriod) as TotalPatients  from Insurance group by ValidityPeriod;

```

**Output:**

<img width="831" height="380" alt="image" src="https://github.com/user-attachments/assets/681aff4a-d955-4ad2-b446-5bf4dbe5b295" />



**Question 2**
---
How many prescriptions were written for each medication?

Sample tablePrescriptions Table

```sql
select Medication,count(prescriptionID)as TotalPrescriptions from Prescriptions group by Medication;
```

**Output:**


<img width="975" height="632" alt="image" src="https://github.com/user-attachments/assets/ea62430a-dd14-44ee-93d9-9f6d621b65ad" />


**Question 3**
---
How many male and female doctors are there in each medical specialty?

Sample table:Doctors Table

```sql
SELECT specialty, gender, COUNT(*) AS total_doctors
FROM Doctors
GROUP BY specialty, gender;
```

**Output:**
<img width="902" height="575" alt="image" src="https://github.com/user-attachments/assets/4df7b816-58a2-4f22-8387-a70d8d48cb51" />


**Question 4**
---
Write a SQL query to find the maximum purchase amount.

Sample table: orders

ord_no   |   purch_amt   |ord_date    |customer_id  |salesman_id|
----------|  ----------  |----------  |-----------  |-----------|
70001       |150.5       |2012-10-05  |3005         |5002|
70009       |270.65      |2012-09-10  |3001         5005|
70002       |65.26       |2012-10-05  |3002     |    5001|

```sql
select max(purch_amt) as MAXIMUM from orders;
```

**Output:**

<img width="957" height="345" alt="image" src="https://github.com/user-attachments/assets/3768b13a-16f1-4532-a7ee-67e87ef3e465" />


**Question 5**

Write a SQL query to find Who has the highest income among employee living in California?

Table: employee

name      |  type|
---------- | ----------|
id          |INTEGER|
name        |TEXT|
age         |INTEGER|
city        |TEXT|

```sql
select name,max(income) from employee group by city having city="California";
```

**Output:**

<img width="800" height="327" alt="image" src="https://github.com/user-attachments/assets/908634af-c122-4836-a587-6f23a1d62a84" />



**Question 6**

Write a SQL query to determine the number of customers who received at least one grade for their activity.

Sample table: customer

customer_id |   cust_name    |    city    | grade | salesman_id 
-------------|----------------|------------|-------|-------------
        3002 | Nick Rimando   | New York   |   100 |        5001
        3007 | Brad Davis     | New York   |   200 |        5001
        3005 | Graham Zusi    | California |   200 |        5002

```sql
select count(customer_id) as COUNT from customer where grade is not NULL;
```

**Output:**

<img width="636" height="326" alt="image" src="https://github.com/user-attachments/assets/1006f787-3a2d-4953-9604-85e7c3c6bd3f" />


**Question 7**

Write a SQL query to  find the average salary of all employees?

Table: employee

name     |   type|
----------|  ----------|
id         | INTEGER|
name       | TEXT|
age        | INTEGER|
city       | TEXT|
income     | INTEGER|

```sql
select avg(income) as Average_Salary from employee;
```

**Output:**

<img width="702" height="287" alt="image" src="https://github.com/user-attachments/assets/d93fd76a-fd14-4a8d-bae3-35356950652a" />


**Question 8**

Write the SQL query that achieves the grouping of data by city, calculates the average income for each city, and includes only those cities where the average income is greater than 500,000.

Sample table: employee

```sql
select city,AVG(income) from employee group by city having AVG(income)>500000;
```

**Output:**

<img width="712" height="436" alt="image" src="https://github.com/user-attachments/assets/eb0a2713-416c-46b2-8dbb-5f333afbddc9" />


**Question 9**

Write the SQL query that accomplishes the selection of number of products for each category from products table which includes only those products where the category ID is greater than 2.

Sample table: products

```sql
select category_id, count(category_id) as COUNT from products group by category_id having category_id>2;
```

**Output:**

<img width="777" height="327" alt="image" src="https://github.com/user-attachments/assets/ff8ecf05-87ae-49e6-a34f-6a8d255c3abd" />


**Question 10**

Write the SQL query that achieves the grouping of data by age intervals using the expression (age/5)5, calculates the average age for each group, and excludes groups where the average age is not less than 24.

Sample table: customer1


```sql
SELECT
    (age / 5) * 5 AS age_interval,
    AVG(age) AS average_age
FROM Doctors
GROUP BY (age / 5) * 5
HAVING AVG(age) < 24;
```

**Output:**

<img width="940" height="507" alt="image" src="https://github.com/user-attachments/assets/1bddf836-0bb9-42bb-9717-538b94f952ee" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
