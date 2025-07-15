## This page is for #4 Data manipulation (DML)

# STATEMENTS
1. [INSERT](#insert)
2. [UPDATE](#update)
3. [DELETE](#delete)

## Overview of Data Manipulation Languages (DML)
- Basically DMLs is a set of statements that help us add, change, or delete data into the table

## INSERT
- We can use the INSERT Statement to add new rows into the tables.
- INSERT isn't exclusive to empty tables. We can still INSERT into already existing tables.
- The rows will be appended/added into the table

## There are two ways to insert data
### Manual Entry
> We simply just use SQL to help us manually add the data.

### [Externally](#insert-data-externally)

## INSERT Syntax
```
INSERT INTO table_name (column1, column2, column3, ...)
VALUES(value1, value2, value3, ...);
```
>[!NOTE]
>if no columns ``` (column1, column2, column3, ...) ``` are specified, SQL expects values for <b>ALL</b> columns

#
>[!IMPORTANT]
> Columns and values must be in the same order so the the first order in the value is the first value of the column order.

> Make sure the datatypes, column count & Constraints are matched. Meaning the if trying to input VAR in a column that only accepts INT, will result in an error.

>[!NOTE]
> Columns not included in INSERT becomes NULL (unless a default or constraint exists).

>[!TIP]
> You can add multiple inserts in the query.

```
INSERT INTO table_name (column1, column2, column3, ...)
VALUES
(value1, value2, value3, ...),
(value1, value2, value3, ...),
(value1, value2, value3, ...),
(value1, value2, value3, ...);

```

Adding data using INSERT
```
INSERT INTO customers (id, first_name, country, score)
VALUES
	(6, 'Anna', 'USA', NULL),
	(7, 'Sam', NULL, 100);
```



### [return to top](#statements)
------------------------------------------------------------------------------------
### Insert data externally
We can insert data from another table.
There will be a source data with the already provided data and there will be a target table where the data will be inserted into

We can do so by doing the following steps:
1. Write an SQL query SELECT, FROM, WHERE, etc in order to select the data from the source table in which the results or answer will be return.
2. We can use the results and create an insert command to insert into the target table.

TASK: copy data from 'customers' table into 'persons'

```
--- insert data from 'customers' into 'persons' ---
--- 1st step. check columns in customers and persons table ---
SELECT * FROM customers;
SELECT * FROM persons;

/* Difference between the two is that persons table do not have a 'country' and 'score' column.
customers table does not have a phone column. so we need to make sure that when inserting, the definitions must match

We can simply replicate by creatinga new query to help us match the persons table, while creating static values */

INSERT INTO persons (id, person_name, birth_date, phone)
SELECT
id,
first_name,
NULL, 
'Unknown'
FROM customers;

--- Note: the column names are mismatched with the target table's column names, it does not matter as long as the datatype is the same---
```

Output:

<img src="https://github.com/user-attachments/assets/841b627b-d710-42ab-b835-f113e52855e2" width="350" />


### [return to top](#statements)
------------------------------------------------------------------------------------

## Update
We can use the UPDATE Statement to change the content of the already existing content.

## Syntax for for UPDATE statement
```
UPDATE table_name
	set column1 = value1,
		column2 = value2
	WHERE <condition>;
```
>[!IMPORTANT]
> WHERE CLAUSE IS IMPORTANT. IF THERE IS NO WHERE CLAUSE, THE WHOLE TABLE WILL BE AFFECTED.

## TASK for UPDATE STATEMENT
Task 1: Change the score of customer with ID 6 to 0

```
--- Change the score of customer with ID 6 to 0 ---
UPDATE customers
	set score = 0
	WHERE id = 6;
```
> This will make is so that the score will be change to 0. ONLY FOR ID = 6

Task 2: Change the score of customer with ID 10 to 0 and update the country to 'UK'
```
--- Change the score of customer 10 to 0 and update the country to UK ---
UPDATE customers
	set score = 0,
		country = 'UK'
	WHERE id = 10;

SELECT * FROM customers;
```
> This will change the values of the row of ID 10, which was [10, Sahra, NULL, NULL] into [10, Sahra, UK, 0]

Task 3: Update all customers with a NULL score by setting their score to 0
```
/* Update all customers with a NULL score by setting their score to 0 */
UPDATE customers
	set score = 0
	WHERE score IS NULL;

SELECT * FROM customers;
```
> This makes it so that the every row with a score of NULL will be selected, and the value with NULL will be changed to 0.

### [return to top](#statements)
------------------------------------------------------------------------------------
## Delete
We can remove rows in the table with the DELETE Statement

## Syntax for DELETE STATEMENT
```
DELETE FROM table_name
WHERE <condition>
```
>[!IMPORTANT]
>WHERE CLAUSE IS IMPORTANT AGAIN. ALWAYS USE WHERE TO AVOID DELETING ALL ROWS UNINTENTIONALLY.

## TASKS for DELETE STATEMENT
Task: Delete all customers with an ID greater than 5.
```
/* Delete all customers with an ID greater than 5 */
DELETE FROM customers
WHERE ID > 5;

SELECT * FROM customers;
```
> This deletes all rows with IDs greater than 5

>[!TIP]
> Check with SELECT before running DELETE to avoid deleting the wrong data.

Task: Delete all data from the persons table
```
/* Delete all data from the persons table */
TRUNCATE TABLE persons;

SELECT * FROM persons;
```
> There is no need for a where clause so the following command works

## TRUNCATE STATEMENT
TRUNCATE and DELETE STATEMENTS are similar, however one retains the primary key ID, especially those that auto-increment.

in the task, you can choose to run ``` DELETE FROM persons; ```

but good practice is to truncate if the unique id data would also be removed.

### [return to top](#statements)
------------------------------------------------------------------------------------


