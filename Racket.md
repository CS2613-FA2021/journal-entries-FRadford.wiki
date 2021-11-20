## Syntax and Semantics
Racket uses an older style of syntax similar to languages like Lisp and Scheme which is very different from modern languages like Java, Python, and JavaScript. Every statement in racket is an expression which means that everything must be wrapped with brackets to group statements into expressions. For example, even operators must be defined as an expression, addition - `(+ 1 2)` would return 3. This can make longer expressions difficult to read as the operators are not in the same order as they would be mathematically.

As such, the language has no real concept of keywords, `define` for example, which defines a new variable or function, is itself a function; as are conditionals, loops, and more. The define function can define either a new variable or a new function, like in Python and JavaScript, types are not defined by the programmer but instead automatically handled by the language.

### Useful Types
|Type|Definition|
|----|----------|
|Boolean|True or False|
|Number|Either an integer, ratio, or floating point number|
|Character|A single character|
|String|A string of characters|

- everything in brackets (S-expression)
- operators can be thought of as functions
- (function arg1 arg2) for example
- (+ 1 2) => 3
- define keyword defines both functions and variables

## Supported Paradigms
Racket is primarily a functional language but does support some object oriented features.

## Data Structures and Libraries
- list type is linked list
- hash map
- slideshow

## Under the hood
One of Rackets main stated use-cases is to write other languages, the language definition at the top of each file is an important part of the language. For example the "slideshow" language is written in racket and is built to create slideshow presentations in a programmatic way. Another example is the "Pollen" language which is built to create documentation and e-books.
- dynamic typing - similar to python
- interpreted 

## References
[Racket docs](https://docs.racket-lang.org/)
[Learn Racket in Y minutes](https://learnxinyminutes.com/docs/racket/)