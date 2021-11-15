1. Singleton class
2. Iqueryable and Ienumerable diff
3.Linq left join
4. Odata in Web api
5.Action Filter
6.CORS
7.Rank
8.Rownumber
9. Rows to columns using Pivot
10.Types of normalisation
11.Union ,Unionall diff
12.PAss data between one comp to another (Input and Output)
13.LAzy loading and where it si implemented and syntax (Keyword)
14.Purpose of constructor
15. Directives and types
----------------------------------------------------------------ans----------------------------

1.a singleton is a class that allows only a single instance of itself to be created 

**The following are the common characteristics of a singleton pattern.**
Private and parameterless single constructor
Sealed class.
Static variable to hold a reference to the single created instance
A public and static way of getting the reference to the created instance.

### Advantages of Singleton Design Pattern
 
Singleton pattern can implement interfaces.
Can be lazy-loaded and has Static Initialization.
It helps to hide dependencies.
It provides a single point of access to a particular instance, so it is easy to maintain.

### static and singleton class diff


2.
## IEnumerable
* IEnumerable exists in the System.Collections namespace.
 
* IEnumerable is suitable for querying data from in-memory collections like List, Array and so on.
 
* While querying data from the database, IEnumerable executes "select query" on the server-side, loads data in-memory on the client-side and then filters the data.

* IEnumerable is beneficial for LINQ to Object and LINQ to XML queries.

### IEnumerable Example
 MyDataContext dc = new MyDataContext ();
IEnumerable<Employee> list = dc.Employees.Where(p => p.Name.StartsWith("S"));
list = list.Take<Employee>(10);
 
### Generated SQL statements of the above query will be :
 SELECT [t0].[EmpID], [t0].[EmpName], [t0].[Salary] FROM [Employee] AS [t0]
WHERE [t0].[EmpName] LIKE @p0
## Notice that in this query "top 10" is missing since IEnumerable filters records on the client side


### IQueryable

1.IQueryable exists in the System.Linq Namespace.
2.IQueryable is suitable for querying data from out-memory (like remote database, service) collections.
 3.While querying data from a database, IQueryable executes a "select query" on server-side with all filters.
4.IQueryable is beneficial for LINQ to SQL queries.

### IQueryable Example
 MyDataContext dc = new MyDataContext ();
IQueryable<Employee> list = dc.Employees.Where(p => p.Name.StartsWith("S"));
list = list.Take<Employee>(10); 
### Generated SQL statements of the above query will be :
 SELECT TOP 10 [t0].[EmpID], [t0].[EmpName], [t0].[Salary] FROM [Employee] AS [t0]
WHERE [t0].[EmpName] LIKE @p0
### Notice that in this query "top 10" is exist since IQueryable executes a query in SQL server with all filters.