This page is for Aggregate Functions (Window Basics).

## Summary of Window Aggregate Functions

<b>Window Aggregate Functions</b> perform calculations on a set of rows and return a <u>single aggregated</u> value for each row.

Visual Representation:

<img src="https://github.com/user-attachments/assets/e730182a-9b01-4276-bb44-1974f05a806f" width="600" />

## Window Aggregate Function Requirements

<img src="https://github.com/user-attachments/assets/642d8229-3a6e-4b1c-ae65-bfd33cbbbe35" width="600" />

- For <b>Window Aggregate Functions</b>. <b>Numeric Values</b> are required as an <u>Expression</u>.
- ``` PARTITION ``` and ``` ORDER BY ``` clauses are <b>optional.</b>

<img src="https://github.com/user-attachments/assets/94811108-ccf1-47e6-a39b-bf76879186db" width="600" />

- ``` COUNT() ``` is the only function that accepts <b>all data types</b>.
- ``` SUM() ```, ``` AVG() ```, ``` MIN() ```, and ``` MAX() ``` only accepts <b>numeric values</b>.

## Example code for Window Aggregate Functions

<img src="https://github.com/user-attachments/assets/ee17678f-968a-48d8-ae76-bd3e815feaba" width="600" />

## Types of Window Aggregate Functions:
1. [COUNT()](#count-window-function)
2. [SUM()](#sum-window-function)
3. [AVG()](#avg-window-function)
4. [MIN()](#min-window-function)
5. [MAX()](#max-window-function)

## COUNT Window Function

``` COUNT(*) ``` Returns the <u>number of rows</u> in a window

```
COUNT(*) OVER (PARTITION BY Product)
```

Visual Example:

<img src="https://github.com/user-attachments/assets/14c8319e-488a-459a-8063-47afefc3521c" width="600" />

> It counts the number of rows in the window. In this case it would be 3 since there are 3 rows of the product ``` Caps ```.

> ``` Gloves ``` is a different window due to the ``` PARTITION ``` clause.

<img src="https://github.com/user-attachments/assets/d7aa3c19-9bd4-46d7-98e6-3e71265b4d17" width="600" />

> There is no difference in using ``` COUNT(1) ``` and ``` COUNT(*) ```. They mean the same.

> Since we are using the ``` Asterisk * ```. It would select the whole row, hence why the ``` NULL ``` in the left example is included.

> To exclude, specify a column in the expression instead of using the ``` Asterisk * ```

## Use cases for COUNT() Window Functions

We can use the ``` COUNT() ``` Window Function for the following:

1. Overall Analysis (```SELECT(*) OVER () <column alias>```)
2. Category Analysis (```SELECT(*) OVER (PARTITION BY <column>) <column alias> ```)
3. Quality Checks: Identify NULLs (``` SELECT(Sale) OVER () <column alias>```)

> Having a specific column instead of using ``` Asterisk * ```  will make the checks strict
4. Quality Checks: Identify Duplicates

<img src="https://github.com/user-attachments/assets/55ec4154-82af-4cdd-b9ac-aaf388d8f281" width="700"/>

- Like this example: we can use ``` COUNT() ``` and ``` PARTITION ``` clause to find how many duplicates a primary key has.



[Return to the top](#summary-of-window-aggregate-functions)
--------------------------------------------------------------------------------

## SUM Window Function
- The ``` SUM ``` Window <u>function returns the <b>sum values</b> in a way</u>

- The ``` SUM ``` function only allows <b>numerical</b> data types.

Visual Example:

<img src="https://github.com/user-attachments/assets/fae1d6ad-2e2c-4f1e-bb57-36e9b7e4d068" width="600" />

## Comparison Analysis

<u>Comparison Analysis</u> is a use case for aggregate window functions that helps us compare a row's value to the aggregate of a group without collapsing the data into a single row.

Example: Finding the percentage contribution of each product's sales to the total sales

<img src="https://github.com/user-attachments/assets/1efaee1c-a747-46b3-bb77-18933ca67f42" width="600" />

[Return to the top](#summary-of-window-aggregate-functions)
--------------------------------------------------------------------------------

## AVG Window Function

[Return to the top](#summary-of-window-aggregate-functions)
--------------------------------------------------------------------------------


