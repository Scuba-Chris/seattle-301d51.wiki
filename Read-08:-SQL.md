## What is SQL?

* Structured Query Language, is a language designed to allow both technical and non-technical users query, manipulate, and transform data from a relational database.

* There are many SQL databases. Such as, SQLite, MySQL, Postgres, Oracle and Microsoft SQL Server. 

## Using SQL

* To get things from the SQL database you need to right select statements.

*To get all the data from a SQL table you would use the code:
SELECT * 
FROM mytable;

to find multiple things
SELECT thing1, thing2
FROM tableName;

### Queries with constraints

* Using WHERE clauses in the query can filter out unneeded data from the query by using conditions. This will minimize the amount of data being returned by the server. Causing the server to be able to return the data faster.

Operator	             Condition	                                               SQL Example
=, !=, < <=, >, >=	     Standard numerical operators	                    col_name != 4
BETWEEN … AND …	Number       is within range of two values (inclusive)     	    col_name BETWEEN 1.5 AND 10.5
NOT BETWEEN … AND …	     Number is not within range of two values (inclusive)   col_name NOT BETWEEN 1 AND 10
IN (…)	                     Number exists in a list	                            col_name IN (2, 4, 6)
NOT IN (…)	             Number does not exist in a list	                    col_name NOT IN (1, 3, 5)


