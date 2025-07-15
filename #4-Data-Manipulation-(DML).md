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
- Manual Entry (values)
> We simply just use SQL to help us manually add the data.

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




