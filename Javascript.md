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
- integer
- string
- float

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
Javascript handles asynchronous programming using a concept called promises. A promise is basically a container for the result of some asynchronous computation, which keeps track of the completion state of that function. A promise has three states, pending, complete, and rejected. A pending promise has not completed its operation as of yet and so has no value to return to the main program. When a promise completes the main thread can access the result of the promise. If a promise is rejected, that means that the operation encountered an error and will that rather than a value.


## Data Structures and Libraries
- Lists
- Node.js

## Under-the-hood
- Javascript engine - v8

## References
- [== vs ===](https://howtodoinjava.com/javascript/javascript-equality-vs-identity-operators/)
- [var, let, const](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)
- [Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
- [Template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
- [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest)