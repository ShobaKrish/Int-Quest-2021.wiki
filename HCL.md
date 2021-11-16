1. Version of Web API
Web API 2 - Current	.NET Framework 4.5
2. get and post
3.Request params validation? How to validate request parameter?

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

4.What are the types of HTTP Error?
HTTP ERROR 401 (UNAUTHORIZED) ...
HTTP ERROR 400 (BAD REQUEST) ...
HTTP ERROR 403 (FORBIDDEN) ...
HTTP ERROR 404 (NOT FOUND) ...
HTTP ERROR 500 (INTERNAL SERVER ERROR)

5.authentication
6.return type
### Void
### HttpResponseMessage
### IHttpActionResult (new in Web API 2.0)
### Some other data type

The interface IHttpActionResult contains one any only one method called “ExecuteAsync”. Here is the definition of the interface: 

public interface IHttpActionResult

{

    Task<HttpResponseMessage> ExecuteAsync(CancellationToken cancellationToken);

}  
7.Solid 
8.Design pattern
9.
Abstraction and Interface
10. Promise and absorb
11.cursor and why cursor is affecting the performance
12.Whether update and delete is possible in function
13.where temp variables are stored in which db


Can we self host Web API?
You can self-host a web API in your own host process. New applications should use OWIN to self-host Web API. See Use OWIN to Self-Host ASP.NET Web API 2