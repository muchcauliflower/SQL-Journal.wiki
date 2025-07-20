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


[Return to the top](#summary-of-window-aggregate-functions)
--------------------------------------------------------------------------------










