# Python
Python is a general purpose programming language, which runs in an interpreter. This makes it quick and easy to work with but not so great when execution speed or memory efficiency are concerns.
## Syntax
Python uses syntax closer to English than many other programming languages, most symbols are replaced with keywords like and, or or, while braces defining blocks are replaced with indentation. Some love the simplicity of this while others hate that the language enforces a format on their code. Personally, its straightforwardness helps me a great deal with readability and makes it easier to get up to speed after a break.

A good example to showcase Python's unique quirks is the for loop, in Java for example, a for loop might look something like this:
```Java
for (int i = 0; i < 10; i++) {
    System.out.println("Hello World!");
}
```
While in Python, that same loop would be implemented something like this:
```Python
for i in range(10):
    print("Hello World!")
```

Notice the lack of brackets, the function "range", the indentation, even the print statement. In this case, the range function is returning a list of numbers from 0 to 9, inclusive, which the for loop uses as the value of i for each iteration. The for loop in Python is really more similar to a for-each loop in Java, rather than checking a condition each time, it checks if the _iterable is exhausted_. [More info](https://docs.python.org/3/reference/compound_stmts.html#for).

Maybe you want to print all the values from a list, in Python that would go something like this:
```Python
numbers = [1, 4, 54, 2, -20]

for num in numbers:
    print(num)
```
Each iteration, the variable "num" is set to the next number in the list, first 1, then 4, then 54, and so on. While for loops are often used to operate on each element of a list, this saves a bit of time and more importantly clearly communicates the intent of the programmer.

### Keywords
Python is dynamically typed (or "duck" typed), which means that there is no need to explicitly declare the type of a variable, `foo = 5` will recognize that 5 is an integer and treat it as such. However, the language is also strongly typed, meaning that it will not automatically convert between incompatible types. In practice, numeric types can operate on each other, 5 + 4.5 will return 9.5, but ambiguous operations like "Hello" + 5 first requires 5 to be converted to a string ("Hello" + str(5)).

Python also reserves some [keywords](https://docs.python.org/3/reference/lexical_analysis.html#keywords) with special meanings that may not be used as variable or class names:
```
False      await      else       import     pass
None       break      except     in         raise
True       class      finally    is         return
and        continue   for        lambda     try
as         def        from       nonlocal   while
assert     del        global     not        with
async      elif       if         or         yield
```
To highlight some of the more unique ones, "with" wraps a block of code with functionality at the start and end of the block, "as" is often used in conjunction with "with" to rename an identifier given by the wrapper, and "in" is used to operate on the items of an iterator.

"with" is particularly useful when working with files, a block like this:
```Python
with open("example.txt", "r") as file:
    do_something()
    write_something()
```
Handles opening and closing the file automatically by calling the special object methods "\_\_enter\_\_" and "\_\_exit\_\_" on the object returned from the expression (in this case the "open" function). On a file object like this, that means simply returning itself in the "\_\_enter\_\_" method and closing the file in the "\_\_exit\_\_" method. [See also](https://docs.python.org/3/reference/compound_stmts.html#with).

"in" is an interesting case as it behaves differently as part of a for loop than part of a conditional statement. When used with an if statement it will search the iterator to check if a value is inside it ([docs](https://docs.python.org/3/reference/expressions.html#in)), while when used as part of a for loop it's more to indicate what value each iteration will be assigned.

## Paradigms
Python is really an object oriented programming language, while functions can be written outside of a class, everything that makes up the language is an object. Where Java has primitive types that are defined by the platform, even integers and floats are objects in Python. One of Python's main goals is to make programming easier and in many ways the language has been designed for ease of use over performance. This decision is one such feature, it makes interacting with the language far more consistent but it does sacrifice the performance benefits of simplifying those primitive types.

Python offers the flexibility to choose object oriented design for complex problems or to write simple functions in a quick script to automate a daily task.
## Data Structures and Libraries
### Data Structures
Python supports a variety of data structures natively and allows new ones to be created easily using specialized classes. The most basic data structures supported are lists, dictionaries, tuples, sets, and objects. 

Lists are similar to Java's arrays in how they function, however they are not as efficient since they are implemented in a more flexible way. Python lists are dynamically allocated and the programmer does not need to specify the size of a list when it is created. In addition, lists can contain a mix of other types within them. While these two features make lists much more flexible than arrays, it also means that they are not as efficient as the more specialized array. Large lists in particular can slow down processing significantly even under fairly simple operations.

Dictionaries are one of python's most useful data structures, each value in the dictionary is associated with a unique key allowing for a highly organized way of managing data.

Tuples are similar to lists, however they are _immutable_, meaning that after they are created, the values within cannot be modified in the same way a list's items can. This allows them to be more efficient while maintaining many of the useful features of lists. They should not be used when the data will need to be modified in place as the tuple must be entirely recreated to modify any of the values inside.
Sets are a unique kind of list and are even more efficient than other data structures. They have the limitation that each value must be unique, if the programmer attempts to add a duplicate value it simply will not be added to the set. While highly specialized, processing a set is much faster than processing a list.

Any other data structure a system calls for like a linked list or a binary tree can be easily implemented using Python's classes in a similar way to any other object oriented language.

### Libraries
![](https://imgs.xkcd.com/comics/python.png)

Python comes with an extensive standard library that includes modules to do a variety of different things, for everything else, python includes a package manager "pip" that allows external libraries to be easily included in a python installation. This relies on the [python package index](https://pypi.org/) which allows package developers to easily host their packages for other developers to download and install using pip. 

With over 300,000 projects on PyPI, Python's extensive libraries are one of its greatest strengths. Some notable packages simplify web development, machine learning, big data, numerical analysis, and even game development. Almost anything a programmer might want to do is probably already implemented in a Python library.
## Under-the-hood
The most common implementation of Python is CPython, which as the name implies, is implemented in C. As mentioned previously, everything in Python is an object, which while flexible, does come with a performance impact. Python is not the language to choose when speed is a priority, many performance oriented python libraries actually call C functions to do heavy work because pure Python is simply not fast enough. Python is an open source language and most of its features have come from the community through Python Enhancement Proposals or [PEPs](https://www.python.org/dev/peps/) which are a great insight into the inner workings of the language.
## References
- [Python documentation](https://docs.python.org/3/reference)
- [PEPs](https://www.python.org/dev/peps/)
- [PyPI](https://pypi.org/)
- [xkcd](https://xkcd.com/353/)