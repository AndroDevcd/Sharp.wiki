## Introduction  
  
Sharp is a simple and modern, type-safe object oriented programming language. Sharp has its roots in the C family of languages as well as other languages such as C# and Java, and will be immediately familiar to C, C++, and Java programmers. Sharp is aimed to be nimble and efficient in the way you program to offer certain benefits you get from C++, Java and C#.  
  
Several Sharp features aid in the construction of robust and durable applications: Garbage collection automatically reclaims memory occupied by unused objects; exception handling provides a structured and extensible approach to error detection and recovery; and the type-safe design of the language makes it impossible to read from uninitialized variables, to index arrays beyond their bounds, or to perform unchecked type casts.  
  
Sharp uses an object-oriented primitive "wrapper" type model (int, long, char, bool, short, etc.), which are often called boxed types. These are heap allocated class objects which are passed by reference, and exist in parallel to Sharp's primitive type `var`.  
  
This guide describes the essential features of the sharp language. Although later chapters describe rules and exceptions in a detail-oriented manner, this chapter strives for clarity and brevity at the expense of completeness. The intent is to provide the reader with an introduction to the language that will facilitate the writing of early programs and the reading of later chapters.  
  
### Hello World  
  
The “Hello, World” program is traditionally used to introduce a programming language. Here it is in Sharp:  
  
```javascript  
mod app;  
  
import std;  
  
def main(string[] args) : var  
{  
	System.println("Hello, World");  
} 
  
```  
  
Sharp source files must have the file extension .sharp. Assuming that the “Hello, World” program is stored in the file hello.sharp, the program can be compiled with the Sharp compiler using the command line  
  
```  
androdevcd:~/workspace/Sharp $ sharpc hello.sharp -o hello  
```  
  
which produces an executable assembly named hello. The output produced by this application when it is run is  
  
```  
androdevcd:~/workspace/Sharp $ sharp hello
Hello, World  
```  
  
The “Hello, World” program starts with a mod directive that states what module your application resides in. Modules provide a hierarchical means of organizing Sharp programs. Modules contain a multitude of different classes and interfaces--for example, the std module contains a number of classes, such as the System class referenced in the program, and a number of other classes, such as string and Array. A import directive that references a given module enables unqualified use of the classes that are members of that module. Because of the import directive, the program can use System.println as shorthand for System.cHandler.printData.  
  
The Application class declared by the “Hello, World” program has a single member, the method named main. The main method is declared with the static modifier. While instance methods can reference a particular enclosing object instance using the keyword self, static methods operate without reference to a particular object. By convention, a static method named main serves as the entry point of your program.  
The output of the program is produced by the println method of the System class in the std module. This class is provided by the standard Sharp library classes, which, by default, are automatically referenced by the Sharp compiler. Note that Sharp itself contains a separate runtime library nested inside the standard libraries to allow for your program to execute properly.  
  
### Program Structure  
  
The key organizational concepts in Sharp are programs, modules, types, and members. Sharp programs consist of one or more source files. Programs declare types, which contain members and can be organized into modules. Classes and interfaces are examples of types. Fields, methods, and delegates are examples of members. When Sharp programs are compiled, they are physically packaged into an assembly file. Generated assembly files do not have file extensions because the language is interpreted and will not run directly on your machine without the Sharp virtual machine.  
  
The Example  
  
```javascript  
  
mod std.collections;  
  
public class Stack {  
	private Entry top;  
	
	public def push(object data) {  
		top = new Entry(top, data);  
	} 
	
	public def pop() : object {  
		if(top==null) throw new IllegalStateException(); 
		object result = top.data;  
		top = top.next;  
		return result;  
	}     

	class Extry {  
		public Entry next;  
		public object data;  

		public Entry(Entry next, object data) { 
			self->next = next;  
			self->data = data;  
		}     
	}  
}  
```  
  
declares a class named Stack in a module called std.collections. The fully qualified name of this class is std.collections#Stack. The class contains several members: a field named top, two methods named push and pop, and a nested class named Entry. The Entry class further contains three members: a field named next, a field named data, and a constructor. Assuming that the source code of the example is stored in the file collections.sharp, the command line `sharpc collections.sharp -c` compiles the example but will not generate an executable. Sharp assembly files contain executable code in the form of Intermediate Language (IL) instructions, and symbolic information in the form of metadata.  
Because an assembly is a self-describing unit of functionality containing both code and metadata, there is no need for #include directives and header files in Sharp. Currently Sharp does not provide functionality to create a library executable (code without a main method) to be compiled and used by other programs, so any code that is to be used must be included in your source code.  
  
Sharp permits the source text of a program to be stored in several source files. When a multi-file Sharp program is compiled, all of the source files are processed together, and the source files can freely reference each other—conceptually, it is as if all the source files were concatenated into one large file before being processed. Forward declarations are never needed in Sharp because, with very few exceptions, declaration order is insignificant. Sharp does not limit a source file to declaring only one public type nor does it require the name of the source file to match a type declared in the source file.  
  
### Types and variables  
  
There are two kinds of types in Sharp: native types and reference types. Variables of native types directly contain their data whereas variables of reference types store references to their data, also known as objects. With reference types, it is possible for two variables to reference the same object and thus possible for operations on one variable to affect the object referenced by the other variable. With native types, the variables each have their own copy of the data, and it is not possible for operations on one to affect the other.  
Sharp’s reference types are further divided into class types, interface types, and array types.  
The following table provides an overview of Sharps’s type system.  
  
**Category**| |**Description**  
:-----:|:-----:|:-----:  
Native Types| |var: any type of numerical/boolean value  
| Reference Types|Class types|object, int, long, bool, short, char, uint, ulong, ushort, uchar  
| | |Unicode strings: string  
| | |User-defined types of the form class C {...}  
| |Interface types|User-defined types of the form interface I {...}  
| |Array types|for example, int[]  
| |Delegate types|User-defined types of the form e.g. delegate::D(...)  
  
  
The integral var type represents any number from 0 to 1.7976931348623158e+308 and negative respectively with 16 digit precision  
  
Character and string processing in Sharp uses Unicode encoding. The char type represents a UTF-16 code unit, and the string type represents a sequence of UTF-16 code units.  
  
The eight integral class types provide support for 8-bit, 16-bit, 32-bit, and 64-bit values in signed or unsigned form.  
Sharp’s bool type is used to represent boolean values—values that are either true or false.  
  
The following table summarizes Sharp’s wrapped numeric types.  

| Category          | Bits | Type   | Range/Precision                                        | 
|-------------------|------|--------|--------------------------------------------------------| 
| Signed integral   | 8    | char   | –128...127                                             | 
|                   | 16   | short  | –32,768...32,767                                       | 
|                   | 32   | int    | –2,147,483,648...2,147,483,647                         | 
|                   | 64   | long   | –9,223,372,036,854,775,808...9,223,372,036,854,775,807 | 
| Unsigned integral | 8    | uchar  | 0...255                                                | 
|                   | 16   | ushort | 0...65,535                                             | 
|                   | 32   | uint   | 0...4,294,967,295                                      | 
|                   | 64   | ulong  | 0...18,446,744,073,709,551,615                         | 
| Floating point    | 64   | var    | 5.0 × 10−324 to 1.7 × 10308, 16-digit precision        | 

Sharp programs use type declarations to create new types. A type declaration specifies the name and the members of the new type. Two of Sharp’s categories of types are user-definable: class types and  interface types.

A class type defines a data structure that contains data members (fields) and function members (methods, delegates, and others). Class types support single inheritance and polymorphism, mechanisms whereby derived classes can extend and specialize base classes.

An interface type  is similar to a class type in that it defines a contract as a named set of function delegate members. A class or struct that implements an interface must provide implementations of the interface’s delegate members to subscribe to the interface. An interface may inherit from multiple base interfaces, and a class or struct may implement multiple interfaces.

A delegate type represents an abstraction of methods with a particular parameter list and return type. Delegates make it possible to abstract methods from the class that defines the delegates to then be used as callback when an event happens. Delegates are similar to the concept of abstract methods found in Java in the sense that any class that implements a delegate subscribes to its creator.

Sharp only supports single-dimensional arrays of any type. Unlike the types listed above, array types do not have to be declared before they can be used. Instead, array types are constructed by following a type name with square brackets. For example, `var[] is a single-dimensional array of var`.

Sharp’s type system is semi-unified such that a value of any type can be treated as an object. Every type in Sharp may directly or indirectly derives from the Object class type, and object is the ultimate type of all types. The primitive type object itself is not a class--but rather a concept on how data is stored. Values of reference types are treated as objects simply by viewing the values as type object. Values of var types are treated as non-object values that are stored on your program's stack for faster access. Values however can be converted to objects by performing boxing and unboxing operations. In the following example, an int value is converted to object and back again to int.

```javascript
mod application;

def main(string[] args) : var {  
	var i = 123;  
	object o = i;  // Boxing  
	var j = (var)o;  // Unboxing  
} 
```

When a value of a value type is converted to type object, an object instance, also called a “box,” is allocated to hold the value, and the value is copied into that box. Conversely, when an object reference is cast to a value type, a check is made that the referenced object is a box of the correct value type, and, if the cast succeeds, the value in the box is copied out, otherwise an exception will be thrown.

Sharp’s semi-unified type system effectively means that value types can become objects “on demand.” Because of the unification, general-purpose libraries that use type object can be used with both reference types and value types.

There are several kinds of variables in Sharp, including fields, array elements, local variables, and parameters. Variables represent storage locations, and every variable has a type that determines what values can be stored in the variable, as shown by the following table.

| Type of Variable        | Possible Contents  | 
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| Non-nullable value type | A value of that exact type  | 
| object                  | A null reference, a reference to an object of any reference type, or a reference to a boxed value of any value type  | 
| Class type              | A null reference, a reference to an instance of that class type, or a reference to an instance of a class derived from that class type | 
| Interface type          | A null reference, a reference to an instance of a class type that implements that interface type | 
| Array type              | A null reference, a reference to an instance of that array type, or a reference to an instance of a compatible array type | 

### Expressions

Expressions are constructed from operands and operators. The operators of an expression indicate which operations to apply to the operands. Examples of operators include +, -, *, /. Examples of operands include literals, fields, local variables, and expressions.

When an expression contains multiple operators, the precedence of the operators controls the order in which the individual operators are evaluated. For example, the expression x + y * z is evaluated as x + (y * z) because the * operator has higher precedence than the + operator.

Most operators can be overloaded. Operator overloading permits user-defined operator implementations to be specified for operations where one or both of the operands are of a user-defined class type.

The following table summarizes Sharp’s operators, listing the operator categories in order of precedence from highest to lowest. Operators in the same category have equal precedence. 

| Category                    | Expression | Description                    | 
|-----------------------------|------------|--------------------------------| 
| Unary                       | +x         | multiply by 1                  | 
|                             | -x         | Negation                       | 
|                             | !x         | Logical negation               | 
|                             | ~x         | Bitwise negation               | 
|                             | ++x        | Pre-increment                  | 
|                             | --x        | Pre-decrement                  | 
| Multaplicative              | x * y      | Multiplication                 | 
|                             | x / y      | Division                       | 
|                             | x % y      | Remainder                      | 
| Addative                    | x - y      | Minus                          | 
|                             | x + y      | Addition                       | 
| Shift                       | x << y     | Left shift                     | 
|                             | x >> y     | Right shift                    | 
| Relational and type testing | x <= y     | Less than or equal             | 
|                             | x >= y     | Greater than or equal          | 
|                             | x < y      | less than                      | 
|                             | x > y      | Greater than                   | 
| Equality                    | x != y     | Not equal to                   | 
|                             | x == y     | Equal to                       | 
|                             | x = y      | Assign                         | 
| Binary And                  | x & y      | Logical And                    | 
|                             | x ^ y      | Logical Not                    | 
|                             | x \| y     | Logical or                     | 
|                             | x && y     | Binary And                     | 
|                             | x \|\| y   | Binary Or                      | 
| Binary Assign               | x += y     | Plus equal                     | 
|                             | x -= y     | Minus equal                    | 
|                             | x *= y     | Multiply equal                 | 
|                             | x /= y     | Divide equal                   | 
|                             | x &= y     | And equal                      | 
|                             | x \|= y    | Or equal                      | 
|                             | x ^= y     | Not equa                       | 
|                             | x %= y     | Modulus equal                  | 

### Statements

The actions of a program are expressed using statements. Sharp supports several different kinds of statements, a number of which are defined in terms of embedded statements.

A block permits multiple statements to be written in contexts where a single statement is allowed. A block consists of a list of statements written between the delimiters `{` and `}`.

Declaration statements are used to declare local variables and constants.

Expression statements are used to evaluate expressions. Expressions that can be used as statements include method invocations, object allocations using the new operator, assignments using = and the compound assignment operators, and increment and decrement operations using the ++ and -- operators.

Selection statements are used to select one of a number of possible statements for execution based on the value of some expression. In this group are the if statements.

**Iteration statements** are used to repeatedly execute an embedded statement. In this group are the while, do, for, and foreach statements.

**Jump statements** are used to transfer control. In this group are the break, continue, goto, throw, and return statements.

The try...catch statement is used to catch exceptions that occur during execution of a block, and the try...finally statement is used to specify finalization code that is always executed, whether an exception occurred or not.

The asm statement is used to control the underlying mechanics of the programming language through os calls etc..

The lock statement is used to obtain the mutual-exclusion lock for a given object, execute a statement, and then release the lock.

The following code snippets describe Sharp’s statements and provides an example for each one.

---

#### Local variable decliration

```javascript
def main(string[] args) : var {
	var a;
	var b = 2, c = 3;
	a = 1;
	System.println(a + b + c);
	return 0;
}
```

#### Local constant declaration

```javascript
def main(string[] args) : var {
	const var pi = 3.1415927;
	const var r = 25;
	System.println(pi * r * r);
	return 0;
}
```

#### Expression statement

```javascript
def main(string[] args) : var {
	var i;
	i = 123;           // Expression statement
	System.println(i); // Expression statement
	i++;               // Expression statement
	System.println(i); // Expression statement
	return 0;
}
```

#### Switch statement

```javascript
enum PhoneBook
{
	MOM = 312_228_4321,
	DAD = 312_276_4321
};

def main(string[] args) : var {
	var i = (var)PhoneBook.MOM;
	switch(i) {
		case 911:
			System.println("Emergency!");
			break;
		case PhoneBook.DAD:
			System.println("Dad!");
			break;
		case PhoneBook.MOM:
			System.println("Mom!");
			break;
	}
	return 0;
}
```

#### If statement

```javascript
def main(string[] args) : var {
	if (sizeof(args) == 0) {
		System.println("No arguments");
	}
	else {
		System.println("One or more arguments");
	}
	return 0;
}
```

#### While statement

```javascript
def main(string[] args) : var {
	var i = 0;
	while (i < sizeof(args)) {
		System.println(args[i]);
		i++;
	}
	return 0;
}
```

#### Do While statement

```javascript
def main(string[] args) : var {
	string s;
	do {
		s = System.readLine();
		if (s != null) System.println(s);
	} while (s != null);
	return 0;
}
```

#### For statement

```javascript
def main(string[] args) : var {
	for (var i = 0; i < sizeof(args); i++) {
		System.println(args[i]);
	}
	return 0;
}
```

#### Foreach statement

```javascript
def main(string[] args) : var {
	foreach (string s : args) {
		System.println(s);
	}
	return 0;
}
```

#### Break statement

```javascript
def main(string[] args) : var {
	while (true) {
		string s = System.readLine();
		if (s == null) break;
		System.println(s);
	}
	return 0;
}
```

#### Continue statement

```javascript
def main(string[] args) : var {
	for (var i = 0; i < sizeof(args); i++) {
		if (args[i].startsWith("/")) continue;
		System.println(args[i]);
	}
	return 0;
}
```

#### Goto statement

```javascript
def main(string[] args) : var {
	int i = 0;
	goto check;
	loop:
		System.println(args[i++]);
	check:
		if (i < sizeof(args)) goto loop;
	return 0;
}
```

#### Return statement

```javascript
def add(var a, var b) : var {
	return a + b;
}

static def main(string[] args) : var {
	System.println(add(1, 2));
	return 0;
}
```

#### Throw/Try statement

```javascript
def divide(var x, var y) : var {
	if (y == 0) throw new DivideByZeroException();
	return x / y;
}
def main(string[] args) : var {
	try {
		if (sizeof(args) != 2) {
			throw new Exception("Two numbers required");
		}
		var x = string.parse(args[0]);
		var y = string.parse(args[1]);
		System.println(divide(x, y));
	}
	catch (Exception e) {
		System.println(e.Message);
	}
	finally {
		System.println(“Good bye!”);
	}
	return 0;
}
```

#### Lock statement

```javascript
class Account
{
	var balance;
	public def withdraw(var amount) {
		lock (self) {
			if (amount > balance) {
				throw new Exception("Insufficient funds");
			}
			balance -= amount;
		}
	}
}
```

#### Asm statement

```javascript
def setLastModifiedTime(File f, var time) : var {  
    // native code here  
    var[] path = f.getAbsolutePath().toArray();  
    var result;  
    /*  
     * This will perform the os call to request the 
     * file to update its modified time
     */  
     asm(  
        "pushl <path>           "  
        "loadl %ebx,<time>      " 
        "int 0xbb               " 
        "smovr_2 %ebx,<result>  "  );  
    return result;  
}
```
----

### Classes and Objects

Classes are the most fundamental of Sharp’s types. A class is a data structure that combines state (fields) and actions (methods and other function members) in a single unit. A class provides a definition for dynamically created instances of the class, also known as objects. Classes support inheritance and polymorphism, mechanisms whereby derived classes can extend and specialize base classes.

New classes are created using class declarations. A class declaration starts with a header that specifies the attributes and modifiers of the class, the name of the class, the base class (if given), and the interfaces implemented by the class. The header is followed by the class body, which consists of a list of member declarations written between the delimiters `{` and` }`.

The following is a declaration of a simple class named Triangle:
```javascript
public class Triangle
{  
	public var x, y, z;
	public Triangle(var x, var y, var z) {  
		self->x = x;  
		self->y = y; 
		self->z = z;  
	}  
}
```
Instances of classes are created using the new expression, which allocates memory for a new instance, invokes a constructor to initialize the instance, and returns a reference to the instance. The following statements create two Triangle objects and store references to those objects in two variables:

Triangle t1 = new Triangle(60, 90, 3);  
Triangle t2 = new Triangle(10, 0, 2);

The memory occupied by an object is automatically reclaimed when the object is no longer in use. It is neither necessary nor possible to explicitly deallocate objects in Sharp.


### Members

The members of a class are either static members or instance members. Static members belong to classes, and instance members belong to objects (instances of classes).

The following table provides an overview of the kinds of members a class can contain.

| Member       | Description                                                                | 
|--------------|----------------------------------------------------------------------------| 
| Constants    | Constant values associated with the class                                  | 
| Fields       | Variables of the class                                                     | 
| Methods      | Computations and actions that can be performed by the class                | 
| Delegates    | Methods enforced by the class to dispatch events to its subscribers        | 
| Operators    | Conversions and expression operators supported by the class                | 
| Constructors | Actions required to initialize instances of the class or the class itself  | 
| Function pointers | Pointers to functions in source code  								| 

### Accessibility

Each member of a class has an associated accessibility, which controls the regions of program text that are able to access the member. There are three possible forms of accessibility. These are summarized in the following table.

| Accessibility      | Meaning                                                           | 
|--------------------|-------------------------------------------------------------------| 
| public             | Access not limited                                                | 
| protected          | Access limited to this class, classes derived from this class, or classes residing in the same module   | 
| private            | Access limited to this class                                      | 

### Type parameters

A class definition may specify a set of type parameters by following the class name with angle brackets enclosing a list of type parameter names. The type parameters can the be used in the body of the class declarations to define the members of the class. In the following example, the type parameters of Map are Key and Value:

```javascript
public class Map<Key, Value> {
	public Key key;
	public Value value;
}
```

A class type that is declared to take type parameters is called a generic class type. Interface types can also be generic.

When the generic class is used, type arguments must be provided for each of the type parameters:

```javascript
	def foo() {
		Map<string, var> map = new Map<string, var>("Audi". 2011);
		var year = map.value;
		string model = map.key;
	}
```

### Base classes

A class declaration may specify a base class by following the class name and type parameters with `base` and the name of the base class. Omitting a base class specification is the same as deriving from type Object. In the following example, the base class of Audi is Car, and the base class of Car is Object:

```javascript
public class Car
{  
	public var year;
	public string make, model;

	public Car(var year, string make, string model) {  
		self->year = year;  
		self->make = make; 
		self->model = model; 
	}  
}

public class Audi base Car  
{  
	public var horsepower;

	public Audi(var hp, var year, string model) {  
		base->Car(year, "Audi", model);
		self->horsepower = hp;  
	}  
}
```

A class inherits the members of its base class. Inheritance means that a class implicitly contains all members of its base class, except for the instance and static constructors of the base class. A derived class can add new members to those it inherits, but it cannot remove the definition of an inherited member. In the previous example, Audi inherits the year, make, and model fields from Car, and every Audi instance contains three fields, year, make, and model.

An implicit conversion exists from a class type to any of its base class types. Therefore, a variable of a class type can reference an instance of that class or an instance of any derived class. For example, given the previous class declarations, a variable of type Car can reference either a Car or a Audi:

```javascript
	Car car = new Car(2018, "Audi", "A7 Quattro");
	Car car = new Audi(340, 2018, "A7 Quattro");
```

### Fields

A field is a variable that is associated with a class or with an instance of a class.

A field declared with the static modifier defines a static field. A static field identifies exactly one storage location. No matter how many instances of a class are created, there is only ever one copy of a static field.

A field declared without the static modifier defines an instance field. Every instance of a class contains a separate copy of all the instance fields of that class.

In the following example, each instance of the Color class has a separate copy of the r, g, and b instance fields, but there is only one copy of the Black, White, Red, Green, and Blue static fields:

```javascript
public class Color  
{  
	public static const Color Black = new Color(0, 0, 0);  
	public static const Color White = new Color(255, 255, 255);  
	public static const Color Red = new Color(255, 0, 0);  
	public static const Color Green = new Color(0, 255, 0);  
	public static const Color Blue = new Color(0, 0, 255);

	private byte r, g, b;

	public Color(byte r, byte g, byte b) {  
		this.r = r;  
		this.g = g;  
		this.b = b;  
	}  
}
```

As shown in the previous example, read-only fields may be declared with a const modifier. Assignment to a readonly field can only occur as part of the field’s declaration.

### Methods

A method is a member that implements a computation or action that can be performed by an object or class. Static methods are accessed through the class. Instance methods are accessed through instances of the class.

Methods have a (possibly empty) list of parameters, which represent values or variable references passed to the method, and a return type, which specifies the type of the value computed and returned by the method. A method’s return type is void if it does not return a value.

Like types, methods may also have a set of type parameters, for which type arguments must be specified when the method is called. Unlike types, the type arguments can often be inferred from the arguments of a method call and need not be explicitly given.

The signature of a method must be unique in the class in which the method is declared. The signature of a method consists of the name of the method, the number of type parameters and the number, modifiers, and types of its parameters. The signature of a method does not include the return type.

Parameters are used to pass values or variable references to methods. The parameters of a method get their actual values from the arguments that are specified when the method is invoked. There are two kinds of parameters: value parameters and reference parameters.

A value parameter is used for input parameter passing. A value parameter corresponds to a local variable that gets its initial value from the argument that was passed for the parameter. Modifications to a value parameter do not affect the argument that was passed for the parameter.

A reference parameter is used for directly modifying the value pointed to by the reference passed. The argument passed for a reference parameter must be of type object, and during execution of the method, the reference parameter represents the same storage location as the argument variable. The following example shows the use of object parameters.

```javascript
mod app;

import std;

def swap(int x, int y) {
	int temp = new int(x);  
	x = y;  
	y = temp;
}
		
def main(string[] args) : var  {
	int i = 1, j = 2;
	swap(i, j);
	System.println("i = " + i + ", j = " + j); // output: i = 1, j = 1
}

```

It is important to note that for any value reference passed to a function, if the value of that parameter argument is ever reassigned to a new reference; The old reference to the original object passed into the function is lost and any updates to the new reference will not be reflected on the previous argument as shown below

```javascript
static def drop(int x) {
	x = new int();
	x = 20;
}

static def print() {
	int x = 10;
	drop(x);
	System.println(x); // outputs: 10
}

```

####  Method body and local variables

A method’s body specifies the statements to execute when the method is invoked.

A method body can declare variables that are specific to the invocation of the method. Such variables are called local variables. A local variable declaration specifies a type name, a variable name, and possibly an initial value. The following example declares two local variables both with which hold an initial value of zero.

```javascript
mod app;

import std;

def main(string[] args) : var {
	var i = 9;
	var j;
		
	System.println(j); // output: 0
	for(; i > 0; i--) {
		j = i+1;
		System.println(j);
	}
}

```

Sharp does not require explicit initialization of a local variable in order to be used. As shown above the initial value of j is zero. The compiler knows that you haven't set the value so it does it automatically for you.

A method can use return statements to return control to its caller. In a method returning void, return statements cannot specify an expression. In a method returning non-void, return statements must include an expression that computes the return value.

### Static and instance methods

A method declared with a static modifier is a static method. A static method does not operate on a specific instance and can only directly access static members.

A method declared without a static modifier is an instance method. An instance method operates on a specific instance and can access both static and instance members. The instance on which an instance method was invoked can be explicitly accessed as `self`. It is an error to refer to self in a static method.

The following Counter class has both static and instance members.

```javascript
class Counter 
{  
	static var nextSerialNo;
	var serialNo;

	public Entity() {  
		serialNo = nextSerialNo++;  
	}

	public def getSerialNo() : var {  
		return serialNo;  
	}

	public static def getNextSerialNo() : var {  
		return nextSerialNo;  
	}

	public static def setNextSerialNo(var value) {  
		nextSerialNo = value;  
	}  
}
```

Each Counter instance contains a serial number. The Counter constructor (which is like an instance method) initializes the new instance with the next available serial number. Because the constructor is an instance member, it is permitted to access both the serialNo instance field and the nextSerialNo static field.

The getNextSerialNo and setNextSerialNo static methods can access the nextSerialNo static field, but it would be an error for them to directly access the serialNo instance field.

The following example shows the use of the Counter class.

```javascript
mod app;

import std;

def main(string[] args) : var {
	Counter.setNextSerialNo(1000);

	Counter c1 = new Counter();  
	Counter c2 = new Counter();

	System.println(c1.getSerialNo());  // Outputs "1000"  
	System.println(c2.getSerialNo());  // Outputs "1001"  
	System.println(Counter.getNextSerialNo());  // Outputs "1002"  
} 
```

Note that the setNextSerialNo and getNextSerialNo static methods are invoked on the class whereas the getSerialNo instance method is invoked on instances of the class.

###  Method overloading

Method overloading permits multiple methods in the same class to have the same name as long as they have unique signatures. When compiling an invocation of an overloaded method, the compiler uses overload resolution to determine the specific method to invoke. Overload resolution finds the one method that best matches the arguments or reports an error if no single best match can be found. The following example shows overload resolution in effect. The comment for each invocation in the main method shows which method is actually invoked.

```javascript
mod app;

import std;

def F() {  
	System.println("F()");  
}

def F(object x) {  
	System.println("F(object)");  
}

def F(int x) {  
	System.println("F(int)");  
}

def F(var x) {  
	System.println("F(var)");  
}

def F(var x, var y) {  
	System.println("F(var, var)");  
}

def main(string[] args) : var {  
	int i = 0;
	F();       // Invokes F()  
	F(i);      // Invokes F(int)  
	F(1.0);    // Invokes F(var)  
	F("abc");  // Invokes F(object)  
	F(1, 1);   // Invokes F(var, var) 
}
```

### Other function members

Members that contain executable code are collectively known as the function members of a class. The preceding section describes methods, which are the primary kind of function members. This section describes the other kinds of function members supported by Sharp: constructors, delegates, pointers, and operators.

The following table shows a generic class called List<T>, which implements a growable list of objects. The class contains several examples of the most common kinds of function members.

```javascript
mod std;  

interface IListUpdate {
	public def delegate::changed(List<T> lst); // Delegate
}

public class List<T>
{
	const var defaultCapacity = 4; // Constant

	T[] items; // Fields
	List<IListUpdate> listeners;
	var count;

	public List(var capacity) { // Constructor
		items = new T[capacity];
	}
	
	public List() { 
	}

	public def add(T item) {  // Methods
		count++;
		items = System.copyOf(items, sizeof(items), count);
		items[count-1] = item;  
		onChanged();  
	}

	public def addListener(IListUpdate listener) {
		if(listeners == null)
			listeners = new List<IListUpdate>();
		listeners.add(listener);
	}

	protected def OnChanged() {  
		if(listeners == null) return;
		
		foreach(IListUpdate listener : listeners.items) {
			listener.changed(self);  
		}
	}
	
	static def equals(List<T> a, List<T> b) : var {  
		if (a == null) return b == null;  
		if (b == null || a.count != b.count) return false;  
		for (int i = 0; i < a.count; i++) {  
			if (!(a.items[i] == b.items[i])) {  
				return false;  
			}  
		}  
		return true;  
	}
	
	public static def operator ==(List<T> a, List<T> b) : var {  // Operators
		return equals(a, b);  
	}

	public static def operator !=(List<T> a, List<T> b) : var {  
		return !equals(a, b);  
	}
}
```

### Constructors

A constructor is a member that implements the actions required to initialize an instance of a class. Classes with static field and members are initialized by the sharp runtime inside the standard library.

A constructor is declared like a method with no return type and the same name as the containing class.

Instance constructors can be overloaded. For example, the **List\<T\>** class declares two instance constructors, one with no parameters and one that takes a var parameter. Instance constructors are invoked using the new operator. The following statements allocate two List\<string\> instances using each of the constructors of the List class.

```javascript
List<string> list1 = new List<string>();  
List<string> list2 = new List<string>(10);
```

Unlike other members, instance constructors are not inherited, and a class has no instance constructors other than those actually declared in the class. If no instance constructor is supplied for a class, then an empty one with no parameters is automatically provided.

### Function pointers

A function pointer is a member that points to a function at runtime based on a certain signature. Function pointer are required to only reference static functions as it could be potentially dangerous calling a function with an incorrect instance member.

Function pointers are declared in a similar fashion to delegates in the sense that function pointers do not have a method body.

As with all other method types function pointers can be overloaded. Function pointers under the hood are considered to be the native type `var` so you have access limited to read only to use and pass the value around.

Below is a representation of using function pointers

```javascript
mod app;

import std;

fn ptr (string); // global pointer

def foo(string message) {
	System.println(message);
}

def main(string[] args) : var {
	// ptr(""); bad! exception thrown
	ptr = foo;
	ptr("I called foo!"); // function pointers can be used just like methods
	var addr = ptr;
	System.println(" foo = " + addr); // example output: foo = 0
}
```

Function pointers are a way to call functions when the function in question needs to be abstracted away from its owner. You can also use pointers as parameters as a way to pass function address around in order to call them later.

```javascript
mod app;

import std;

def printFunction(fn ptr (string[] args) : var, string message) {
	System.println(message + ptr);
}

def main(string[] args) : var {
	printFunction(main, "address to main is "); // example output: address to main is 1
}
```

### Delegates

An delegate is a member that enables a class or object to provide notifications. A delegate is declared like a function except that the declaration does not include a method body and the type must be a delegate type by appending ``delegate::`` just after the ``def`` keyword.

Within a class that declares a delegate member, the delegate behaves just like a function. The class that implements the delegate function(i.e. the subscriber) stores a reference to the delegate in the inherited class or interface(i.e. the submitter). If no subscriber is attached to the delegate function, an exception is thrown stating ``std#RuntimeErr (delegate function has no subscribers)``. It is important to note that only a single instance can be attached to a delegate function at once, so in order to use multiple listeners you must implement the design pattern above.

The List\<T\> class declares a list of interfaces with the delegate member called ``changed``, which indicates that a new item has been added to the list. The changed event is raised by the onChanged method, which first checks whether the listener list is null (meaning that no subscribers are present). The notion of raising an event is precisely equivalent to invoking the delegate represented by the event—thus, there are no special language constructs for raising events.

Subscribers react to events through the delegate function being called on that instance. The subscriber to the delegate function is called as if the delegate function was called as apart of the class like any other function. Subscribers are attached and removed by being added or deleted from a list of listeners. The following example attaches a subscriber to the changed event of a List\<string\>.

```javascript
mod app;

import std;

public class ListTracker : IListUpdate 
{  
	static var changeCount;

	public def delegate::changed(List<string> lst) {  
		changeCount++;  
	}
}

def main(string[] args) : var {  
	List<string> names = new List<string>();  
	names.add(new ListTracker());  
	names.Add("Liz");  
	names.Add("Martha");  
	names.Add("Beth");  
	System.println(changeCount);  // Outputs "3"  
}  
```

### Operators

An operator is a member that defines the meaning of applying a particular expression operator to instances of a class. Two kinds of operators can be defined: unary operators and binary operators. All operators must be declared as non-static.

The ``List<T>`` class declares two operators, operator  == and operator  !=, and thus gives new meaning to expressions that apply those operators to List instances. Specifically, the operators define equality of two ``List<T>`` instances as comparing each of the contained objects using their Equals methods. The following example uses the == operator to compare two ``List<int>`` instances.

```javascript
mod app;

import std;

def main(string[] args) : var {  
	List<int> a = new List<int>();  
	a.Add(1);  
	a.Add(2);  
	List<int> b = new List<int>();  
	b.Add(1);  
	b.Add(2);  
	System.println(a == b);  // Outputs "True"  
	b.Add(3);  
	System.println(a == b);  // Outputs "False"  
}  
```

The first ``System.println`` outputs 1 because the two lists contain the same number of objects with the same values in the same order. Had ``List<T>`` not defined operator ==, the first ``System.println`` would have output 0 because a and b reference different ``List<int>`` instances.

### Arrays

An array is a data structure that contains a number of variables that are accessed through computed indices. The variables contained in an array, also called the elements of the array, are all of the same type, and this type is called the element type of the array.

Array types are reference types, and the declaration of an array variable simply sets aside space for a reference to an array instance. Actual array instances are created dynamically at run-time using the new operator. The new operation specifies the length of the new array instance, which is then fixed for the lifetime of the instance. The new operator automatically initializes the elements of an array to their default value, which, for example, is zero for all numeric types and null for all reference types.

The following example creates an array of var elements, initializes the array, and prints out the contents of the array.

```javascript
mod app;

import std;

def main(string[] args) : var {  
	var[] a = new var[10];  
	for (var i = 0; i < sizeof(a); i++) {  
		a[i] = i * i;  
	}  
	for (var i = 0; i < sizeof(a); i++) {  
		System.println("a[" + i + "] = {" + a[i] + "}");  
	}  
} 
```

This example creates and operates on a single-dimensional array. Sharp currently does not support multi-dimensional arrays. 

The new operator permits the initial values of the array elements to be specified using an array initializer, which is a list of expressions written between the delimiters `{` and `}`. The following example allocates and initializes an var[] with three elements.

```javascript
var[] a = new var[] {1, 2, 3};
```

The previous examples are equivalent to the following

```javascript
var[] t = new var[3];  
t[0] = 1;  
t[1] = 2;  
t[2] = 3;  
var[] a = t;
```

### Interfaces

An interface defines a contract that can be implemented by classes. An interface can contain only delegates. An interface does not provide implementations of the members it. Interfaces simply act as the blueprints for classes to subscribe to delegate functions created within the interface.

Interfaces may employ multiple inheritance. In the following example, the interface IComboBox inherits from both ITextBox and IListBox.

```javascript
interface IControl  
{  
	def paint();  
}

interface ITextBox: IControl  
{  
	def setText(string text);  
}

interface IListBox: IControl  
{  
	def setItems(string[] items);  
}

interface IComboBox: ITextBox, IListBox {}
```

Classes can implement multiple interfaces. In the following example, the class EditBox implements both IControl and IDataBound.

```javascript
interface IDataBound  
{  
	def bind(Binder b);  
}

public class EditBox : IControl, IDataBound  
{  
	public def delegate::paint() {...}

	public def delegate::bind(Binder b) {...}  
}
```

When a class or struct implements a particular interface, instances of that class or struct can be implicitly converted to that interface type. For example

```javascript
EditBox editBox = new EditBox();  
IControl control = editBox;  
IDataBound dataBound = editBox;
```

In cases where an instance is not statically known to implement a particular interface, dynamic type casts can be used. For example, the following statements use dynamic type casts to obtain an object’s IControl and IDataBound interface implementations. Because the actual type of the object is EditBox, the casts succeed.

```javascript
object obj = new EditBox();  
IControl control = (IControl)obj;  
IDataBound dataBound = (IDataBound)obj;
```

### Enums

An enum type is a distinct value type with a set of named constants. The following example declares and uses an enum type named Color with three constant values, Red, Green, and Blue.

```javascript
mod app;

import std;

enum Color  
{  
	Red,  
	Green,  
	Blue  
}

def printColor(Color color) {  
	switch (color) {  
		case Color.Red:  
			System.println("Red");  
			break;  
		case Color.Green:  
			System.println("Green");  
			break;  
		case Color.Blue:  
			System.println("Blue");  
			break;  
		default:  
			System.println("Unknown color");  
			break;  
	}  
}

def main(string[] args) : var {  
	Color c = Color.Red;  
	printColor(c);  
	printColor(Color.Blue);  
}  
```

Each enum type represents a static reference to the class `Enum`. In order to assign an enum to a variable it must be explicitly casted to a var.

When an enum member declaration does not explicitly specify a value, the member is given the value zero (if it is the first member in the enum type) or the value of the textually preceding enum member plus one.

Enum values can be converted to integral values and vice versa using type casts. For example

```javascript
var i = (var)Color.Blue;  // int i = 2;  
```

Considering that enums are static references to the type class `Enum` any enum declared must be assigned to it respective value otherwise its default value will be null as shown below

```javascript
Color c;

try {
	System.println(c); // NullptrException
} catch(NullptrException e) {}

c = Color.Red;
System.println(c); // outputs: Red
```
