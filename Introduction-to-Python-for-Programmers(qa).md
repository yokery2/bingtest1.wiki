
2024-09-13 11:36

Status:

Tags:
```table-of-contents
title: 
style: nestedList # TOC style (nestedList|nestedOrderedList|inlineFirstLevel)
minLevel: 0 # Include headings from the specified level
maxLevel: 0 # Include headings up to the specified level
includeLinks: true # Make headings clickable
debugInConsole: false # Print debug info in Obsidian console
```
# Why Choose Python?

## 零散学习点
### map，lambda
Certainly! I'll elaborate on both `map` and `lambda` functions, and provide more examples of their usage.

1. Lambda Functions:

Lambda functions are small, anonymous functions defined with the `lambda` keyword. They can have any number of arguments but can only have one expression.

Syntax: `lambda arguments: expression`

Examples:
```python
# Simple addition
add = lambda x, y: x + y
print(add(5, 3))  # Output: 8

# Multiplying by a constant
multiply_by_10 = lambda x: x * 10
print(multiply_by_10(5))  # Output: 50

# Checking if a number is even
is_even = lambda x: x % 2 == 0
print(is_even(4))  # Output: True
print(is_even(7))  # Output: False
```

2. Map Function:

`map()` applies a function to every item in an iterable (like a list) and returns a map object.

Syntax: `map(function, iterable, ...)`

More examples:
```python
# Converting temperatures from Celsius to Fahrenheit
celsius = [0, 10, 20, 30, 40]
fahrenheit = list(map(lambda c: (c * 9/5) + 32, celsius))
print(fahrenheit)  # Output: [32.0, 50.0, 68.0, 86.0, 104.0]

# Capitalizing names
names = ['alice', 'bob', 'charlie']
capitalized = list(map(str.capitalize, names))
print(capitalized)  # Output: ['Alice', 'Bob', 'Charlie']

# Using map with multiple iterables
a = [1, 2, 3]
b = [10, 20, 30]
result = list(map(lambda x, y: x + y, a, b))
print(result)  # Output: [11, 22, 33]
```

3. Combining Map and Lambda:

```python
# Finding the length of words in a list
words = ['Python', 'is', 'awesome']
lengths = list(map(lambda word: len(word), words))
print(lengths)  # Output: [6, 2, 7]

# Squaring numbers and filtering out odd results
numbers = [1, 2, 3, 4, 5]
squared_evens = list(filter(lambda x: x % 2 == 0, map(lambda x: x**2, numbers)))
print(squared_evens)  # Output: [4, 16]
```

4. Using Map with Custom Functions:

```python
def multiply(x):
    return x * x

numbers = [1, 2, 3, 4]
squared = list(map(multiply, numbers))
print(squared)  # Output: [1, 4, 9, 16]
```

5. Map with Built-in Functions:

```python
# Converting strings to integers
string_numbers = ['1', '2', '3', '4']
integers = list(map(int, string_numbers))
print(integers)  # Output: [1, 2, 3, 4]
```

These examples demonstrate the versatility of `map()` and `lambda` functions. They're particularly useful for functional programming in Python, allowing for concise and expressive code, especially when working with lists and other iterables.

Would you like me to explain any of these examples further or provide more complex use cases?

### lambda create function objects
That's an interesting perspective! Let's think through this carefully:

1. In Python, lambdas are indeed functions. Specifically, they are anonymous functions.

2. When we assign a lambda to a variable or pass it as an argument, we're working with a function object.

3. However, when we call a lambda, it executes and returns a value, just like any other function.

4. The return value of a lambda when called is not itself a function, unless explicitly designed to return one.

Let's consider an example:

```python
square = lambda x: x**2

print(type(square))  # <class 'function'>
print(type(square(5)))  # <class 'int'>
```

In this case, `square` is a function, but `square(5)` returns an integer.

So while lambda expressions themselves create function objects, their return values when called can be of any type, depending on the expression in the lambda body.

It's more accurate to say that lambda expressions always create function objects, but these functions can return values of any type when called.

Would you like me to elaborate on any part of this explanation?
### built-in method
Creating built-in methods like those shown in the image isn't something you can do directly in Python. Those are implemented in C as part of the Python core. However, I can explain how to create methods that behave similarly for your own custom classes. Here's a step-by-step approach:

1. Define a class:
   First, you need to create a class that will contain your methods.

2. Create methods within the class:
   These methods will be callable on instances of your class, similar to how string methods work on string objects.

3. Use the `@classmethod` decorator for methods that don't need an instance:
   This is similar to some built-in methods that can be called on the class itself.

Here's an example to illustrate this:

```python
class MyString:
    def __init__(self, value):
        self.value = value

    def my_capitalize(self):
        return self.value.capitalize()

    def my_count(self, substring):
        return self.value.count(substring)

    @classmethod
    def from_list(cls, list_of_strings):
        return cls(" ".join(list_of_strings))
```

You can use this class like this:

```python
# Creating an instance
s = MyString("hello world")

# Using instance methods
print(s.my_capitalize())  # Output: "Hello world"
print(s.my_count('l'))    # Output: 3

# Using class method
new_s = MyString.from_list(["hello", "world"])
print(new_s.value)  # Output: "hello world"
```

While this approach allows you to create methods that behave similarly to built-in methods, there are some key differences:

1. Performance: Built-in methods are implemented in C and are generally faster.
2. Availability: Your methods will only be available on instances of your class, not on built-in types.
3. Syntax: Built-in methods often use double underscores (like `__sub`) for certain parameters, which has special meaning in Python.

If you want to modify the behavior of built-in types, you can subclass them, but this is generally discouraged as it can lead to unexpected behavior.

Would you like me to elaborate on any part of this explanation or provide more examples?

### modules and packages
Certainly! Let's explore how Python code can be organized into modules and packages with some examples.

1. Modules:
A module is simply a Python file containing code. It can define functions, classes, and variables that can be used in other Python files.

Example:
Let's create a module named `math_operations.py`:

```python
# math_operations.py

def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

PI = 3.14159
```

Now we can use this module in another file:

```python
# main.py
import math_operations

result = math_operations.add(5, 3)
print(result)  # Output: 8

print(math_operations.PI)  # Output: 3.14159
```

You can also import specific functions or variables:

```python
from math_operations import subtract, PI

result = subtract(10, 7)
print(result)  # Output: 3
```

2. Packages:
A package is a way of organizing related modules into a directory hierarchy. It's essentially a directory containing Python modules and a special `__init__.py` file.

Example structure:
```
my_package/
    __init__.py
    module1.py
    module2.py
    subpackage/
        __init__.py
        module3.py
```

Let's create this structure:

```python
# my_package/__init__.py
# This can be empty or contain initialization code

# my_package/module1.py
def greet(name):
    return f"Hello, {name}!"

# my_package/module2.py
def farewell(name):
    return f"Goodbye, {name}!"

# my_package/subpackage/__init__.py
# This can be empty or contain initialization code

# my_package/subpackage/module3.py
def calculate_area(radius):
    return 3.14 * radius ** 2
```

Now you can use these modules in your main script:

```python
# main.py
from my_package import module1, module2
from my_package.subpackage import module3

print(module1.greet("Alice"))  # Output: Hello, Alice!
print(module2.farewell("Bob"))  # Output: Goodbye, Bob!
print(module3.calculate_area(5))  # Output: 78.5
```

Benefits of using modules and packages:
1. Code organization: Keep related code together.
2. Namespace management: Avoid naming conflicts.
3. Reusability: Use the same code in multiple projects.
4. Maintainability: Easier to update and manage smaller, focused files.

