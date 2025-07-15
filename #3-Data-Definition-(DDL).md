# This Page is for Chapter #3 Data Definition (DDL)

# STATEMENTS
There are 3 Statements in this chapter:

1. [CREATE](#create)
2. [ALTER](#alter)
3. [DROP](#drop)

## Overview of Data Definition Language (DDL)
- We can use DDLs to define the structure of out data.

## Create
``` Create ``` state creates a new table in the database base.

## Syntax for CREATE Statement
```
CREATE TABLE table_name (
    column1 datatype NOT NULL,
    column2 datatype,
    column3 datatype,
   ....
); 
```
>[!NOTE]
> There are definitions when creating the table.

> ``` column1 ``` is the <u>column name</u>.

> ``` datatype ``` is the <u>datatype</u> (eg. VARCHAR, CHAR, INT, etc).

> and lastly ``` NOT NULL ``` is a <u>constraint</u>. NOT NULL would mean that the the when there is a field. The id <u>must not be NULL or empty.</u>

## TASK for CREATE statement
Task: Create a new table called persons with columns: id, person_name, birth_date, and phone

```
CREATE TABLE persons(
id INT NOT NULL,
person_name VARCHAR(50) NOT NULL,
birth_date DATE,
phone VARCHAR(15) NOT NULL,
CONSTRAINT pk_persons PRIMARY KEY (id)
);
```
>[!IMPORTANT]
>It is good practice to have constraints. Practices for me back then was to only have the constraint for the ID. But now it would make sense that the name would have a constraint as well since of course we wouldn't want any fields with no names.

> Depending on the circumstance. Some columns will require a constraint. For this example, the phone column has a constraint. It indicates maybe the phone number is mandatory to be collected.

## SQL Constraints
``` CONSTRAINT pk_persons PRIMARY KEY(id) ```

## What does it mean?
## CONSTRAINT
A constraint is a <u>rule</u> enforced on data in a table. It <b>helps maintain the accuracy and integrity of the data.</b>

## PRIMARY KEY CONSTRAINT
The ```PRIMARY KEY``` constraint ensures that:
1. The column cannot contain ```NULL``` values.
2. The values in the column must be unique so meaning no 2 fields must contain the same primary key.

> So PRIMARY KEY (id) means that the id column uniquely identifies each row in the persons table.

## Other things to consider
- You cannot create another table with the same name. An error will pop up

<img src="https://github.com/user-attachments/assets/69667362-ac43-4bbf-b3a5-996e9f304eeb" width="450" />



- In the event you lost the script with the CREATE query. you can simply right-click on the table,

Script Table as > CREATE To > New Query Editor Window

<img src="https://github.com/user-attachments/assets/2217fa58-d60e-4a0a-b5c1-9b4a3d548bab" width="800" />

A new query editor will pop up.

<img src="https://github.com/user-attachments/assets/7b0ada75-07fc-45f5-acb6-7d90d3034037" width="800" />

### [Back to top](#statements)
------------------------------------------------------------------------------------
## ALTER
- Besides being able to CREATE, we can ALTER. We can change the structure, edit the definition of the table.
- Alter tells SQL that we want to edit the definitions in the table.
- eg, changing the datatype, adding columns. etc

## TASK for ALTER
Task 1: Add a new column called email o the persons table

```
ALTER TABLE persons
ADD email varchar(50) NOT NULL;
```
> This adds a new column called 'email'

>[!NOTE]
> The new columns are appended at the end of the table by default
> If we want the column at an earlier order. we would need to delete and create from scratch which is bad when data are present.

Task 2: Remove the column phone from the persons table
```
ALTER TABLE persons
DROP COLUMN phone;
```
> This will remove the column 'phone'

>[!IMPORTANT
> Deleting a column will delete every data that was in that column.

### [Back to top](#statements)
------------------------------------------------------------------------------------
## DROP
- We use this to delete or drop the entire table from the database.

## TASK for DROP
Task: Delete the table persons from the database
```
DROP TABLE persons;
```
### [Back to top](#statements)
------------------------------------------------------------------------------------



