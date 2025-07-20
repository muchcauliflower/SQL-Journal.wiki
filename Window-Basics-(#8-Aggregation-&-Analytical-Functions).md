This page is for Window Basics (#8 Aggregation & Analytical Functions).

[Return to main](https://github.com/muchcauliflower/SQL-Journal/wiki/Window-Basics-(%238-Aggregation-&-Analytical-Functions))

## Overview of Window Functions
Window functions are similar to ``` GROUP BY ``` which both are used to <u>perform calculations across rows.</u>

Difference between Window Functions and ``` GROUP BY ```:

## Purpose

|Feature |Description|
|--------|-----------|
|GROUP BY|Aggregates data across groups of rows, returning <u><b>one row per group.</b></u>|
|Window Functions|Perform calculations across a set of rows <u>related to the current row</u>, but <b><u>retain the original lows</u></b>|

## Result Set
- ``` GROUP BY ``` reduces the number of rows.
- <u>Window Function</u> do <b>not reduce</b> the number of rows. They add an additional column with the aggregated value.

Taken from table Sales.Orders:

<img src="https://github.com/user-attachments/assets/1c2fb061-c021-43c3-985c-57756431fdd8" width="1100" />


Using ``` GROUP BY ```:

<img src="https://github.com/user-attachments/assets/491c0446-4e10-43bf-8b7e-d313b8b3cfe0" width="300" />

> A <u>group result has returned</u>.

> The following rows that have the same ProductID have been grouped together.

<u>In the event that there may be other columns that are present, <b>aggregation is still required</b></u>

eg. Adding ``` OrderID ```, ``` OrderDate ```

```
SELECT
	OrderID,
	OrderDate,
	ProductID,
	SUM(SALES) totalSales
FROM Sales.Orders
GROUP BY ProductID;
```

> This will return an error.

> ``` Column 'Sales.Orders.OrderID' is invalid in the select list because it is not contained in either an aggregate function or the GROUP BY clause. ```

- Adding ``` OrderID ``` and ``` OrderDate ``` in the ``` GROUP BY ``` clause will return a result, <b>however will return a segregated SUM as there are other columns to consider.</b>

<img src="https://github.com/user-attachments/assets/5befe3e8-934f-464b-a7b1-64139e7a6331" width="320" />

## Applying Window Functions
With the use of <u><b>Window Functions</b></u>. <b>All original rows are preserved</b>, with <u>all aggregated columns added.</u>

## Window Function Syntax

The Basic Syntax of window functions:

```
<window_function>() OVER (
    [PARTITION BY partition_expression]
    [ORDER BY order_expression]
    [ROWS | RANGE frame_specification]
)
```

For the case of the example. we can use the Window Function(```SUM() OVER() ```)
```
SELECT
	OrderID,
	OrderDate,
	ProductID,
	SUM(sales) OVER(PARTITION BY ProductID) AS totalSales
FROM Sales.Orders;
```

Output:

<img src="https://github.com/user-attachments/assets/e22c6c9c-f739-4385-8579-717e7ed50b12" width="375" />

> The Window Functions retains ``` SUM(sales) ``` per ``` ProductID ``` because of the ``` PARTITION BY ```.

> Simply, ``` PARTITION BY ProductID ``` keeps the focus only on the column so the SUM is able to work

> In short: ``` PARTITION BY ``` <b>isolates the aggregation to ProductID, without touching other columns.</b>

## </> Window Syntax

Visual Representation of the Window Function Syntax:

<img src="https://github.com/user-attachments/assets/4ee36f6b-94bb-44ba-a65f-8b3fa0e77ebf" width="900" />

```
<window_function>() OVER (
    [PARTITION BY partition_expression]
    [ORDER BY order_expression]
    [ROWS | RANGE frame_specification]
)
```

Example:

``` AVG(Sales) OVER ( PARTITION BY Category ORDER BY OrderDate ROWS UNBOUNDED PRECEDING ) ```

# Window Function and Expression

<u>Window Function</u>:

- The ```<window_function>()``` from the example would be ``` AVG(Sales) ```

<b><Window Functions</b> here are the calculations used/performed on or within the window.

There are many <b>Window Functions</b>. They are classified into <u>three categories:</u>

1. [Aggregate Functions](https://github.com/muchcauliflower/SQL-Journal/wiki/Aggregate-Functions-(Window-Basics))
2. [Rank Functions](https://github.com/muchcauliflower/SQL-Journal/wiki/Rank-Functions-(Window-Basics))
3. [Value Functions](https://github.com/muchcauliflower/SQL-Journal/wiki/Value-Offset-Functions-(Window-Basics))

>[!NOTE]
>They have their own separate pages due to the many functions they have.

<u>Function Expression</u>:

- In ``` AVG(Sales) ```, ``` Sales ``` would be the <b>Function Expression</b>.

<b>Function Expressions</b> are arguments you pass to a function.

here are the following Window Expression you can pass in the function:

<img src="https://github.com/user-attachments/assets/344a54a6-5a8e-4ad2-a449-7c2f4f08bf27" width="900" />

<u>Data types allowed in each function:</u>

Here is the different data types accepted for each function:

<img src="https://github.com/user-attachments/assets/52f97164-3bfd-44a1-950a-dba197d2d014" width="900" />

[Return to top (Window Function and Expression)](#window-function-and-expression)
--------------------------------------------------------------------------------

>[!NOTE]
>Last <u>Value Function</u> is <b>LAST_VALUE()</b>

## Over Clause
<u>Over clause</u>

- After the [Window Function](#window-function-and-expression) (``` AVG(Sales) ```, <b>an</b> ``` OVER() ``` <b>clause is next</b>.

The ``` OVER ``` clause <b>tells SQL that the function used a window function</b>


## Partition By

- The ``` PARTITION BY ``` is the first used inside the ``` OVER() ``` clause

<b>PARTITION BY</b> divides the result set into <u>partitions (Windows)</u>

- <b>PARTITION BY</b> divides the rows into groups, based on the column/s

Visual Representation:

<img src="https://github.com/user-attachments/assets/4d64b548-c6d1-4178-85be-4a92874c84c2" width="900" />

>[!IMPORTANT]
> Understanding the the PARTITION BY calculation in this representation makes understanding partition easier.

Examples of how calculation works with PARTITION BY:

<b>Without</b> PARTITION BY:

```
SUM(Sales) OVER ()
```

> This calculates total sales <b>across all rows <u>Entire Result Set</u></b>.

PARTITION BY <b>Single Column</b>:

```
SUM(Sales) OVER (PARTITION BY Product)
```

> This calculates total sales <u>for each product</u>.

PARTITION BY <b>Combined-Columns</b>:

```
SUM(Sales) OVER (PARTITION BY Product, OrderStatus)
```

> This calculates total sales for each combination of Product and order Status.

## PARTITION Clause on Window Syntax
<b>The</b> ``` PARTITION ``` <b>clause is OPTIONAL. If you don't specify the partition clause, the window function treats all rows as a single partition.</b>

Current visual representation of the window function so far with ``` PARTITION ``` Clause:

<img src="https://github.com/user-attachments/assets/27c49403-1a69-4227-8569-4b8482682311" width="900" />


[Return to top (Window Function and Expression)](#window-function-and-expression)
--------------------------------------------------------------------------------

## Order By

- The ``` ORDER BY ``` clause is defined within the ``` OVER() ``` clause.
<b>ORDER BY</b> sorts the data within a window in either <u>Ascending</u> ```ASC``` or <u>Descending</u> ```DESC```

## ORDER BY Clause on Window Syntax

- For <b>Aggregate Functions</b> (``` SUM() ```, ``` AVG() ```, ``` MIN() ```, ``` MAX() ```, ``` COUNT() ```). The <b>ORDER BY</b> is <b><u>OPTIONAL</u></b>. Window functions <u>can compute over the entire partition without order.</u>

- However, for <b>Ranking Functions</b> (``` ROW_NUMBER() ```, ``` RANK() ```, ``` DENSE_RANK() ```, ``` CUME_DIST() ```, ``` PERCENT_RANK ```, ``` NTILE() ```) and <b>Value Functions</b> (``` LEAD() ```, ``` LAG() ```, ``` FIRST_VALUE() ```, ``` LAST_VALUE() ```) is <b><u>REQUIRED</u></b>. <b>Ranking Functions</b> is meaningless without a defined order and is dependent on cases for <b>Value Functions</b>.

Current visual representation of the window function so far with ``` ORDER ``` clause:

<img src="https://github.com/user-attachments/assets/aeaf5f48-24cb-470d-9204-26bdb24c0935" width="900" />


[Return to top (Window Function and Expression)](#window-function-and-expression)
--------------------------------------------------------------------------------

## Frame Clase

- the example code. The last remaining parts ``` ROWS UNBOUNDED PRECEDING ``` is a <u>window frame</u> or Frame Clause

A <b>Window Frame</b> defines a subset of rows within each window that is relevant for the calculation.

In my own words:
- The <b>frame clause</b> is like zooming into a subset of a window from a ``` PARTITION BY ```.
- Simply. We want to work on a <b>specific range</b> of rows within a window, not the <b>entire window</b>

> A partition within a partition.. Partitionception

## Frame Clause Syntax

Here is the visual representation of a frame clause:

The frame clause consists of the following:

- ```Frame Types```: ROW or RANGE
- ``` Frame Boundary (Lower value) ```: Current ROW, N PRECEDING, or UNBOUNDED PRECEDING
- ``` Frame Boundary (Higher Value) ```: CURRENT ROW, N FOLLOWING, or UNBOUNDED FOLLOWING

When a using a frame clause:
- Frame clauses can only be used together with ``` ORDER BY ``` clause.
- ``` LOWER VALUE ``` must be <B>BEFORE</b> the ``` HIGHER VALUE ```.

<img src="https://github.com/user-attachments/assets/e06bf3c1-567a-460b-a7ab-906a55204ba1" width="900" />

Example
```
SELECT
	OrderID,
	OrderDate,
	OrderStatus,
	Sales,
	SUM(Sales) OVER (PARTITION BY OrderStatus ORDER BY OrderDate
	ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING) TotalSales
FROM Sales.Orders
```

## Visual Process of ``` FRAME ``` clause:

``` BETWEEN CURRENT ROW AND 2 FOLLOWING ```

<img src='https://github.com/user-attachments/assets/39125104-7920-4427-a457-b3f60c2f7251' width = 500>


Explanation:

- When using a ``` FRAME ``` clause. SQL will select a <b>frame</b> within the window (In the ``` PARTITION BY ```). Simply a frame within a frame.
- In this case the frame clause mentions ``` CURRENT ROW AND 2 FOLLOWING ```, that means when it is selecting that current row, it will <u>highlight</u> the 2 following rows as well and will calculate the <u>highlighted row</u>.

> The calculated sum of 20, 10, and 30 is 70

<img src='https://github.com/user-attachments/assets/2683dc05-d1d7-41fc-b32b-9ea486467957' width = 500>


- It then selects the following row in which the highlight moves as well since it queries the <u>2 following</u>.

> The calculated sum of 10, 30, and 5 is 45

<img src='https://github.com/user-attachments/assets/7d5e5f4b-df54-461a-aaf5-8ac17a7b83f0' width = 500>

> The calculated sum of 30, 5, and 70 is 105

<img src='https://github.com/user-attachments/assets/6ef39552-59f1-47b2-92bf-95bc03dad4fe' width = 500>

- When the selected row gets out of range, it simply returns nothing. It will not restart and return to the 1st row.

> The calculated sum of 5 and and 70 is 75

<img src='https://github.com/user-attachments/assets/be489575-bd46-4c7c-b6d6-b66b4225f644' width = 500>

- Same case for the previous highlight.

> The calculated sum is only 70 as the following 2 rows are out of range and therefore, will return nothing to sum with.

----------------------------------------------------------------------------------------------------

``` BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING ```

<img src ='https://github.com/user-attachments/assets/6f2e077b-4de1-45c9-aa23-2b63424f3306' width = 500>

``` UNBOUNDED FOLLOWING ``` means the highlight stays at the last row. it will not move the highlight. So every time the current row goes to the next row, the highlight becomes smaller.

The values of the result table are as follows:

|MONTH|SALES|RESULT                           |
|-----|-----|---------------------------------|
|Jan  |20   |```20+10+30+5+70``` = ``` 135 ```|
|Feb  |10   |```10+30+5+70``` = ``` 115 ```   |
|Mar  |30   |```30+5+70``` = ``` 105 ```      |
|Apr  |5    |```5+70``` = ``` 75 ```          |
|Jun  |70   |                       ``` 70 ```|


----------------------------------------------------------------------------------------------------

``` BETWEEN 1 PRECEDING AND CURRENT ROW ```

<img src = 'https://github.com/user-attachments/assets/27835804-0801-4ab1-af13-38368f4e80d7' width = 500>


``` PRECEDING ``` means a row before the current row.

The values of the result table are as follows:

|MONTH|SALES|RESULT                           |
|-----|-----|---------------------------------|
|Jan  |20   |```20```                         |
|Feb  |10   |```10+20``` = ``` 30 ```         |
|Mar  |30   |```30+10``` = ``` 40 ```         |
|Apr  |5    |```5+30``` = ``` 35 ```          |
|Jun  |70   |```70+5``` = ``` 75 ```          |



----------------------------------------------------------------------------------------------------

``` BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW ```

<img src = 'https://github.com/user-attachments/assets/ab56abd9-725c-4239-93df-797a1ae08596' width = 500>

``` UNBOUNDED PROCEEDING ``` means the highlight stays at the beginning of the frame. The <b>starting range does not change</b>

The values of the result table are as follows:

|MONTH|SALES|RESULT                           |
|-----|-----|---------------------------------|
|Jan  |20   |```20```                         |
|Feb  |10   |```20+10``` = ``` 30 ```         |
|Mar  |30   |```20+10+30``` = ``` 60 ```      |
|Apr  |5    |```20+10+30+5``` = ``` 65 ```    |
|Jun  |70   |```20+10+30+5+70``` = ``` 135 ```|

----------------------------------------------------------------------------------------------------

``` BETWEEN 1 PRECEDING AND 1 FOLLOWING ```

<img src = 'https://github.com/user-attachments/assets/8a7ac21a-ba08-46dd-a6ec-05f9c9d57499' width = 500>

- Selects or highlights the 1 row(s) before the current row until 1 row(s) after the current row.

The values of the result table are as follows:

|MONTH|SALES|RESULT                           |
|-----|-----|---------------------------------|
|Jan  |20   |```20+10```                      |
|Feb  |10   |```20+10+30``` = ``` 60 ```      |
|Mar  |30   |```10+30+5``` = ``` 45 ```       |
|Apr  |5    |```30+5+70``` = ``` 105 ```      |
|Jun  |70   |```5+70``` = ``` 75 ```          |

----------------------------------------------------------------------------------------------------

``` BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING ```

<img src = 'https://github.com/user-attachments/assets/c8a8c1fd-08aa-4609-8337-be1647b13108' width = 500>

This simply selects the beginning until the end of the window. As if there was no ``` Frame ``` clause.

----------------------------------------------------------------------------------------------------

## Window Function Rules

There are 4 rules or constraints when using the ``` WINDOW ``` clause.

1. Window functions can be used <b>ONLY</b> in <u>SELECT</u> and <u>ORDER BY</u> clauses.

2. <u>Nesting</u> Window Functions is not allowed.

3. SQL ``` EXECUTE ``` ``` WINDOW ``` Functions after WHERE clause.

4. Window Function can be used together with ``` GROUP BY ``` in the same query. <b>ONLY IF</b> the same <b>columns</b> are used.

<img src="https://github.com/user-attachments/assets/ca32c7b9-53b7-4cbb-b33b-d41a279310d9" width="900" />

[Return to top](#overview-of-window-functions)
--------------------------------------------------------------------------------

## Summary

- <b>Window Functions</b> perform calculations across a set of table rows related to the current row, <b>without collapsing</b> the result set (unlike ``` GROUP BY ```)

<u>Windows vs GROUP BY</u>
- <b>Window Functions</b> are more powerful and flexible
- ``` GROUP BY ``` reduces the rows as Windows preserve them

<u>Preserving rows</u>
- Preserving Rows <b>keep detailed row-level data</b> while adding calculated metrics (like running totals, ranks, or comparisons).
- Through preserving, we <b>avoid losing context<b> as <b>both original data and computed result are shown side by side</b>.
- We are also able to <b>query complex analytics</b> (e.g "Top 3 per category", "value vs average", etc.) <b>without subqueries or joins</b>.

<u>Window Function Structure</u>
The structure are as followes

```
f(n) <Window Function> OVER (Window Definition)
```

Window Definition includes:
- ``` PARTITION BY ```: Divides data
- ``` ORDER BY ```: Sort data
- ``` FRAME ``` clause: Define the subset of rows (optional)

<u>Types of Window Functions</u>

<b>Aggregate</b>:

- ``` SUM() ```
- ``` AVG() ```
- ``` MIN() ```
- ``` MAX() ```
- ``` COUNT() ```

<b>Rank</b>:
- ``` RANK() ```
- ``` DENSE_RANK() ```
- ``` ROW_NUMBER() ```
- ``` NTILE() ```

<b>Value</b>:
- ``` LEAD() ```
- ``` LAG() ```
- ``` FIRST_VALUE() ```
- ``` LAST_VALUE() ```
- ``` NTH_VALUE() ```

<u>Rules</u>:

1. Can be used <b>ONLY</b> in ``` SELECT ``` and ``` ORDER BY ``` clauses.
2. <b>Nesting</b> window functions is <b>not allowed</b>.
3. Executed <b>after</b> ``` WHERE ``` clause (in logical query processing)
4. Can be combined with ``` GROUP BY ``` <b>ONLY IF same columns are used</b>.

[Return to top](#overview-of-window-functions)
--------------------------------------------------------------------------------
