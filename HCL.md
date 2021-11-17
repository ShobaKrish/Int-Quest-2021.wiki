1. Version of Web API
Web API 2 - Current	.NET Framework 4.5
2. get and post
3.
## 4.What are the types of HTTP Error?
HTTP ERROR 401 (UNAUTHORIZED) ...
HTTP ERROR 400 (BAD REQUEST) ...
HTTP ERROR 403 (FORBIDDEN) ...
HTTP ERROR 404 (NOT FOUND) ...
HTTP ERROR 500 (INTERNAL SERVER ERROR)

5.authentication
6.return type
# ### Void
# ### HttpResponseMessage
# ### IHttpActionResult (new in Web API 2.0)
# ### Some other data type

The interface IHttpActionResult contains one any only one method called “ExecuteAsync”. Here is the definition of the interface: 

public interface IHttpActionResult

{

    Task<HttpResponseMessage> ExecuteAsync(CancellationToken cancellationToken);

}  
7.Solid 
8.Design pattern
9.
Abstraction and Interface
## 10. Promise and observables
Promises deal with one asynchronous event at a time, while observables handle a sequence of asynchronous events over a period of time.
Observables Are lazy: they're not executed until we subscribe to them using the subscribe() method.
Promise Are not lazy: execute immediately after creation
----------

SP and function
* 1. The function must return a value but in Stored Procedure it is optional. Even a procedure can return zero or n values.

* 1. Functions can have only input parameters for it whereas Procedures can have input or output parameters.

* 1. Functions can be called from Procedure whereas Procedures cannot be called from a Function.

* 1. The procedure allows SELECT as well as DML(INSERT/UPDATE/DELETE) statement in it whereas Function allows only SELECT statement in it.
* 1. Stored Procedures cannot be used in the SQL statements anywhere in the WHERE/HAVING/SELECT section whereas Function can be.
* 1. An exception can be handled by try-catch block in a Procedure whereas try-catch block cannot be used in a Function.

* 1. We can use Transactions in Procedure whereas we can't use Transactions in Function.
----------
## 11.cursor and why cursor is affecting the performance
This cursor will fetch exactly the same set of data but it does it on a row by row basis, and it takes heck of a lot longer to do so, as a matter of fact 48 seconds as opposed to 87 milliseconds, that’s 55172% slower! This is because the set-based logic for which RDBMS systems like SQL Server are optimized is completely broken and the entire query process has to be repeated for each row.
----
12.Whether update and delete is possible in function
13.where temp variables are stored in which db
tempdb
------------------
Can we self host Web API?
You can self-host a web API in your own host process. New applications should use OWIN to self-host Web API. See Use OWIN to Self-Host ASP.NET Web API 2

---

Request params validation? How to validate request parameter?

You can do model validation in Web Api get method like this

Sample Model

    public class Contacts
    {
        [Required]
        [StringLength(10, MinimumLength = 3)]
        public string contactTypeId { get; set; }
        [Required]
        [StringLength(10, MinimumLength = 3)]
        public string apiKey { get; set; } 
    }
Sample Get method

    [HttpGet]
        public Customer GetCustomer(int? id,[FromUri]Contacts contact)
        {
            if (ModelState.IsValid)
            {

            }
        }
Get Url - /Api/Customer/10/GetCustomer?contactTypeId=test1&apiKey=test2
