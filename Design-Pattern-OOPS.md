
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
=================OOPS--------------------------------------------------
## Internal and protected 

protected: The type or member can be accessed only by code in the same class , or in a class that is derived from that class . 
internal: The type or member can be accessed by any code in the same assembly, but not from another assembly.

## 14.Purpose of constructor
The main use of constructors is to initialize the private fields of the class while creating an instance for the class. When you have not created a constructor in the class, the compiler will automatically create a default constructor of the class



### Methods Overloading

Same name but different signatures

Method / Function overloading is multiple methods in a class with the same name but different signatures.

The following is a C# method:

namespace MethodOverloading  
{  
class Program  
{  
static void Main(string[] args)  
{  
myMethod(4,4);  
}  
  
public static void myMethod(int a, int b)  
{  
Console.WriteLine("myMethod Version 1 is printed");  
}  
// Number of parameter  
  
public static void myMethod(int a, int b, int c)  
{  
Console.WriteLine("myMethod Version 2 is printed");  
}  
// Type of parameters  
  
public static void myMethod(float a, float b, float c)  
{  
Console.WriteLine("myMethod Version 3 is printed");  
}  
  
public static void myMethod(float a, int b, float c)  
{  
Console.WriteLine("myMethod Version 4 is printed");  
}  
// Method parameter  
  
public static void myMethod(float a, out int b, float c)  
{  
Console.WriteLine("b={0} , myMethod Version 5 is printed");  
b =(int)(a + c);  
}  
  
} 

### Method Overriding
Method overriding is nothing but a feature by which a derived class can provide a new implementation for the base class method having the same name and signature as in a derived class. A derived class method can be overridden using the keyword override and that must be virtual or abstract in the base class.

namespace MethodOverriding  
{  
class Program  
{  
public class cars  
{  
public virtual void displayBrand()  
{  
Console.WriteLine("Base Class - I am Cars");  
}  
}  
  
public class Maruti : cars  
{  
public override void displayBrand()  
{  
Console.WriteLine("Derived Class - I am Maruti");  
}  
}  
static void Main(string[] args)  
{  
cars car = new Maruti();  
car.displayBrand();  
  
Console.ReadLine();  
}  
  
} 

### Method Hiding
Method hiding is nothing but invoking the hidden base class method when the base class variable reference is pointing to the derived class object.
This can be done by the new keyword in the derived class method implementation, in other words the derived class has the same method with the same name and signature.

namespace MethodHiding  
  
{  
class Program  
{  
public class cars  
{  
public virtual void displayBrand()  
{  
Console.WriteLine("Base Class - I am Cars");  
}  
}  
  
public class Honda : cars  
{  
public new void displayBrand()  
{  
Console.WriteLine("Derived Class - I am Honda");  
}  
}  
  
static void Main(string[] args)  
{  
cars car = new Maruti();  
car.displayBrand();  
  
Console.ReadLine();  
}  
} 
### Important Sticky

In method overloading, the method with the name and signature but different return type will provide a complier error and is not allowed in C#.
Method overriding is only possible in derived classes.
To override a base class method in a derived class with the same name and signature, the base class method should be virtual or abstract.
 Method hiding will be done using the new keyword in the derived class for virtual methods in the base class.


## What is the difference between method hiding and method overriding in C#?
In method overriding, when base class reference variable pointing to the object of the derived class, then it will call the overridden method in the derived class. In the method hiding, when base class reference variable pointing to the object of the derived class, then it will call the hidden method in the base class.

method overriding, when the subclass have the same method with the same signature in the subclass. Method hiding, when the subclass have the same method name, but different parameter. In this case,##  you're not overriding the parent method, but hiding it.
---------------------

## Virtual methods have an implementation and provide the derived classes with the option of overriding it.
 ## Abstract methods do not provide an implementation and forces the derived classes to override the method.

---------

 # Design pattern 
 

## What is Singleton design pattern with example?
 
Use the Singleton pattern when a class in your program should have just a single instance available to all clients; 
for example, ## a single database object shared by different parts of the program


##  The following are the common characteristics of a singleton pattern.
Private and parameterless single constructor
Sealed class.
Static variable to hold a reference to the single created instance
A public and static way of getting the reference to the created instance.

Advantages of Singleton Design Pattern
 
## The advantages of a Singleton Pattern are,
Singleton pattern can implement interfaces.
Can be lazy-loaded and has Static Initialization.
It helps to hide dependencies.
It provides a single point of access to a particular instance, so it is easy to maintain.
Disadvantages of Singleton Design Pattern
 
## The disadvantages of a Singleton Pattern are,
Unit testing is a bit difficult as it introduces a global state into an application
Reduces the potential for parallelism within a program by locking.

## SINGLETON VS STATIC CLASS
A Singleton can implement interfaces, inherit from other classes and allow inheritance. While a static class cannot inherit their instance members. So Singleton is more flexible than static classes and can maintain state.
Singleton Objects stored on heap while static class stored in stack.
Singleton Objects can have constructor while Static Class cannot.
Singleton Objects can dispose but not static class.
Singleton Objects can clone but not with static class.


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
-----Design pattern---------------------------------------------
 

## Factory design pattern:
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

## Single Responsibility Principle (SRP)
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

## Why Generic Interface creates problem?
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

## Partial class: 
With partial classes, you can physically separate a class into multiple files.
During compilations, it compiles to one single class
![image](https://user-images.githubusercontent.com/42432216/153647386-f83bded0-1b40-40fa-8786-6a03e440370e.png)

 
 ##  Private Vs sealed class

Private	
Private classes cannot be declared directly inside the namespace.	
We cannot create an instance of a private class.	
Private Class members are only accessible within a declared class.	

Sealed
Sealed classes can be declared directly inside the namespace.
We can create the instance of sealed class.
Sealed class members are accessible outside the class through object.

## Static vs Sealed 

Static class:
Cannot be instantiated i.e  we cannot have objects of this class. To access methods of this class, you can directly use classname.method.
It is a sealed class i.e. this class cannot be inherited.
It can only have static members.

Sealed class: 
This class Can be instantiated
This class cannot be inherited



## static vs singleton

 Singleton:
Singleton is a pattern and not a keyword. 
This pattern ensures that a class has only one instance and provides a global point of access to it.
A singleton allows a class for which there is just one, persistent instance across the lifetime of an application
it created a single instance and that instance (reference to that instance) can be passed as a parameter to other methods, and treated as a normal object.
A Singleton can implement interfaces, inherit from other classes and allow inheritance
Singleton Objects stored on heap
Singleton Objects can have constructor 

Static:
While a static class allows only static methods and and you cannot pass static class as parameter.
Static class cannot be inherited 
Static Class cannot have constructor
static class stored in stack.