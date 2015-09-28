Access Modifiers in java
There are two types of modifiers in java: access modifiers and non-access modifiers.
The access modifiers in java specifies accessibility (scope) of a data member, method, constructor or class.
There are 4 types of java access modifiers:
1.	private
2.	default
3.	protected
4.	public
5.	There are many non-access modifiers such as static, abstract, synchronized, native, volatile, transient etc. Here, we will learn access modifiers.
1) private access modifier
The private access modifier is accessible only within class.
Simple example of private access modifier
In this example, we have created two classes A and Simple. A class contains private data member and private method. We are accessing these private members from outside the class, so there is compile time error.
2) default access modifier

If you don't use any modifier, it is treated as default by default. The default modifier is accessible only within package.
Example of default access modifier
In this example, we have created two packages pack and my pack. We are accessing the A class from outside its package, since A class is not public, so it cannot be accessed from outside the package.
	3) protected access modifier
The protected access modifier is accessible within package and outside the package but through inheritance only.
The protected access modifier can be applied on the data member, method and constructor. It can't be applied on the class.
Example of protected access modifier
In this example, we have created the two packages pack and my pack. The A class of pack package is public, so can be accessed from outside the package. But msg method of this package is declared as protected, so it can be accessed from outside the class only through inheritance.
4) public access modifier
The public access modifier is accessible everywhere. It has the widest scope among all other modifiers.

 =>Constructors in Java
 Constructor is a block of code, which runs when you usenew keyword in order to instantiate an object. It looks like a method, however it is not a method. Methods have return type but constructors don’t have any return type.
=>two types of constructor
Default constructor: It is also known as no-arg constructor. Constructor with no arguments is known as default constructor.
class Demo
{
     public Demo()
     {
         System.out.println("This is a default constructor");
     }
}
Parameterized constructor: Constructor with argument list is known as parameterized constructor.
class Demo
{
      public Demo(int num, String str)
      {
           System.out.println("This is a parameterized constructor");
      }
}
