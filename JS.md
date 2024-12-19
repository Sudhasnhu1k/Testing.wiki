### hoisting in JS? [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

   1. Hoisting in JavaScript is a process in which all the Variables, Functions and Class defination are declared BEFORE execution of the code 
3. Variables are initialised to UNDEFINED when they are declared and Function defination is storedAS IT IS.
4. They are declared in Memory Allocation Phase in the Memory Component of Execution Context, so we can use them even BEFORE they are declared.
5. UNDEFINED means Variable has been declared but value is not ASSIGNED but NOT DEFINED means Variables is NOT DECLARED.
6. When we assign Variable to a Function defination, we CAN NOT call this Variable as Function BEFORE declaration as it will behave as Variable with UNDEFINED value.

### Closure definition:  [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

  Closure definition: a function bound together with its lexical environment is known as Closure. This means an inner nested function has access to its parents' lexical scope, and is able to remember variables the were declared in that environment, even after that functions has been removed from the call stack.   

  * Uses of Closure
    1> Module Design Parent
    2> Currying
    3> Functions like "once"
    4> memoryize
    5> SetTimeouts
    6> Maintaining state in async world
    7> Iterators
	
    #### Currying [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

	Currying is a functional programming technique that involves breaking down a function that takes multiple arguments into a series of functions that take one argument each. This creates a chain of functions, where each function returns another function until the final result is achieved.

    ####  Memorization [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

	 Memorization in JavaScript is a technique used to optimize functions by caching the results of expensive function calls and returning the cached result when the same inputs occur again. 

### Scope and Lexical concept  [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)
Scope: where you can access the value of our function in our code
Lexical environment is a place where variables and functions live or physically present during the program execution.
  
Lexical environment = execution context(EC) Local Memory + Reference to Lexical Environment of its parent.
  
Lexical Environment of its parent is the scope where a function is physically present or defined.  So, suppose a function x(), is defined and invoked in the GEC, when function x()'s EC is pushed  in the call stack, it stores a reference to its parent's lexical environment i.e. the GEC's memory.

Whenever a new Execution Context is pushed in the Call Stack it holds a reference to the Lexical Environment of its parent, i.e. the execution context(EC) memory from where it was invoked.

### Let, Var, Const

<html>
<body>
<!--StartFragment-->
var | let | const
-- | -- | --
The scope of a var variable is functional or global scope. | The scope of a let variable is block scope. | The scope of a const variable is block scope.
It can be updated and re-declared in the same scope. | It can be updated but cannot be re-declared in the same scope. | It can neither be updated or re-declared in any scope.
It can be declared without initialization. | It can be declared without initialization. | It cannot be declared without initialization.
It can be accessed without initialization as its default value is “undefined”. | It cannot be accessed without initialization otherwise it will give ‘referenceError’. | It cannot be accessed without initialization, as it cannot be declared without initialization

<!--EndFragment-->
</body>
</html>var	let	const
The scope of a [var](https://www.geeksforgeeks.org/javascript-var/) variable is functional or global scope.	The scope of a [let](https://www.geeksforgeeks.org/javascript-let/) variable is block scope.	The scope of a [const](https://www.geeksforgeeks.org/javascript-const/) variable is block scope.
It can be updated and re-declared in the same scope.	It can be updated but cannot be re-declared in the same scope.	It can neither be updated or re-declared in any scope.
It can be declared without initialization.	It can be declared without initialization.	It cannot be declared without initialization.
It can be accessed without initialization as its default value is “undefined”.	It cannot be accessed without initialization otherwise it will give ‘referenceError’.	It cannot be accessed without initialization, as it cannot be declared without initialization


