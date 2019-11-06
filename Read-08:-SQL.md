## SQL: Structured Query Language

### Relational database: A relational database represents a collection of related (two-dimensional) tables.

### Select query
`SELECT column, another_column, …` 
`FROM mytable;`

### Where clause
`SELECT column, ...
 From table
 WHERE (condition AND condition) or condition;`

### Conditional operators
* = Case sensitive exact string comparison (notice the single equals)
* != or <>  Case sensitive exact string inequality comparison
* LIKE  Case insensitive exact string comparison
* NOT LIKE  Case insensitive exact string inequality comparison
* %  Used anywhere in a string to match a sequence of zero or more characters (only with LIKE or NOT LIKE)
* _  Used anywhere in a string to match a single character (only with LIKE or NOT LIKE)
* IN (…)  String exists in a list
* NOT IN (…)  String does not exist in a list

### Grouping
* SELECT DISTINCT... removes duplicate records and return unique records
* GROUP BY... groups records on particular columns

### Sorting
* ORDER BY column... sorts the records on the column provided (columnA, columnB, columnC for custom sort)

### Joins
* INNER JOIN table2 ON table1.property = table2.property... joins table1 and table2 on property and returns only the records where property is the same in both table
* LEFT OUTER JOIN table2 ON table1... returns all records from table1 and only the records from table2 where the properties are equal
* RIGHT OUTER JOIN table2 ON table1... returns all records from table2 and only the records from table1 where the properties are equal
* FULL OUTER JOIN... keeps records from both tables

### Aggregating functions
* COUNT(*), COUNT(column)... A common function used to counts the number of rows in the group if no column name is specified. Otherwise, count the number of rows in the group with non-NULL values in the specified column.
* MIN(column)... Finds the smallest numerical value in the specified column for all rows in the group.
* MAX(column)... Finds the largest numerical value in the specified column for all rows in the group.
* AVG(column)... Finds the average numerical value in the specified column for all rows in the group.
* SUM(column)... Finds the sum of all numerical values in the specified column for the rows in the group.
* Aggregators require a GROUP BY on the aggregated column

### HAVING
* HAVING comes after GROUP BY section and filters after aggregation

### INSERT
* `INSERT INTO mytable
VALUES (value_or_expr, another_value_or_expr, …),
       (value_or_expr_2, another_value_or_expr_2, …),
       …;`

### UPDATE
* `UPDATE mytable
SET column = value_or_expr, 
    other_column = another_value_or_expr, 
    …
WHERE condition;`

### DELETE
* `DELETE FROM mytable
WHERE condition;`

### CREATE TABLE
* `CREATE TABLE IF NOT EXISTS mytable (
    column DataType TableConstraint DEFAULT default_value,
    another_column DataType TableConstraint DEFAULT default_value,
    …
);`

### ALTER TABLE
* `ALTER TABLE mytable
ADD column DataType OptionalTableConstraint 
    DEFAULT default_value;`

### Cheat Sheet
* [http://www.cheat-sheets.org/sites/sql.su/](http://www.cheat-sheets.org/sites/sql.su/)