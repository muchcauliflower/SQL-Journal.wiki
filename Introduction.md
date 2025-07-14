This is the First part of the road map which is the Introduction
>[!NOTE]
> Again. The way i plan to tackle the tutorials would be following the transcript and then make my own notes

#### Topics covered in this section:
- [What is SQL?](#what-is-sql)
- [What is a Database and Types](#what-is-a-database-and-types)
- [SQL Commands](#sql-commands)
- [Why learn SQL?](#why-learn-sql)
- [SQL Components](#sql-components)
- [SQL Coding Style](#sql-coding-style)
- [Setup Your Environment](#setup-your-environment)

---

## What is SQL?

Everything around us is Data, from out names, our numbers, etc
Where do we store our data?
- On everyday uses we store them on our excel, text files, spreadsheets and whatnot.

## How about companies?
- They need something bigger places. hence the need for databases.

#### What is a database?
- Basically a container for storing data.
- But instead of dumping files in the folders, the database organizes the data so it is easy to manage.
- So simply the first point

#### Why the need for databases?
- Especially for bigger data, it will take a long time to find data. We can use databases to find a specific data without the need to manually find data.
- We simply "talk" to the database and ask a question and the database will return an answer?

#### How do we "talk" to the database?
- Of course, with the use of SQL

#### So What is SQL?
- SQL Stands of <u><b>Structured Query Language</b></u>.

#### Why the use of SQL?
- SQL is able to handle large and big data. Simple spreadsheet and excel files can only handle data to an extent.
- Storing data in a database is much more secure compared to spreadsheets

---

### DBMS and SQL Server

### What are DBMS and SQL servers?
- During Database Transactions, there will be many processes fetching data from the database, from people and apps in general that relies on displaying data. Since a database is just storage, hence the need for a Database Management System.

#### DBMS
- A Database Management System (DBMS) is a software that can handle all the requests from external sources. It also handles the security from what is allowed in the database.

#### SQL Server
- This is the hardware aspect, since our own laptops or personal computers are not able to handle to store all the data. There is the need for an external hardware which is strong enough, spacious enough, and also stays on for 24 hours!
- The company can choose to have a server locally on their own offices, or they can choose to have cloud services (eg, AWS)

### Summary
#### Database
- Stores the data
#### SQL
- Structure Query Language, the programming language that helps the user speak to the database
#### DBMS
- Database Management System, manages the database
#### Server
- Where the Database lives

## What is a Database and Types
### Database Types
- There are many kinds, they grouped by SQL and NoSQL

### SQL Database:
There is only one: <b><u>Relational Databases</u></b>
- They are like spreadsheets in which they have columns and rows. Relational Databases contain "Tables" in which they related with one another.
- Examples of relational database systems are: <b>Microsoft SQL Server, MySQL, PostgreSQL</b>

### NoSQL Database:
They are:
<b><u>Key-Value Databases</u></b>:
- This database contains pairs of key and value (key-value pairs).
- Basically a very big dictionary in which the an assigned key is paired with another data or a value
- Examples of key-value database systems are: <b>Redis, Amazon DynamoDB</b>

<b><u>Column-Based Databases</u></b>:
- Instead of grouping data by rows, this type of database is grouped into columns.
- A much more advanced database has this type of database is used to handle huge-er amount of data where the main function is to search for data.
- Examples of column-based database systems are: <b>Apache Cassandra, Amazon Redshift</b>

<b><u>Graph Databases</u></b>:
- This database has objects in which they are related to one another. So the main point to this kind is to find ways on how to connect the objects or points.
- Example of a graph database would be <b>Neo4j</b>

<b><u>Document Databases</u></b>:
- The database is stored as entire documents where the structure of the data is not important, but what is important is to fit everything in one page.
- Example of a Document database would be <b>MongoDB</b>

>[!NOTE]
>In the course, the main focus would be <b>Relational Databases</b> only 

### Database Structures
- Many databases are very structured and organized. There is a hierarchy with the server, where the database lives.

Shortened:
#### Server: 
- holds <b>databases</b>
#### Database:
- container of data
- holds <b>schemas</b>
#### Schema:
- logical container
- makes the tables in the database organized
- holds <b>tables</b>
#### Table:
- Similar to spreadsheets, contains rows and columns.
- each column (or field) has a type of data (eg. ID, Name, Birth date)
- each row (record), where the data is stored.

Example:
|ID      |Name   |Score    |Birthdate   |
|:------:|:-----:|:-------:|:----------:|
|1       |Maria  |350      |1988-01-15  |
|2       |John   |900      |2000-02-10  |
|3       |Peter  |  0      |1990-03-20  |

### - The columns of this table would be ID being the first column, Name being the second, so on and so forth
### - An example of a row would be the the one with the ID 1, the whole row consists of the name of Maria, score of 350, and the birthdate of 1988-01-15

>[!NOTE]
>- In most tables there contains and requires something called a <b>Primary Key</b>, it is a unique identifier to assign each row. It is used to compare it with other tables, and so that we can find a data quickly. Each primary key is <u>unique</u>, meaning that there is no copy and no row has the same ID.

#### Values
- A cell in the table is a <b>value</b>. Each value stores a specific <u>data type</u>

#### Data type
It is parameter..? or rule on what kind of data type is stored. Example of data types would be:
- Numeric (INT, DECIMAL)
- Text (CHAR, VARCHAR)
- Date & Time (Date: '2025-10-30', Time: '09:30:00')
---
## SQL Commands
### Types of SQL Commands
Data Definition Language
- CREATE, ALTER, DROP

Data Manipulation Language
- INSERT, UPDATE, DELETE

Data Query Language
- SELECT
---

## Why learn SQL?
### Reason 1: <b>We need to talk to the data</b>
- This is quite explanatory. In order to deal with database, we have to have the appropriate language to interact with them. 
### Reason 2: High Demand
- In most or all tech industries, jobs like software engineers, data analytics, and data engineers will need to deal with databases
### Reason 3: Industry Standard
- Most Industries like PowerBI, Tableau, KAFKA, Spark, Synapse, have a uniformed programming language they use for database management which is SQL.

## SQL Components


## SQL Coding Style

### Setup Your Environment
