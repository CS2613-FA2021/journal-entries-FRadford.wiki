## Syntax and Semantics
Matlab's syntax is somewhat similar to that of Python, types are not explicitly defined but are strongly enforced. Rather than brackets to denote blocks, a statement like `for` or `if` starts the block and the keyword `end` denotes the end of the block. All data is Matlab is stored in array format, that said, an array element can be one of a set of the usual types or objects. By default all numbers in Matlab are stored as double precision floating point numbers but arrays can be explicitly defined with other numeric types. All data in an array must be of the same type, for example a double array would hold doubles, while a character array can only hold characters ([docs](https://www.mathworks.com/help/matlab/matrices-and-arrays.html)).

### Basic Types
|Type|Definition|
|----|----------|
|int8, int16, int32, int64|Signed integers stored using 8, 16, 32, or 64 bits respectively|
|uint8, uint16, uint32, uint64|Unsigned (positive only) integers stored using 8, 16, 32, or 64 bits respectively|
|single|Single precision floating point numbers (32 bits)|
|double|Double precision floating point numbers (64 bits)|
|character|Represents a single character (stored as an array)|
|string|A string of characters (of course, stored in an array)|

From the table, character and string arrays look fairly similar, the main difference is that character arrays in Matlab store each character as a separate element in the array while string arrays store an entire string in each element. One way to think about this is to consider the character array as the equivalent of a single string while the string array is like an array of character arrays. Depending on how the data will be used, it might make more sense to use a character array rather than a string array with one element.
```Matlab
charArray = 'Hello World!' % single quotes create a character array with each character stored separately
=> ['H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!']

stringArray = "Hello World!" % double quotes create an array with the given string as the first element
=> ["Hello World!"]
```

### Conditionals and Loops
Conditional statements and loops in Matlab share a very similar syntax with Python, the main difference being that the block must be closed with the keyword `end` ([docs](https://www.mathworks.com/help/matlab/control-flow.html)).

```Matlab
if true
    for i = 1:10
        do_something();
    end
else
    while true
        do_something_else();
    end
end
```

### Functions
The syntax to define a function is slightly strange in Matlab, I would describe it as a blend between the syntax of Java and JavaScript (or even a little bit like Racket). The return value of the function must be specified in the function signature, somewhat similar to how Java requires the return type to be defined however this also defines the variable name that will be returned at the end of the function. In the signature this variable is then assigned to the name of the function followed by the function's arguments, a bit like functions in pre-ES6 JavaScript ([docs](https://www.mathworks.com/help/matlab/ref/function.html?s_tid=doc_ta)). For example:

```Matlab
function return_val = do_something(x, y)
    return_val = x * y;
end
```

## Supported Paradigms
Matlab supports a host of paradigms including, procedural, functional, object oriented, imperative, and declarative. Some features Matlab includes from these paradigms include classes and objects; anonymous functions; functions in general; and various built in methods to abstract away implementation details.

### Declarative
Matlab provides an array of built in functions to perform tasks like reading and plotting data without requiring the user to specify the exact implementation of those features. This allows the programmer to take a more hands-off, declarative approach and specify what they want to do rather than how it should be done.

For example a simple declarative program in Matlab to plot the locations of cities that are stored in a csv file might look something like this:
```Matlab
cities = readtable("Cities1.csv");
cities.Properties.VariableNames = ["City", "x", "y"];

scatter(cities.x, cities.y, 60, "black", "filled")
```
Using the built in methods `readtable` and `scatter` the programmer doesn't have to think about how the file will be opened, read, and transformed or how the plot will be set up and each point drawn to the screen. Given 4 points in the csv file, Matlab will output the following plot.

![Example scatter plot](https://imgur.com/0MbEUez.png)

In this application, Matlab really shines. The same output could be achieved using Python and particular libraries but it would certainly not be three lines of code.

### Object Oriented
Though the assignment questions for this block didn't really have a reason to make use of it, Matlab provides a way to define classes and methods to model data and program flow in an object oriented way. The syntax to do so is a bit different from most other object oriented languages but accomplishes the same goals ([docs](https://www.mathworks.com/help/matlab/matlab_oop/user-defined-classes.html)). For example, a simple class is defined below
```Matlab
classdef Car
    properties % defines public object properties
        color
        model
    end
    
    properties (Access = private) % defines private object properties
        mileage
        lastMaintenanceDate
    end

    methods % defines public methods
        function obj = Car(color, model, mileage, lastMaintenanceDate) % constructor
            obj.color = color;
            obj.model = model;
            obj.mileage = mileage;
            obj.lastMaintenanceDate = lastMaintenanceDate;
        end

        % other public methods here
    end
    
    methods (Access = private) % defines private methods
        % private methods go here
    end
end
```

Matlab also supports more advanced object oriented concepts such as inheritance, abstract methods and classes, static methods, property constraints, overloading, and more.

### Functional
Matlab also supports functional programming, which makes a lot of sense given how mathematically focused Matlab is. The language works well with functions that don't share common state variables and supports anonymous functions for one-off computations. Anonymous functions in Matlab are simply functions that only execute one statement and are stored as a variable rather than read from a program file ([docs](https://www.mathworks.com/help/matlab/matlab_prog/anonymous-functions.html)). For example, defining a simple equation is a great application for anonymous functions like this: 
```Matlab
eqn = @(x) x.^2 + 3*x; % the dot here specifies that the square should apply to each element of the input matrix

y = eqn(5)
=>  40
```

Many built in functions like `integral` take a function as one of their inputs, which is another great application for anonymous functions, for example:
```Matlab
eqn = @(x) x.^2 + 3*x;

q = integral(eqn, 0, 1) % take the integral of the equation from 0 to 1
=> 1.833
```
## Data Structures and Libraries
Uniquely, all data in Matlab is represented as a matrix or array, Matlab is short for "Matrix Laboratory" after all. Even primitive types like double and int64 cannot exist on their own and must be in an matrix, even if it is only 1x1. With that in mind, Matlab provides some really useful data structures to represent various kinds of data. In addition to matrices, which must have the same type for all their data, there are cell arrays, tables, and struct arrays.

### Data Structures
|Type|Details|Primary Use|
|----|-------|-----------|
|Matrix|The most basic data structure in Matlab - a two dimensional rectangular array where all elements are of the same type (double, string, etc)|Primarily used with numeric data as the language provides a great deal of linear algebra functionality|
|Cell Array|An extension of matrices that allows each column to have a different data type by storing the data inside a cell rather than directly inside the array|Useful when working with mixed data as each column can be handled separately, I used this data type for Q3 of the assignment|
|Table|Stores data differently than in an array, instead data is organized into named columns and can be accessed through dot notation|Very useful when reading in data from a csv or excel file as the data is laid out in a similar way|
|Struct Array|Another extension of matrices that makes each element in the array a struct which holds data organized by field and are also accessed through dot notation|Very useful when storing sets of related data, each struct might have an employee name and their salary for example|

### Libraries
Matlab has an exhaustive set of extensions but as it is a closed source program they are only available from MathWorks. Depending on your license, you may have access to these or you may have to pay extra for access to these extensions. This is a very different approach from other languages but it does ensure that all extensions are well supported and well documented.

There are extensions provided for everything from curve fitting to neural networks to detailed simulations to HDL coders for FPGAs and ASICs; radar systems and biology to machine vision and wireless communications. If nothing else, Matlab provides an array of packages that can be incredibly useful for engineering, statistics, and data analysis workflows. In this regard Matlab still has a significant advantage over more general purpose languages with packages maintained by the community.

## Under the Hood
Matlab is a fairly old programming language, it was originally programmed in Fortran as a simple matrix calculator during the 1970s. Over time the language has evolved as more features were added, most of the system has been rewritten in C but to this day Matlab can run Fortran subroutines ([see also](https://www.tomandmaria.com/Tom/Writing/MolerBio.pdf)). This long history has lead to Matlab being noticeably slower than the other languages explored in this course but it has also lead to an interesting set of features in the language today. Matlab is a compiled language, when the run button is pressed in the editor, the code will be recompiled which adds some extra time to the program's execution.

### Memory Management
Matlab has automatic memory management, which allows the user to ignore what's happening in memory so that they can focus on the problem they are trying to solve. Variables are usually passed by value into functions rather than by reference but the compiler optimizes this by checking if values are actually changed in the function before creating a copy ([see also](https://blogs.mathworks.com/loren/2006/05/10/memory-management-for-functions-and-variables/)). Similarly, members of a structure that are not changed by an operation are not copied, only those that are modified are copied for the operation.

For example, this function only modifies the variable `a` so only that variable is copied and passed by value while the others are passed by reference to save time and memory.
```Matlab
function y = foo(x,a,b)
    a(1) = a(1) + 12; 
    y = a * x + b;
end
```

### Language Attributes
* Matlab is dynamically typed (similar to Python, types must be explicitly converted)
* Matlab is a compiled language
* Matlab is a very large language (the installed size of the runtime is around 2GB)
* Matlab has automatic memory management
* Matlab is mostly written in C these days

## Final Thoughts
Compared to Racket, Matlab's syntax was a breeze to learn. It has some quirks compared to other languages, function and class definitions are a bit backwards comparatively but I found them easy to work around. For engineering work, Matlab provides a good selection of packages for simulations and analysis and I don't see it losing its foothold there anytime soon.

Matlab is good at what it does and once you know what you're doing it can be very fast to program in due to all the built in high level functions. Python is probably my go to for most things but it is nice that Matlab includes plotting functions by default unlike Python which has a few competing libraries at this point. Personally, I can't see myself paying for a license but while I have access to the language through the university I will probably find times to use it. If I had known about Matlab before the digital logic class I'm taking I would probably have looked into the HDL coder package as Matlab is much nicer to write than the VHDL that class has focused on.

## References
- [Matlab Documentation](https://www.mathworks.com/help/)
- [Matlab Under the Hood](https://blogs.mathworks.com/loren/2006/05/10/memory-management-for-functions-and-variables/)
- [Cleve Moler Bio](https://www.tomandmaria.com/Tom/Writing/MolerBio.pdf)