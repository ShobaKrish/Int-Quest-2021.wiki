## 1. Version of Web API
Web API 2 - Current	

.NET Framework 4.5

## Exception Handling in ASP.NET Web API

### HttpResponseException -The HttpResponseException type is a special case. This exception returns any HTTP status code that you specify in the exception constructor. For example, the following method returns 404, Not Found, if the id parameter is not valid.
public Product GetProduct(int id)
{
    Product item = repository.Get(id);
    if (item == null)
    {
        throw new HttpResponseException(HttpStatusCode.NotFound);
    }
    return item;
}

### Exception Filters - You can customize how Web API handles exceptions by writing an exception filter. An exception filter is executed when a controller method throws any unhandled exception that is not an HttpResponseException exception.
### Registering Exception Filters  -There are several ways to register a Web API exception filter:

By action
By controller
Globally

### HttpError -The HttpError object provides a consistent way to return error information in the response body. The following example shows how to return HTTP status code 404 (Not Found) with an HttpError in the response body.



## Exception filters

Exception filters implement the System.Web.Http.Filters.IExceptionFilter interface. The simplest way to write an exception filter is to derive from the System.Web.Http.Filters.ExceptionFilterAttribute class and override the OnException method.

Here is a filter that converts NotImplementedException exceptions into HTTP status code 501, Not Implemented:

C#

Copy
namespace ProductStore.Filters
{
    using System;
    using System.Net;
    using System.Net.Http;
    using System.Web.Http.Filters;

    public class NotImplExceptionFilterAttribute : ExceptionFilterAttribute 
    {
        public override void OnException(HttpActionExecutedContext context)
        {
            if (context.Exception is NotImplementedException)
            {
                context.Response = new HttpResponseMessage(HttpStatusCode.NotImplemented);
            }
        }
    }
}

There are several ways to register a Web API exception filter:

By action
By controller
Globally
To apply the filter to a specific action, add the filter as an attribute to the action:

C#

Copy
public class ProductsController : ApiController
{
    [NotImplExceptionFilter]
    public Contact GetContact(int id)
    {
        throw new NotImplementedException("This method is not implemented");
    }
}
To apply the filter to all of the actions on a controller, add the filter as an attribute to the controller class:

C#

Copy
[NotImplExceptionFilter]
public class ProductsController : ApiController
{
    // ...
}
To apply the filter globally to all Web API controllers, add an instance of the filter to the GlobalConfiguration.Configuration.Filters collection. Exception filters in this collection apply to any Web API controller action.

C#

Copy
GlobalConfiguration.Configuration.Filters.Add(
    new ProductStore.NotImplExceptionFilterAttribute());


 ## Conventional and attribute based routing:
Routing is how Web API matches a URI to an action. 
Web API 2 supports a new type of routing, called attribute routing. As the name implies, attribute routing uses attributes to define routes. 

public static class WebApiConfig
{
                public static void Register(HttpConfiguration config)
    {
        config.MapHttpAttributeRoutes();
    
                // school route
        config.Routes.MapHttpRoute(
            name: "School",
            routeTemplate: "api/myschool/{id}",
            defaults: new { controller="school", id = RouteParameter.Optional }
            constraints: new { id ="/d+" }
        );

                // default route
        config.Routes.MapHttpRoute(
            name: "DefaultApi",
            routeTemplate: "api/{controller}/{id}",
            defaults: new { id = RouteParameter.Optional }
        );
    }
}

## Can we self host Web API?
You can self-host a web API in your own host process. New applications should use OWIN to self-host Web API. See Use OWIN to Self-Host ASP.NET Web API 2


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



## How to migrate from Http to Https
Acquire & Install an SSL Certificate.


 
## 4.What are the types of HTTP Error?
HTTP ERROR 401 (UNAUTHORIZED) ...
HTTP ERROR 400 (BAD REQUEST) ...
HTTP ERROR 403 (FORBIDDEN) ...
HTTP ERROR 404 (NOT FOUND) ...
HTTP ERROR 500 (INTERNAL SERVER ERROR)

 
6.return type
#   Void
#   HttpResponseMessage
#  IHttpActionResult (new in Web API 2.0)
#  Some other data type

The interface IHttpActionResult contains one any only one method called “ExecuteAsync”. Here is the definition of the interface: 

public interface IHttpActionResult

{

    Task<HttpResponseMessage> ExecuteAsync(CancellationToken cancellationToken);

}  



## What is WCF ABC?
WCF ABC stands for Address, Binding, and Contract.

Address (Where)
WCF Address specifies to a specific location, where the service is hosted. A WCF Address is specified as a URI. URI’s first part specifies the transport protocol (HTTP, TCP, Net.pipe and MSMQ), and the other parts specify the host machine address and service path as shown in below fig.

WCF address example
Others sample Addresses are given below:

 
 http://www.mywebsite/MyService
 net.tcp://www.mywebsite/MyService
 net.pipe://www.mywebsite/MyPipeService
 net.msmq://www.mywebsite/MyMsMqService
Binding (How)
WCF binding specifies how the service and client will communicate with each other in terms of transport protocols and encoding (such as text or binary). WCF binding is a set of binding elements and each element specify, how the service and client will communicate with each other. Each binding must have at least one transport element and one message encoding element.


Contract (What)
WCF contract specifies what the service contains. WCF has five types of contracts: service contract, operation contract, data contract, message contract and fault contract. Each contract defines certain behavior.

[ServiceContract]  
public interface ITest  
{    
 [OperationContract]    
 string ShowMessage(string strMsg);  
}  
public class Service: ITest  
{    
 public string ShowMessage(string strMsg)    



## WCF vs web service
Web services support only one protocol- HTTP and HTTPS during communication, but WCF supports more protocols like- HTTP, TCP, and MSMQ that can be extended for a comprehensive solution, reliable session, and transactions. It signifies WCF is more adaptable to work together for a variety of software

The difference between WCF and ASMX or ASP.net web service is that ASMX is designed to send and receive messages using SOAP over HTTP only. While the WCF can exchange messages using any format over any transport protocol


## What are the various ways of hosting a WCF service?
There are four ways of hosting a WCF service.

 1. Self-Hosting
 1. Windows services hosting
 1. IIS hosting
 1. Windows Activation Services hosting (WAS)

## What are the ways to create a WCF Client?
There are two ways to create a WCF Client or calling a WCF Service as:

* WCF Proxy
* Channel factory

## Name the namespace that is used to access WCF service?

System.ServiceModel is used to access WCF service

## 19)   List out the types of binding available in WCF?

The types of binding available in WCF are

BasicHttpBinding
NetTcpBinding
WSHttpBinding
NetMsmqBinding


 
## Difference between WCF and Web Service
 .NET provides various options for creating services under .NET Framework. Before WCF, ASP.NET Web Services are used to create service in .NET Framework. Now WCF is the latest programming model for building and developing the service-oriented application.

WebService is language independent and Web Services communicate by using standard web protocols and data formats, such as - Http, XML, Soap.

WCF allows applications to communicate with each other in the distributed environment. WCF is a set of technologies that covers ASMX web services, Web Services Enhancements (WSE), .NET Remoting and MSMQ. In this article, you will learn the difference between ASP.NET Web Service and WCF.


## Difference between WCF and ASP.NET Web Service
WCF	ASP.NET Web Service
ServiceContract and OperationContract attributes are used for defining WCF service.	
WebService and WebMethod attributes are used for defining web service.

Supports various protocols like HTTP, HTTPS, TCP, Named Pipes and MSMQ.	Supports only HTTP, HTTPS protocols.
Hosted in IIS, WAS (Windows Activation Service), Self-hosting, Windows Service.	Hosted only in IIS.

Supports security, reliable messaging, transaction and AJAX and REST supports.	
Support security but is less secure as compared to WCF.

Supports DataContract serializer by using System.Runtime.Serialization.	
Supports XML serializer by using System.Xml.Serialization.


Supports One-Way, Request-Response and Duplex service operations.	
Supports One-Way and Request-Response service operations.

WCF are faster than Web Services.	
Web Services are slower than WCF

Hash Table can be serialized.	
Hash Table cannot be serialized. It can serializes only those collections which implement IEnumerable and ICollection.

Unhandled Exceptions does not return to the client as SOAP faults. WCF supports better exception handling by using FaultContract.	
Unhandled Exceptions returns to the client as SOAP faults.

Supports XML, MTOM, Binary message encoding.	
Supports XML and MTOM (Message Transmission Optimization Mechanism) message encoding.

Supports multi-threading by using ServiceBehaviour class.	
Doesn’t support multi-threading.


## Windows Communication Foundation (WCF) is a framework for building service-oriented applications. Using WCF, you can send data as asynchronous messages from one service endpoint to another. A service endpoint can be part of a continuously available service hosted by IIS, or it can be a service hosted in an application.

## What is difference between Web API and WCF in C#?
WCF is used for developing SOAP-based services whereas Web API is used for both SOAP-based and RESTful services. WCF does not offer any support for MVC features whereas Web API supports MVC features. WCF supports HTTP, UDP, and custom transport protocol whereas Web API supports only HTTP protocol.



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
Cors browser in WebAPI? Request from different domain throws error because of security reason. Access control - Allow origin is the property of the browser that restricts the request from different domains. Using cors browser , we are allowed to pass request from different domains.
**------------Cors ** https://www.c-sharpcorner.com/article/enable-cors-in-asp-net-webapi-2/
We are sending 3 AJAX requests to get the response from WebService:
same domain, other domain(domain1.com), other domain(domain2.com) with CORS enabled. 1.When the Request comes from same domain, it works perfectly. 2.When the Request comes from some other domain(domain1.com), it throws an error. It means, the browser has a property called Access-Control-Allow-Origin which restricts the requests from different domains for security purposes. So, we need to enable CORS to accomplish the request. 3.From the above discussion, we need to enable CORS in Server-to-Server requests. Request comes from the other domain, it works perfectly because CORS is enabled.

![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/enable-cors-in-asp-net-webapi-2/Images/CORS.png)

