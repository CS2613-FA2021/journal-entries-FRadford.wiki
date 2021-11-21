## Syntax and Semantics
Racket uses an older style of syntax similar to languages like Lisp and Scheme which is very different from modern languages like Java, Python, and JavaScript. Every statement in Racket is an expression which means that everything must be wrapped with brackets to group statements into expressions. For example, even operators must be defined as an expression, addition - `(+ 1 2)` would return 3. This can make longer expressions difficult to read as the operators are not in the same order as they would be mathematically.

As such, the language has no real concept of keywords, `define` for example, which defines a new variable or function, is itself a function; as are conditionals, loops, and more. The define function can define either a new variable or a new function, like in Python and JavaScript, types are not defined by the programmer but instead automatically handled by the language.

### Useful Types
|Type|Definition|
|----|----------|
|Boolean|True or False (`#t` and `#f` in Racket)|
|Number|Either an integer, ratio, or floating point number (e.g. `1`, `1/2`, `1.5`)|
|Character|A single character, defined by a hash followed by a slash (e.g. `#\A`)|
|String|A string of characters, defined by quotations (e.g. `"Hello!"`)|

### Conditionals
Conditionals in Racket work similarly to many other languages with the notable exception that the else clause cannot be omitted. A simple if statement may look something like this:
```Racket
(if (= (+ 2 2) 5)
    "Two plus two is five"
    "Two plus two is not five")
```
In this case, "Two plus two is not five" would be printed to the console. When an if statement does not need an else clause, it is common to use a false value in the else clause. For example
```Racket
(if (< 4 5))
    "Four is less than five"
    #f)
```
Racket also provides a fairly nice case like syntax with `cond` which evaluates a list of conditionals and executes the first matching statement. For example
```Racket
(define s "Hello Racket!")
(cond [(equal? s "Hello Racket!") "Hello World!"]
      [(equal? s "Goodbye!") "Bye!"]
      [else "What?"])
```
This syntax can be very powerful when defining recursive functions, which go very well with the functional nature of Racket.

### Recursion
Recursion works really well with Racket, so much so that it is often easier to write a recursive function to perform a task than the equivalent iterative process.

## Supported Paradigms
Racket is primarily a functional language, other paradigms could be implemented using the tools available (see [ProfessorJ](https://docs.racket-lang.org/profj/index.html)), but in general, Racket is made for the functional paradigm.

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