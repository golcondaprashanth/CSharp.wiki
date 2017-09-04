
**Constructor **

A constructor that takes no parameters is called a default constructor. Default constructors are invoked whenever an object is instantiated by using the new operator and no arguments are provided.

Unless the class is static, classes without constructors are given a public default constructor by the C# compiler in order to enable class instantiation. For more information, see Static Classes and Static Class Members.
You can prevent a class from being instantiated by making the constructor private.

Constructors for struct types resemble class constructors, but structs cannot contain an explicit default constructor because one is provided automatically by the compiler. This constructor initializes each field in the struct to the default values.

**Static**

Use statics to access static members and can access without creating an instance of a object. 

Class A
{ 
   public static int a = 1;
}

Class B
{
   //A obj1 = new obj1(); -- not required
    Console.WriteLine( A.a); -- Can directly access without creating an instance
}