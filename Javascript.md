## Syntax and Semantics
JavaScript's syntax is similar in many ways to Java's syntax but is generally less verbose and explicit. In Java, variables are statically typed and their type must be defined at creation and cannot change type during the execution of the program. JavaScript, like Python, is dynamically typed so variables are declared more generically and may be assigned to a different type at any time.
### Variables
Variables in JavaScript are dynamically typed, at definition there is no need to declare the type of the variable as it will be determined by the value it is assigned. To declare a variable, the keywords var, let, or const can be used -- let and const were introduced in 2015 in the ES6 specification to make variable behavior clearer. The three keywords differ in their scope, modifiability, and initial values. ([Article](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/))
#### Scope
Scope is the most important difference between var and the new keywords. Scope refers to the availability of a variable, for example a variable in the global scope can be accessed by any function whereas a variable in a function's scope cannot be accessed from outside that function. 

`var` can be in either global or function scope depending on where it is declared, if declared outside a function it will be global while if declared inside a function it will be restricted to that function. Sometimes the scope of a variable declared with var is unclear and can cause unexpected behavior.
```JavaScript
var example = "Some text";

if (5 > 2) {
    var example = "Some other text";
}

console.log(example); // Some other text
```
At first glance, I would assume that the example variable inside the if block is in that block's scope and has no effect outside of it but they are actually both in the same scope and the variable is overwritten.

`let` and `const` are restricted to a "block" scope, they can only be used within the curly braces they are defined in. This more restricted approach makes scoping more consistent and easier to understand. The same example using let rather than var looks like this:
```JavaScript
let example = "Some text";

if (5 > 2) {
    let example = "Some other text";
}

console.log(example); // Some text
```
Since the second let statement is inside the if block, it is in a different scope than the let statement outside the block and does not effect the variable outside the block.

#### Modifiability
`var` allows both re-declaration and modification, this also contributes to the bug above as the language does not complain when the example variable is re-declared.

`let` only allows modification and raises an error if a variable is re-declared in the same scope.

`const` is neither re-declarable or modifiable, const variables are fixed throughout the program. The exception to this is objects, while the object cannot be changed, its attributes can.

#### Initial Value / Hoisting
In JavaScript all variable declarations are "hoisted" to the top of their scope upon execution. When a variable is declared with var, this hoisted definition is initialized to the value `undefined`, this allows usage of the variable before it is given its proper value and can lead to some nasty bugs. Variables declared with let or const are not initialized with a value and will throw an error if they are used before they are assigned a value.

To Summarize:
|Keyword|Scope          |Modifiability        |Initial Value|
|-------|---------------|---------------------|-------------|
|var    |global/function|re-declare and update|undefined    |
|let    |block          |update only          |uninitialized|
|const  |block          |neither              |uninitialized|

**Note:** With the introduction of let and const, best practice is to **stop using var**
### Comparison operators
JavaScript includes two different operators to compare variables in a conditional statement; the equality operator (==), and the identity operator (===). While both compare the two variables and return a boolean, they differ in that the equality operator will attempt to convert both variables to the same type before comparing them while the identity operator will not. This is important to keep in mind when comparing varied types as these automatic conversions can be unintuitive. In general, to match the behavior of other languages, it is best to use the identity operator and convert explicitly.

For example while `"3" == 3` is true, `"3" === 3` is false as the types are not modified.

[See also](https://howtodoinjava.com/javascript/javascript-equality-vs-identity-operators/)

### Data Types
Mostly taken from (here)[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures]
|Type     |Description                                                   |
|---------|--------------------------------------------------------------|
|Boolean  |Represents a True or False value                              |
|Null     |Points to a non-existent value                                |
|Undefined|Has not been assigned a value                                 |
|Number   |Stores double precision floating point values                 |
|BigInt   |Stores integers of arbitrary value                            |
|String   |A collection of characters which can be indexed               |
|Symbol   |A unique and immutable value that can be used as an Object key|

## Supported Paradigms
JavaScript is a general purpose language that is mostly used for web development, but with runtimes like node.js, has branched out into desktop apps as well.

JavaScript code is commonly a mix of both object oriented and functional programming styles. Object oriented programming is often used to define the structure of data in a program while the features of functional programming, especially anonymous functions, lend themselves well to the event driven nature of the web. If desired, code can also be written in a more imperative or procedural way, which can be useful for simpler scripts.

Some paradigms that aren't well supported include declarative and logical. In declarative programming the programmer defines what should happen but not how it should happen. Markup languages and SQL are good examples of declarative languages. JavaScript isn't explicitly declarative but a programmer could write functions to be used in a declarative way. Logical programming defines a set of facts and rules which the language engine uses to automatically solve for given goals. This style has mostly fallen out of favor, and is mostly incompatible with other paradigms so only a few languages like Prolog support it.

|Paradigm       |Supported|Benefit                                                                   |
|---------------|---------|--------------------------------------------------------------------------|
|Object-Oriented|Yes      |Highly structured, easy to group functionality                            |
|Imperative     |Yes      |Simple listing of commands, one thing after another                       |
|Procedural     |Yes      |Imperative + common procedures can be separated out and re-used           |
|Functional     |Yes      |No global state, easy to reason about                                     |
|Event-Driven   |Yes      |Listeners and callbacks - easily handle asynchronous events               |
|Declarative    |Semi     |Declare what should happen, not how - e.g. SQL                            |
|Logical        |No       |Specify facts and rules, the language engine finds solutions automatically|

### Promises
Javascript handles asynchronous programming using a concept called promises. A promise is basically a container for the result of some asynchronous computation, which keeps track of the completion state of that function. A promise has three states, pending, complete, and rejected. A pending promise has not completed its operation as of yet and so has no value to return to the main program. When a promise completes the main thread can access the result of the promise. If a promise is rejected, that means that the operation encountered an error and will return that rather than a value.

There are a couple of ways to access the value of a promise in the latest versions of JavaScript, with the main two being .then and await. 

.then was introduced alongside promises as the first method of access, it is chained after the function call which will return a promise and defines a callback function to run when the promise completes. For example, you might have a function that is waiting for a response from an api and so it returns a promise. Using the then function would look something like `someApiCall().then(onSuccess, onFailure)` which defines what should be done if the promise is fufilled and if it is rejected. One major benefit of this approach is chaining, where multiple .then functions are chained on the end of a promise. Using chaining, you could get some data from one api, then pass it to another, then pass the data from that to a function that does a bunch of processing and then finally print something to the screen or write a file, all with chained .then calls, something like this:
```JavaScript
getSomething("search string")
.then(function(searchResult) {
    return getSomethingElse(searchResult);
})
.then(function(apiResult) {
    return doSomeProcessing(apiResult);
})
.then(function(final) {
    console.log("Did some processing and got: " + final);
});
```

The await keyword was added along with the async keyword which defines asynchronous functions and can only be used within them. Essentially, this keyword pauses the execution of the function it is called in and waits for a promise to be resolved before allowing execution to continue. Since it returns the value of the promise when one is available, it can be used like this `let response = await someApiCall()` and then the response value could be used by the rest of the function, this can save a lot of indentation when used as an alternative to callback functions but is a bit less elegant when it comes to chaining. The previous example could be implemented using async and await like this:
```JavaScript
async function processApi(searchString) {
    let searchResult = await getSomething(searchString);
    let apiResult = await getSomethingElse(searchResult);
    let final = await doSomeProcessing(apiResult);

    console.log("Did some processing and got: " + final);
};
```

But this approach really lends itself better to fewer await calls as they can get lost in the function easily.

## Data Structures and Libraries
### Data Structures
In JavaScript, everything is either a primitive data type or an object ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)). That said, objects allow a great deal of flexibility and the language supports some common data structures through objects out of the box, arrays and sets are some of the most commonly used while JSON is a major benefit of the JavaScript language.

"Arrays are regular objects for which there is a particular relationship between integer-keyed properties and the length property." ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)) - in layman's terms, arrays are a collection of other objects which are each identified by a unique number - their index. This makes them work very similar to arrays in Java and many other programming languages. JavaScript provides a number of array methods through the prototype system that make working with arrays simpler, the length of an array does not need to be defined at creation, objects are added with the `push()` method and removed with `pop()`, array length is a property, and functions like `indexOf()` make finding elements a breeze. In addition, JavaScript now provides typed arrays to allow for more consistency and efficiency when you know beforehand that all the elements an array contains will be of the same type.

Maps and Sets are known as "keyed collections" and both relate keys to values, in a map, both are set by the programmer (much like dictionaries in Python) while a set duplicates the value to both to create a unique set of objects. These keys and values can be any primitive type or object which allows a great deal of flexibility when working with them. 

Sets are a easy way to ensure that a list has no duplicate items as when a duplicate is added to a set, it is simply ignored. Sets implement many of the same methods as arrays and can generally be used interchangeably, one notable difference is that sets cannot be indexed directly, though `Set.values()` will return an indexable form of the collection. 

Since objects in JavaScript are more or less a collection of keys and values, they are very similar to maps on the surface. Some of the major differences are that maps do not include any default values like objects do, they maintain the order of their keys as they were inserted, and they can be easily iterated over; more details [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map).

As previously mentioned, objects in JavaScript are more or less a set of keys and values, however through prototyping they can also define functionality that each object will be able to perform. In recent versions of JavaScript, the class keyword was introduced to simplify defining objects with many functions and just generally make the syntax look more similar to other languages. JavaScript supports inheritance through this system as well as many other object oriented concepts, a fairly recent addition being easy private variables.

JavaScript Object Notation, or JSON, is a way of representing JavaScript objects in a textual format. It is often used for data exchange between websites and almost every API out there will return information encoded in JSON. This feature is so useful that many other programming languages have modules that can read JSON into their object format. JSON is a major benefit of the JavaScript language and makes interacting with other web services very easy and very powerful. This is probably a major contributor to the interconnected-ness of the modern internet.

To recap:
|Data Structure|Main Benefit                                                    |Notes                                                      |
|--------------|----------------------------------------------------------------|-----------------------------------------------------------|
|Array         |Store and process related data easily                           |More Java-like than Python-like                            |
|Map           |Store information organized by an easily accessible key         |Very similar to Python dictionaries                        |
|Set           |Store a unique set of objects, no duplicates                    |Makes removing duplicates from a list trivial              |
|Object        |Very generic, functionality can be added through prototyping    |New class keyword makes creating objects much more familiar|
|JSON          |Store the information that an object encodes in a textual format|Super great for communicating with APIs and the like       |

### Libraries
Libraries in JavaScript have traditionally been included one at a time in the HTML file for a webpage. With node.js and npm (node package manager), installing and managing libraries is far simpler and has led to an explosion in the number of available libraries. Some of the most useful ones include libraries like XMLHttpRequests to interact with other services, the plethora of unit testing frameworks to choose from, authentication, user interfaces, automation, database interaction, and many, many, more. Libraries exist to satisfy almost any functionality that you can think of and are widely used to simplify and empower JavaScript development.

## Under-the-hood
JavaScript has historically been an interpreted language, recently however, many implementations have added a just-in-time compiler to increase performance.

### Important Concepts
- Execution context
  - Stores everything that is needed to run a program; variable names and values; function names and definitions; and all the program instructions.
  - There exists a global execution context as well as an execution context for each function (this is to do with scope).
  - There is only one global execution context which holds all the global variables and functions.
  - Each function creates a new execution context which holds all its local variables and any child functions **every time it is executed**.
- Stack
  - A stack is known as a First-in-Last-Out structure where each new element is added on top of the last and must be removed from the stack before the next element can be removed.
  - In JavaScript, like many other languages, "stack frames" are added and removed from the execution stack in order to control the program flow.
  - A new stack frame is created for each execution context which holds all the variables it needs.
  - When the execution of one frame is done, control passes back to the caller so it can continue. 
- Lexical and Variable environments
  - Variable environments are declared for each new execution context and hold all variables declared with the `var` keyword.
  - Lexical environments on the other hand are defined for each block and hold variables declared with `let` and `const`.
  - This means each execution context can have multiple lexical environments
- Closure
  - Prevents the lexical environment of a function defined in one outer environment from being modified by the environment that calls it.
  - For example:
    ```JavaScript
    function functionA() {
        let outer = "function A"; // functionA's lexical environment

        function functionB() {
            console.log(outer);
        }
  
        return functionB;
    }

    function functionC(innerFunction) {
        let outer = "function C"; // functionC's lexical environment

        innerFunction(); // will conosole.log function A
    }
    ```
    When called by function C, function B still prints the variable that was defined in function A! Even when called by another function, the lexical environment of function B is not changed and remains as it was defined.
- Scope
  - All these different environments are generally summed as as different variable "scopes". 
  - `var` variables are available in the same function's scope while `let` and `const` variables are only available in the same block's scope.
- [See also](https://javascript.plainenglish.io/javascript-under-the-hood-a-comprehensive-look-at-scope-and-closure-9ccfb1bfbfb7)

### v8 Engine
Node.js is built using the v8 JavaScript engine which was originally developed for Google Chrome but has since been open-sourced. The engine is implemented in C++ and compiles JavaScript code down to machine code just before execution. This combined with their efficient garbage collector implementation has made it one of the most performant JavaScript runtimes out there. ([ref](https://v8.dev/))

## Final Thoughts
JavaScript is probably not a language I will use extensively from here on out, but I do like how easy asynchronous programming is once you understand promises and of course it is the language of the web and if I ever do any web development I can guarantee that I'll be using it again.

Probably the most difficult part of working with JavaScript for me is the level of uncertainty I seem to have with the value of a variable. With all the implicit conversions, and strange scoping behaviors I find myself working with the wrong type pretty often. This doesn't seem to happen as much with Python, maybe that's because I have more experience with it, or maybe its dynamic typing is just more robust but either way, I ran into issues with types pretty frequently during the assignment.

A fair amount of oddities arise from the split between ES6 and before which can make it difficult to find answers online that work with ES6 code. With unit testing in particular, I ran into an issue where jest could not deal with files that used import and export statements. Almost all the solutions I found online suggested using another library to convert ES6 imports to require statements at runtime until I finally found the configuration option I needed to make it work natively. This particular issue was because jest has only recently started supporting ES6 as far as I can tell but I imagine that many packages have similar troubles. This is not unlike the transition from Python 2 to Python 3 when I think about it, but I mostly never had any issues with that since I didn't start learning Python before Python 3 was widely supported.

On a more positive note, JavaScript with node is far more performant than I have been led to believe from what I have read online. This is probably down to the JIT compiler used by the v8 engine but it was surprising to me that even very large matrices could be summed in just a few milliseconds. I would have to do more looking into it, but because of the compiler, it might be more performant than Python in a lot of cases.

## References
- [== vs ===](https://howtodoinjava.com/javascript/javascript-equality-vs-identity-operators/)
- [var, let, const](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)
- [Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
- [Template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
- [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest)
- [Types and Data Structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
- [v8 Engine](https://v8.dev/)
- [Under the Hood](https://javascript.plainenglish.io/javascript-under-the-hood-a-comprehensive-look-at-scope-and-closure-9ccfb1bfbfb7)