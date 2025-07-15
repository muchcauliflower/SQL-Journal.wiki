This page will tackle on JOIN.

On the roadmap, JOINS are separated into 2 types basic and advanced joins

>[!IMPORTANT]
>To Reduce the burnout from the tutorial hell. I am planning to tackle these notes by reading the documentation. Most documentation are from [w3schools](https://www.w3schools.com/)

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

## Inner Join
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

### [return to top](#basic-joins)
----------------------------------------------------------------------

## Left Join
The ``` LEFT JOIN ``` returns all records from the left table, and the matching records from the right table. The results is 0 records from the right side if there is no match.

## Syntax for LEFT JOIN
```
SELECT column_name(s)
FROM table1
LEFT JOIN table2
ON table1.column_name = table2.column_name;
```
Example Database
|CustomerID|CustomerName|ContactName|Address|City|PostalCode|Country|
|----------|------------|-----------|-------|----|----------|-------|




