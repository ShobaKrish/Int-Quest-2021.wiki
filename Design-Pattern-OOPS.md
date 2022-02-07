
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

-----Design pattern---------
 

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

-----Design pattern----------------
