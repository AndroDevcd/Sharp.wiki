## Introduction

Sharp is a simple and modern, type-safe object oriented programming language. Sharp has its roots in the C family of languages as well as other languages such as C# and Java, and will be immediately familiar to C, C++, and Java programmers. Sharp is aimed to be nimble and efficient in the way you program to offer certain benefits you get from C++, Java and C#.

Several Sharp features aid in the construction of robust and durable applications: Garbage collection automatically reclaims memory occupied by unused objects; exception handling provides a structured and extensible approach to error detection and recovery; and the type-safe design of the language makes it impossible to read from uninitialized variables, to index arrays beyond their bounds, or to perform unchecked type casts.

Sharp uses an object-oriented primitive "wrapper" type model (int, long, double, char, bool, float, short), which are often called boxed types. These are heap allocated class objects which are passed by reference, and exist in parallel to Sharp's primitive type (var).

This guide describes the essential features of the sharp language. Although later chapters describe rules and exceptions in a detail-oriented and sometimes mathematical manner, this chapter strives for clarity and brevity at the expense of completeness. The intent is to provide the reader with an introduction to the language that will facilitate the writing of early programs and the reading of later chapters.

### Hello World

The “Hello, World” program is traditionally used to introduce a programming language. Here it is in Sharp:

```javascript
mod application;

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

