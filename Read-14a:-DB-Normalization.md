# DB Normalization

## Duplicate record avoidance
* make tables serve a single purpose
* allow the relations build complexity in queries

## Forms of normalization
* First Normal Form – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
* Second Normal Form – The table is in first normal form and all the columns depend on the table’s primary key.
* Third Normal Form – the table is in second normal form and all of its columns are not transitively dependent on the primary key

## Benefits
* reduced storage footprint
* reduced errors due to duplicate information
* reduced complexity during modifications and updates