- This page is for #7 Row-Level Functions.

>[!NOTE]
>Notes are are taken from documentation again. Multiple sources were used.

## Overview of Row Level Functions
- A row function in SQL structure query results by assigning row numbers, ranks, and partitions.
- It enhances data organization, making sorting, filtering, and pagination more efficient. Businesses use these functions to optimize reporting, analytics, and query performance.

A row function is a built-in function that assigns a unique number or rank to each row in a result set based on specified criteria.

Source: [upgrad](https://www.upgrad.com/blog/row-function-in-sql/)

There are many types of functions, these include:

1. String Functions
2. Numeric Functions
3. Date & Time Functions
4. Null Functions
5. Case Statements

## String Functions
- String Functions are built-in functions that enable us to manipulate and process text data stored in a database. Example of text fields are names, descriptions, and addresses.

Source: [datacamp](https://www.datacamp.com/tutorial/sql-string-functions)

These functions are:
1. CONCAT
2. LOWER/UPPER
3. TRIM
4. REPLACE
5. LEN
6. LEFT
7. RIGHT
8. SUBSTRING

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

[Return to String Functions](#string-functions)
--------------------------------------------------------------------
### LOWER/UPPER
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

[Return to String Functions](#string-functions)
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
|string         |Required. The string to removs spaces or characters from|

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


[Return to String Functions](#string-functions)
--------------------------------------------------------------------

### REPLACE()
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

### STUFF Function
- The ```STUFF()``` Function is similar to REPLACE() in which it deletes a part and inserts.
- The function deletes a part of a string and then inserts another part into the string, starting at a <u>specified position.</u>