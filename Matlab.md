## Syntax and Semantics
Matlab's syntax is somewhat similar to that of Python, types are not explicitly defined but are strongly enforced. Rather than brackets to denote blocks, a statement like `for` or `if` starts the block and the keyword `end` denotes the end of the block. All data is Matlab is stored in array format, that said, an array element can be one of a set of the usual types or objects. By default all numbers in Matlab are stored as double precision floating point numbers but arrays can be explicitly defined with other numeric types. All data in an array must be of the same type, for example a double array would hold doubles, while a character array can only hold characters.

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
Conditional statements and loops in Matlab share a very similar syntax with Python, the main difference being that the block must be closed with the keyword `end`.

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
The syntax to define a function is slightly strange in Matlab, I would describe it as a blend between the syntax of Java and JavaScript (or even a little bit like Racket). The return value of the function must be specified in the function signature, somewhat similar to how Java requires the return type to be defined however this also defines the variable name that will be returned at the end of the function. In the signature this variable is then assigned to the name of the function followed by the function's arguments, a bit like functions in pre-ES6 JavaScript. For example:

```Matlab
function return_val = do_something(x, y)
    return_val = x * y;
end
```

## Supported Paradigms
Matlab mostly supports the functional paradigm but also supports some object oriented concepts. 

## Data Structures and Libraries
Uniquely, all data in Matlab is represented as a matrix or array, Matlab is short for "Matrix Laboratory" after all.

## Under the Hood

## References