## This page is for #5 Filtering data

## This chapter will be about the different types of operators and how to use them

## Operators
1. Comparison Operators
2. Logical Operators
3. BETWEEN
4. IN
5. LIKE

## Overview:
## Comparison Operators
The first group of operators in SQL would be comparison operators they are:
- = (equal to)
- <> OR =! (not equal to)
- > (greater than)
- > (greater than or equal to)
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


## Logical Operators
The second group of operators. They are:
- AND
- OR
- NOT

They are used to combine multiple operators

## Range Operators
There is only one operator which is:
- BETWEEN

we use BETWEEN in order to check if a value falls within a specific range.

## Membership Operator
They are two:
- IN
- NOT IN

Check if a value is in the list or not

## Search Operator
There is only one:
- LIKE

It is used to search a specific thing in a text.