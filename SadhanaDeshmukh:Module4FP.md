# What is functional programming?   
* There are three “types” of programming: procedural programming, object-oriented programming, and functional programming. 
* In object-oriented programming (OOP), we create “objects”, which are structures that have data and methods related to it. 
* In functional programming, everything is a function. Functional programming tries to keep data and behavior separate, and OOP brings those concepts together.  

**Rules of functional programming -** 
> **Data is immutable:** If you want to change data, such as an array, you return a new array with the changes, not the original.  
> **Functions are stateless:** The function always gives the same return value for the same arguments.

**Best practices that you should generally follow:**  
1. Your functions should accept at least one argument.  
1. Your functions should return data, or another function.
1. Don’t use loops.

Functional programming (FP) is an approach to software development that uses pure functions to create maintainable software. In other words, building programs by applying and composing functions. 

**Pure functions:**
These functions have two main properties.  
* First, they always produce the same output for same arguments irrespective of anything else. 
* Secondly, they have no side-effects i.e. they do not modify any arguments or local/global variables or input/output streams called immutability. 
The pure function’s only result is the value it returns.