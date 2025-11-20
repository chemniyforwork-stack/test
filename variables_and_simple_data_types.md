# VARIABLES AND SIMPLE DATA TYPES

## Introduction

In this chapter, you'll learn about the different types of data you can work with in Python. You'll learn to store information in variables and how to use those variables in your programs. You'll explore the fundamental data types that Python provides for working with text, numbers, and boolean values.

---

## Table of Contents

1. [What Are Variables?](#what-are-variables)
2. [Variable Naming Rules and Conventions](#variable-naming-rules-and-conventions)
3. [Strings](#strings)
4. [Numbers](#numbers)
5. [Booleans](#booleans)
6. [Type Checking and Conversion](#type-checking-and-conversion)
7. [Best Practices](#best-practices)
8. [Summary](#summary)
9. [Exercises](#exercises)

---

## What Are Variables?

A **variable** is a label that you can assign a value to. Variables allow you to store information and reference it throughout your program. Think of a variable as a container that holds data.

### Creating Your First Variable

```python
message = "Hello, Python world!"
print(message)
```

**Output:**
```
Hello, Python world!
```

In this example:
- `message` is the variable name
- `"Hello, Python world!"` is the value stored in the variable
- The `=` operator assigns the value to the variable
- `print()` displays the value of the variable

### Variables Can Change

Variables are called "variables" because their values can vary throughout your program:

```python
message = "Hello, Python world!"
print(message)

message = "Hello, Python learners!"
print(message)
```

**Output:**
```
Hello, Python world!
Hello, Python learners!
```

Python interprets the variable based on its most recent value.

---

## Variable Naming Rules and Conventions

Following proper naming conventions makes your code more readable and professional.

### Rules (Must Follow)

1. **Variable names can contain only letters, numbers, and underscores**
   - Valid: `my_variable`, `variable1`, `_private_var`
   - Invalid: `my-variable`, `my variable`, `my@variable`

2. **Variable names must start with a letter or underscore**
   - Valid: `name`, `_name`, `name2`
   - Invalid: `2name`, `9total`

3. **Variable names cannot use Python keywords**
   - Invalid: `class`, `for`, `if`, `while`, `def`, `return`
   - These words have special meaning in Python

4. **Variable names are case-sensitive**
   - `name`, `Name`, and `NAME` are three different variables

### Conventions (Should Follow)

1. **Use lowercase letters and underscores for variable names**
   ```python
   # Good
   first_name = "Ada"
   last_name = "Lovelace"

   # Avoid
   FirstName = "Ada"
   LASTNAME = "Lovelace"
   ```

2. **Use descriptive names**
   ```python
   # Good
   student_age = 20
   course_title = "Introduction to Python"

   # Avoid
   a = 20
   x = "Introduction to Python"
   ```

3. **Avoid using lowercase 'l' and uppercase 'O'**
   - They can be confused with 1 and 0

---

## Strings

A **string** is a series of characters enclosed in quotes. Strings are one of the most commonly used data types in Python.

### Creating Strings

You can use single quotes or double quotes:

```python
name = "Ada Lovelace"
message = 'Python is awesome!'
```

This flexibility allows you to include quotes within strings:

```python
quote = "I said, 'Python is amazing!'"
another_quote = 'The book "Python Crash Course" is great.'
```

### String Methods

Python provides many methods to work with strings. Methods are actions that can be performed on data.

#### Changing Case

```python
name = "ada lovelace"

print(name.title())     # Output: Ada Lovelace
print(name.upper())     # Output: ADA LOVELACE
print(name.lower())     # Output: ada lovelace
```

- `title()`: Capitalizes the first letter of each word
- `upper()`: Converts all characters to uppercase
- `lower()`: Converts all characters to lowercase

#### Combining Strings (Concatenation)

```python
first_name = "ada"
last_name = "lovelace"

full_name = first_name + " " + last_name
print(full_name.title())  # Output: Ada Lovelace
```

Using f-strings (Python 3.6+):

```python
first_name = "ada"
last_name = "lovelace"

full_name = f"{first_name} {last_name}"
print(f"Hello, {full_name.title()}!")  # Output: Hello, Ada Lovelace!
```

F-strings are the most modern and readable way to format strings in Python.

#### Removing Whitespace

```python
language = "  python  "

print(language.rstrip())   # Output: "  python"
print(language.lstrip())   # Output: "python  "
print(language.strip())    # Output: "python"
```

- `rstrip()`: Removes whitespace from the right side
- `lstrip()`: Removes whitespace from the left side
- `strip()`: Removes whitespace from both sides

#### Other Useful String Methods

```python
message = "Hello, World!"

# Length of string
print(len(message))  # Output: 13

# Check if substring exists
print("World" in message)  # Output: True

# Replace text
new_message = message.replace("World", "Python")
print(new_message)  # Output: Hello, Python!

# Split string into list
words = message.split(", ")
print(words)  # Output: ['Hello', 'World!']
```

### Escape Characters

Special characters in strings:

```python
# Tab character
print("Languages:\n\tPython\n\tJavaScript\n\tJava")

# Output:
# Languages:
#     Python
#     JavaScript
#     Java

# Quotation marks
message = "She said, \"Python is great!\""
print(message)  # Output: She said, "Python is great!"
```

Common escape characters:
- `\n`: Newline
- `\t`: Tab
- `\\`: Backslash
- `\'`: Single quote
- `\"`: Double quote

---

## Numbers

Python handles two main types of numbers: integers and floats.

### Integers

**Integers** are whole numbers without decimal points:

```python
age = 25
year = 2024
temperature = -5

print(age)         # Output: 25
print(year)        # Output: 2024
print(temperature) # Output: -5
```

#### Basic Operations with Integers

```python
# Addition
print(2 + 3)    # Output: 5

# Subtraction
print(5 - 2)    # Output: 3

# Multiplication
print(3 * 4)    # Output: 12

# Division (always returns a float)
print(10 / 2)   # Output: 5.0

# Floor Division (returns integer)
print(10 // 3)  # Output: 3

# Modulus (remainder)
print(10 % 3)   # Output: 1

# Exponentiation
print(2 ** 3)   # Output: 8
```

#### Order of Operations

Python follows standard mathematical order of operations (PEMDAS):

```python
result = 2 + 3 * 4
print(result)  # Output: 14 (not 20)

result = (2 + 3) * 4
print(result)  # Output: 20
```

### Floats

**Floats** are numbers with decimal points:

```python
price = 19.99
pi = 3.14159
temperature = -2.5

print(price)        # Output: 19.99
print(pi)           # Output: 3.14159
print(temperature)  # Output: -2.5
```

#### Operations with Floats

```python
print(0.1 + 0.1)    # Output: 0.2
print(0.2 + 0.2)    # Output: 0.4
print(2 * 0.1)      # Output: 0.2
```

#### Float Precision Issues

Be aware of floating-point precision:

```python
print(0.1 + 0.2)  # Output: 0.30000000000000004
```

This is not a Python bug but a limitation of how computers represent decimal numbers. For precise decimal calculations, use the `decimal` module.

### Underscores in Numbers

For readability, you can use underscores in large numbers:

```python
universe_age = 14_000_000_000
print(universe_age)  # Output: 14000000000

price = 1_999.99
print(price)  # Output: 1999.99
```

Python ignores the underscores when storing the values.

### Multiple Assignment

You can assign values to multiple variables in one line:

```python
x, y, z = 1, 2, 3
print(x)  # Output: 1
print(y)  # Output: 2
print(z)  # Output: 3
```

### Constants

Python doesn't have built-in constant types, but by convention, we use ALL_CAPS for values that should remain constant:

```python
MAX_CONNECTIONS = 5000
PI = 3.14159
```

---

## Booleans

**Booleans** represent one of two values: `True` or `False`. They're essential for conditional logic.

### Creating Boolean Values

```python
is_student = True
is_graduated = False

print(is_student)    # Output: True
print(is_graduated)  # Output: False
```

### Boolean Operations

```python
# Comparison operators
print(5 > 3)         # Output: True
print(5 < 3)         # Output: False
print(5 == 5)        # Output: True
print(5 != 3)        # Output: True
print(5 >= 5)        # Output: True
print(5 <= 4)        # Output: False

# Logical operators
print(True and True)   # Output: True
print(True and False)  # Output: False
print(True or False)   # Output: True
print(not True)        # Output: False
```

### Boolean Context

Many values evaluate to `True` or `False`:

```python
# Empty values are False
print(bool(""))      # Output: False
print(bool(0))       # Output: False
print(bool(None))    # Output: False

# Non-empty values are True
print(bool("Hello")) # Output: True
print(bool(42))      # Output: True
print(bool(-1))      # Output: True
```

---

## Type Checking and Conversion

### Checking Types

Use the `type()` function to check a variable's type:

```python
age = 25
name = "Alice"
price = 19.99
is_active = True

print(type(age))       # Output: <class 'int'>
print(type(name))      # Output: <class 'str'>
print(type(price))     # Output: <class 'float'>
print(type(is_active)) # Output: <class 'bool'>
```

### Type Conversion

Convert between types using type conversion functions:

```python
# String to Integer
age_str = "25"
age_int = int(age_str)
print(age_int)        # Output: 25
print(type(age_int))  # Output: <class 'int'>

# Integer to String
count = 42
count_str = str(count)
print(count_str)      # Output: "42"
print(type(count_str)) # Output: <class 'str'>

# String to Float
price_str = "19.99"
price_float = float(price_str)
print(price_float)    # Output: 19.99

# Float to Integer (truncates decimal)
value = 3.7
value_int = int(value)
print(value_int)      # Output: 3
```

### Practical Example: Combining Strings and Numbers

You cannot directly concatenate strings and numbers:

```python
age = 25
# This will cause an error:
# message = "I am " + age + " years old."

# Correct approach using str():
message = "I am " + str(age) + " years old."
print(message)  # Output: I am 25 years old.

# Better approach using f-strings:
message = f"I am {age} years old."
print(message)  # Output: I am 25 years old.
```

---

## Best Practices

### 1. Use Meaningful Variable Names

```python
# Good
student_name = "Alice"
course_grade = 95
enrollment_year = 2024

# Avoid
s = "Alice"
g = 95
y = 2024
```

### 2. Follow Naming Conventions

```python
# Variables and functions: lowercase with underscores
user_age = 30
total_count = 100

# Constants: uppercase with underscores
MAX_SPEED = 120
DEFAULT_TIMEOUT = 30
```

### 3. Use Type Hints (Python 3.5+)

```python
name: str = "Alice"
age: int = 25
price: float = 19.99
is_active: bool = True
```

Type hints improve code readability and help catch errors early.

### 4. Comment When Necessary

```python
# Calculate the area of a circle
radius = 5
PI = 3.14159
area = PI * radius ** 2
```

### 5. Use f-strings for String Formatting

```python
# Modern and readable
name = "Alice"
age = 25
message = f"{name} is {age} years old."

# Older methods (still valid but less preferred)
message = "{} is {} years old.".format(name, age)
message = "%s is %d years old." % (name, age)
```

---

## Summary

In this chapter, you learned:

- **Variables** store information that can be used and modified throughout your program
- **Variable naming rules** ensure your code is valid and readable
- **Strings** are sequences of characters used for text data
  - You can manipulate strings with methods like `upper()`, `lower()`, `strip()`
  - F-strings provide an elegant way to format strings
- **Numbers** come in two types:
  - **Integers**: whole numbers
  - **Floats**: numbers with decimal points
- **Booleans** represent `True` or `False` values
- **Type conversion** allows you to change data from one type to another
- **Best practices** include using meaningful names, following conventions, and writing clear code

These fundamental concepts form the foundation for everything you'll do in Python programming.

---

## Exercises

Try these exercises to reinforce what you've learned:

### Exercise 1: Personal Message
Store a person's name in a variable and print a message to them:
```python
# Your code here
```

### Exercise 2: Name Cases
Store a person's name and print it in lowercase, uppercase, and title case:
```python
# Your code here
```

### Exercise 3: Famous Quote
Find a quote from a famous person. Print the quote and the person's name:
```python
# Your code here
```

### Exercise 4: Simple Math
Print the results of four different mathematical operations that each result in the number 8:
```python
# Your code here
```

### Exercise 5: Age Calculator
Store your birth year in a variable. Calculate your age in 2024 and print a message:
```python
# Your code here
```

### Exercise 6: Temperature Converter
Store a temperature in Celsius. Convert it to Fahrenheit and print the result:
Formula: F = (C × 9/5) + 32
```python
# Your code here
```

### Exercise 7: String Cleanup
Create a string with extra whitespace and use methods to clean it up:
```python
# Your code here
```

### Exercise 8: Number Games
Create variables for two numbers, then print their sum, difference, product, quotient, and remainder:
```python
# Your code here
```

---

## Additional Resources

- Python Official Documentation: https://docs.python.org/3/
- PEP 8 – Style Guide for Python Code: https://pep8.org/
- Python String Methods: https://docs.python.org/3/library/stdtypes.html#string-methods

---

**Next Chapter**: In the next chapter, you'll learn about Lists - one of Python's most powerful and flexible data structures.
