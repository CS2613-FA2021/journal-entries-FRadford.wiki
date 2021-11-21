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
Recursion works really well with Racket, so much so that it is often easier to write a recursive function to perform a task than the equivalent iterative process. As mentioned before, a common pattern is to use the `cond` statement to define these functions. For example, this function which I used in the assignment to generate a list of integers from 2 up to a given number, gave me some trouble when I tried to define it iteratively but is only two lines defined recursively. The function first checks if the length given is less than 2, and if it is not, it calls itself again but with the current length appended to the list and that length again reduced by one. This ultimately creates a list of all the numbers from the given length down to 2 and returns it to the caller.
```Racket
(define (create-list nums length)
  ; makes a list of integers from 2-n
  (cond [(< length 2) nums] ; base case -- end recursion
        [else (create-list (cons length nums) (sub1 length))] ; continue recursion
  )
)
```
[This](https://docs.racket-lang.org/guide/Lists__Iteration__and_Recursion.html#%28part._.Recursion_versus_.Iteration%29) quote from the Racket docs sums up the language's approach to recursion pretty nicely:
> ... recursion does not lead to particularly bad performance in Racket, and there is no such thing as stack overflow; you can run out of memory if a computation involves too much context, but exhausting memory typically requires orders of magnitude deeper recursion than would trigger a stack overflow in other languages. These considerations, combined with the fact that tail-recursive programs automatically run the same as a loop, lead Racket programmers to embrace recursive forms rather than avoid them.

Due to some optimizations and implementation choices that the Racket developers made, recursion in racket doesn't have the same memory costs as it does in other languages and can often be reduced to use the same memory as the equivalent iterative approach! This is a large part of what makes many Racket programs recursively defined.

This code snippet also highlights that there is no return keyword in Racket! This can be a bit difficult to reason with at first, but essentially, a function will return the last thing declared in it. For example the base case here, is simply the word `nums` this signals to the program that we would like to return the `nums` list from the function when it is finished.

### Iteration
There are still some cases where recursion isn't the best solution and so Racket also supports loops to allow for iterative processes to be implemented. That said, you won't find a while loop defined in Racket as this type of loop can almost always be defined recursively, what you will find is a flexible for loop that allows easy iteration over data structures.

Some examples include:
```Racket
; looping over the elements of a list
(for ([i (in-list '(1 2 3 4))])
    (displayln i)
)
; => 1 2 3 4

; looping 10 times
(for ([i 10])
    (displayln i)
)
; => 0 1 2 3 4 5 ...

; looping over multiple sequences
(for ([i 10] [j (in-list '("a" "b" "c"))])
    (printf "~a: ~a\n" i j)
)
; => 0: a 1: b 2: c
```
## Supported Paradigms
As previously mentioned, everything in the base Racket language is a function, however by creating a new language, the programmer can parse a file however they like. In [ProfessorJ](https://docs.racket-lang.org/profj/index.html) for example, the language code is written to parse Java code into the Racket language. Theoretically this allows any paradigm to be implemented in Racket while the language itself is functional.

In practice though, when writing programs with the Racket language, they will be mostly functional. However since Racket allows function calls outside of functions, it is also possible to write code in a more imperative or procedural way.

### Anonymous Functions
One of the main benefits of functional programming is the ability to write [anonymous functions](https://docs.racket-lang.org/guide/syntax-overview.html#%28part._.Anonymous_.Functions_with_lambda%29).
> Programming in Racket would be tedious if you had to name all of your numbers ... It turns out that having to name all your functions can be tedious, too.

Racket allows functions to be defined as a `lambda` expression which take no name for the function and therefore cannot be called again by name. This is useful in the case that a function is only used in one place and never again. For example the lambda function here is used to add an exclamation mark to the end of a string and is passed to a function which will apply it twice to a given string. Being so simple and unlikely to be needed outside of this context, it makes more sense to use an anonymous function here rather than defining it above and then using it.
``` Racket
(define (twice function value)
    (function (function value))
)

(twice (lambda (string) (string-append string "!")) "hello")
; => "hello!!"
```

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