This page is for Numeric Functions (#7 Row-Level Functions).

[Return to main page](https://github.com/muchcauliflower/SQL-Journal/wiki/%237-Row%E2%80%90Level-Functions)

## Numeric Functions

This is a quick overview on the numeric functions, syntax and examples.

While <u>string</u> functions are used to manipulate text. Numeric Functions are used to manipulate numerical data. These functions allow to manipulate numbers, perform calculations, and <b>aggregate data</b>.

- SQL Numeric Functions are used to perform operations on numeric data such as ``` INT ```, ``` FLOAT ```, ``` DECIMAL ```, ``` DOUBLE ```, etc.
- These functions help manipulate numbers such as performing arithmetic operations, rounding, formatting, and aggregating data.

>[!IMPORTANT]
> NOTE: Not every function exists in SSMS. There are ways or equivalents to it in SSMS.

Commonly used SQL Numeric Functions are:
## 1. ABS()
- Absolute value: returns absolute value of a number (converts negative numbers to positive)

Syntax of ABS():
```
SELECT ABS(number)
```

Example of ABS():
```
SELECT ABS(-25)
```

> Outputs 25.

[Return to top](#numeric-functions)
--------------------------------------------------------------------

## 2. CEIL()/CEILING()
- Rounds a number <b>up</b>.

Syntax of CEIL():
```
SELECT CEIL(number);
```

Example of CEIL():
```
SELECT CEIL(12.34);
```

> Output: 13

[Return to top](#numeric-functions)
--------------------------------------------------------------------

## 3. FLOOR()
- Rounds a number <b>down</b>.

Syntax of FLOOR():
```
SELECT FLOOR(number);
```

Example of FLOOR():
```
SELECT FLOOR(12.63);
```

> Output: 12


[Return to top](#numeric-functions)
--------------------------------------------------------------------

## 4. ROUND()
- Rounds a number to a specified number of <u>decimal places</u>.

Syntax of ROUND():
```
SELECT ROUND(number, decimal_places);
```

Example of ROUND():
```
SELECT ROUND(15.6789, 2);
```
> Output: 15.68
> Since the following decimal number after the 2nd is 8 (higher than 5, will round up)

[Return to top](#numeric-functions)
--------------------------------------------------------------------

## 5. TRUNCATE()
- Removes the decimal places <u>without any rounding</u>.
- It truncates the <b>number to the specified number of decimal places</b> 

Syntax of TRUNCATE():
```
SELECT TRUNCATE(number, decimal_places;)
```

Example of TRUNCATE():
```
SELECT TRUNCATE(12.98765, 2)
```
> Output: 12.98
> Keeps the first 2 decimal places based on the parameter ``` 2 ```. Following Decimal places will be removed.

[Return to top](#numeric-functions)
--------------------------------------------------------------------

## 6. MOD()
- Returns the remainder of a division operation. Usually for tasks like determining even/odd numbers or finding remainders in mathematical operations.

Syntax of MOD():
```
SELECT MOD(dividend, divisor);
```

Example of MOD():
```
SELECT MOD(10, 3);
```
> Output: 1

[Return to top](#numeric-functions)
--------------------------------------------------------------------

## 7. POWER()
- Function is used to raise a number to the power of another number. Usually used in mathematical calculations like compound interest or growth rate.

Syntax of POWER():
```
SELECT POWER(base, exponent);
```

EXAMPLE:
```
SELECT POWER(2,3);
```
> Output: 8

[Return to top](#numeric-functions)
--------------------------------------------------------------------

## 8. SQRT()
- Returns a square root of a number. This is useful for mathematical calculations involving geometry or statistical analysis.

Syntax of SQRT():
```
SELECT SQRT(number);
```

Example of SQRT():
```
SELECT SQRT(16);
```
> Output: 4

[Return to top](#numeric-functions)
--------------------------------------------------------------------

## 9. RAND()
- RAND() function generates a random floating-point number between 0 and 1. This function is commonly used for simulations, lotteries of generating random samples.

Syntax for RAND():
```
SELECT RAND();
```

Example of RAND():
```
SELECT RAN();
```
> Output: 0.287372

[Return to top](#numeric-functions)
--------------------------------------------------------------------
