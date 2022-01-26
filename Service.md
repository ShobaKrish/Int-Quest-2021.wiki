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

## WCF vs web service
Web services support only one protocol- HTTP and HTTPS during communication, but WCF supports more protocols like- HTTP, TCP, and MSMQ that can be extended for a comprehensive solution, reliable session, and transactions. It signifies WCF is more adaptable to work together for a variety of software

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