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

Notice the lack of brackets, the function "range", the indentation, even the print statement. Pay particular attention to the keyword "in", what is it doing? Python's for loop does much more than increment an index, which makes it quite unique. In this case, the range function is returning a list (well, an iterator, but I'll get to that) of numbers from 0 to 9, inclusive, which the for loop uses as the value of i for each iteration. The for loop in Python is really more similar to a for-each loop in Java, rather than checking a condition each time, it checks if the _iterable is exhausted_. 

Maybe you want to print all the values from a list, in Python that would go something like this:
```Python
numbers = [1, 4, 54, 2, -20]

for num in numbers:
    print(num)
```
Each iteration the variable "num" is set to the next number in the list, first 1, then 4, then 54, and so on. With for loops being used so often to operate on each element of a list, this saves a bit of time and more importantly clearly communicates the intent of the programmer.


## Paradigms

## Data Structures and Libraries

## Under-the-hood