- This page is for #7 Row-Level Functions.

>[!NOTE]
>Notes are are taken from documentation again. Multiple sources were used.

## Overview of Row Level Functions
- A row function in SQL structure query results by assigning row numbers, ranks, and partitions.
- It enhances data organization, making sorting, filtering, and pagination more efficient. Businesses use these functions to optimize reporting, analytics, and query performance.

A row function is a built-in function that assigns a unique number or rank to each row in a result set based on specified criteria.

Source: [upgrad](https://www.upgrad.com/blog/row-function-in-sql/)

There are many types of functions, these include:
## Function List

1. [String Functions](https://github.com/muchcauliflower/SQL-Journal/wiki/String-Functions-(%237-Row%E2%80%90Level-Functions))
2. [Numeric Functions](#numeric-functions)
3. [Date & Time Functions](#datetime-functions)
5. Case Statements

## Numeric Functions

This is a quick overview on the numeric functions, syntax and examples.

While <u>string</u> functions are used to manipulate text. Numeric Functions are used to manipulate numerical data. These functions allow to manipulate numbers, perform calculations, and <b>aggregate data</b>.

- SQL Numeric Functions are used to perform operations on numeric data such as ``` INT ```, ``` FLOAT ```, ``` DECIMAL ```, ``` DOUBLE ```, etc.
- These functions help manipulate numbers such as performing arithmetic operations, rounding, formatting, and aggregating data.

>[!IMPORTANT]
> NOTE: Not every function exists in SSMS. There are ways or equivalents to it in SSMS.

Commonly used SQL Numeric Functions are:
1. ABS()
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

2. CEIL()/CEILING()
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

3. FLOOR()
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

4. ROUND()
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

5. TRUNCATE()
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

6. MOD()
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

7. POWER()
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

8. SQRT()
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

9. RAND()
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

[Return to top](#function-list)
--------------------------------------------------------------------
## DateTime Functions

In SSMS or SQL Server, there are many Date and time datatypes. These include:
- ``` time ```
- ``` date ```
- ``` smalldatetime ```
- ``` datetime ```
- ``` datetime2 ```
- more

In SQL, 
- the <u>date</u> is comprised with 3 parts: The <b>year</b>, <b>month</b>, and <b>day</b>.
- as for the time, being comprised of: <b>hours</b>, <b>minutes</b>, and <b>seconds</b>.

Example of the date format:
``` 2025-08-20 (YYYY-MM-DD) ```

Example of the time format:
``` 18:55:45 ```

If we put them together, we get a ```Timestamp``` (for oracle, postgres, MySQL) or ``` Datetime2 ``` (for SQL Server)

Example of Datetime2:
``` 2025-08-20 18:55:45 ```

### Date and Time Values
We have 3 different sources to get the date and time:
1. Date Column from a table
- We can get date and time from the columns that have the datetime value
2. Hardcoded Constant String Value
3. GETDATE() Function
- This returns the current date and time at the moment when the query is executed.

## Date and time functions overview

- We can use the different datetime functions to manipulate such as extracting parts of the date and time.

- We can also change the date format

- We can do calculations as well such as adding years or finding the differences of 2 days.

- Lastly we can test the date or validate if the date is true.

### Types of datetime functions
There are 4 types of datetime functions the follow are:
1. [Part Extraction](#part-extraction)
2. [Format & Casting](#format-and-casting)
3. [Calculation](#calculation)
4. [Validation](#validation)

## Part Extraction
- These functions are able to extract parts of the date and time of a value.
These functions are:
- [DAY()](#day-month-and-year-function)
- [MONTH()](#day-month-and-year-function)
- [YEAR()](#day-month-and-year-function)
- [DATEPART](#datepart-function)
- [DATENAME](#datename-function)
- [DATETRUNC](#datetrunc-function)
- [EOMONTH()](#eomonth-function)

### DAY() | MONTH() | YEAR()
### day month and year function
- Extracts the integer representing the respective parts of a date.

Syntax of DAY():
```
DAY(date)
```

Syntax of MONTH():
```
MONTH(date)
```

Syntax of YEAR():
```
YEAR(date)
```

> Using GETDATE() function for today's date of 18/7/2025
Example and output of the following functions:

Using DAY() function:
```
SELECT DAY(GETDATE());
```

> Returns 18

Using MONTH() function:
```
SELECT MONTH(GETDATE());
```

> Returns 7

Using YEAR() function:
```
SELECT YEAR(GETDATE());
```

> Returns 2025

[Return to types of datetime functions](#types-of-datetime-functions)
--------------------------------------------------------------------------------
### DATEPART Function
- The DATEPART() function returns a specified part of a date.
- This function will return an integer value.

Syntax of DATEPART()
```
DATEPART(interval, date)
```

Using DATEPART() function:
```
SELECT DATEPART(year, GETDATE()) AS DatePartInt;
```
> This is similar to using the previous functions but instead of using the function alone, we are able to use parameters and arguments on what we are looking for.


### Interval Parameter
The ``` interval ``` parameter accepts the following
- year, yyyy, yy = Year
- quarter, qq, q = Quarter
- month, mm, m = month
- dayofyear, dy, y = Day of the year
- day, dd, d = Day of the month
- week, ww, wk = Week
- weekday, dw, w = Weekday
- hour, hh = hour
- minute, mi, n = Minute
- second, ss, s = Second
- millisecond, ms = Millisecond
- microsecond, mcs = Microsecond
- Nanosecond, ns = Nanosecond
- tzoffset, tz = Timezone offset
- iso_week, isowk, isoww = ISO week

- The ```DATEPART()``` function is able to return much more detailed parts of a datetime value

[Return to types of datetime functions](#types-of-datetime-functions)
--------------------------------------------------------------------------------

### DATENAME Function
- The ``` DATENAME() ``` function returns a specified part of a date.
- This function returns the result as a string value.

Syntax for DATENAME()
```
DATENAME(interval, date)
```

[See the parameter values for ``` interval ```](#interval-parameter)

Use of DATENAME() function:

```
SELECT(DATENAME(MM, GETDATE())) AS NameOfMonth;
```
> Returns ``` July ```

[Return to types of datetime functions](#types-of-datetime-functions)
--------------------------------------------------------------------------------
### DATETRUNC Function
- ``` DATETRUNC ``` function returns an input date truncate to a specified datepart.

Syntax of DATETRUNC():
```
DATETRUNC(interval, date)
```

[See the parameter values for ``` interval ```](#interval-parameter)

Use of DATETRUNC():
```
SELECT(DATETRUNC(MM, GETDATE())) AS TruncatedFromMonth;
```

> This returns ``` 2025-07-01 00:00:00.000 ```. The values after month (DD,mi,ss,ms,ns) gets truncated.

[Return to types of datetime functions](#types-of-datetime-functions)
--------------------------------------------------------------------------------
### EOMONTH Function
- ``` EOMONTH() ``` returns the last day of the month containing a specified date, with an optional offset.

Syntax of EOMONTH:
```
EOMONTH ( start_date [ , month_to_add ] )
```

- ``` start_date ``` is the date of which to return the last day of the month.
- ``` month_to_add ``` is an <u>optional</u> expression that specifies the number of months to add to the ``` start_date ```

Example of EOMONTH():
```
SELECT(EOMONTH(GETDATE())) AS LastDayOfMonth;
```

> Returns ``` 2025-07-31 ```. Last day of the month of July 2025

With the ``` month_to_add ``` expression added:
```
SELECT(EOMONTH(GETDATE(), 2)) AS LastDayOfMonthAfter2Months;
```

> Returns ``` 2025-09-30 ```. Last day of September as 2 months was added to the original date.

[Return to types of datetime functions](#types-of-datetime-functions)
--------------------------------------------------------------------------------

## Format and Casting
- These functions are able to change the formats of the date and time values.
These functions include:
- [FORMAT()](Format Function)
- [CONVERT()](Convert Function)
- [CAST()](Cast Function)

### Format Function
- ``` FORMAT() ``` formats a value with a specified format

Syntax of FORMAT():
```
FORMAT(value, format, culture);
```

``` value ```: Required. The value to be formatted
``` format ```: Required. The format pattern
``` culture ```: Optional. Specifies a culture (from SQL Server 2017)

```
SELECT FORMAT(12345678, '##-##-####');
```

> Returns ``` 12-34-5678 ```

Besides date Formatting, ``` FORMAT ``` can also manipulate and change other values or formats such as currencies

```
SELECT FORMAT(1234.56, 'C', 'en-US') AS USD,    -- $1,234.56
       FORMAT(1234.56, 'C', 'fr-FR') AS EuroFR, -- 1 234,56 €
       FORMAT(1234.56, 'C', 'ja-JP') AS Yen;    -- ¥1,235

```

[Return to format and casting functions](#format-and-casting)
--------------------------------------------------------------------------------

### Convert Function
``` CONVERT() ``` converts a value into a specified type.

Syntax for ``` CONVERT(): ``
```
CONVERT(data_type(Length), expression, style)
```

Examples of ``` CONVERT ```

1. Convert string to a date:

```
SELECT CONVERT(DATE, '2025-07-18') AS ConvertedDate;
-- Result: 2025-07-18
```
> The static data ``` '25-07-18' ``` was a ``` STRING ``` and now is converted into a ``` DATE ``` data type.

2. Convert a datetime to a string with formatting
```
SELECT CONVERT(VARCHAR, GETDATE(), 101) AS USFormat;
```
> Returns ```07/18/2025```

> ``` 101 ``` is an optional argument which is a style. these are the following styles.

|Style|Format    |Example   |
|-----|----------|----------|
|101  |mm/dd/yyyy|07/18/2025|
|102  |dd/mm/yyyy|18/07/2024|
|103  |yyyymmdd  |20250718  |

3. Convert a float into an integer
```
SELECT CONVERT(INT, 123.45) AS ConvertedInt;
```

> Returns 123

4. Convert Integer to a String
```
SELECT CONVERT(VARCHAR, 12345) AS StringValue;
```
> Returns '12345'

5. Returns datetime as a time(as a string)
```
SELECT CONVERT(VARCHAR, GETDATE(), 108) AS TimeOnly;
-- Output: '14:35:22' (hh:mm:ss)
```

[Return to format and casting functions](#format-and-casting)
--------------------------------------------------------------------------------

### Cast Function
- Similar to ```CONVERT()```. ``` CAST() ``` converts a value of any type into a specified datatype.

Syntax of CAST()
```
CAST(expression AS datatype(Length))
```

Example of CAST()
```
SELECT CAST(25.65 AS varchar);
```
> Returns ``` 25.65 ``` as a VARCHAR.

### Difference between CAST() and CONVERT()
- ``` CAST() ``` follows American National Standards Institute (ANSI) Standards while ``` CONVERT() ``` does not.
- ``` CONVERT() ``` has ```datastyles```. making conversion more exclusive to other formats.

[Return to format and casting functions](#format-and-casting)
--------------------------------------------------------------------------------


[Return to types of datetime functions](#types-of-datetime-functions)
--------------------------------------------------------------------------------

## Calculation
- These functions calculate the date and times
These functions include:
- [DATEADD()](#dateadd-function)
- [DATEDIFF()](#datediff-function)

### DATEADD Function

- Adds(or substracts) a specified time interval to a date

Syntax for DATEADD()

```
DATEADD(datepart, number, date)
```

Example of DATEADD():

Adding 10 days:
```
SELECT DATEADD(DAY, 10, GETDATE()) AS TenDaysAfter;
```

> Returns ``` 2025-07-29 00:45:24.087 ```

Subtracting 3 months

```
SELECT DATEADD(MONTH, -3, '2025-07-19') AS ThreeMonthsBefore;
```

> Returns ``` 2025-04-19 00:00:00.000 ```

[Return to calculation](#calculation)
--------------------------------------------------------------------------------

### DATEDIFF Function
- ``` DATEDIFF() ``` returns the difference between two dates in a specified unit.

Syntax if DATEDIFF()
```
DATEDIFF(datepart, startdate, enddate)
```

Examples of DATEDIFF():
Number of days between two dates:

```
SELECT DATEDIFF(DAY, '2025-07-01', '2025-07-18') AS DaysDiff;
```

> Returns 17

Number of months between dates:

```
SELECT DATEDIFF(MONTH, '2025-01-01', '2025-07-18') AS MonthsDiff;
```

> Returns 6

Number of Years between dates:

```
SELECT DATEDIFF(YEAR, '2000-07-18', GETDATE()) AS YearsDiff;
```

> Returns 25

[Return to calculation](#calculation)
--------------------------------------------------------------------------------

[Return to types of datetime functions](#types-of-datetime-functions)
--------------------------------------------------------------------------------


## Validation
- This only includes one: ``` ISDATE ```.

### ISDATE function
``` ISDATE() ``` is used to check whether an expression can be converted to a valid date/time

Syntax for ISDATE():

```
ISDATE(expression)
```

This will only result in a 1 or 0. meaning true (can be converted) or false (cannot be converted)

Examples of ISDATE():
```
SELECT ISDATE('2025-07-18') AS IsValidDate;   -- Returns 1
SELECT ISDATE('not a date') AS IsValidDate;   -- Returns 0
```