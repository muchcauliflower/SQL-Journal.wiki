This page is for Aggregate Functions (#8 Aggregation & Analytical Functions)

[Return to main page](https://github.com/muchcauliflower/SQL-Journal/wiki/%238-(Aggregation-&-Analytical-Functions))

- Aggregations are used to uncover insights on date.
- They accept <u>multiple inputs</u> and will give a <u>single output</u>

## Aggregate Functions
The following functions focused in this page comprises of:
- [COUNT()](#count-function)
- [SUM()](#sum-function)
- [AVG()](#avg-function)
- [MIN()](#min-and-max-functions)
- [MAX()](#min-and-max-functions)

## COUNT function
- The ``` COUNT() ``` function returns the number of rows that matches a <u>specified criterion</u>

Syntax if COUNT():
```
SELECT COUNT(column_name)
FROM table_name
WHERE condition;
```

EXAMPLE OF COUNT():

<img src="https://github.com/user-attachments/assets/7df10f1c-f143-414e-8350-84bff661787a" width="650" />

> This gives a count if ``` 2 ``` as the under the ```ManagerID``` column, the value ``` 1 ``` was mentioned twice.

[Return to top](#aggregate-functions)
-----------------------------------------------------------------------------------

## SUM Function
```SUM() ``` returns the total sum of a numeric column.

Syntax of SUM():
```
SELECT SUM(column_name)
FROM table_name
WHERE condition;
```

Example of SUM():

<img src="https://github.com/user-attachments/assets/d65cb789-a4b4-41e1-9d4a-d10d17cf5ac6" width="550" />

> These displays the all the orders and quantity  of each order for the productID ``` 101 ```.

> SUM() Function sums them all up together. result to ``` 8 ```.


[Return to top](#aggregate-functions)
-----------------------------------------------------------------------------------

## AVG function
``` AVG ``` returns the average value of a numeric column.

Syntax of AVG():
```
SELECT AVG(column_name)
FROM table_name
WHERE condition;
```

Example of AVG():

<img src="https://github.com/user-attachments/assets/988e248f-412b-4028-b1ce-d0bcf1dba844" width="550" />

> This returns the average quantity ordered for productID ``` 101 ```. Which is ``` 2 ```

[Return to top](#aggregate-functions)
-----------------------------------------------------------------------------------

## MIN and MAX Functions
``` MIN() ``` and ``` MAX ``` returns the min and max values of the aggregated value.

> Basically returns the smallest or the largest value of the selected column.

Syntax for MIN() and MAX():

MIN():

```
SELECT MIN(column_name)
FROM table_name
WHERE condition;
```

MAX():

```
SELECT MAX(column_name)
FROM table_name
WHERE condition;
```

>[!NOTE]
> WHERE clause is optional.

Example of MIN() and MAX():

<img src="https://github.com/user-attachments/assets/c71d161a-4a6b-41b7-abd8-858f10be7d05" width="530" />

> Based on the Table, the lowest quantity order is ``` 1 ``` hence the value in the ``` MIN_Purchase ``` and ``` 3 ``` being in the ``` MAX_Purchase ```.




