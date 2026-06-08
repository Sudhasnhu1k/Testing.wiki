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

### Event delegation [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Event delegation is a technique where you attach a single event listener to a parent element, and that event listener handles events occurring on its child elements. It helps optimize performance and reduce memory consumption.


### 1.1 Event Loop [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

![1000126711](https://github.com/user-attachments/assets/41eb5155-83c5-494e-b2af-29bfa53ff2ce)


### 1.2 Call, Bind, Apply  [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

![1000126710](https://github.com/user-attachments/assets/d4d6dc7c-9a18-44bf-9224-74de42a4d86f)

### 3. Scope and Lexical concept[^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)
Scope: where you can access the value of our function in our code
Lexical environment is a place where variables and functions live or physically present during the program execution.
  
Lexical environment = execution context(EC) Local Memory + Reference to Lexical Environment of its parent.
  
Lexical Environment of its parent is the scope where a function is physically present or defined.  So, suppose a function x(), is defined and invoked in the GEC, when function x()'s EC is pushed  in the call stack, it stores a reference to its parent's lexical environment i.e. the GEC's memory.

Whenever a new Execution Context is pushed in the Call Stack it holds a reference to the Lexical Environment of its parent, i.e. the execution context(EC) memory from where it was invoked.

### 4. Let, Var, Const [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)
<img width="1616" height="648" alt="image" src="https://github.com/user-attachments/assets/c2b6ae64-3f8e-4876-b41c-8e8f6d66d999" />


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

* Promise methods

* Promise.all - Waits for all promises to resolve. If any promise rejects, the entire result is rejected.

* Promise.race - Returns the first settled (fulfilled/rejected) promise.

* Promise.allSettled - Waits for all promises to settle (resolve or reject) and returns their statuses.

* Promise.any - Returns the first fulfilled promise, ignoring rejections.


### 9.1 Promise vs Observable [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

* Promise 
Promises execute immediately on creation. Promises are eager

Promises emit single value

Promise don't have operators

Promise can't be cancel

* Observable 
Observables are declarative; computation does not start until subscription. Its Lazy

Emits multiple values over a period of time

Observables provides operatos like map, filter, reduce, retry, that is useful for complex transformation

Observables can be cancel using unscribe method

### 10. Async Await: [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

async/await is a modern JavaScript feature that simplifies working with asynchronous code. It allows you to write asynchronous code in a synchronous-like manner, making it easier to read, understand, and debug.

Why Use async/await?

Before async/await, JavaScript developers handled asynchronous code using:
Callbacks (led to callback hell)
Promises (better, but still required .then() chaining)
How async/await works - Declaring a function as async makes it return a promise automatically even if it is returning a simple value.

### 11. JavaScript Code is executed? [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

* A global execution context is created when a JS program is run
* Execution context is created in two phases - memory creation phase and code execution phase
* Whenever a function is executed, a new execution context is created
* The return keyword returns the thread of execution to the line where function was invoked
* When the function is completely executed, the execution context is deleted
* JS engine has a call stack to maintain the order of execution of execution context

### 12. use strict" in JavaScript

* "use strict"; is a directive in JavaScript that enforces stricter parsing and error handling.
* It helps catch common coding mistakes and prevents the use of certain bad practices.
Example:
`"use strict";`
`x = 10; // ReferenceError: x is not defined (without `var`, `let`, or `const`)`
* It is recommended for writing secure and optimized JavaScript code.


### 13. == And === [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

The “===” operator compares both content and type, whereas “==” compares only content


### 14. Relative, Absolute [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Static: The default value. Elements are positioned according to the normal flow of the document and are not affected by top, bottom, left, or right properties.

Relative: The element remains in the normal flow, but its final position is offset relative to its original position. Other elements on the page behave as if the element were still in its original location, so the offset might cause it to overlap other content.

Absolute: The element is removed entirely from the normal document flow. It is then positioned relative to its nearest positioned ancestor (an ancestor with a position other than static). If no positioned ancestor exists, it is positioned relative to the initial containing block (the viewport). The space the element would have occupied is closed up, and surrounding elements flow as if it were not there.

Fixed: This value is similar to absolute, but the element is always positioned relative to the browser's viewport. It stays in the same place on the screen even when the user scrolls the page. This is often used for persistent headers or footers.

### 15. SOLID Principle [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

SOLID Principles

SOLID is a set of five object-oriented design principles that help developers write clean, maintainable, and scalable code.

SOLID principles make applications easier to maintain, test, and scale.

S- Single Responsibility Principle (SRP)

A class or component should have only one reason to change.

Example (Frontend): A component should either handle UI rendering or business logic not both.

0 Open/Closed Principle (OCP)

Code should be open for extension but closed for modification.

We should be able to add new features without modifying existing tested code.

L- Liskov Substitution Principle (LSP)

A derived class should be replaceable for its base class without breaking functionality.

I Interface Segregation. Principle (ISP)

Avoid large, general-purpose interfaces. Instead, we should use small, specific ones.

D Dependency Inversion Principle (DIP)

High-level modules should not depend on low-level modules. Both should depend on abstractions.

In Angular, this is commonly achieved using Dependency Injection.


### 15. Introduction [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Hi, I am Sudhanshu Kumar. Thank you for this opportunity. I am a Frontend Developer with 4.5 years of experience, specializing in Angular, TypeScript, HTML, and CSS. I have been part of Agile teams, contributing to the design and development of scalable web applications, as well as supporting deployment activities. I am a quick learner with strong analytical and interpersonal skills, which help me adapt to new technologies and collaborate effectively with my team. I always aim to deliver quality work within timelines to meet business and customer expectations.

I am excited about the opportunity at Cybage, as I believe it will allow me to further enhance my expertise, work on innovative solutions, and contribute meaningfully to the team. I look forward to discussing how my skills and experience align with the role.

### 16. Project Details.[^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

In my current project, I am working for the AFS client, University-level management portal. The main goal is to digitalize and simplify the way university-related information is handled. My role was focused on frontend development using Angular, TypeScript, HTML, and CSS. I am responsible for creating responsive and user-friendly modules, integrating REST APIs for real-time data, and ensuring smooth performance. Since we followed Agile methodology, I also contributed to sprint activities and supported deployment tasks. Currently I am leading the 8 member team as my lead is on medical leave.


### 17. Why leaving the current company. [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

I completely understand your concern. My decision to explore new opportunities is not because of any issues with Accenture but rather a strong desire to align my career with a role that best fits my long-term goals. While Accenture has provided me with valuable experience, I realized that the opportunities at Deloitte—especially in terms of challenging projects, technical growth, and long-term career progression—are better aligned with my aspirations.

As for commitment, I want to assure you that I am not someone who frequently switches jobs. My priority is to find a company where I can contribute meaningfully, grow professionally, and stay for the long term. That’s why I have done thorough research about Deloitte’s work culture, projects, and growth opportunities. I am confident that this role is the right fit, and I am fully committed to growing with the company.


