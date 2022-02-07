1. Deployining in IIS with Authentication and authorisation in secured way
2. Themes in .net
3. How to secure config files in IIS
4. Garbage collection nd GEnerations  and it types explain
5. Finalise and Dispose
6. Asp.net running on remote machine . Deploy code remeotely without IIS 
7.Nested tables 
8.Convert Date to Char oin SQL
9.Routing attributes in API
How to get the count of no of lines/ words/paragraph/Characters in text file



----------------SQL-----------------
## Table scan and CI scan
when a table has a Clustered Index it will do a Clustered Index Scan and when the table does not have a clustered index it will do a Table Scan.  Since this table does not have a clustered index and there is not a WHERE clause SQL Server scans the entire table to return all rows. 

IN SQL Server using Common Table Expression or CTE, ## we can find the second highest salary: 

WITH T AS
(
SELECT *
   DENSE_RANK() OVER (ORDER BY Salary Desc) AS Rnk
FROM Employees
)
SELECT Name
FROM T
WHERE Rnk=2;

## sECOND LARGEST WITHOUT USING cte

SELECT name, MAX(salary) AS salary 
FROM employee 
WHERE salary <> (SELECT MAX(salary) 
FROM employee);
------

## How to find the third largest salary? 
Simple, we can do one more nesting.  

SELECT name, MAX(salary) AS salary
  FROM employee
 WHERE salary < (SELECT MAX(salary) 
                 FROM employee
                 WHERE salary < (SELECT MAX(salary)
                 FROM employee)
                ); 



SP and function
* 1. The function must return a value but in Stored Procedure it is optional. Even a procedure can return zero or n values.

* 1. Functions can have only input parameters for it whereas Procedures can have input or output parameters.

* 1. Functions can be called from Procedure whereas Procedures cannot be called from a Function.

* 1. The procedure allows SELECT as well as DML(INSERT/UPDATE/DELETE) statement in it whereas Function allows only SELECT statement in it.
* 1. Stored Procedures cannot be used in the SQL statements anywhere in the WHERE/HAVING/SELECT section whereas Function can be.
* 1. An exception can be handled by try-catch block in a Procedure whereas try-catch block cannot be used in a Function.

* 1. We can use Transactions in Procedure whereas we can't use Transactions in Function.
------
## 11.cursor and why cursor is affecting the performance
This cursor will fetch exactly the same set of data but it does it on a row by row basis, and it takes heck of a lot longer to do so, as a matter of fact 48 seconds as opposed to 87 milliseconds, that’s 55172% slower! This is because the set-based logic for which RDBMS systems like SQL Server are optimized is completely broken and the entire query process has to be repeated for each row.


12.Whether update and delete is possible in function
13.where temp variables are stored in which db
tempdb
----------------SQL--------------------------
