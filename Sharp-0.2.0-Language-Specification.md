## Introduction

Sharp is a simple and modern, type-safe object oriented programming language. Sharp has its roots in the C family of languages as well as other languages such as C# and Java, and will be immediately familiar to C, C++, and Java programmers. Sharp is aimed to be nimble and efficient in the way you program to offer certain benefits you get from C++, Java and C#.

Several Sharp features aid in the construction of robust and durable applications: Garbage collection automatically reclaims memory occupied by unused objects; exception handling provides a structured and extensible approach to error detection and recovery; and the type-safe design of the language makes it impossible to read from uninitialized variables, to index arrays beyond their bounds, or to perform unchecked type casts.

Sharp uses an object-oriented primitive "wrapper" type model (int, long, double, char, bool, float, short), which are often called boxed types. These are heap allocated class objects which are passed by reference, and exist in parallel to Sharp's primitive type (var).

This guide describes the essential features of the sharp language. Although later chapters describe rules and exceptions in a detail-oriented and sometimes mathematical manner, this chapter strives for clarity and brevity at the expense of completeness. The intent is to provide the reader with an introduction to the language that will facilitate the writing of early programs and the reading of later chapters.

### Hello World

The “Hello, World” program is traditionally used to introduce a programming language. Here it is in Sharp:

```javascript
mod application;

import std;

class Starter 
{
      public static def main(string[] args) : var
      {
          System.println("Hello, World");
      }
}

```

Sharp source files typically have the file extension .sharp or .sh. Assuming that the “Hello, World” program is stored in the file hello.sh, the program can be compiled with the Sharp compiler using the command line

```
sharpc hello.sh
```

which produces an executable assembly named hello. The output produced by this application when it is run is

```
Hello, World
```

The “Hello, World” program starts with a mod directive that states what module your application resides in. Modules provide a hierarchical means of organizing Sharp programs and libraries. Modules contain a multitude of different classes and interfaces--for example, the std module contains a number of classes, such as the System class referenced in the program, and a number of other classes, such as string and Array. A import directive that references a given module enables unqualified use of the classes that are members of that module. Because of the import directive, the program can use System.println as shorthand for System.cHandler.printData.

The Start class declared by the “Hello, World” program has a single member, the method named main. The main method is declared with the static modifier. While instance methods can reference a particular enclosing object instance using the keyword self, static methods operate without reference to a particular object. By convention, a static method named main serves as the secondary entry point of a program.
The output of the program is produced by the println method of the System class in the std module. This class is provided by the standard Sharp Framework classes, which, by default, are automatically referenced by the Sharp compiler. Note that Sharp itself contains a separate runtime library nested inside the standard libraries to allow for your program to execute properly.

### Program Structure

The key organizational concepts in Sharp are programs, modules, types, members, and assemblies. Sharp programs consist of one or more source files. Programs declare types, which contain members and can be organized into modules. Classes and interfaces are examples of types. Fields, methods, and delegates are examples of members. When Sharp programs are compiled, they are physically packaged into assemblies. Assemblies typically do not have file extensions because the language is interpreted.

The Example

```javascript

mod std.collections;

class Stack 
{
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
    
    class Extry 
    {
        public Entry next;
        public object data;
        public Entry(Entry next, object data) {
        	self->next = next;
        	self->data = data;
        }
    
    }
}
```

declares a class named Stack in a module called std.collections. The fully qualified name of this class is std.collections#Stack. The class contains several members: a field named top, two methods named push and pop, and a nested class named Entry. The Entry class further contains three members: a field named next, a field named data, and a constructor. Assuming that the source code of the example is stored in the file collections.sh, the command line
sharpc collections.sh
compiles the example as a executable. Assemblies contain executable code in the form of Intermediate Language (IL) instructions, and symbolic information in the form of metadata.
Because an assembly is a self-describing unit of functionality containing both code and metadata, there is no need for #include directives and header files in Sharp. Currently Sharp does not provide functionality to create such assembly as a library (code without a main method) to be compiled and used by other programs, so any code that is to be used must be included in your source code.

Sharp permits the source text of a program to be stored in several source files. When a multi-file Sharp program is compiled, all of the source files are processed together, and the source files can freely reference each other—conceptually, it is as if all the source files were concatenated into one large file before being processed. Forward declarations are never needed in Sharp because, with very few exceptions, declaration order is insignificant. Sharp does not limit a source file to declaring only one public type nor does it require the name of the source file to match a type declared in the source file.

### Types and variables

There are two kinds of types in Sharp: native types and reference types. Variables of native types directly contain their data whereas variables of reference types store references to their data, also known as objects. With reference types, it is possible for two variables to reference the same object and thus possible for operations on one variable to affect the object referenced by the other variable. With native types, the variables each have their own copy of the data, and it is not possible for operations on one to affect the other.
Sharp’s reference types are further divided into class types, interface types, and array types.
The following table provides an overview of Sharps’s type system.

**Category**| |**Description**
:-----:|:-----:|:-----:
Native Types| |var: any type of numerical/boolean value
| Reference Types|Class types|object, int, long, short, char, uint, ulong, ushort, uchar
| | |Unicode strings: string
| | |User-defined types of the form class C {...}
| |Interface types|User-defined types of the form interface I {...}
| |Array types|for example, int[]
| |Delegate types|User-defined types of the form e.g. delegate::D(...)


The integral var type represents any number from 0 to 1.7976931348623158e+308 and negative respectively with 16 digit precision

Character and string processing in Sharp uses Unicode encoding. The char type represents a UTF-16 code unit, and the string type represents a sequence of UTF-16 code units.


