# This section is for the 2nd Chapter, Query Data (SELECT).

# Overview of the SELECT
- Simply. As Database Managers, your company, or you would require to look for certain data. And in order to do so, you need to 'ask' your data (a query). We used a statement from SQL called SELECT. SELECT is what helps us ask our data, in which the database will fetch a prepare a result to be sent back to you.
- So simply, we ASK a question through a query (SELECT statement) and the database will fetch us get us an answer as a result.
- Selecting will not change the information in the database, or any structure. Just reads it and gives us what we want.

# Before starting, in SQL before communicating and asking queries, there is the need to connect to the database. It can be done so by doing the following:
1. After logging in into SSMS, click on 'New Query'. Next there should be a drop-down with 'master', you can change the drop-down to select the desired database.
<img src="https://github.com/user-attachments/assets/7e190826-0681-4590-89bc-c30a8a052909" width="650" />

2. There is another way through the <b>USE</b> statement.
- Click on 'New Query', without using the drop-down (So using the master database', you can input ``` USE (DATABASE NAME)``` and execute it. To know if it is change, the query name would change.

before USE:

<img src="https://github.com/user-attachments/assets/a36a3449-4c4b-4c8b-b559-0a2efe3e2405" width="800" />

after USE:

<img src="https://github.com/user-attachments/assets/31882783-532c-4ef7-8f55-cfc90f35616c" width="800" />



# Clauses
In every SQL Query there are many different sections that can help us called clauses. They are:
1. [SELECT](#select-clause)
2. DISTINCT
3. TOP
4. [FROM](#from-clause)
5. JOIN
6. [WHERE](#where-clause)
7. [GROUP BY](#group-by-clause)
8. HAVING
9. [ORDER BY](#order-by-clause)
---
# SELECT CLAUSE
## SELECT * FROM
## SELECT *
- Retrieves All Columns.
- The <u>asterisk/star *</u> means to select <b>all</b>.

## FROM CLAUSE
- This is usually paired with the SELECT statement where the user selects which table it wants to get the data from.
- Tells SQL where to find the data.

## Syntax for SELECT * FROM
- simply type it is
```
SELECT * FROM TABLE
```

## Order of how the process goes
For this example:
1. SQL will look into
```
FROM Table
```
- It selects which table is being selected first.
2. SQL will then run
```
SELECT *
```
- In which all data will be selected
---

>[!NOTE]
>Notes can be done in SQL through the use of the following
```
--- One line Comment

--- or

/* Multiple
line
comment */
```

---
## TASKS
>[!IMPORTANT]
>All the queries that are provided here are used from resources' datasets.

>[!NOTE]
>This Section will simply just be on how to use the following functions with their commands. I will not a step by step guide. Maybe on some causes in which clauses need to be explained in which there will be extra content.

## 1. Retrieve All Customer Data
```
SELECT *
FROM customers
```

### For the sake of the table name
```
FROM customers
```

### customer is a table name in the database. It can be found under the 'Tables' folder in the database

<img src="https://github.com/user-attachments/assets/8321629c-5a63-4688-9831-cd53c8d53d29" width="300" />

-- Retrieve All Order Data
```
SELECT *
FROM orders;
```

## SELECT Few Columns
- Instead of Selecting All, we can pink <b>only</b> the <b>Columns</b> we <b>need</b>

We can do the following:
```
SELECT
first_name,
country
FROM customer;
```

This only creates a table in which there is the first_name and the country. This does not show the 'score' column in the table.

# TASK Retrieve each customer's name, country and score
```
SELECT
first_name,
country,
score
FROM customers;
```

>[!NOTE]
>The order of columns will displayed will change if the order in the query is change.
```
SELECT
first_name,
score,
country
FROM customers;
```
- this will give the columns first_name, score, country, instead of the first_name, country, score.
---
## WHERE CLAUSE
- The WHERE clause helps users Filter data based on Conditions
- Conditions that are not met will not be displayed or returned
- Conditions that are met will return.

examples of conditions:
- Score Higher than 500,
- country == 'Germany'

## Syntax of WHERE clause
'''
SELECT *
FROM Table
WHERE Condition
'''

## TASK WHERE Clause
Task 1: Retrieve customer with a score <u>not equal to 0</u>

```
SELECT *
FROM customers
WHERE score != 0;
```
>This will remove the 5th row (Peter, USA, 0) as the score is 0.

Task 2: Retrieve customers from Germany

```
SELECT *
FROM customers
WHERE country = 'Germany';
```
>This will only return the 1st and 4th row as both have 'Germany'
---
## ORDER BY CLAUSE
We use ORDER BY CLAUSE to <u>Sort</u> data by
- ASC: Ascending (Lowest to Highest Value)
- DESC: Descending (Highest to Lowest Value)

## Syntax of ORDER BY Clause
```
SELECT *
FROM Table
ORDER BY score ASC
```
> Order by requires a column as a parameter or else it will give an error, if there is no ASC or DESC Clause, SQL will default to ASC.

## TASK ORDER BY Clause
Task 1: Retrieve all customer and sort the results by the highest score first
```
SELECT *
FROM customers
ORDER BY score DESC;
```
> The order from first to last now is John, Georg, Martin, Maria, Peter

Task 2: Retrieve all customer and sort the results by the lowest score first
```
SELECT *
FROM customers
ORDER BY score ASC;
```
> Order now is Peter, Maria, martin, Georg, John
---
## Nested ORDER BY Clause
- We can use multiple ORDER BY clause to filter date
eg.

```
SELECT *
FROM customers
ORDER BY
country ASC,
score DESC
```
> The first ORDER BY clause sorts the <u>countries</u> in <u>ascending</u> order. A-Z

> Next, sorts the <u>score</u> in <u>descending</u> order.

>[!NOTE]
>Through the use of Nested ORDER BY(s), we can refine the sorting in our database.

## TASK Nested ORDER BY Clause
Task: Retrieve all customers and sort the results by the country and then by the highest score.

```
SELECT *
FROM customers
ORDER BY
country ASC,
score DESC;
```
> The results show that rows that are from the country 'Germany' come first, followed by UK and USA. Since the countries now are in alphabetical order.

> Next, since the rows that are already sorted by countries will be sorted by the score from highest to lowest.

>[!NOTE]
> Column order in ORDER BY is crucial, as sorting is sequential.
---

## GROUP BY Clause
- Aggregate your date
- GROUP BY clause <u>Combines</u> rows with the <u>same value</u>
- <u>Aggregates</u> a column by another column

example of group by:
Total score by country.

## Syntax for GROUP BY
```
SELECT
country,
SUM(score)
FROM table
GROUP BY country
```

## TASK GROUP BY clause
Task 1: Find the total score for each country

```
SELECT
country,
SUM(score)
FROM customers
GROUP BY country;
```
output:

<img src="https://github.com/user-attachments/assets/6dc55eac-173d-4daf-94f1-3d9303c45344" width="250" />

> There are rows of 3 countries: Germany, UK, and USA and their scores now are all totaled based on the country.

>[!NOTE]
>Since there is a new column (SUM SCORE) made by grouping, there will not be a name for the column. We can simply use the AS alias to name the column

```
SELECT
country,
SUM(score) AS 'total score'
FROM customers
GROUP BY country;
```
>[!NOTE]
>The alias only exist in this query, the database's actual data has not been altered. and it cannot be used on other queries.

The GROUP BY clause in

``` GROUP BY country; ```

is the non aggregated the GROUP BY, so if other if there are more columns besides country, it has to be added in.

> All columns in the SELECT must be either aggregated or included in the GROUP BY

example for multiple non aggregated columns:
```
SELECT
country,
first_name,
SUM(score) AS 'total score'
FROM customers
GROUP BY country, first_name;
```

> the columns that don't have a SUM() must be in the GROUP BY clause or else an error will occur.

TASK 2: Find the total score and total number of customers for each country.
```
SELECT
country,
sum(score) as 'total score',
COUNT(customers) AS total_customers
from customers
GROUP BY country;
```

> This selects the country, the sum of scores, and the number of customers. It is also grouped by the country.
---









