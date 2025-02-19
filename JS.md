### 1. hoisting in JS? [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

   1. Hoisting in JavaScript is a process in which all the Variables, Functions and Class defination are declared BEFORE execution of the code 
3. Variables are initialised to UNDEFINED when they are declared and Function defination is storedAS IT IS.
4. They are declared in Memory Allocation Phase in the Memory Component of Execution Context, so we can use them even BEFORE they are declared.
5. UNDEFINED means Variable has been declared but value is not ASSIGNED but NOT DEFINED means Variables is NOT DECLARED.
6. When we assign Variable to a Function defination, we CAN NOT call this Variable as Function BEFORE declaration as it will behave as Variable with UNDEFINED value.

### 2. Closure definition:  [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

  Closure definition: a function bound together with its lexical environment is known as Closure. This means an inner nested function has access to its parents' lexical scope, and is able to remember variables the were declared in that environment, even after that functions has been removed from the call stack.   

  * Uses of Closure

1> Currying
2> memoryize
3> SetTimeouts

#### Currying [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Currying is a functional programming technique that involves breaking down a function that takes multiple arguments into a series of functions that take one argument each. This creates a chain of functions, where each function returns another function until the final result is achieved.

####  Memorization [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Memorization in JavaScript is a technique used to optimize functions by caching the results of expensive function calls and returning the cached result when the same inputs occur again. 

### 3. Scope and Lexical concept[^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)
Scope: where you can access the value of our function in our code
Lexical environment is a place where variables and functions live or physically present during the program execution.
  
Lexical environment = execution context(EC) Local Memory + Reference to Lexical Environment of its parent.
  
Lexical Environment of its parent is the scope where a function is physically present or defined.  So, suppose a function x(), is defined and invoked in the GEC, when function x()'s EC is pushed  in the call stack, it stores a reference to its parent's lexical environment i.e. the GEC's memory.

Whenever a new Execution Context is pushed in the Call Stack it holds a reference to the Lexical Environment of its parent, i.e. the execution context(EC) memory from where it was invoked.

### 4. Let, Var, Const [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)


### 5.undefined vs not defined in JS [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

* Undefined is a Special Placeholder which is used to reserve memory for the variables in the memory creation phase. Even before a single line of code is executed JS engine assigns undefined to the variables.

* Not Defined means if we try to console or access any variable which is not declared in the code then we get Not Defined error.

### 6. Application Optimization [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Pagination and Infinite Scroll

Debounce User Input

Image Optimization

Code Splitting

Lazy Loading

### 7. RxJS (Reactive Extensions for JavaScript) [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

A library for reactive programming using observables, which makes it easier to handle asynchronous data streams like user inputs, HTTP requests, or real-time updates.
Manages complex event interactions (debouncing, throttling)

### 8. Observable  [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

* An Observable is a unique Object similar to a Promise that can help manage async code. Observables are not part of the JavaScript language so we need to rely on a popular Observable library called RxJS. The observables are created using new keyword.

Observer: 

* is a collection of callbacks that knows how to listen to values delivered by the Observable.


### 9. Promise [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

The promise is created with a callback function that takes two parameters: resolve and reject. The callback function is responsible for doing something asynchronous, which may succeed or fail. If the operation succeeds, the resolve function is called with the value. If the operation fails, the reject function is called with the reason.

The promise.then() method is used to handle the promise's fulfillment. The then() method takes a callback function that is called with the value of the fulfilled promise. The promise.catch() method is used to handle the promise's rejection. The catch() method takes a callback function that is called with the reason of the rejected promise.

### 10. Async Await: [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Async await is a modern JavaScript feature used to handle asynchronous operations, providing syntactic sugar over promises by allowing asynchronous code to be written in a synchronous-like manner

### 11. JavaScript Code is executed? [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

* A global execution context is created when a JS program is run
* Execution context is created in two phases - memory creation phase and code execution phase
* Whenever a function is executed, a new execution context is created
* The return keyword returns the thread of execution to the line where function was invoked
* When the function is completely executed, the execution context is deleted
* JS engine has a call stack to maintain the order of execution of execution context

### 12. 




### Relative, Absolute [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Relative: Positioned relative to its normal position.

Absolute: Positioned relative to the nearest positioned ancestor.

Fixed: Positioned relative to the viewport and doesn’t scroll.

### What is the box model in CSS?[^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)


Describes how an element’s size is calculated using:

Content

Padding

Border

Margin

### Introduction [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

My name is Sudhanshu Kumar, and I have 3.8 years of experience in software development. Currently, I am working with Accenture as an Angular Developer, where I have been involved in designing and developing a wide range of software applications using technologies such as Angular, TypeScript, HTML, CSS, Git, and Jenkins.

I have gained  experience in building scalable and high-performing web applications. I have had the opportunity to work in agile teams, collaborating closely with cross-functional teams to ensure timely delivery and high-quality solutions. I also support my team in deployment-related activities, helping to ensure smooth and efficient deployment processes.

I am very excited about the opportunity to contribute to Infosys and further develop my skills in a challenging and dynamic environment



