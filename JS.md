### 1. hoisting in JS? [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

   1. Hoisting in JavaScript is a process in which all the Variables, Functions and Class defination are declared BEFORE execution of the code 
3. Variables are initialised to UNDEFINED when they are declared and Function defination is storedAS IT IS.
4. They are declared in Memory Allocation Phase in the Memory Component of Execution Context, so we can use them even BEFORE they are declared.
5. UNDEFINED means Variable has been declared but value is not ASSIGNED but NOT DEFINED means Variables is NOT DECLARED.
6. When we assign Variable to a Function defination, we CAN NOT call this Variable as Function BEFORE declaration as it will behave as Variable with UNDEFINED value.

### 2. Closure definition:  [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

A function bound together with its lexical environment is known as Closure. This means an inner nested function has access to its parents' lexical scope, and is able to remember variables the were declared in that environment, even after that functions has been removed from the call stack.   

  * Uses of Closure

1> Currying
2> memoryize
3> SetTimeouts

#### Currying [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Currying is a functional programming technique that involves breaking down a function that takes multiple arguments into a series of functions that take one argument each. This creates a chain of functions, where each function returns another function until the final result is achieved.

####  Memorization [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Memorization in JavaScript is a technique used to optimize functions by caching the results of expensive function calls and returning the cached result when the same inputs occur again. 

### 3. Application Optimization (LAZY LOADING.......) [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Pagination and Infinite Scroll
Debounce User Input
Image Optimization
Code Splitting
* Lazy Loading :
Lazy Loading is a technique in Angular where feature modules are loaded only when the user navigates to a specific route instead of loading the entire application at startup. This improves initial load time, reduces bundle size, and enhances application performance.


### 3. Call, Bind, Apply  [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

![1000126710](https://github.com/user-attachments/assets/d4d6dc7c-9a18-44bf-9224-74de42a4d86f)

### 4. Event delegation [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Event delegation is a technique where you attach a single event listener to a parent element, and that event listener handles events occurring on its child elements. It helps optimize performance and reduce memory consumption.


### 5. Event Loop [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

![1000126711](https://github.com/user-attachments/assets/41eb5155-83c5-494e-b2af-29bfa53ff2ce)

### 6. Excuation JavaScript Code? [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

* A global execution context is created when a JS program is run
* Execution context is created in two phases - memory creation phase and code execution phase
* Whenever a function is executed, a new execution context is created
* The return keyword returns the thread of execution to the line where function was invoked
* When the function is completely executed, the execution context is deleted
* JS engine has a call stack to maintain the order of execution of execution context


### 7. Scope and Lexical concept[^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)
Scope: where you can access the value of our function in our code
Lexical environment is a place where variables and functions live or physically present during the program execution.
  
Lexical environment = execution context(EC) Local Memory + Reference to Lexical Environment of its parent.
  
Lexical Environment of its parent is the scope where a function is physically present or defined.  So, suppose a function x(), is defined and invoked in the GEC, when function x()'s EC is pushed  in the call stack, it stores a reference to its parent's lexical environment i.e. the GEC's memory.

Whenever a new Execution Context is pushed in the Call Stack it holds a reference to the Lexical Environment of its parent, i.e. the execution context(EC) memory from where it was invoked.

### 8. Let, Var, Const [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)
<img width="1616" height="648" alt="image" src="https://github.com/user-attachments/assets/c2b6ae64-3f8e-4876-b41c-8e8f6d66d999" />


###95.undefined vs not defined in JS [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

* Undefined is a Special Placeholder which is used to reserve memory for the variables in the memory creation phase. Even before a single line of code is executed JS engine assigns undefined to the variables.

* Not Defined means if we try to console or access any variable which is not declared in the code then we get Not Defined error.


# 10. RxJS (Reactive Extensions for JavaScript) [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

A library for reactive programming using observables, which makes it easier to handle asynchronous data streams like user inputs, HTTP requests, or real-time updates.
Manages complex event interactions (debouncing, throttling)

## 11. Operator RxJS:

* switchMap:
Cancels the previous API call if a new one is triggered.
Use when you only care about the latest API request.

* mergeMap:
Allows multiple API calls to run concurrently.
Use when you need results from all API calls, even if they overlap.

* concatMap:
Executes API calls sequentially, waiting for the previous one to complete before starting the next.
Use when strict sequential execution is required.

* exhaustMap()
Ignores new requests until current one completes.
`buttonClick$`
`.pipe(`
  `exhaustMap(() =>`
    `this.http.post('/submit')`
  `)`
`)`
`.subscribe();`

* forkJoin()

Waits for all observables to complete.

forkJoin({
  users: this.http.get('/users'),
  roles: this.http.get('/roles')
})
.subscribe(result => {
  console.log(result);
});
Use Case

Load multiple APIs on page load.

### 12. Observable vs Observer [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

* An Observable is a unique Object similar to a Promise that can help manage async code. Observables are not part of the JavaScript language so we need to rely on a popular Observable library called RxJS. The observables are created using new keyword.

Observer: 

* is a collection of callbacks that knows how to listen to values delivered by the Observable.


### 13. Promise [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

The promise is created with a callback function that takes two parameters: resolve and reject. The callback function is responsible for doing something asynchronous, which may succeed or fail. If the operation succeeds, the resolve function is called with the value. If the operation fails, the reject function is called with the reason.

The promise.then() method is used to handle the promise's fulfillment. The then() method takes a callback function that is called with the value of the fulfilled promise. The promise.catch() method is used to handle the promise's rejection. The catch() method takes a callback function that is called with the reason of the rejected promise.

* Promise methods

* Promise.all - Waits for all promises to resolve. If any promise rejects, the entire result is rejected.

* Promise.race - Returns the first settled (fulfilled/rejected) promise.

* Promise.allSettled - Waits for all promises to settle (resolve or reject) and returns their statuses.

* Promise.any - Returns the first fulfilled promise, ignoring rejections.


### 14 Promise vs Observable [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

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

### 15. Async Await: [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

async/await is a modern JavaScript feature that simplifies working with asynchronous code. It allows you to write asynchronous code in a synchronous-like manner, making it easier to read, understand, and debug.

Why Use async/await?

Before async/await, JavaScript developers handled asynchronous code using:
Callbacks (led to callback hell)
Promises (better, but still required .then() chaining)
How async/await works - Declaring a function as async makes it return a promise automatically even if it is returning a simple value.

# 16. NgRX [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)
It is a framework for building reactive applications in Angular by managing global and local state. It implements the Redux pattern using RxJS and Angular Signals, ensuring a predictable, unidirectional data flow that is ideal for large-scale enterprise applications.

Best for global state shared across multiple features. It relies on a unidirectional data flow composed of five main elements:

* Store: A single, immutable database in the client that serves as the single source of truth.
* Actions: Unique events dispatched by components or services that express what happened (e.g., [Book List] Load Books).
* Reducers: Pure functions that listen to actions and return a new, updated state.
* Selectors: Pure functions used to slice and query specific pieces of data from the store.
* Effects: Side-effect model utilizing RxJS to isolate asynchronous operations (like API fetching) from components.

### 16. use strict" in JavaScript

* "use strict"; is a directive in JavaScript that enforces stricter parsing and error handling.
* It helps catch common coding mistakes and prevents the use of certain bad practices.
Example:
`"use strict";`
`x = 10; // ReferenceError: x is not defined (without `var`, `let`, or `const`)`
* It is recommended for writing secure and optimized JavaScript code.


### 13. == And === [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

The “===” operator compares both content and type, whereas “==” compares only content


### 17. Introduction [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Hi, I am Sudhanshu Kumar, and I have over 5 years of experience as a Frontend Developer specializing in Angular, TypeScript, JavaScript, HTML, CSS, API integration and performance optimization

Currently, I am working with Accenture as a Senior Angular Developer, contributing to projects for Google. I have experience building scalable applications, improving application performance, and delivering high-quality solutions in Agile environments. I am also involved in performance optimization, code reviews, defect resolution, and collaborating with cross-functional teams to deliver quality solutions.

I am passionate about building efficient, user-centric applications, learning new technologies, and solving complex business problems. 

Thank you, and I look forward to discussing my experience in more detail.

### 16. Project Details.[^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

Currently, I am working on the Clover Project for Google through Accenture. Clover is a web application used to manage and track the development of features for Google Pixel devices.

For example, if Google plans to introduce a new audio feature or enhance an existing one, the entire process—from requirement gathering, development, testing, approvals, and final release—is tracked through this application. It helps different teams such as Product Managers, Developers, QA, and Test Engineers work together and monitor the progress of features.

The frontend of the application is built using Angular, TypeScript, HTML, and CSS, while the backend is developed using Java.

One interesting aspect of the project is that we use Protocol Buffers (Protobuf) for communication between the frontend and backend. Instead of sending data in large JSON formats, Protobuf helps us exchange data in a smaller and faster format, which improves performance.

My role involves developing new UI features, enhancing existing functionalities, integrating backend APIs, implementing state management using NgRx and Signals, optimizing application performance, fixing bugs, participating in code reviews, and working closely with backend and QA teams in an Agile environment.


### 17. Why leaving the current company. [^](https://github.com/Sudhasnhu1k/Testing/wiki/JS#wiki-pages-box)

I completely understand your concern. My decision to explore new opportunities is not because of any issues with Accenture but rather a strong desire to align my career with a role that best fits my long-term goals. While Accenture has provided me with valuable experience, I realized that the opportunities at Deloitte—especially in terms of challenging projects, technical growth, and long-term career progression—are better aligned with my aspirations.

As for commitment, I want to assure you that I am not someone who frequently switches jobs. My priority is to find a company where I can contribute meaningfully, grow professionally, and stay for the long term. That’s why I have done thorough research about Deloitte’s work culture, projects, and growth opportunities. I am confident that this role is the right fit, and I am fully committed to growing with the company.


