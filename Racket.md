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
### Lists and Pairs
> A list is recursively defined: it is either the constant null, or it is a pair whose second value is a list.

[Lists](https://docs.racket-lang.org/reference/pairs.html) in Racket are implemented as linked lists and can be constructed using either `list`, `cons`, or `'` as a shorthand. Lists and Pairs in Racket are immutable, meaning that their values cannot be modified once they are linked and the whole list must be re-created to modify any value.

|Function|Behavior|Examples|
|--------|--------|--------|
|`cons`  |Creates a pair from the two given arguments, the first argument is linked to the next|`(cons 1 2) => (1 2)`, `(cons 1 (list 2 3)) => (1 2 3)`|
|`list`  |Creates a list from its given arguments, not very useful for adding to lists|`(list 1 2) => (1 2)`, `(list (list 1 2) 3) => ((1 2) 3)`|
|`'`     |Shorthand for `list`|`'(1 2) => (1 2)`, `'('(1 2) 3) => ((1 2) 3)`|

There is a wide array of built-in functions that operate on lists in Racket, some of most useful include `map`, `filter`, `remove`, `sort`, and `member` but there are many, many more ([see docs](https://docs.racket-lang.org/reference/pairs.html)).

### Hash Tables
Hash tables are very similar to dictionaries in Python, as they map keys to values. Hash tables can be either mutable or immutable so that the programmer can choose which makes more sense for their application. Mutable tables are defined with `make-hash`, `make-hasheqv`, or `make-hasheq` depending on the comparison operator that will be used for comparing keys. Conversely, immutable tables are defined with `hash`, `hasheqv`, and `hasheq` respectively. For example:
```Racket
(define fruits (hash "apple" 'red "banana" 'yellow)) ; define an immutable hash table

(hash-ref fruits "apple") ; => 'red
(hash-ref fruits "coconut") ; => hash-ref: no value found for key: "coconut"
```
`hash-set` will return a new hash-table with the updated value when used on a immutable table while it will simply update the table if used on a mutable table.

### Libraries
Libraries in Racket are often implemented as a "language", though they are sometimes included directly into a Racket program using `require`. For example the slideshow library can either be included with `#lang slideshow` or with `(require slideshow)`. In the case of the slideshow package, it makes no difference as the slideshow language also exports all the functions from base Racket. The base language includes a lot of functionality, but modules exist for interacting with xml, working with dates, and more. While not exhaustive due to the relative lack of popularity of the language, the `raco` command line tool can be used to install packages from the Racket package database. Many of these packages are listed in the [Racket docs](https://docs.racket-lang.org/index.html).

#### Notable Libraries / Languages
|Title|Purpose|
|-----|-------|
|xml  |Used to read and write XML files|
|Pollen|Used for writing e-books with rich features|
|Slideshow|Used for create slideshow presentations programmatically|

## Under the hood
Racket is a dynamically typed language, similar to Python. Unlike JavaScript, Racket does not implicitly convert between types before comparisons or other operations. Racket also implements a precise garbage collector among various other optimizations.

Racket is a compiled language. In the interactive environment, the code is compiled on-the-fly and not saved out to a file after running the program. This can give the impression that Racket is an interpreted language because it does the compilation step automatically, but this compilation step is what makes the language not interpreted. Alternatively, the command line tool `raco` can be used to export a compiled file to disk or even to bundle a program into an executable ([Docs](https://docs.racket-lang.org/guide/performance.html?q=compiler#%28part._.J.I.T%29)).

### Languages
One of Racket's main use-cases is to write other languages, the language definition at the top of each file defines how that file will be executed. This essentially works by using Racket to parse another file into Racket expressions and then executing them. For example the "slideshow" language is written in Racket and is built to create slideshow presentations in a programmatic way. Another example is the "Pollen" language which is built to create documentation and e-books.

Scrolling through the libraries listed in the Racket docs, you'll find packages that implement many different languages in Racket such as Java, JavaScript, and Scheme. You'll also find many languages that have been implemented exclusively in Racket like Pollen, Heresy, and Pie. The author of [Beautiful Racket](https://beautifulracket.com/) strongly advocates for using Racket to write domain specific languages in his book (which he wrote using Pollen).

### Implementations
There are two main implementations of the Racket language, CS and BC, CS has been the default since Racket version 8.0. The CS implementation is implemented in the Chez Scheme language, a variant of Scheme. The older BC implementation was implemented in C, which itself has two distinct implementations with the main difference between them being in the garbage collector. In practice, there is little difference between the two implementations ([Docs](https://docs.racket-lang.org/guide/performance.html#%28tech._c%29)).

### Recap
- Racket is a compiled language - performance is good
- The standard implementation is in Chez Scheme
- Racket is a good base to build other languages on top of
- Dynamically typed
- Automatic memory management

## Final Thoughts
Personally, I struggled with the syntax of Racket a fair deal. Being so different from the other languages that I know makes it hard to look at a Racket file and quickly understand what each procedure is doing. Racket's focus on recursion over iteration was also jarring to me and I struggled to solve the assignment questions in the way I usually would in another language. That said, once I embraced this different way of thinking, I could imagine a way to solve each problem with recursion instead of loops.

I will probably not use Racket much after this, I believe that if I did it wouldn't take long before I run into a problem I can't solve and with the community being smaller, it may be difficult to find help. In contrast, Python and Java are equally capable languages and they have much larger communities which makes finding solutions to difficult problems far easier.

The one aspect of the language that I might come back for is the fact that it is structured to make creating new languages easier. If I were ever going to create a new language to do something specific, Racket might be a good option to do that with as many of the difficult implementation details are already taken care of, compared to using a language like C.

## References
- [Racket docs](https://docs.racket-lang.org/)
- [Learn Racket in Y minutes](https://learnxinyminutes.com/docs/racket/)
- [Beautiful Racket](https://beautifulracket.com/)