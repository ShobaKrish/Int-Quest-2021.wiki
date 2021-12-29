
## 1. Singleton class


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
1.Singleton class

a class has only one instance in the program that provides a global point of access to it. In other words, a singleton is a class that allows only a single instance of itself to be created and usually gives simple access to that instance.
 

2.The following are the common characteristics of a singleton pattern.
Private and parameterless single constructor
Sealed class.
Static variable to hold a reference to the single created instance
A public and static way of getting the reference to the created instance.



Static vs sealed vs singletonpattern 
1.Static is a sealed class (cannot be inherited)
2. Sealed class cannot be inherited
3.Singleton pattern is a sealed class

Singleton Class instance can be passed as a parameter to another method whereas static class cannot

 a static class can’t be instantiated.Means you can't create instance of          any static class
you cannot use the new keyword to make a variable of that class type.
you access the static class members by using class name.
.Static is a sealed class (cannot be inherited)
Static class also cannot inherit from other classes


Sealed class can be instantiated.
It can inherit from other classes.
It cannot be inherited.




When you use static class:
A static class can be used as a convenient container for sets of methods that just operate on input parameters and do not have to get or set any internal instance fields. For example, in the .NET Class Library, the static System.Math class contains methods that perform mathematical operations, without any requirement to store or retrieve data that is unique to a particular instance of the Math class. That is, you apply the members of the class by specifying the class name and the method name, as shown in the following example.

C#

Copy
double dub = -3.14;  
Console.WriteLine(Math.Abs(dub));  
Console.WriteLine(Math.Floor(dub));  
Console.WriteLine(Math.Round(Math.Abs(dub)));  
  
// Output:  
// 3.14  
// -4  
// 3  
--------------------------------------------------

## 2. Iqueryable and Ienumerable diff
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

-------------


## 3.Linq left join
 using System.Collections.Generic;
namespace LINQJoin
{
    public class Employee
    {
        public int ID { get; set; }
        public string Name { get; set; }
        public int AddressId { get; set; }

        public static List<Employee> GetAllEmployees()
        {
            return new List<Employee>()
            {
                new Employee { ID = 1, Name = "Preety", AddressId = 1},
                new Employee { ID = 2, Name = "Priyanka", AddressId =2},
                new Employee { ID = 3, Name = "Anurag", AddressId = 0},
                new Employee { ID = 4, Name = "Pranaya", AddressId = 0},
                new Employee { ID = 5, Name = "Hina", AddressId = 5},
                new Employee { ID = 6, Name = "Sambit", AddressId = 6}
            };
        }
    }

    public class Address
    {
        public int ID { get; set; }
        public string AddressLine { get; set; }

        public static List<Address> GetAddress()
        {
            return new List<Address>()
            {
                new Address { ID = 1, AddressLine = "AddressLine1"},
                new Address { ID = 2, AddressLine = "AddressLine2"},
                new Address { ID = 5, AddressLine = "AddressLine5"},
                new Address { ID = 6, AddressLine = "AddressLine6"},
            };
        }
    }
}
![](https://dotnettutorials.net/wp-content/uploads/2019/06/c-users-pranaya-pictures-inner-join-using-group-j.png)
![](https://dotnettutorials.net/wp-content/uploads/2019/06/c-users-pranaya-pictures-defaultifemplty-in-outer.png)
using System.Linq;
using System;
namespace LINQJoin
{
    class Program
    {
        static void Main(string[] args)
        {
            var QSOuterJoin = from emp in Employee.GetAllEmployees()
                              join add in Address.GetAddress()
                              on emp.AddressId equals add.ID                               
                              into EmployeeAddressGroup
                              from address in EmployeeAddressGroup.DefaultIfEmpty()
                              select new {emp, address };
            
            foreach (var item in QSOuterJoin)
            {
                Console.WriteLine($"Name : {item.emp.Name}, Address : {item.address?.AddressLine} ");
            }

            Console.ReadLine();
        }
    }
}
## 4. Odata in Web api 
Explain oData with ASP.Net Web API. A: OData is the acronym for Open Data Protocol. It is a Rest-based data access protocol. OData provides a way to manipulate data by making use of CRUD operation. ASP.Net Web API supports OData V3 and V4.

To use OData in ASP.Net Web API, you would need an OData package. You have to run the below command in the Package Manager Console.

Install-Package Microsoft.AspNet.Odata

## 5.Action Filter
 An action filter is an attribute that you can apply to a controller action -- or an entire controller -- that modifies the way in which the action is executed

Filter in WebaPI

Filters are actually attributes that can be applied on the Web API controller or one or more action methods

Filter Type	Interface	Class	Description
Simple Filter	IFilter	-	Defines the methods that are used in a filter
Action Filter	IActionFilter	ActionFilterAttribute	Used to add extra logic before or after action methods execute.
Authentication Filter	IAuthenticationFilter	-	Used to force users or clients to be authenticated before action methods execute.
Authorization Filter	IAuthorizationFilter	AuthorizationFilterAttribute	Used to restrict access to action methods to specific users or groups.
Exception Filter	IExceptionFilter	ExceptionFilterAttribute	Used to handle all unhandled exception in Web API.
Override Filter	IOverrideFilter	-	Used to customize the behaviour of other filter for individual action method.

## 6.CORS
Cors browser in WebAPI? Request from different domain throws error because of security reason Access control - Allow origin is the property of the browser that restricts the request from different domains. Using cors browser , we are allowed to pass request from different domains.
**------------Cors ** https://www.c-sharpcorner.com/article/enable-cors-in-asp-net-webapi-2/
We are sending 3 AJAX requests to get the response from WebService:
same domain, other domain(domain1.com), other domain(domain2.com) with CORS enabled. 1.When the Request comes from same domain, it works perfectly. 2.When the Request comes from some other domain(domain1.com), it throws an error. It means, the browser has a property called Access-Control-Allow-Origin which restricts the requests from different domains for security purposes. So, we need to enable CORS to accomplish the request. 3.From the above discussion, we need to enable CORS in Server-to-Server requests. Request comes from the other domain, it works perfectly because CORS is enabled.

![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/enable-cors-in-asp-net-webapi-2/Images/CORS.png)


## 7.Rank
## 8.Rownumber
================
## Rank (Second highest salary)

select EMPID, Name,Salary,  
RANK() over (order by Salary desc) as _Rank,  
DENSE_RANK () over (order by Salary desc) as DenseRank ,  
ROW_NUMBER() over (order by Salary desc) as RowNumber from Employee

![Rank ](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/rank-denserank-and-rownumber-functions-in-sql-server/Images/image003.jpg)



NTILE(N)

It divides the number of rows as per specified partition and assigns unique value in the partition.
SELECT *, 
       NTILE(2) OVER(
       ORDER BY Marks DESC) Rank
FROM ExamResult
ORDER BY rank;![](https://www.sqlshack.com/wp-content/uploads/2019/07/ntilen-sql-rank-function.png)
====================



## 9. Rows to columns using Pivot
## 10.Types of normalisation
 

“Database normalization is the process of restructuring a relational database in accordance with a series of so-called normal forms in order to reduce data redundancy and improve data integrity.  
 

Database normalization
Database Normalization is a process and it should be carried out for every database you design. The process of taking a database design, and apply a set of formal criteria and rules, is called Normal Forms.

The database normalization process is further categorized into the following types:

First Normal Form (1 NF)
Second Normal Form (2 NF)
Third Normal Form (3 NF)
Boyce Codd Normal Form or Fourth Normal Form ( BCNF or 4 NF)
Fifth Normal Form (5 NF)
Sixth Normal Form (6 NF)


## 11.Union ,Unionall diff
## 12.PAss data between one comp to another (Input and Output)
## 13.LAzy loading and where it si implemented and syntax (Keyword)
## 14.Purpose of constructor
The main use of constructors is to initialize the private fields of the class while creating an instance for the class. When you have not created a constructor in the class, the compiler will automatically create a default constructor of the class


## 15. Directives and types
## 16. dependency injecton:

DI is a design pattern and with the help of this, we will develop a loosely coupled code.
We can develop DI with different ways,

Constructor Injection
Property Injection
Method Injection

In the folder BusinessLayer, make a class- SchoolBusinessLayer.cs and one interface- ISchoolBusinessLayer.cs
SimilarinDataAccessLayer. Make a class- SchoolDataAccessLayer.cs and one interface- ISchoolDataAccesslayer.cs.

Throughout the project development, we never created any object. We communicated with one layer and another with the help of an interface.

Implement this method in SchoolBusinessLayer.cs. This method gets data from DataAccessLayer.

For this, in Constructor of SchoolBusinessLayer, inject ISchoolDataAccessLayer.

![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/implement-dependency-injection-in-web-api/Images/ISchoolDataAccessLayer.jpg)
-----------------------------



 

Factory design pattern:
 “A factory is an object which is used for creating other objects”. 
As per the definition of Factory Design Pattern, the Factory Design Pattern create an object without exposing the object creation logic to the client and the client refers to the newly created object using a common interface.

----------------------------------------------------------------ans----------------------------

## SOLID principles are the design principles that enable us to manage most of the software design problems.
pROVIDE US THE WAY TO MOVE FROM TIGHTLY COUPLED TO LOOSELY COUPLED

S: Single Responsibility Principle (SRP)
O: Open closed Principle (OCP)
L: Liskov substitution Principle (LSP)
I: Interface Segregation Principle (ISP)
D: Dependency Inversion Principle (DIP)

Single Responsibility Principle (SRP)
It says that every class should have single responsibility. A class should not have more than one reason to change.

Example

Suppose, you have created a class XmlValidator for XML validation, which has the responsibility to validate XML.

If there is a need to update XML, then a separate class should be created for the same. XmlValidator class should not be used for updating XML. 

public class XmlValidator   
    {  
  
        public void Validate()  
        {  
  
              
        }  
         
    }   
For updating a new class, it should be created. 

public class XmlUpdate  
    {  
  
        public void DoUpdate()  
        {  
  
  
        }  
  
  
    }

-------------

## Open Close Principle (OCP)
A class should be open for an extension and closed for the modification.

Example

Suppose, we have a class name Customer, which has a property InvoiceNumber, which has an integer type 

public class Customer  
    {  
        public int InvoiceNumber  
        {  
            get;  
            set;  
  
        }  
    }   
In the future, if the requirement changes now, InvoiceNumber should be alphanumeric rather than only an integer. Hence, in this case, you should create a subclass CustomerNew with a same property but different datatype rather than modifying the previous one. 

public class CustomerNew : Customer  
    {  
  
        public new String InvoiceNumber  
        {  
            get;  
            set;  
  
        }  
    }

-------

## Liskov Substitution Principle (LSP)
A parent object should be able to replace its child during runtime polymorphism.

Example

Suppose, you have two classes, Cooler and Fan, both are inherited from a common interface named ISwitch, which has three methods- On, Off and Regulate. 


public interface ISwitch  
    {  
        void On();  
        void Off();  
    }  
  
    public class Cooler : ISwitch  
    {  
        public void On()  
        {  
              
        }  
        public void Off()  
        {  
  
        }  
  
        public void Regulate()  
        {  
  
        }  
  
    }  
  
    public class Fan : ISwitch  
    {  
        public void On()  
        {  
  
        }  
  
        public void Off()  
        {  
  
        }  
        public void Regulate()  
        {  
  
        }  
  
    }  
  
    public class MainClass  
    {  
        public void AddObject()  
        {  
            List<ISwitch> Switch = new List<ISwitch>();  
            Switch.Add(new Cooler());  
            Switch.Add(new Fan());  
            
            foreach (var o in Switch)  
            {  
                o.Regulate();  
            }  
        }  
    }   
Everything was fine until a new class introduced for same interface named Bulb, which has only two methods On and Off. It does not have Regulate method. Thus Bulb class is given below. 

public class Bulb : ISwitch  
    {  
        public void On()  
        {  
  
        }  
  
        public void Off()  
        {  
  
        }  
        public void Regulate()  
        {  
            throw new NotImplementedException();  
        }  
  
    }   
Now, AddObject method will be updated, as shown below. 

public void AddObject()  
        {  
            List<ISwitch> Switch = new List<ISwitch>();  
            Switch.Add(new Cooler());  
            Switch.Add(new Fan());  
            Switch.Add(new Bulb());            
  
            foreach (var o in Switch)  
            {  
                o.Regulate();  
            }  
        }   
In this case, Regulate method will throw an error.

One horrible solution to this problem is to put an if condition. 

foreach (var o in Switch)  
            {  
  
if(o is Bulb)  
    continue;  
  
                o.Regulate();  
            }   
This is an example of bad design, if above condition is used somewhere, it clearly means that there is a violation of LSK principle. 


## Interface Segregation Principle (ISP)
Client specific interfaces are better than general purpose interfaces.

Suppose, we have one interface for clicking.


public interface IClick{   
    void onClick(Object obj);  
}  

As time passes, new requirement comes for adding one more function onLongClick. You need to add this method in already created interface.


public interface IClick{   
    void onClick(Object obj);  
    void onLongClick(Object obj);  
}  

After some time, one new requirement comes for adding function for touch also and you need to add the method in the same interface


public interface IClick{   
    void onClick(Object obj);  
    void onLongClick(Object obj);  
    void onTouch(Object obj);  
}  

At this point, you need to decide to change the name of interface too because touch is different than click.

In this way, this interface becomes a problem—generic and polluted. At this stage, ISP comes into play. 

Why Generic Interface creates problem?
Suppose, some clients need only onClick function and some need only onTouch function, then one will be useless for both. Hence ISP gives the solution, which splits the interface into two interfaces.

ITouch and IClick. The client which has required onClick can implement IClick, which needs onTouch. It can implement ITouch and when it needs both, it can implement both.


public interface IClick{   
    void onClick(Object obj);  
    void onLongClick(Object obj);  
}  
  
public interface ITouch{   
    void onClick(Object obj);  
    void onTouch(Object obj);  
}

---------------


## Dependency Inversion Principle (ISP)
It states two points, where the first point is a higher level module, which should not depend on a low level module. Both should depend on abstraction. The second point is abstraction, which should not depend on detail. 
Detail should depend on abstraction.

In other words, no object should be created inside a class. They should be passed or injected from outside. When it  is received, it will be an interface rather than a class.

This is also a bad design. 

class Student  
{  
    // Handle to EventLog writer to write to the logs  
    LogWriter writer = null;  
Public Student(LogWriter writer)  
    {  
  
     This.writer = writer;  
}  
    // This function will be called when the student has problem  
    public void Notify(string message)  
    {  
        writer.Write(message);  
    }  
}   
The written classes given above are bad designs because in the case of a change in LogWrite, you have to disturb Student class. We should use an interface inside Student instead of a class.

With Dependency Injection, the code is given, as shown below. 

class Student  
{  
    // Handle to EventLog writer to write to the logs  
    ILogWriter writer = null;  
Public Student(ILogWriter writer)  
    {  
  
      This.writer = writer;  
}  
    // This function will be called when the student has problem  
    public void Notify(string message)  
    {  
        writer.Write(message);  
    }  
}  

SOLID: 

Single responsibility principle-Every software module should have only one reason to change.”

To simplify the coding process, we choose 3-layer architecture to implement this project. Our application includes three layers: API, Application, Entity, and Infrastructure (a.k.a. Data Access Layer).
![](https://media.enlabsoftware.com/wp-content/uploads/2021/09/07143401/Project-Structure-Modules-in-SOLID-principles-in-C.png)
As you can see in the above screenshot, each layer is designed for one responsibility:

API: Handle requests from clients.
Application: Process business logic.
Data Access Layer: 
Entities: POCO classes, construction, and model validation.
Infrastructure: Communicate with the database (Persistent Layer).
 

Open/Closed Principle
“Software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification.”


"Open for extension."
It means that the module’s behavior can be extended. When the requirements of the application change, you can extend the module with new behaviors that adapt to those changes.
"Closed for modification."
The source code of such a module is inviolate when you extend the module's behavior. You shouldn't refactor and modify the existing code for the module until bugs are detected. The reason is the source code has already passed the unit testing, so changing it can affect other existing functionalities.


Liskov Substitution Principle
“You should be able to use any derived class instead of a parent class and have it behave in the same manner without modification.”


This principle clearly states that when you have a parent class and a child class in your project, the child class can be a substitution of the parent class without changing the correctness of the application.

Interface Segregation Principle
“Clients should not be forced to implement interfaces they don't use. Instead of one fat interface, many small interfaces are preferred based on groups of functions, each one serving one submodule.”

Dependency Inversion Principle
It’s the last principle in SOLID and states two critical parts as follows:

High-level modules should not depend on low-level modules. Both should depend on abstractions (interface).
Abstractions should not depend upon details. Details should depend on abstractions.

------------------









