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

1. [String Functions](#string-functions)
2. [Numeric Functions](#numeric-functions)
3. Date & Time Functions
4. Null Functions
5. Case Statements

## String Functions
- String Functions are built-in functions that enable us to manipulate and process text data stored in a database. Example of text fields are names, descriptions, and addresses.

Source: [datacamp](https://www.datacamp.com/tutorial/sql-string-functions)

These functions are:
1. [CONCAT](#concat)
2. [LOWER/UPPER](#lower-and-upper-functions)
3. [TRIM](#trim)
4. [REPLACE](#replace)
5. [LEN](#len)
6. [LEFT](#left)
7. [RIGHT](#right)
8. [SUBSTRING](#substring)

### CONCAT
- CONCAT or concatenate simply adds two strings together.

### Syntax and example of CONCAT()

Syntax:

```
CONCAT(string1, string2, ...., string_n)
```

Example:

```
SELECT CONCAT('W3Schools','.com')
```
> Returns ``` W3Schools.com ```

>[!IMPORTANT]
>To concatenate with spaces, have a space in the strings or add a separate string with the space.

Example:
```
SELECT CONCAT('SQL', ' ', 'is', ' ', 'fun!');

or

SELECT CONCAT('SQL ', 'is ', 'fun!');
```

> Returns ``` SQL is fun! ```

> Either make a separate string or add a space in the provided string given that it is able to be edited.

[Return to top](#function-list)
--------------------------------------------------------------------
### LOWER/UPPER
#### Lower and Upper Functions
- The ``` LOWER ``` and ``` UPPER ``` converts the text in the field to <u>upper-case</u>

### Syntax and examples for UPPER() and LOWER()

UPPER() Syntax:

```
UPPER(text)
```

LOWER() Syntax:

```
LOWER(text) 
```

Example of use cases
```
--- Example: Convert the text in "CustomerName" to upper-case: ---
SELECT UPPER(CustomerName) AS UppercaseCustomerName
FROM Customers;

--- Example: Convert the text in "CustomerName" to upper-case: ---
SELECT LOWER(CustomerName) AS LowercaseCustomerName
FROM Customers;
```
> Will return a column ``` UppercaseCustomerName``` and ```LowercaseCustomerName``` with fields of data in upper-case and lower-case

[Return to top](#function-list)
--------------------------------------------------------------------

### TRIM
- The ``` TRIM() ``` functions removes the space character OR specified characters from start to end of a string.

>[!NOTE]
> By default, the ``` TRIM() ``` function removes <u>leading and trailing spaces</u> from a string.

### Syntax for TRIM()
```
TRIM([characters FROM]string)
```


|Parameter      |Description|
|---------------|-----------|
|characters FROM|Optional. Specific characters to remove|
|string         |Required. The string to removes spaces or characters from|

Example of TRIM():
```
SELECT TRIM('#! ' FROM '    #SQL Tutorial!    ') AS TrimmedString;
```
> The output would be ``` SQL Tutorial ```
> Just as mentioned, the function removes <u>leading and trailing spaces</u> towards the characters removed.

There is also the use of ```LTRIM()``` and ```RTRIM()```

Syntax and usage of LTRIM() and RTRIM()
```
--- LTRIM() ---
SELECT LTRIM('     SQL Tutorial') AS LeftTrimmedString; 

--- RTRIM() ---
SELECT RTRIM('SQL Tutorial     ') AS RightTrimmedString; 
```

> Simply just removes the trailing spaces from the strings.


[Return to top](#function-list)
--------------------------------------------------------------------

### REPLACE
- The ``` REPLACE() ``` function replaces all occurrences of a substring within a string, with a new substring
- This means. replace will replace <u>ALL<u> of that same character.

### Syntax of REPLACE()
```
REPLACE(string, old_string, new_string)
```
Example of REPLACE() function
```
--- Replace "SQL" with "HTML" ---
SELECT REPLACE('SQL Tutorial', 'SQL', 'HTML'); 
```
> This will return ' HTML Tutorial ' as 'SQL' has been replaced with 'HTML'

Example 2 (All occurrences):
```
SELECT REPLACE('SQL Tutorial', 'T', 'M'); 
``` 
> This will return 'SQL MuMorial' as all 'T's in the string has been replaced with 'M's

>[!NOTE]
>The search is case-insensitive

Example of case-insensitive searches

```
SELECT REPLACE('ABC ABC ABC', 'a', 'c'); 
```
> This will return ' cBC cBC cBC ' as it does not matter if the old string is in upper-case or not.

There is a function that is similar to replacing called ``` STUFF() ```

### STUFF
- The ```STUFF()``` Function is similar to REPLACE() in which it deletes a part and inserts.
- The function deletes a part of a string and then inserts another part into the string, starting at a <u>specified position.</u>

### Syntax of STUFF() Function
```
STUFF(string, start, length, new_string)
```

|Parameter      |Description|
|---------------|-----------|
|string         |Required. String to be modified|
|start          |Required. The position in string to <u>start<u> to delete some character|
|length         |Required. The number of characters to delete from string|
|new_string     |Required. The new string to insert into string at the start position|


Example of STUFF() Function
```
SELECT STUFF('SQL Tutorial', 1, 3, 'HTML'); 
```
> Explanation, the replace starts in the first position or index, at 'S', and the length 3 will remove the 3 indexes starting from the starting index. so 'SQL'.

[Return to top](#function-list)
--------------------------------------------------------------------

### LEN
- Returns the length of the string

### Syntax of LEN
```
LEN(string)
```

Example cases of LEN() function
```
SELECT LEN('W3Schools.com'); 
```
> Returns 13

>[!NOTE]
>Trailing spaces at the end of the string is not included when calculating.

>However, when there is spaces after the starting string, it is calculated.

>To include the trailing spaces, use ``` DATALENGTH() ``` function.

```
SELECT DATALENGTH('   W3Schools.com   '); 
```

> It will count both leading and trailing spaces instead of the start and end of a string.

[Return to top](#function-list)
--------------------------------------------------------------------

### LEFT
- The ```LEFT()``` function extracts a number of characters from a string (starting from the left)

### Syntax for LEFT()
```
LEFT(string, number_of_chars)
```

Example of LEFT():

```
SELECT LEFT('SQL Tutorial', 3) AS ExtractString;
```
> Returns only 'SQL'

### RIGHT
- Just like ``` LEFT() ```, ``` RIGHT() ``` extracts a number of characters from a string starting from the right.

### Syntax for RIGHT()
```
RIGHT(string, number_of_chars)
```

Example of RIGHT():

```
SELECT RIGHT('SQL Tutorial', 3) AS ExtractString; 
```

> Returns 'ial'

[Return to top](#function-list)
--------------------------------------------------------------------

### SUBSTRING
- Instead of Replacing or Stuffing. ```SUBSTRING()``` extracts the characters of a string

### Syntax of SUBSTRING()
```
SUBSTRING(string, start, length)
```

Example of SUBSTRING()
```
SELECT SUBSTRING('SQL Tutorial', 1, 3) AS ExtractString; 
```
> Returns 'SQL'

[Return to top](#function-list)
--------------------------------------------------------------------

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

