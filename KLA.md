1. Interface
2.Abstract class
3. in project where u included abstract class and interface
4. Overloading and over riding
5. Abstract and virtual 
6. Impact of derived class in Abstract and virtual
methods
7. When to use new and override keyword
8. Exception : catch{throw}
(or)
catch (exception)
{throw ex}

which is the best way of handling exception 
9. Dependency injection in c#
10. Significant usage of dependency injection 
11. Singleton and factory design patteren 
12. Index in sql
13. Table scan and Index scan
 14.If the user needs to read millin records table from web page without any performance issue or by clicking more pages
pagination is used 
15. Co mon table expressions 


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

## throw is used to throw current exception
 while ## throw(ex) mostly used to create a wrapper of exception. throw(ex) will reset your stack trace so error will appear from the line where throw(ex) written 
while throw does not reset stack trace and you will get information about original exception

-------------------------
## Table scan and CI scan
when a table has a Clustered Index it will do a Clustered Index Scan and when the table does not have a clustered index it will do a Table Scan.  Since this table does not have a clustered index and there is not a WHERE clause SQL Server scans the entire table to return all rows. 

---------

## best way to handle exception

Use throw instead of throw ex.
Log the exception object while logging exceptions.
Avoid catch block that just rethrows it.
Do not swallow the exception.
Throw exceptions instead of returning an error code.
Common failure conditions should be handled without throwing exceptions.
Use grammatically correct and meaningful error messages.
ApplicationException should never be thrown from code.
Use the predefined exception types.
End custom exception class names with the word Exception.

-----
 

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

-------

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