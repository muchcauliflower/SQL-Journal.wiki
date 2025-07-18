This page is for Null Functions (#7 Row-Level Functions).

[Return to main page](https://github.com/muchcauliflower/SQL-Journal/wiki/%237-Row%E2%80%90Level-Functions)

# Null Functions

The following NULL Functions that will be covered in this page will be:
1. [ISNULL](#isnull)
2. [NULLIF](#nullif)
3. [COALESCE](#coalesce)
4. [CASE WHEN](#case-when)
5. [IS NULL/ IS NOT NULL](#is-null-and-is-not-null)

### ISNULL

- ``` ISNULL ``` replaces ``` NULL ``` with a specified value.

Syntax of ``` ISNULL ```:

```
ISNULL(column_name, replacement_value)
```

Example of ``` ISNULL ```:

<img src="https://github.com/user-attachments/assets/80719ae9-081f-4ddc-aaec-74cba66e1d78" width="600" />

> ```ISNULL()``` converts the NULL values of the ``` salary ``` into a replacement value. In this case ``` 0 ```.

[return to top](#null-functions)
----------------------------------------------------------------

### NULLIF
- ``` NULLIF ```returns ``` NULL ``` if two expressions are <b>equal</b>; otherwise will return the <b>first</b> expression.

Syntax of ``` NULLIF ```:

```
NULLIF(expression1, expression2)
```

Example of ``` NULLIF ```:

```
SELECT NULLIF(100, 100); -- Returns NULL
SELECT NULLIF(100, 200); -- Returns 100
```

Use case for ``` NULLIF() ```:

Avoid division by zero:
```
SELECT Amount / NULLIF(Quantity, 0) FROM Sales;
```
> Makes sure to return NULL if ever quantity is 0.

[return to top](#null-functions)
----------------------------------------------------------------

## COALESCE
- ``` COALESCE ``` returns the first non-```NULL``` expression from the list.

Syntax of COALESCE:

``` 
COALESCE(expression1, expression2, expression3, ...., expressionN)
```

Example pf COALESCE:

```
SELECT COALESCE(NULL, NULL, NULL, 'non-null string', 'non-null number');
```

> Returns ``` 'non-null string' ``` as its the first non-null value.

[return to top](#null-functions)
----------------------------------------------------------------

## CASE WHEN
- A ``` CASE WHEN  ``` is used to implement if-then-else logic in sql.

Syntax of ``` CASE WHEN ```:

```
CASE
  WHEN condition1 THEN result1
  WHEN condition2 THEN result2
  ELSE default_result
END
```

Example of ``` CASE WHEN ```:

```
SELECT
	CASE
		WHEN 1000 IS NULL THEN 'Not Provided'
		WHEN 1000 > 500 THEN 'High'
		ELSE 'Low'
	END AS SalaryStatus;
```

Use case on tables:
```
SELECT
  CASE 
    WHEN Salary IS NULL THEN 'Not Provided'
    WHEN Salary > 5000 THEN 'High'
    ELSE 'Low'
  END AS SalaryStatus
FROM Employees;
```

> Will give the following outputs based on the conditions. This will return 'high'


[return to top](#null-functions)
----------------------------------------------------------------

## IS NULL and IS NOT NULL
- These are used to check whether a value is ``` NULL ``` or not

Syntax for ``` IS NULL ``` and ``` IS NOT NULL ```:

```
SELECT * FROM table WHERE column IS NULL;
SELECT * FROM table WHERE column IS NOT NULL;
```

Example for ``` IS NULL ``` and ``` IS NOT NULL ```:

<img src="https://github.com/user-attachments/assets/8429655a-28b9-4901-9844-b372ad8efa89" width="550" />

[return to top](#null-functions)
----------------------------------------------------------------