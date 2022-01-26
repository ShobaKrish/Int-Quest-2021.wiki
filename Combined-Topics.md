## What is new in ASP.Net Web API 2.0?
A: The features introduced in ASP.NET Web API framework v2.0 are:

Attribute Routing
External Authentication
CORS (Cross-Origin Resource Sharing)
OWIN (Open Web Interface for .NET) Self Hosting
IHttpActionResult
Web API Odata


## How do we make sure that Web API returns data in JSON format only?
A: To ensure that web API returns data in JSON format only, open “WebApiConfig.cs” file as well as add the below line:

config.Formatters.JsonFormatter.SupportedMediaTypes.Add(new MediaTypeHeaderValue(“application/json”))


## Explain oData with ASP.Net Web API. 
A: OData is the acronym for Open Data Protocol. It is a Rest-based data access protocol. OData provides a way to manipulate data by making use of CRUD operation. ASP.Net Web API supports OData V3 and V4.

To use OData in ASP.Net Web API, you would need an OData package. You have to run the below command in the Package Manager Console.

Install-Package Microsoft.AspNet.Odata


## What are the advantages of using ASP.Net Web API?
A: The advantages of using ASP.Net Web API are mentioned below:

It completes support for routing
Supports full features of HTTP (like Get,Put,Post,Delete for CRUD operations).
Widely supported clients like browsers and mobiles.
It Can be hosted in IIS or outside of IIS(self hosted).
It supports OData
It supports validation and model binding
It supports non-soap based services like xml or json string.(MediaTypeFormatter)


## What are Media type formatters in Web API?
A: The Media type formatter in Web API include:

MediaTypeFormatter – It is the base class that helps to handle serializing and deserializing strongly-typed objects.
BefferedMediaTypeFormatter – It signifies a helper class to allow asynchronous formatter on top of the asynchronous formatter infrastructure.


## What is Serialization in C#?
 
Serialization in C# is the process of bringing an object into a form that it can be written on stream. It's the process of converting the object into a ( stream of bytes)form so that it can be stored on a file, database, or memory; or, it can be transferred across the network. Its main purpose is to save the state of the object so that it can be recreated when needed.
 
serialization![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/serialization-and-deserialization-in-c-sharp/Images/Serialization.PNG)

## What is model binding in web API?
 
Model Binding is the most powerful mechanism in Web API 2. It enables the response to receive data as per requester choice. i.e. it may be from the URL either form of Query String or Route data OR even from Request Body. It's just the requester has to decorate the action method with [FromUri] and [FromBody] as desired

## How does a model binder work?
Image result for model binding in web api
The model binding refers to converting the HTTP request data (from the query string or form collection) to an action method parameters. These parameters can be of primitive type or complex type.

## 10. Can we use Web API with traditional ASP.Net Forms?
A: Web API can easily be used with ASP.Net Forms. You can add Web API Controller and route in Application Start method in Global.asax file.

## 150.Web aPI filter
Filter Type	Interface	Class	Description
Simple Filter	IFilter	-	Defines the methods that are used in a filter
Action Filter	IActionFilter	ActionFilterAttribute	Used to add extra logic before or after action methods execute.
Authentication Filter	IAuthenticationFilter	-	Used to force users or clients to be authenticated before action methods execute.
Authorization Filter	IAuthorizationFilter	AuthorizationFilterAttribute	Used to restrict access to action methods to specific users or groups.
Exception Filter	IExceptionFilter	ExceptionFilterAttribute	Used to handle all unhandled exception in Web API.
Override Filter	IOverrideFilter	-	Used to customize the behaviour of other filter for individual action method.


## Advantages of using the IHttpActionResult:

It simplifies unit testing of controllers.
It moves the common logic for creating HTTP responses into separate classes.
It makes the controller action method clearer, by hiding the low-level details of constructing the response.
IHttpActionResult contains a single method, ExecuteAsync, which asynchronously creates an HttpResponseMessage instance.



There are two major cases for handling exceptions, the case where we are able to send an error response and the case where all we can do is log the exception. An example for the latter case is when an exception is thrown in the middle of streaming response content; in that case it is too late to send a new response message since the status code, headers, and partial content have already gone across the wire, so we simply abort the connection. Even though the exception can't be handled to produce a new response message, we still support logging the exception. In cases where we can detect an error, we can return an appropriate error response as shown in the following:

## C# Example for IHttpActionResult

Copy
public IHttpActionResult GetProduct(int id)
{
    var product = products.FirstOrDefault((p) => p.Id == id);
    if (product == null)
    {
        return NotFound();
    }
    return Ok(product);
}


## When to Use Put and When Patch?
Let's start with both a simple and a slightly simple statement.

When a client needs to replace an existing Resource entirely, they can use PUT. When they're doing a partial update, they can use HTTP PATCH.

For instance, when updating a single field of the Resource, sending the complete Resource representation can be cumbersome and uses a lot of unnecessary bandwidth. In such cases, the semantics of PATCH make a lot more sense.

Another important aspect to consider here is idempotence. PUT is idempotent; PATCH can be idempotent but isn't required to be. So, depending on the semantics of the operation we're implementing, we can also choose one or the other based on this characteristic.



## HHTPPUT and HHTTP POST


PUT- Create/Update new source; idempotent
POST - Create new resource ; non idempotent

Idemmpotent- The value doesnt change Eg: x=4 ; Ir request URL and response url is same then it is idempotent: cust od will be generated by client/user; Client already knows the customer id and that customer exists; If cust id exists then it updates if customer id not exists it creates a new customer  id with value 1001
non-Idem potenet - The value keeps changing Eg x=x++ ; If req url and response url are different; customer id will be generated by server:


-------Webapi---------------
1.
## What is webapi?

The ASP.NET Web API is an extensible framework for building HTTP based services(RESTful services) that can be accessed in different applications on different platforms such as web, windows, mobile etc.
It supports http protocol.
It sends data as  a response(JSON/XML/Other format)

ASP.NET Web API is a framework that helps you to build services by making it easy to reach a wide range of clients including browsers, mobiles, tablets, etc.
Web API receives requests from different types of client devices like mobile, laptop, etc, and then sends those requests to the webserver to process those requests and returns the desired output to the client.

## 2. Which protocols are supported by webApi and Wcf?
WCF supports HTTP, UDP, and custom transport protocol whereas Web API supports only HTTP protocol.

## 3.diff between httpput nd httppost?
HTTPGet method creates a query string of the name-value pair whereas HTTPPost method passes the name and value pairs in the body of the HTTP request.
HTTPGet method is default whereas you need to specify HTTPPost attribute if you are posting data using HTTPPost method.


HTTPPUT- add and update records
HTTPPost- add new records
HTTPdelete - Deleting records
HTTP get- read records
HTTPPATCH- update records partially 

HTTP PUT- IDempotent (IF request url is same as response url)(ID generated by client Ex:ID=1001, if records already available then update, if no record for that ID then create )
HHTP Post - non idempotent(If req and response url is different)(ID is generatd by server during creation of resoucrce)

Add a new resource -POST
Update a new resource - PUT
CLient generated ID - PUT

HTTPPUT- Full updates
HTTPPATCH- Customised updates

## 4. What did create method will return in case of web api. 
HTTPStatus code:
OK: 200(Success)
Created: 201(Successful creation of data)
BadRequest: 400(This is used for Bad Request. If you enter something wrong or you missed some required parameters, then the request would not be understood by the server, and you will get 400 status code.)
401: This is used for Unauthorized Access. If the request authentication failed or the user does not have permissions for the requested operations
NotFound: 404(This will come if the Data Not Found.)
InternalServerError: 500
 

## 5.Action Method Return Type
Void- 204 "No Content" status code as a response when you send HTTP DELETE request 
Primitive type or Complex type
HttpResponseMessage-Convert directly to an HTTP response message.
IHttpActionResult - Call ExecuteAsync to create an HttpResponseMessage, then convert to an HTTP response message.

## 6.Web API Filter attribute


Filter Type	Interface	Class	Description
Simple Filter	IFilter	-	Defines the methods that are used in a filter
Action Filter	IActionFilter	ActionFilterAttribute	Used to add extra logic before or after action methods execute.
Authentication Filter	IAuthenticationFilter	-	Used to force users or clients to be authenticated before action methods execute.
Authorization Filter	IAuthorizationFilter	AuthorizationFilterAttribute	Used to restrict access to action methods to specific users or groups.
Exception Filter	IExceptionFilter	ExceptionFilterAttribute	Used to handle all unhandled exception in Web API.
Override Filter	IOverrideFilter	-	Used to customize the behaviour of other filter for individual action method.

## 7. There are 4 common methods of Web API Authentication:
HTTP Authentication Schemes (Basic & Bearer)
API Keys
OAuth (2.0)
OpenID Connect

 
8.WEB API create function error message type in case of parameter casting error and database layer error
 
-----------------------------## C#-yield

## What is Thread? 
A thread is defined as the execution path of a program. Threads are lightweight processes. 
When a C# program starts execution, the main thread is automatically created. The threads created using the Thread class are called the child threads of the main thread. 
The Abort() method is used for destroying threads.
.NET Framework has thread-associated classes in System.Threading namespace.  A Thread is a small set of executable instructions.
In .NET Core, the common language runtime (CLR) plays a major role in creating and managing threads lifecycle. In a new .NET Core application, the CLR creates a single foreground thread to execute application code via the Main method. This thread is called primary or main thread.

 But in a single processor machine, only one thread can execute at a time. The rest of the threads have to wait until the processor becomes available. Creating more than a few threads on a single processor machine may create a resource bottleneck if not managed properly. Ideally, you want a couple of threads per processor. In the case of dual core processors, having 4 threads is ideal. In the case of a quad core processor, you can create up to 8 threads without noticing any issues.



GET	Get()
get()
GET()
GetAllStudent()
*any name starting with Get *	Retrieves data.
POST	Post()
post()
POST()
PostNewStudent()
*any name starting with Post*	Inserts new record.
PUT	Put()
put()
PUT()
PutStudent()
*any name starting with Put*	Updates existing record.
PATCH	Patch()
patch()
PATCH()
PatchStudent()
*any name starting with Patch*	Updates record partially.
DELETE	Delete()
delete()
DELETE()
DeleteStudent()
*any name starting with Delete*	Deletes record.

*****************************SQL

1.	SQL server nolock
The NOLOCK hint allows SQL to read data from tables by ignoring any locks and therefore not being blocked by other processes. This can improve query performance, but also introduces the possibility of dirty reads.

3.	SQL query to find out duplicate records

SELECT OrderID, COUNT(OrderID)
FROM Orders
GROUP BY OrderID
HAVING COUNT(OrderID)>1

4. how do we retrieve the top 10 best selling products.
product - pid, price
Order- Oid,Pid , Qty

select top 5 P.ID, sum(Quantity)
from customer_invoice
group by P.Id
Order by sum(Quantity) desc


2.	## SQL groupby and partition by:
A group by normally reduces the number of rows returned by rolling them up and calculating averages or sums for each row. partition by does not affect the number of rows returned, but it changes how a window function's result is calculated.


2.1	SQL - Difference between group by and partition by
1.We get a limited number of records using the Group By clause
We get all records in a table using the PARTITION BY clause.


Student Name, Subjcolumn:  Subj1,sub2,sub3

2.2	Group by ex1: List of students and total

select studentname, sum(subj)as total
from studenttable
groupby studename

output:

John 300
jac 200

Group by ex 2:
SELECT Customercity, 
       AVG(Orderamount) AS AvgOrderAmount, 
       MIN(OrderAmount) AS MinOrderAmount, 
       SUM(Orderamount) TotalOrderAmount
FROM [dbo].[Orders]
GROUP BY Customercity;

2.3	PArtition by: 

SELECT Customercity, 
       CustomerName, 
       OrderAmount, 
       AVG(Orderamount) OVER(PARTITION BY Customercity) AS AvgOrderAmount, 
       MIN(OrderAmount) OVER(PARTITION BY Customercity) AS MinOrderAmount, 
       SUM(Orderamount) OVER(PARTITION BY Customercity) TotalOrderAmount
FROM [dbo].[Orders];

Chicago Roland 300
Chicago John 280
Austin Edward 250
Austin  Ray 200
Austin  stella 200



1.---------------## How you do Unit testing in last project?

Positive and negative scearios. 
Changes that I made that doesnt affects the existing functionality.

Search page functionality that fetches list of records same as before 

2.---------------## How to deal with issues which are reproducible at QA but not on Dev.?
- Database pointed to QA and Dev are same
- any recent deployment in QA causes the issue
- Check for timeline from when the issue has been reporoduced in QA

3---------------## What questions you would ask the product owner during the grooming session. 
About user experience on recently moved tickets/ recently deployed items
If there is any performance issues 
Functionality enhancement can be done for better user experience
Are there security aspects we need to take into account?
Where do we see dependencies with other user stories or teams?

4.-------------## How you were working in agile and grooming sessions takes place. 
1.Scrum master , Business analyst, alongwith the team 

2.If it any critical incident happened for the day , that will be discussed at first 
3. Current spring assigned JIRAS, if any clarifications and demos that will be discussed
4. LAst few mins for grooming the pending ungroomed tickets  for the tickets which needs to work on next sprint

5______________Solera---------------------------------
About yourself and the previous projects?
Solera Inc, lot of applications, claim for car insurance and repair 
One maaco vehicle repair category : 
Retail-> direct customer to bodyshop
Trade nd fleet -> through agency'
Insurance -> claim for insu
Warranty-> 1year warranty 


Paint:
spot-> One o the parts repain in car GLcode
Overall-> car paint materials related to GL code


Vendor
supply car parts 

weekly status business report:
wsbr report
saturday-friday List of sale n repair and profit 

date in and dateout - vehicle repair completed
comppleted-> customer taken 

Estimates:
Import estimates by  body shop for trand n fleet nd insurance
**************************************

1.	## c# yield

 https://www.youtube.com/watch?v=4fju3xcm21M
control moves from caller to source and source back to caller to and fro.
USe of yield keyword is for stateful custom iteration
main()
{
MyList.Add(1);
MyList.Add(2)
foreach(int i in Filter())
{
console.WriteLine(i);
}
console.REadLine();
IEnumerable<int> Filter()
{
foreach(int i in MyList)
{
if(i>3)
{
yield return i;
}
}
}
You use a yield return statement to return each element one at a time.

You can use a yield break statement to end the iteration.
Stateful custom iteration

The yield contextual keyword actually does quite a lot here.

The function returns an object that implements the IEnumerable<object> interface. If a calling function starts foreaching over this object, the function is called again until it "yields". This is syntactic sugar introduced in C# 2.0. In earlier versions you had to create your own IEnumerable and IEnumerator objects to do stuff like this.

-------------------
2. task vs thread
https://www.youtube.com/watch?v=No7QqSc5cl8

Threading:parallel code execution. It helps in execute programming code parallely
1.foreground thread: If the main function quits, foreground Threads run until it completes its task
2.Backgroundthread: If main function quits, background thread also stop executing (obj1.ISBackground= true) 

If i have multiple function and to run this logic parallely using thread.
Main(){
Thread obj1 - new Thread(Func1);
Thread obj2 = new Thread(Func2);
obj1.Start();
obj2.Start();
}



Threads : have core affinity: Once the thread runs on one core it always runs on that core.

If am running one million iteration method in for loop of a method. Core processor should get optimally utilized. 
Performance monitoring tool .If I have 2 core processor. 1/2 million in core 1 and another half million task should run in core2.
 

TPL: all the core processors are optimally utilized . TPL divides tasks, look for which of the processors currently loaded less and execute logic on those processors.
Benefits:
TPL encapsulates multicore execution.
TPL automatically does Thread pooling.


What is a Task in C# ?
.net framework provides System.Threading.Tasks.Task class to let you create threads and run them asynchronously.

Queuing a work item to a thread pool is useful, but there is no way to know when the operation has finished and what the return value is.

So thats the reason Microsoft Introduced the concept of Task.

Task is an object that represents some work that should be done.

The Task can tell you if the work is completed and if the operation returns a result, the Task gives you the result.
__________________________________

3.## c#- Linq anonymous object

Linq is a uniforming programming model for any kind of data access.
It enables you to query and manipulate data independently of datasources.
It is a query language which can query any datasourceand any transform

var myquery = from tempvar in objcountries
		where  tempvar =="India"
		select tempvar.countrycode;


anonymous linq objects:
 var result = tickets.GroupBy(t => t.EventName)
                    .Select(g  => new { 
                             EventName = g.Key, 
                             TicketCount = g.Sum(t => t.TicketCount), 
                             Price = g.Sum(t => t.Price)
                    });

foreach(var x in result)
     Console.WriteLine("EventName = {0}, TicketCount = {1}, Price = {2}"
                       , x.EventName , x.TicketCount , x.Price);

4.SOLID Principles is a coding standard that all developers should have a clear concept for developing software properly to avoid a bad design.
 

S - Single Responsibility Principle (known as SRP)
O - Open/Closed Principle
L - Liskov’s Substitution Principle
I - Interface Segregation Principle
D - Dependency Inversion Principle

O — Open/Closed Principle
This principle suggests that “classes should be open for extension but closed for modification”. What is means is that if the class A is written by the developer AA, and if the developer BB wants some modification on that then developer BB should be easily do that by extending class A, but not by modifying class A.
The easy example would be the RecyclerView.Adapter class. Developers can easily extend this class and create their own custom adapter with custom behaviour without modifying the existing RecyclerView.Adapter class.

_-------------------Code


2.
public static char FirstNonRepeatedCharInString (string str)  
{  
    int i, j;  
    bool isRepeted = false;  
    char[] chars = str.ToCharArray();  
    for (i=0; i<chars.Length;i++)  
    {  
        isRepeted = false;  
        for (j=0;j<chars.Length;j++)  
        {  
            if ((i!=j) && (chars[i]==chars[j]))  
            {  
               isRepeted = true;  
               break;  
             }  
         }  
         if (isRepeted ==false)  
         {  
            return chars[i];  
          }  
      }  
      return ' ';  
   }  

## 3. CTE:

WITH myCTE as
(
select statement
)
select * from myCTE

Ex2:

With CTE1 as
(sql query),
CTE2 as
(sql query )
select cte1 
Union 
selet CTE2




-----------------------------------


## How does the Token-Based Authentication work?
In order to understand how the token based authentication works, please have a look at the following diagram.
https://dotnettutorials.net/wp-content/uploads/2018/11/How-does-the-Token-Based-Authentication-work.png

How does the Token-Based Authentication work

The Token-Based Authentication works as Follows:

The user enters his credentials (i.e. the username and password) into the client (here client means the browser or mobile devices, etc).
The client then sends these credentials (i.e. username and password) to the Authorization Server.
Then the Authorization Server authenticates the client credentials (i.e. username and password) and generates and returns an access token. This Access Token contains enough information to identify a user and also contains the token expiry time.
The client application then includes the Access Token in the Authorization header of the HTTP request to access the restricted resources from the Resource Server until the token is expired.

https://www.c-sharpcorner.com/article/token-based-authentication-using-web-api-2-owin-and-identity/


## Struct vs Class
Struct

The struct is value type in C# and it inherits from System.Value Type.
Struct is usually used for smaller amounts of data.
Struct can't be inherited to other type.
A structure can't be abstract.
Class

The class is reference type in C# and it inherits from the System.Object Type.
Classes are usually used for large amounts of data.
Classes can be inherited to other class.
A class can be abstract type.
We can create a default constructor.

## Why to use finally block in C#?

Answer
Finally block will be executed irrespective of exception. So while executing the code in try block when exception is occurred, control is returned to catch block and at last finally block will be executed. So closing connection to database / releasing the file handlers can be kept in finally block.



## C# program to count no of lines, words,characters and paragraphs in a text file 


## How to register an exception filter globally?
One can register exception filter globally using following code:
GlobalConfiguration.Configuration.Filters.Add (new MyTestCustomerStore.NotImplExceptionFilterAttribute())


## How to handle errors in Web API?
Web API generally provides greater flexibility in terms of handling errors. Exception handling is a technique that is used to handle run-time errors in application code. One can use HttpResponseException, HttpError, Exception filters, register exception filters, Exception handlers to handle errors. Exception filter can be used to identify unhandled exceptions on actions or controllers, exception handlers can be used to identify any type of unhandled exception application-wide, and HttpResponseException can be used when there is the possibility of an exception.

What do you mean by Caching and What are its types?
Caching is basically a technique or process of storing data somewhere or in the cache for future requests. The cache is a temporary storage area. Caching keeps all frequently or recently accessed files or data in the cache memory and accesses them from the cache itself rather than actual address of data or files. The cache interface simply improves the storage mechanism for request/response object pairs that are being cached.

## Advantages of Caching:

It is considered the best solution to ensure that data is served where it is needed to be served that too at a high level of efficiency which is best for both client and server.
It delivers web objects faster to the end-user.
It reduces load time on the website server.
It leads to faster execution of any process.
It decreases network costs.
Types of Caching:
There are basically three types of caching as given below:

Page Caching
Data Caching
Fragment Caching


## What is ASP.NET Web API routing?
Routing is the most important part of ASP.NET Web API. Routing is a way how Web API matches a URI to an action. It is basically a process that decides which action and controller should be called. The controller is basically a class that handles all HTTP requests. All public methods of controllers are basically known as action methods or just actions. Whenever a Web API framework receives any type of request, it routes that request to action. 

There are basically two ways to implement routing in Web API as given below:
Convention-based routing: Web API supports convention-based routing. In this type of routing, Web API uses route templates to select which controller and action method to execute. 

Attribute-based routing: Web API 2 generally supports a new type of routing known as attribute routing. As the name suggests, it uses attributes to define routes. It is the ability to add routes to the route table via attributes. 

## How to unit test Web API?
Using Web API tools like Fiddler, we can perform unit testing in Web API. Fiddler is basically a free debugging proxy for any browser that can be used to compose and execute various HTTP requests to Web API and check HTTP response. It is simply used for testing restful web services. It allows one to inspect and check both incoming and outgoing data to monitor and modify requests and responses before the browser receives them.  Below is given some setting that is needed to be done fiddler:

Fiddler – Compose Tab -> Enter Request Headers -> Enter Request Body and then execute.


## What is the difference between method hiding and method overriding in C#?
In method overriding, when base class reference variable pointing to the object of the derived class, then it will call the overridden method in the derived class. In the method hiding, when base class reference variable pointing to the object of the derived class, then it will call the hidden method in the base class.
Method hiding  is also known as Method Shadowing
In method hiding, you can hide the implementation of the methods of a base class from the derived class using the new keyword. Or in other words, in method hiding, you can redefine the method of the base class in the derived class by using the new keyword.



## In Call by value, a copy of the variable is passed whereas in Call by reference, a variable itself is passed


Program to remove particular index position 
public string Remove(int StartIndex)  
or
public string Remove(int StartIndex, int count)



// C# program to illustrate the
// public string Remove(int StartIndex, int count)
using System;

class Geeks {

	// Main Method
	public static void Main()
	{

		// original string
		String str = "GeeksForGeeks";

		Console.WriteLine("Given String : " + str);

		// delete the string from index 2 to length 4
		Console.WriteLine("New String1 : " + str.Remove(2, 4));

		// delete the string from index 5 to length 3
		Console.WriteLine("New String2 : " + str.Remove(5, 3));
	}
}
Given String : GeeksForGeeks
New String1 : GeorGeeks
New String2 : GeeksGeeks


## What is two way data binding in Angular 8?
The two-way binding has a feature to update data from component to view and vice-versa. In two-way databinding, automatic synchronization of data happens between the Model and the View. Here, change is reflected in both components.
Angular's two-way binding syntax is a combination of square brackets and parentheses, [()]. The [()] syntax combines the brackets of property binding, [], with the parentheses of event binding, (), as follows.

src/app/app.component.html
content_copy
<app-sizer [(size)]="fontSizePx"></app-sizer>


## Program to count no of line in a text file:

Using File.ReadAllLines
A very simple way to obtain a line count for a text file is using the ReadAllLines method. This method reads an entire text file into an array of strings. Each string represents a single line of text, so reading the Length property of the array returns the total line count. Although simple, you should use this with care as loading very large files will use a lot of memory unnecessarily. It is also possible that there will not be enough memory available to load the entire text, causing an exception to be thrown.

int count = File.ReadAllLines(@"c:\Test\TextFile.txt").Length;


## Program to count no of words in a text file:
using System;  
                      
public class CountWordFile  
{      
    public static void Main()  
    {  
        String line;  
        int count = 0;  
          
        //Opens a file in read mode  
        System.IO.StreamReader file = new System.IO.StreamReader(@"data.txt");    
              
        //Gets each line till end of file is reached  
        while((line = file.ReadLine()) != null){  
            //Splits each line into words  
            String[] words= line.Split(' ');  
            //Counts each word  
            count = count + words.Length;  
        }  
          
        Console.WriteLine("Number of words present in given file: " + count);  
        file.Close();  
    }  
}  
Output:

Number of words present in given file: 63
===============================

## How to call interface with same method name ?

Through Explicit interface implementation

using System;  
interface I1  
{  
    void Hello();  
}  
interface I2 
{  
    void Hello();  
}  
class Test : I1, I2  
{  
    void I1.Hello()  
    {  
        Console.WriteLine("Hello to all-I1");  
    }  
    void I2.Hello()  
    {  
        Console.WriteLine("Hello to all-I2");  
    }  
}  
public class interfacetest  
{  
    public static void Main()  
    {  
        I1 Obj1 = new Test();  
        Obj1.Hello();  
        I2 Obj2 = new Test();  
        Obj2.Hello();  
    }  
}
Note: So in your example, you are calling the "Hello" method on the "Test" class. However, Test implements both Hello functions. Therefore, it can be treated as both for one object. So you need to assign an object of that class to a variable defined as that specific interface.

Now press F5 to execute it.

![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/UploadFile/rohatash/inherit-multiple-interfaces-with-the-same-method-name-in-C-Sharp/Images/Interface-3.jpg)

93.	##  2types of DataType:
###  Value type :
1.They holds data directly 2.It is stored in stack memory 3.It cannot be null
### Reference Type:
 1.They doesnt hold the data directly.They hold the address on which the actual data present. 2.It is stored in heap memory 3.It can work with null reference type
## Value type

bool
byte
char
decimal
double
enum
float
int
long
sbyte
short
struct
uint
ulong
ushort

### The followings are reference type data types:

String
Arrays (even if their elements are value types)
Class
Delegate


## Why string is reference data type?
So String is a Reference type, because its does not have default allocation size


## PAss by value vs pass by reference



## What is difference between .NET Core and .NET Framework?
Net Core does not support desktop application development and it rather focuses on the web, windows mobile, and windows store. . Net Framework is used for the development of both desktop and web applications as well as it supports windows forms and WPF applications.

 NET Core is Cross-Platform.
. NET Core is Open Source.

## HTTPS is HTTP with encryption. The difference between the two protocols is that HTTPS uses TLS (SSL) to encrypt normal HTTP requests and responses. As a result, HTTPS is far more secure than HTTP


## A Clustered index is a type of index in which table records are physically reordered to match the index. A Non-Clustered index is a special type of index in which logical order of index does not match physical stored order of the rows on disk.

 In a non-clustered index, the leaf pages of the index do not contain any actual data, but instead contain pointers to the actual data.

## A web service is a web application which is basically a class consisting of methods that could be used by other applications. It also follows a code-behind architecture such as the ASP.NET web pages, although it does not have a user interface