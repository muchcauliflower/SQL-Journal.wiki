This page will tackle on JOIN.

On the roadmap, JOINS are separated into 2 types basic and advanced joins

## Overview of JOIN
When we have a database, sometimes we might want a very detailed table from the multiple tables. We can choose to manually create the table with all the columns and rows or we can <b><u>join</u></b> the columns and rows from both tables to return a new table to be created

When we JOIN tables. We simply join ```table1``` to ```table2```. However, in the context of SQL. When joining. ```table1``` would be the ```left``` table while ```table2``` would be right ```right``` table. We would join the <u><b>columns</u></b> of tables A and B.

There are 4 common types of JOINS:
1. INNER JOIN
2. FULL JOIN
3. LEFT JOIN
4. RIGHT JOIN

In order to join the tables, we need to define the <u><b>Key Columns</b></u> between the two columns. It is a requirement for joining tables
As for joining rows through SET operators. The same <u><b>rows</b></u> are required

So before <b><u>joining</u></b>. We need to decide on whether we want to combine the columns or the rows. And then the different types of methods to do so!


## Basic Joins
The follow JOINS include:
1. [INNER JOIN](#inner-join)
2. [LEFT JOIN](#left-join)
3. [RIGHT JOIN](#right-join)
4. [FULL JOIN](#full-join)

## Advanced JOINS
Advance JOINS include:
1. [LEFT anti JOIN](#left-anti-join)
2. [RIGHT anti JOIN](#right-anti-join)
3. [FULL anti JOIN](#full-anti-join)
4. [Cross JOIN](#cross-join)

## Overview of JOIN
So example:
We have 2 tables ``` table1 ``` and ``` table2 ```

table1:

|Name   |ID|
|-------|--|
|Maria  |1 |
|John   |2 |
|Georg  |3 |
|Martin |4 |


table2:

|ID| Country|
|--|--------|
|1 | Germany|
|2 |     USA|
|4 | Germany|
|5 |     USA|

We can query both tables in one query by <u>connecting</u> them. And in order to connect the tables, we need a <u><b>key</b></u>. A column <u>that exists on both the left and the right side</u> and from the example. They key column would be ```id```. Now with the use of connecting both columns. We can query and create a query that reference both tables.

> For the case of the example. You are able to return the following:

|ID|Name   | Country|
|--|-------|--------|
|1 |Maria  | Germany|
|2 |John   |     USA|
|4 |Martin | Germany|

> The 3rd row ``` 3, Georg, Germany ``` was not in the JOIN query as there was no row with the ID ``` 3 ``` in the RIGHT table.

## Why the use of JOINs?
1. Recombine Data
- Some databases. Most data are split into multiple tables. We use JOIN to help connect them all together.

2. Data Enrichment: Getting Extra Data
- We can get extra information from another table for the main table.

3. Check for Existence (Filtering)
- We can check if a the rows are present in the other table.
- Example for use case would be customers and orders (There may be customers but we don't know if they have ordered or not.)

## JOIN TYPES

Visual Representation of the JOIN types:

<img src="https://github.com/user-attachments/assets/f6e8e981-164f-4104-b284-2fd28db50f9e" width="1000" />

When we join tables there are three possibilities.

- When overlapped. We have the matching data between both tables. So <b><u>both</u></b> of the data is available on the left and the right side of the table.

- When only left is highlighted. We have all the data.

- If there only the left circle but not the part where the right is overlapping is highlighted. It would be <b><u>unmatched</u></b>

This builds many scenarios for matching. These are the following scenarios:

<img src="https://github.com/user-attachments/assets/6fb7ad53-42b7-4483-8d6f-639b94b77ce5" width="1100" />

- NO JOIN: Returns Data from Tables without combining them.
- This isn't a join type.

Syntax of NO JOIN
```
SELECT *
FROM customers;

SELECT *
FROM orders;
```
> Simply just have 2 separate queries.

## Inner Join
- Returns <u>only matching</u> rows from <u>both</u> tables.

>[!IMPORTANT]
>To Reduce the burnout from the tutorial hell. I tackled this part by reading the documentation. The documentation are from [w3schools](https://www.w3schools.com/)
The INNER JOIN keyword select records that have matching values in <b><u>BOTH</u><b> tables.

Example of products Table:
|ProductID|ProductName  |CategoryID|Price|
|---------|-------------|----------|-----|
|1        |Chais        |1         |18   |
|2        |Chang        |1         |19   |
|3        |Aniseed Syrup|2         |10   |

And Categories Table:
|CategoryID|CategoryName|Description|
|---------|-------------|-----------|
|1        |Chais        |1          |
|2        |Chang        |1          |
|3        |Aniseed Syrup|2          |

We can use the ```INNER JOIN``` to join Products and Categories:

```
SELECT ProductID, ProductName, CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```
> This will provide ```ProductID``` and ```ProductName``` from the <u>Products table</u>, followed by the ```CategoryName``` from the Categories table

## Syntax for INNER JOIN
``` 
SELECT column_name(s)
FROM table1
INNER JOIN table2
ON table1.column_name = table2.column_name;
```

>[!IMPORTANT]
> Column Ambiguity: Add the table name before the column to avoid confusion in joins with same-named columns.

example:
```
SELECT 
	customers.id,
	first_name,
	id,
	sales
FROM customers
INNER JOIN orders
ON id = customer_id
```
> this case. There are two columns named 'id' one from the customers table and one from the orders table. It is important to add a table name to at least one so as to avoid column ambiguity errors.


### [return to top](#basic-joins)
----------------------------------------------------------------------

## Left Join
- Returns <u>ALL ROWS</u> from <b>Left</b> and <u>only matching</u> from <b>right</b>

The ``` LEFT JOIN ``` returns all records from the left table, and the matching records from the right table. The results is 0 records from the right side if there is no match.

## Syntax for LEFT JOIN
```
SELECT column_name(s)
FROM table1
LEFT JOIN table2
ON table1.column_name = table2.column_name;
```

## RIGHT JOIN
- Returns <u>ALL</u> rows from <b>right</b> and <u>only matching</u> from <b>left</b>

## FULL JOIN
- Returns <u>ALL</u> Rows from <b>both</b> tables.

The results for ``` LEFT JOIN ```, ``` RIGHT JOIN ```, and ``` FULL JOIN ```.

<img src="https://github.com/user-attachments/assets/b3fefbf7-6c7b-4b48-a32b-0f67cb5c0ead" width="700" />


### [return to top](#basic-joins)
----------------------------------------------------------------------
## LEFT ANTI JOIN
- Returns Rows form <u>Left</u> that has <b><u>NO MATCH</u></b> in <u>right</u>.

## Syntax for LEFT ANTI JOIN
```
SELECT *
FROM table1
LEFT JOIN table2
ON table1.key = table2.key
WHERE table2.key IS NULL
```

## RIGHT ANTI JOIN
- Returns Rows from <u>right</u> that has <b><u>NO MATCH</u></b> in <u>left</u>.
## Syntax for RIGHT ANTI JOIN
```
SELECT *
FROM table1
RIGHT JOIN table2
ON table1.key = table2.key
WHERE table1.key IS NULL
```

## FULL ANTI JOIN
-Returns <u>ONLY ROWS</u> that <u>DONT MATCH</u> in either tables.

## Syntax for FULL ANTI JOIN
```
SELECT *
FROM table1
FULL JOIN table2
ON table1.key = table2.key
WHERE
table1.key IS NULL
OR
table2.key IS NULL
```

## CROSS JOIN
- Combines <u>Every Row</u> from <b>Left</b> with <u>Every Row</u> from <b>Right</b>
- ALL Possible Combinations <b><u>Cartesian Join</u></b>

## Syntax for CROSS JOIN
```
SELECT *
FROM table1
CROSS JOIN B
```
> No condition is needed


The results for ``` ANTI LEFT JOIN ```, ``` ANTI RIGHT JOIN ```, ``` ANTI FULL JOIN```, and ```CROSS JOIN```.

<img src="https://github.com/user-attachments/assets/f7439f9d-1a1a-41f8-9012-ba6b8e4c84de" width="500" />

### [return to top](#basic-joins)
----------------------------------------------------------------------
## Multi-table queries and Conclusion
- There will be many scenarios which require to think on how to join the tables especially on cases in which there may require to join 3 or more tables.
- It is just a matter on practice on how to join.


### [return to top](#basic-joins)
----------------------------------------------------------------------