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
