# What is functional programming?   
* There are three “types” of programming: procedural programming, object-oriented programming, and functional programming. 
* In object-oriented programming (OOP), we create “objects”, which are structures that have data and methods related to it. 
* In functional programming, everything is a function. Functional programming tries to keep data and behavior separate, and OOP brings those concepts together.  

### **Rules of functional programming -** 
> **Data is immutable:** If you want to change data, such as an array, you return a new array with the changes, not the original.  
> **Functions are stateless:** The function always gives the same return value for the same arguments.

### **Best practices that you should generally follow:**  
1. Your functions should accept at least one argument.  
1. Your functions should return data, or another function.
1. Don’t use loops.

Functional programming (FP) is an approach to software development that uses pure functions to create maintainable software. In other words, building programs by applying and composing functions. 

**Variables are Immutable:**
1. In functional programming, we can’t modify a variable after it’s been initialized. 
1. We can create new variables, but we can’t modify existing variables.
1. This really helps to maintain state throughout the runtime of a program. 
1. Once we create a variable and set its value, we can have full confidence knowing that the value of that variable will never change.  

### **Advantages:**  

* Pure functions are easier to understand because they don’t change any states and depend only on the input given to them. 
* The ability of functional programming languages to treat functions as values and pass them to functions as parameters make the code more readable and easily understandable.
* Testing and debugging is easier. Since pure functions take only arguments and produce output. They use immutable values, so it becomes easier to check some problems in programs written uses pure functions.
* It is used to implement concurrency/parallelism because pure functions don’t change variables or any other data outside of it.

### **Disadvantages:**  

* Sometimes writing pure functions can reduce the readability of code.
* Writing programs in recursive style instead of using loops can be bit intimidating.
* Writing pure functions are easy but combining them with the rest of the application and I/O operations is a difficult task.
* Immutable values and recursion can lead to decrease in performance.

# Important terms in functional programming

### **Immutability / Referential transparency:**
1. In functional programs variables once defined do not change their value throughout the program.
1. Functional programs do not have assignment statements. 
1. If we have to store some value, we define new variables instead. 
1. This eliminates any chances of side effects.
1. State of any variable is constant at any instant. 

```
x = x + 1 // here value of x has been changed so,
// it is not referential transparent.
```

### **Function Composition:**
It's the application of a function to the output of another function. e.g. 
```
const deductTaxes = (grossSalary) => grossSalary * 0.8
const addBonus = (grossSalary) => grossSalary + 500

const netSalary = addBonus(deductTaxes(2000))
```
![image](https://user-images.githubusercontent.com/124679059/220863985-77b3027a-ceca-434a-85bd-5f142b7c05fb.png)

### Deterministic Functions 
A function is deterministic if, given the same input, it returns the same output. For example:
```
const joinWithComma = (names) => names.join(', ')

console.log(joinWithComma(["Shrek", "Donkey"])) 
console.log(joinWithComma(["Shrek", "Donkey"])) 
```
A common non-deterministic function is Math.random which will give a new value each time.

![p2](https://user-images.githubusercontent.com/124679059/220864279-77f85fb3-ec64-48bc-9f29-4f6edb6cbae3.PNG)

### **Pure functions:**
A pure function is a function that is deterministic and has no side effects.
These functions have two main properties.  
* First, they always produce the same output for same arguments irrespective of anything else. 
* Secondly, they have no side-effects i.e. they do not modify any arguments or local/global variables or input/output streams called immutability. 
The pure function’s only result is the value it returns. e.g.

```
    function calculateGST( Price ) {
    return Price * 0.05;
    }
    console.log(calculateGST(15))
```
![p3](https://user-images.githubusercontent.com/124679059/220864482-8004e0fb-5fba-4ec0-bc38-c8eaa082989e.PNG)

### **Recursion**: 
1. There are no “for” or “while” loop in functional languages. 
1. Iteration in functional languages is implemented through recursion. 
1. Recursive functions repeatedly call themselves, until it reaches the base case. 
e.g.
```
fib(n)
    if (n <= 1)
        return 1;
    else
        return fib(n - 1) + fib(n - 2);

```

### **Higher Order function:**
The functions which take at least one function as parameter or returns a function as it results or performs both is called Higher Order Function. It is a great tool when it comes to functional programming. There are three important functions -  
* map()
* filter()
* reduce()

**Program to double elements of an array**  
without map
```
const num = [10, 20, 30];
const num10 = [];
for(let i = 0; i < num.length; i++) {
  num10.push(num[i] * 2);
}
console.log(num10);
```
with map
```
const num = [10, 20, 30];
const num10 = num.map(i => i * 2);
console.log(num10);
```
![p4](https://user-images.githubusercontent.com/124679059/220865307-686ca026-9053-4780-bee1-23485ca913ef.PNG)

**Program to check which students are present** 
without filter
```
var students = [
  { name: 'John', status: true},
  { name: 'Micheal', status: false },
  { name: 'Ade', status: true },
  { name: 'Enuel', status: false },
  { name: 'Alamu',status: true },
];
var presentStudent= [];
for(let i = 0; i < students.length; i++) {
  if(students[i].status >= true) {
    presentStudent.push(students[i].name);
  }
}
console.log(presentStudent);
```
with filter-  

```
var students = [
  { name: 'John James', status: true},
  { name: 'Micheal Obi', status: false },
  { name: 'Bola Ade', status: true },
  { name: 'Emmanuel', status: false },
  { name: 'Faithfulness Alamu', status: true },
];
var presentStudent =students.filter(student => student.status == true);
console.log(presentStudent);
```
![p5](https://user-images.githubusercontent.com/124679059/220865698-a7aea0ad-bc75-442b-88b8-a385252c9c2c.PNG)

**Reduce-**    
This method executes a callback function on every element in the array, which results in a single value. The method accepts two arguments:
* Callback function
* Initial value

**Program to add number of an array**
without reduce  
```
var numbers = [10, 29, 11, 43, 37];
let addition = 0;
for(let i = 0; i < numbers.length; i++) {
  addition = addition + numbers[i];
}
console.log(addition);
```
with reduce -
```
const numbers = [10, 29, 11, 43, 37];
const addition = numbers.reduce((sum, value) => sum + value, 10);
console.log(addition); 
```
![p6](https://user-images.githubusercontent.com/124679059/220866073-502dc481-21cb-4715-8841-fabc5d5e33dc.PNG)

### **Arity**
Arity is the number of arguments that a function takes.

```
var display = function(value)
{
    console.log (value);
}

var sum = function(first, second)
{
    console.log (first+second);
}
display(100)
sum(10,30)
```
![p7](https://user-images.githubusercontent.com/124679059/220866625-19ed5672-0402-4f63-9983-86c623b08f7d.PNG)

### **Curried Functions**
Currying is the transformation of a function with multiple arguments into a sequence of single-argument functions. That means converting a function like this f(a, b, c, ...) into a function like this f(a)(b)(c)...   
Normally we write -

```
function isGreaterThan(a, b) {
  return b > a;
}

console.log(isGreaterThan(3,5))
```

By currying this program -

```
function isGreaterThan(a) {
  return function(b) {
    return b > a;
  }
}
console.log(isGreaterThan(3)(5))
```
![p8](https://user-images.githubusercontent.com/124679059/220866995-7305a805-3484-4150-94eb-9012759c837e.PNG)

### **Functors**
A functor is simply something that can be mapped over. In OOP-speak, we’d call it a ‘Mappable’ instead. An array can be mapped over — you can map a function over an array as -

```
console.log([ 2, 4, 6 ].map(x => x + 3))
```

if we want to create a program to add anything by 1 then we may write something like this -

```
function plusl(value) {
if (Array.isArray(value)) {
var newArray = []
for(var i=0; i<value.length;i++) 
newArray [i] = value[i] + 1
return newArray
}
if(typeof value === 'string') 
{
var chars = value.split('')
var newCharArray = []
for(var i=0; i<chars.length;i++) 
newCharArray[i] =String. fromCharCode(chars[i].charCodeAt(0) + 1)

return newCharArray.join('')
}
return value + 1
}
console. log(plusl('ABC')) 
console. log(plusl([1,2,3,4,5])) 
console. log(plusl(8)) 
```
![i1](https://user-images.githubusercontent.com/124679059/221486146-9dc7e5f9-3e68-4128-bb9a-618b3241af07.PNG)

And what if we want to perform this task by minus of subtraction operation as well. It will become much more complex.
Which can be done in much more easy and effective way by using functors, like this-

```
function stringFunctor(value,fn){
    var chars = value.split("")
    return chars.map(function(char){
        return String.fromCharCode(fn(char.charCodeAt(0)))
    }).join("")
} 
function minus1(value){
    return value-1;
}
function plus1(value){
return value + 1
}
console. log(stringFunctor('ABC',plus1)) 
console. log(stringFunctor('XYZ',minus1)) 
console. log([1,2,3,4,5].map(plus1)) 
console. log([1,2,3,4,5].map(minus1)) 
console. log(plus1(8))
console. log(minus1(8))
```
![i2](https://user-images.githubusercontent.com/124679059/221488287-31976780-42e5-482c-8148-6d2f6d0b4f88.png)

### Closure 
A closure is a feature of JavaScript that allows inner functions to access their outer scope. Closure helps in binding a function to its outer boundary and is created automatically whenever a function is created. 

```
function outer()
{
    var b = 1;
    function inner(){
        return b;
    }
    b=10;
    return inner;
}
var inner=outer();
console.log(inner());
```
![p10](https://user-images.githubusercontent.com/124679059/220891378-3f51a780-e842-4557-88ec-baff9ec1dd56.PNG)



