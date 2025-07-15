## This page is for #5 Filtering data

## This chapter will be about the different types of operators and how to use them

## Operators
1. [Comparison Operators](#comparison-operators)
2. [Logical Operators](#logical-operators)
3. [Range Operators (BETWEEN)](#range-operators)
4. [Membership Operators (IN and NOT IN)](#membership-operators)
5. [Search Operators (LIKE)](#search-operators)

## Overview:
## Comparison Operators
The first group of operators in SQL would be comparison operators they are:
- = (equal to)
- <> OR =! (not equal to)
- ```> (greater than)```
- ```> (greater than or equal to)```
- < (lesser than)
- <= (lesser than or equal to)

## What are comparison operators
Comparison operators used to compare 2 things
how its place would be

``` Expression ``` ``` Operator ``` ``` Expression ```
which are conditions

example:


```column1 = value``` ```first_name = 'john'```

we can use comparison on functions:

``` FUNCTION = value ``` OR ``` UPPER(first_name) = 'JOHN' ```

More advance:

``` subquery = value ``` | ``` (SELECT AVG(SALES) FROM orders) = 1000 ```

Visual Representation:

<img src="https://github.com/user-attachments/assets/035d9d25-d952-4d22-b6d2-bead2ee0e7d4" width="800" />

### [back to top](#operators)
------------------------------------------------------------------------------------------------------------

## Logical Operators
The second group of operators. They are:
- AND
- OR
- NOT

They are used to combine multiple operators

## SYNTAX for Logical operators
>[!NOTE]
>Applicable with every operator

```
SELECT * FROM customers
WHERE country = 'Germany' and score > 400;
```
> This will only print out Martin as Maria has a score of 350 and does not meet the 400.

## OR Example
```
SELECT * FROM customers
WHERE country = 'Germany' or score > 400;
```
> This will print out the ones that have a score more than 400. Maria did not reach 400 but since it is as or. She has hit the condition on country = 'Germany.'

### [back to top](#operators)
------------------------------------------------------------------------------------------------------------
## Range Operators
There is only one operator which is:
- BETWEEN

we use BETWEEN in order to check if a value falls within a specific range.

## Syntax for BETWEEN
```
SELECT *
FROM customers
WHERE score BETWEEN 100 AND 500;
```
> This will print out Maria And Martin

>[!IMPORTANT]
>The lower boundary ```100``` and upper boundary ```500``` are included in the BETWEEN so the value is TRUE. Hence why Martin's name is printed

The other way we can tackle this query is just using both comparison and logical operators
```
SELECT *
FROM customers
WHERE score >=100 AND score <=500;
```
>It is the same.

### [back to top](#operators)
------------------------------------------------------------------------------------------------------------
## Membership Operators
They are two:
- IN
- NOT IN

Check if a value is in the list or not

## IN AND NOT IN
IN Operator checks if a value exists in a list.

TASK for IN
Task Retrieve all customers from either Germany or USA

```
SELECT *
FROM customers
WHERE country IN ('Germany','USA');
```
> It is same if to have both comparison and logical operators ``` WHERE country = 'Germany' OR country = 'USA' ```

### [back to top](#operators)
------------------------------------------------------------------------------------------------------------
## Search Operators
There is only one:
- LIKE

It is used to search a specific thing in a text.

Firstly. To understand the LIKE operator, we need to define a pattern, we have 2 special characters

> ``` % ``` This accepts anything whether its NULL, or not NULL. it can be lots of data
> ``` _ ``` Exact 1

Visual Presentation:

<img src="https://github.com/user-attachments/assets/19cb6b67-6b89-48c0-8d26-13d15fcee834" width="800" />

TASK for LIKE OPERATOR
Task: Find all customers whose first name starts with 'M'

```
SELECT *
FROM customers
WHERE first_name LIKE 'M%';
```

> Will print out both Maria and Martin

Task: Find all customers whose first name ends with 'n'

```
SELECT *
FROM customers
WHERE first_name LIKE '%n';
```

> Will print out both John and Martin

Task: Find all customers whose first name contains 'r'

```
SELECT *
FROM customers
WHERE first_name LIKE '%r%';
```
> Will print Maria, Georg, Martin, Peter

Task: Find all customers whose first name has 'r' in the third position
```
SELECT *
FROM customers
WHERE first_name LIKE '__r%';
```
> Will print Maria and Martin

### [back to top](#operators)
------------------------------------------------------------------------------------------------------------