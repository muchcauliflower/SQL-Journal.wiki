This page is for SET Operators.

>[!IMPORTANT]
>Besides resources and transcripts from the video. Documentation from [w3schools](https://www.w3schools.com/) are taken as well.

## Overview of Set Operators
Now instead of joining the columns and we prefer to join rows. We can use SET operators.
- This cases is only when we want to join rows, to stack rows of both tables.

There are 4 types of SET Operators:
1. [UNION](#union)
2. [UNION ALL](#union-all)
3. [EXCEPT](#except)
4. [INTERCEPT](#intercept)

Others:
- [Delta Detection](#delta-detection)
- [Data Completeness Check](#data-completeness-check)

[Overall and summary](#overall-and-summary)

For each method there are different rules

<img src="https://github.com/user-attachments/assets/b47459cc-abaa-4570-938c-f3d218d992d6" width="1000" />

## Syntax and Rules
There are certain rules to follow when using SET operators:
1. SQL Clauses
- Set Operator can be used almost in all <u>all clauses</u>
- However, the ``` ORDER BY ``` clause is allowed <u>only once at the end</u> of the query

Visual Representation:

<img src="https://github.com/user-attachments/assets/835e7663-5227-49fa-9a85-badebd8b7694" width="660" />

2. EACH query must have the <u>same</u> number of columns.

## Example of Rule 2:

<img src="https://github.com/user-attachments/assets/95078bca-527b-49e8-b14f-cd0784b27cd7"  width="700" />

> Both <u>customers</u> table and <u>employees</u> table have the same number of columns. SQL was able to UNION the 2 tables.

- When the number of columns is not equal to one another:

<img src="https://github.com/user-attachments/assets/ce3cb48d-69ad-4e64-9326-b5e5ad386f71" width="500" />

> An error would occur.

3. Column data types must be <u>compatible across queries</u>.

When combining data. we need to make sure they are compatible. We can do so by checking the column properties in the columns folder.

<img src="https://github.com/user-attachments/assets/fefe4968-df66-4d18-840b-23f0b6b4a00a" width="300" />

> both the ``` FirstName ``` and ``` LastName ``` column type have the same data type of ``` varchar ```

> Having mismatched datatypes will result to an error

4. The result set takes column names from the first query.
5. Correct Columns:
- Even if all rules are met and SQL shows no errors, the result may be incorrect.
- Incorrect column selection leads to inaccurate results.


## Union
> Sources taken from w3school documentation

The ``` UNION ``` operator is used to combine the result-set of two or more ```select``` statements.

- Every ``` SELECT ``` statement within ``` UNION ``` must have the <u>same number of columns</u>.
- The columns must also have similar <u> data types </u>
- The columns in every ``` SELECT ``` statement must also be in the same order.


## Syntax for UNION
```
SELECT column_name(s) FROM table1
UNION
SELECT column_name(s) FROM table2;
```

## UNION ALL
The difference between UNION and UNION ALL:
- <b>UNION</b> <u>does not</u> accept or select duplicate values. 
- <u>UNION ALL</u> <u>does</u> accept duplicate values.

## Syntax for UNION ALL
```
SELECT column_names(s) FROM table1
UNION ALL
SELECT column_name(s) FROM table2;
```

## UNION AND UNION ALL example:

<img src="https://github.com/user-attachments/assets/ee5b869c-d18b-4b12-95a2-8953ba9c6f17" width="500" />

> The UNION all has <u>duplicate values</u> unlike UNION.

[back to top](#overview-of-set-operators)
--------------------------------------------------------------------

## Except
- The ``` EXCEPT ``` operator allows you to return that rows that exists in the first result but not in the second.
- You can find records in one table that do not have records in another table.

## Syntax for EXCEPT
```
SELECT column_name(s)
FROM table1
EXCEPT
SELECT column_name(s)
FROM table2
```

Example output:

<img src="https://github.com/user-attachments/assets/10e2b8fb-c857-444f-a785-5e204606c26b" width="650" />

> ``` Anna Adams ```, ``` Jossef Goldberg ```, ``` Mark Schwarz ``` Is in the first table but not the in second.

[back to top](#overview-of-set-operators)
--------------------------------------------------------------------

## INTERCEPT
- The ``` INTERCEPT ``` statement will intersect the data sets of the two <u>SELECT statements</u>.
- It will only return the rows that <b>BOTH</b> statements have in common.

Key Characteristics of SQL INTERSECT:
- Returns only the common rows between two result sets.
- Ensures uniqueness by automatically removing duplicate rows.
- Requires that both ``` SELECT ``` statements have the same number of column.
- The data types of corresponding columns in both queries must be compatible.

## Syntax for INTERSECT operator

```
SELECT column1, column2...
FROM table1
INTERSECT
SELECT column1, column2...
FROM table2
WHERE condition
```

TASK example:
Task: Find employees, who are also customers

```
SELECT
	FirstName,
	LastName
FROM Sales.Customers
INTERSECT
SELECT
	FirstName,
	LastName
FROM Sales.Employees
```


<img src="https://github.com/user-attachments/assets/6699eece-e00d-487a-bfd1-96c227f761ef"  width="400" />

> This will print out ``` Kevin, Brown ```, and ``` Mary, NULL ``` AS these rows are present in <b>both</b> tables.

[back to top](#overview-of-set-operators)
--------------------------------------------------------------------

## Combine Information
- This part is on the use cases on JOINs and SET operators

The cases in which JOINS and SET operators are used would be:

- Combining similar information before analyzing the data.
- Database developers divide the data into multiple tables to optimize performance and archive old data.

Example task:
- Orders data are stored in separate tables (Orders and OrdersArchive)
- Combine all orders data into one report without duplicates.

```
SELECT *
FROM sales.Orders

UNION

SELECT *
FROM sales.OrdersArchive;
```

>[!TIP]
>This answer is correct. However, it is the best practice to list needed columns instead of the asterisk ``` * ```

better way:

```
SELECT
OrderID,
ProductID,
CustomerID,
SalesPersonID,
OrderDate,
ShipDate,
OrderStatus,
ShipAddress,
BillAddress,
Quantity,
Sales,
CreationTime
FROM sales.Orders

UNION

SELECT
OrderID,
ProductID,
CustomerID,
SalesPersonID,
OrderDate,
ShipDate,
OrderStatus,
ShipAddress,
BillAddress,
Quantity,
Sales,
CreationTime
FROM sales.OrdersArchive;
```
> The reason for mentioning everything is in the event that maybe the schema may change, maybe there may be newer columns or removed columns. Hence the requirement to manually input the requested column.

> Using the asterisk ``` * ``` will just blindly select the columns from the first to the last.


[back to top](#overview-of-set-operators)
--------------------------------------------------------------------

## Delta Detection
- Usually for Data Engineering, <u>Delta Detection</u> is used to identify the difference or changes (delta) between two batches of data.

Example:
- Data Engineers build data pipelines in order to load daily new data from the source system into the data warehouse or lake. 
- In the pipeline, they are required to make a logic in order to identify what are the new data generated from the source system in order to insert into the data warehouse.
- The ``` EXCEPT ``` statement will be used

Visual Representation by Data with Baraa:

<img src="https://github.com/user-attachments/assets/337f2557-4035-4f84-afb0-1fc9f9d75306" width="650" />

> Delta detection and EXCEPTs are used to make sure no repeating data goes inside the warehouse. for this case, customer_id 1.

## Data Completeness Check
- USE cases for set operators would be for data completeness checks.
- ``` EXCEPT ``` operator can be used to compare tables to detect <u>discrepancies</u;> between databases.

Visual Representation:

<img src="https://github.com/user-attachments/assets/99fa32da-1355-48cd-a2d3-c41c1eb1ef47" width="650" />

> We use EXCEPT to between 2 tables to make sure there are no missing or mismatched rows.
> Simple checking EXCEPT from database A to database B and vice versa and checking the return results. If there are results, there are discrepancies.

## Overall and summary

This is a summary from Data with Baraa

<img src="https://github.com/user-attachments/assets/6fe96f7e-dc78-4781-9592-3fd5a063b772" width="845"/>

[back to top](#overview-of-set-operators)
--------------------------------------------------------------------