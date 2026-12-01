# Python Prerequisites: Part 5 of 9

[← Previous](./Python-Prerequisites-Part-04.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-06.md)

## Functions in Python

### Introduction to Functions

- A function is a block of code that performs a specific task
- **[Why use them?]** They help in organizing code, reusing code, and improving readability
- **[Video Roadmap]**
    - Introduction to Functions
    - Defining Functions
    - Calling Functions
    - Function Parameters
    - Default Parameters
    - Variable-Length Arguments
    - Return Statement

[00:00:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

#### [Video Roadmap]

- Traditional arguments and keyword arguments
- Return statement
- **[Importance]** Functions are essential components when writing any Python projects, particularly in data science.

#### Introduction to Functions

- A function is a block of code that performs a specific task
- **[Why use them?]**
    - Helps in organizing code
    - Facilitates code reuse
    - Improves readability

```python
def function_name(parameters):
    """Docstring"""

# Function body
    return expression
```

![Basic Python function syntax](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2R43WQAP0T641SSPD775M.jpg)
[00:01:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:01:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Function Syntax

- **`def`&#32;keyword**: Used to start the function definition
- **Function name**: The identifier used to call the function
- **Parameters**: Defined within parentheses to receive input values
- **Docstring**: A string used to provide comments explaining what the function does, helping other developers understand the code
- **Function body**: The block of code containing the logic to be executed
- **`return`&#32;statement**:
    - Used to send a value back from the function
    - **[Note]** A return statement is not strictly required; some functions may not return a value, while others definitely will.

[00:02:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Why Functions are Required

- **[The Problem]** Without functions, if you need to perform a specific logic (like checking if a number is even or odd) multiple times in a project, you would have to rewrite the same code repeatedly.
- **[The Solution]** Functions allow you to write the logic once and then reuse it throughout your project, preventing redundancy.

#### Example: Even or Odd Check

![Code demonstrating an even or odd check logic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2SZ8W6KZMVPWFKW94TCR4.jpg)
[00:03:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

```python
num = 24
if num % 2 == 0:
    print("the number is even")
else:
    print("the number is odd")
```

- In this example, the code checks if the remainder of `num` divided by 2 is zero.
- If `True`, it prints that the number is even; otherwise, it prints that the number is odd.
- **[Reusability]** If this logic were needed in several different parts of a program, it would be much more efficient to wrap it in a function rather than copying and pasting this `if/else` block.

```python

# Output of the check:
the number is even
```

[00:03:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Refactoring Logic into a Function

- **[The Transition]** Instead of copying and pasting the same `if/else` logic across multiple files, the entire block of code can be encapsulated within a function for better reuse.
- **Implementation Steps**:
    - Use the `def` keyword to begin the definition.
    - Provide a descriptive function name (e.g., `even_or_odd`).
    - Define parameters within the parentheses to accept input (e.g., `num`).
    - Write the logic inside an indented block.

```python
def even_or_odd(num):
    """This function performs..."""
    if num % 2 == 0:
        print("the number is even")
    else:
        print("the number is odd")
```

![Refactoring even/odd logic into a function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2TW15EANA0RN43CRXPXJ8.jpg)
[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **Indentation**: In Python, once the `def` line is entered, the code block must be indented to indicate it belongs to the function.
- **Docstrings**: A docstring (a string enclosed in triple quotes) can be added immediately after the function definition to explain the function's purpose to other developers.

[00:04:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Completing the `even_or_odd` Function

- **[Docstrings]** A docstring is a string enclosed in triple quotes used to explain the function's purpose.
    - While not strictly compulsory (the function will run without it), it is considered a best practice for writing clean, maintainable code.

```python
def even_or_odd(num):
    """This function finds even or odd"""
    if num % 2 == 0:
        print("the number is even")
    else:
        print("the number is odd")
```

![Implementation of the even_or_odd function with a docstring](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2VS45PB7EC7NNFSDAC5N1.jpg)
[00:04:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Function Logic]** The logic inside the function uses the parameter `num` passed during the function call:
    - The `if` statement checks the condition `num % 2 == 0`.
    - If the condition is met, it prints that the number is even.
    - Otherwise, the `else` block executes, printing that the number is odd.

[00:05:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Function Execution and Indentation

- **[The Importance of Indentation]** Python relies on indentation to define the scope of code blocks.
    - If the code inside a function is not properly indented, Python will raise an `IndentationError`.

```python
def even_or_odd(num):
    """This function finds even or odd"""
    if num%2==0:
    print("the number is even")
    else:
    print("the number is odd")
```

![IndentationError due to missing indentation block](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2WS2JXN5XQN8PWA0WMJE9.jpg)
[00:05:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Error Message]** A common error when indentation is missed is: `IndentationError: expected an indented block after 'if' statement on line X`.

### Calling a Function

- Once a function is defined, it can be executed (called) anywhere in the code by using its name and providing the necessary arguments.

```python

# Call this function
even_or_odd(24)
```

![Calling the even_or_odd function with an argument](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2WS2KDRE9CRYWJYA2J6ZT.jpg)
[00:06:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Example]** Calling `even_or_odd(24)` will trigger the logic within the function and output:
    - `the number is even`

[00:06:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Definition]** A function is a block of code designed to perform a specific task.
- **[Why use functions?]** They solve the problem of having to rewrite the same logic repeatedly.
    - **Code Reusability**: Instead of writing the same code block multiple times, you can define it once in a function and call it whenever needed.
    - **Code Organization**: Functions help structure code into logical, manageable sections.
    - **Improved Readability**: Using functions makes the code easier for humans to understand, especially in professional settings where many people work on the same codebase or different models.
- **[Function Syntax]** The standard structure for defining a function in Python is:

```python

# syntax
def function_name(parameters):
    """Docstring"""

# Function body
    return expression
```

[00:07:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Functions with Multiple Parameters

- Functions are not limited to a single input; they can be defined to accept multiple parameters separated by commas.
- **[Example]** An `add` function that takes two numbers, `a` and `b`, and returns their sum:

```python

# function with multiple parameters
def add(a, b):
    """Add two numbers"""
    c = a + b
    return c
```

![Defining an add function with multiple parameters](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2YDWG2VFBWFY36MCYYYDA.jpg)
[00:08:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:08:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Refining Function Returns

- Instead of assigning a calculation to a temporary variable and then returning that variable, you can return the expression directly to make the code cleaner.

```python

# Instead of this:
def add(a, b):
    c = a + b
    return c

# Do this:
def add(a, b):
    return a + b
```

![Refactoring add function to return expression directly](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2ZHQGBK1ZCZFY99W2NTQJ.jpg)
[00:08:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Capturing Function Results

- When a function returns a value, you can assign the result of the function call to a variable.
- **[Example]** Capturing the sum of 2 and 4:

```python
result = add(2, 4)
print(result)
```

![Calling add function and storing the result in a variable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2ZHQGGJNPNJP3VS81ZKGY.jpg)
[00:09:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Execution Flow]**
    1. The function `add(2, 4)` is called.
    2. The function calculates `2 + 4` and returns `6`.
    3. The value `6` is stored in the variable `result`.
    4. `print(result)` outputs `6` to the console.
- **[Flexibility]** Functions are highly customizable; you can use any number of parameters and write any logic you need within the function body.

[00:09:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Default Parameters

- You can assign default values to parameters within a function definition.
- **[Why use them?]** This allows the function to be called with fewer arguments than it is defined to accept, as the function will fall back to the pre-defined default value if an argument is not provided.
- **[Example]** Defining a `greet` function with a default `name` parameter:

```python

# Default Parameters
def greet(name):
    print(f"Hello {name}")
```

![Defining a function with a default parameter](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P308FEC6J5QG994W6F2WW0.jpg)
[00:10:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:10:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Using Parameters in F-Strings

- Parameters can be used directly inside f-strings to create dynamic messages.
- When a function is called with a specific value, that value is injected into the placeholder defined in the f-string.
- **[Example]** A `greet` function that welcomes a user by name:

```python

# Default Parameters
def greet(name):
    print(f"Hello {name} Welcome To the paradise")

greet("Krish")
```

![Defining a greet function with an f-string parameter](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P32T7NG0XC57HT2EDDJ35J.jpg)
[00:11:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Output]**
    - `Hello Krish Welcome To the paradise`
- **[How it works]**
        - The string `f"Hello {name} Welcome To the paradise"` uses `{name}` as a placeholder.
        - When `greet("Krish")` is executed, the variable `name` becomes `"Krish"`.
        - The f-string evaluates and replaces `{name}` with the actual value, resulting in the personalized greeting.

[00:11:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Handling Missing Arguments with Default Values

- If a function is defined with a parameter but called without providing an argument for it, Python raises a `TypeError`.
- **[Example]** Calling `greet()` without providing the required `name` argument:

```python

# Function definition
def greet(name):
    print(f"Hello {name} Welcome To the paradise")

# Calling without the required argument
greet()
```

![TypeError when calling a function with missing positional argument](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P326A6MQGJQ0MXWNHQVK7R.jpg)
[00:12:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Error Message]** `TypeError: greet() missing 1 required positional argument: 'name'`
- **[Solution]** Assign a default value to the parameter in the function definition. This makes the argument optional during the function call.
- **[Example]** Defining `greet` with a default value of "Guest":

```python

# Function with a default parameter
def greet(name="Guest"):
    print(f"Hello {name} Welcome To the paradise")

# Now this call works without arguments
greet()
```

![Function definition using a default parameter](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P326A6HB60P66WRYXJNC7D.jpg)
[00:12:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Execution Flow]**
    - Python checks if an argument was provided for `name`.
    - If no argument is provided, it uses the default value (`"Guest"`) instead of raising an error.

[00:12:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Default Parameters in Practice

- When a function is called without providing an argument for a parameter with a default value, the default value is used.
- **[Example]** Using a `greet` function with `name="Guest"`:

```python

# Function definition
def greet(name="Guest"):
    print(f"Hello {name} Welcome To the paradise")

# Calling without an argument uses the default
greet()

# Output: Hello Guest Welcome To the paradise

# Calling with an argument replaces the default
greet("Krish")

# Output: Hello Krish Welcome To the paradise
```

![Executing a function with and without arguments](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P337GKYD53PNYZKPDQBVSD.jpg)
[00:12:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Variable Length Arguments

- Functions can be designed to accept a variable number of arguments.
- This topic is divided into two main types:
    - Positional arguments
    - Keyword arguments

[00:13:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Using `*args` for Multiple Parameters

- When a function needs to accept many different parameters, defining each one individually can be cumbersome.
- **[Solution]** Use a single positional argument to capture all passed values.
- While any name can be used (e.g., `*fish`), it is standard practice to use `*args` to represent variable-length positional arguments.

**[Example]** Defining a function with `*args` to handle multiple numbers:

```python
def print_numbers(*args):

# 'args' will capture all passed positional arguments into a tuple
    print(args)
```

![Defining a function with *args to capture multiple parameters](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P345W3XSD4HQ6Q3WVV8NBG.jpg)
[00:14:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Mechanism]**
    - The `*` operator tells Python to collect all extra positional arguments into a single tuple named `args` (or whatever name is chosen).
    - This allows the function to be called with any number of arguments without raising a `TypeError` for missing parameters.

[00:14:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Best Practices for Variable-Length Arguments

- While any name can be used with the `*` operator (e.g., `*krish`), the industry standard and best practice is to use `*args` to represent variable-length positional arguments.
- **[Mechanism]** The `*` prefix collects all passed positional arguments into a single collection (a tuple) that can be iterated over within the function.

**[Example]** Using a custom name `*krish` to iterate through passed numbers:

```python
def print_numbers(*krish):
    for number in krish:
        print(number)

# Calling the function with multiple arguments
print_numbers(1, 2, 3, 4, 5, 6)
```

![Defining a function with a custom star argument name](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3532DVS6CSYS7DWJY3RB3.jpg)
[00:14:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:15:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Positional Arguments

- Arguments passed to a function in a specific order are known as positional arguments.
- **[Mechanism]** When using a star operator (e.g., `*krish`) in a function definition, that variable acts as a collector for all positional arguments passed during the function call.

**[Example]** Capturing multiple positional arguments with `*krish`:

```python
def print_numbers(*krish):
    for number in krish:
        print(number)

# Passing multiple positional arguments
print_numbers(1, 2, 3, 4, 5, 6, 7, 8, "Krish")
```

![Demonstrating positional arguments captured by *krish](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P363JF2BB7JPQAJQXA1DTE.jpg)
[00:16:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- In the example above, `*krish` captures the integers `1` through `8` as well as the string `"Krish"` into a single collection, which is then iterated over.

### Best Practices for Naming

- While any identifier can follow the `*` (such as `*krish`), it is standard industry practice to use `*args` to represent these variable-length positional arguments.

```python
def print_numbers(*args):
    for number in args:
        print(number)
```

![Using the standard *args naming convention](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P363JFXAA8Q9D8N3T5P2QG.jpg)
[00:16:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:16:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Keyword Arguments

- While positional arguments (`*args`) collect values into a tuple, keyword arguments allow for more flexible function calls by passing named parameters.
- **[Mechanism]** Use the double star (`**`) operator to capture keyword arguments.
- **[Best Practice]** The industry standard name for this parameter is `**kwargs`.

**[Example]** Defining a function with `**kwargs` to capture named parameters:

```python
def print_details(**kwargs):
    print(kwargs)
```

![Defining a function with **kwargs to capture keyword arguments](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P36XEG9MR1HKG37EN1WNDQ.jpg)
[00:17:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[How it works]**
    - When calling the function with named arguments (e.g., `key=value`), Python collects them into a dictionary named `kwargs`.
    - This allows the function to handle any number of named parameters without explicitly defining them in the function signature.

[00:17:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Iterating Through Keyword Arguments

- Since keyword arguments are collected into a dictionary via `**kwargs`, they can be accessed using standard dictionary methods.
- **[Mechanism]** To access both the parameter name (key) and its assigned value, use the `.items()` method within a loop.

**[Example]** Iterating over `kwargs` using `.items()`:

```python
def print_details(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")
```

![Iterating through kwargs using the .items() method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3827E3N0QABNNZV8Y6K4J.jpg)
[00:18:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:18:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Providing Keyword Arguments

- Keyword arguments are passed to a function by explicitly specifying the parameter name followed by an equals sign and the value (`key=value`).
- **[Mechanism]** When a function is defined with `**kwargs`, any arguments passed in this `key=value` format are collected into a dictionary.

**[Example]** Passing named parameters to a function:

```python
def print_details(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}:{value}")

# Passing keyword arguments
print_details(name="Krish", age=32, country="India")
```

![Passing keyword arguments to print_details](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P38ZDC7E0GKH6S9P58WYF6.jpg)
[00:19:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- In the example above:
    - The arguments `name="Krish"`, `age=32`, and `country="India"` are all captured by `**kwargs`.
    - The resulting `kwargs` dictionary contains the key-value pairs: `{'name': 'Krish', 'age': 32, 'country': 'India'}`.
    - Because they are in a dictionary, they can be easily iterated over using the `.items()` method to print each key and its corresponding value.

[00:19:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Combining Positional and Keyword Arguments

- Python allows you to use both `*args` and `**kwargs` in the same function signature to handle any combination of arguments.
- **[Rule]** When combining them, the positional parameter (`*args`) must come before the keyword parameter (`**kwargs`).

**[Example]** A function that prints both positional values and keyword pairs:

```python
def print_details(*args, **kwargs):
    for val in args:
        print(f"{val}")
    for key, value in kwargs.items():
        print(f"{key}: {value}")
```

![Combining *args and **kwargs in a single function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3A3AWJ82PVGPVN624ASCF.jpg)
[00:20:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[How it works]**
    - The `*args` collects all extra positional arguments into a tuple.
    - The `**kwargs` collects all extra keyword arguments into a dictionary.
    - Using f-strings inside the loops allows for clean, formatted output for both types of data.

**[Execution Output]**

If called with `print_details(1, 2, 3, name="Krish", age=32)`:

- The positional loop prints `1`, `2`, and `3`.
- The keyword loop prints `name: Krish` and `age: 32`.

[00:20:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Argument Ordering Rules

- When calling a function that accepts both positional and keyword arguments, the order of arguments is strictly enforced.
- **[The Rule]** All positional arguments must be specified **before** any keyword arguments.

**[Error Example]** Attempting to place a positional argument after a keyword argument:

```python
def print_details(*args, **kwargs):
    for val in args:
        print(f"Positional argument: {val}")
    for key, value in kwargs.items():
        print(f"{key}: {value}")

# This will cause a SyntaxError
print_details(1, 2, 3, name="Krish", age=32, country="India", 4, "Krish")
```

![Syntax error when positional arguments follow keyword arguments](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3AXJXNGXFYARM6JYT8H3S.jpg)
[00:21:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Error Message]** `Positional argument cannot appear after keyword arguments`
- This error occurs because Python needs to know which values belong to which parameters; once you start using `key=value` syntax, Python assumes all subsequent values must also be named to avoid ambiguity.

**[Correct Implementation]** To avoid this error, ensure all non-named values come first:

```python

# Correct order: Positional arguments first, then keyword arguments
print_details(1, 2, 3, 4, "Krish", name="Krish", age=32, country="India")
```

[00:21:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Positional vs. Keyword Arguments

Understanding the difference between these two types of arguments is essential for proper function calls.

- **Positional Arguments**
    - These are passed to a function based on their order (position).
    - You only provide the values; you do not specify the parameter names.
    - **[Example]** `print_details(1, 2, 3, 4, "Krish")`
        - Here, `1`, `2`, `3`, `4`, and `"Krish"` are treated as positional arguments.
- **Keyword Arguments**
    - These are passed by explicitly associating a name (key) with a value.
    - They are passed in a `key=value` format.
    - **[Example]** `name="Krish", age=32, country="India"`
        - The function knows exactly which parameter each value belongs to because of the explicit labels.

![Comparison of positional and keyword arguments in function call](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3D00XAC4M1T79A1E5ZWE8.jpg)
[00:21:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

| Argument Type | Syntax | Identification Method |
| --- | --- | --- |
| **Positional** | `value1, value2` | Based on the order in which they are passed |
| **Keyword** | `key1=value1, key2=value2` | Based on the explicit parameter names provided |

### Return Statements

- The next topic involves understanding how functions send data back to the caller using the `return` statement.

[00:22:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Return Statements

- The `return` statement is used to exit a function and send a value back to the caller.
- **[Returning a single value]** A function can perform a calculation and return the result.

```python
def multiply(a, b):
    return a * b

multiply(2, 3)
```

![Function returning a single product](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3D92BYC9DZ5ZS25DR2J2S.jpg)
[00:22:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Returning multiple values]** Functions can return more than one value by separating them with commas in the `return` statement.

```python
def multiply(a, b):
    return a * b, a

multiply(2, 3)
```

![Function returning multiple values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3D92CSZG8FBSM0MZ4QXE8.jpg)
[00:23:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

**[Execution Output]**

When calling `multiply(2, 3)` with the multiple return logic:

- The output is `(6, 2)`
- **[Why this happens]** Python automatically packs the comma-separated values into a single tuple.

[00:23:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Returning Multiple Parameters

- A function can return more than one value by separating them with commas in the `return` statement.
- When multiple values are returned this way, Python essentially returns them as a single tuple.

**[Code Example]**

```python

### Return multiple parameters
def multiply(a, b):
    return a*b, a

multiply(2, 3)
```

![Function returning multiple parameters](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3EA4Y62VGQCK2FD1989FZ.jpg)
[00:23:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

**[Execution Output]**

If `multiply(2, 3)` is called:

- The first value is the result of `a * b` (e.g., $$2 \times 3 = 6$$).
- The second value is the original value of `a` (e.g., $$2$$).
- The output is `(6, 2)`.

---

### Upcoming Function Topics

- Random functions
- Extra functions
- Higher-order functions

[00:00:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Temperature Conversion Example

- To demonstrate practical function usage, a function is created to handle temperature conversions between Celsius and Fahrenheit.
- **[Function Logic]** The function takes two parameters:
    - `temp`: The temperature value to be converted.
    - `unit`: A string indicating the current unit ('C' for Celsius or 'F' for Fahrenheit).

```python
def convert_temperature(temp, unit):
    """This function converts temperature from Celsius to Fahrenheit or vice versa"""
```

![Temperature conversion function definition with docstring](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3EPTPECC9D4PGAD03SD8C.jpg)
[00:01:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:01:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Temperature Conversion Implementation

- A function `convert_temperature` is defined to handle conversions between Celsius and Fahrenheit.
- **[Logic]** The function checks the `unit` parameter to determine the conversion direction.

```python
def convert_temperature(temp, unit):
    """This function converts temperature between Celsius and Fahrenheit"""
    if unit == 'C':
        return temp * 9/5 + 32  # Celsius To Fahrenheit
```

![Temperature conversion function implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3FMXAA2MBTYKRNM1CW40V.jpg)
[00:01:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Formula]** To convert Celsius to Fahrenheit, the temperature is multiplied by $\frac{9}{5}$ and then $$32$$ is added to the result.

[00:02:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Temperature Conversion Implementation (Continued)

- The function includes logic to handle the conversion from Fahrenheit to Celsius.
- **[Formula]** To convert Fahrenheit to Celsius, subtract 32 from the temperature and then multiply by $$5/9$$.

```python
def convert_temperature(temp, unit):
    """This function converts temperature between Celsius and Fahrenheit"""
    if unit == 'C':
        return temp * 9/5 + 32  # Celsius To Fahrenheit
    elif unit == 'F':
        return (temp - 32) * 5/9  # Fahrenheit to celsius
```

![Implementation of Fahrenheit to Celsius conversion logic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3GEM1Y85G64QBXQRVP2RV.jpg)
[00:02:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:03:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Temperature Conversion Implementation (Continued)

- To handle cases where the provided unit is neither 'C' nor 'F', an `else` statement is added to return `None`.

```python
def convert_temperature(temp, unit):
    """This function converts temperature between Celsius and Fahrenheit"""
    if unit == 'C':
        return temp * 9/5 + 32  # Celsius To Fahrenheit
    elif unit == 'F':
        return (temp - 32) * 5/9  # Fahrenheit to celsius
    else:
        return None
```

![Temperature conversion function with else clause](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3HBV6HNQS3CBRFZVT207G.jpg)
[00:03:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Testing the Function]** The function is called with specific values to verify the conversion logic:
    - Converting 25 degrees Celsius: `print(convert_temperature(25, 'C'))` $\rightarrow$ Output: `77.0`
    - Converting 77 degrees Fahrenheit: `print(convert_temperature(77, 'F'))` $\rightarrow$ Output: `25.0`

[00:04:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Password Strength Checker

- A practical example of using functions to implement validation logic.
- **[Purpose]** To determine if a user-provided password meets strength requirements, preventing the use of weak passwords (e.g., "123455").

```python
def is_strong_password(password):
    """This function checks if the password is..."""
```

![Starting definition of a password strength checker function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3JBXKSGEBCH3KYK4S2RV1.jpg)
[00:05:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:05:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Password Strength Checker Implementation

- The function `is_strong_password` is designed to evaluate whether a given password meets security criteria.
- **[Rule 1: Minimum Length]** A password must be at least eight characters long.
    - If `len(password) < 8`, the function returns `False`.

![Implementation of minimum password length check](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3K72VDTQ5Z6NKTNV0Z24H.jpg)
[00:05:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
```

- **[Rule 2: Presence of Digits]** The speaker begins to implement a check to see if the password contains any numeric digits using the `any()` function.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(...):
```

[00:06:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Password Strength Checker Implementation (Continued)

- **[Digit Validation Rule]** A strong password must contain at least one digit.
- To implement this, the code iterates through each character in the password string using a `for` loop.
- The `.isdigit()` method is used on each character to check if it is a numeric digit.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password)<8:
        return False
    if not any(char.isdigit() for char in password):
        return False
```

![Implementing digit validation in password strength checker](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3M3E1B3CRRHYC98011NZN.jpg)
[00:06:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:07:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Password Strength Checker Implementation (Continued)

- **[Rule 3: Presence of Lowercase Characters]** A password must contain at least one lowercase letter.
    - This is implemented by checking if it is **not** true that all characters are lowercase.
    - Specifically, the function uses `any()` combined with the `.islower()` method to verify the presence of lowercase characters.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(char.isdigit() for char in password):
        return False
    if not any(char.islower() for char in password):
        return False
```

![Implementing lowercase character check in password strength function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3N4F22FMBR0P0SN2ZR0CH.jpg)
[00:07:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Next Step]** The speaker prepares to implement a similar check for uppercase characters to ensure the password has variety.

[00:08:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Rule 3: Presence of Uppercase Characters]** A strong password must contain at least one uppercase letter.
- To check this, the `any()` function is used in conjunction with the `.isupper()` method to iterate through the password.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(char.isdigit() for char in password):
        return False
    if not any(char.islower() for char in password):
        return False
    if not any(char.isupper() for char in password):
        return False
```

![Password strength checker implementation with multiple rules](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3P4M7AFCWF06Q5GJKR3W3.jpg)
[00:08:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Rule 4: Presence of Special Characters]** The speaker begins to implement a check for special characters (e.g., `!@#$%&*+_`).
- The logic involves checking if the password contains any characters from a predefined set of special symbols.
- If no special character is found, the function returns `False` to indicate a weak password.

[00:09:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Final Validation Rules]** To complete the checker, the function must verify the presence of uppercase characters and special characters.
- If any of these specific conditions are not met, the function returns `False`.
- If all conditions are satisfied, the function returns `True`, indicating a strong password.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(char.isdigit() for char in password):
        return False
    if not any(char.islower() for char in password):
        return False
    if not any(char.isupper() for char in password):
        return False
    if not any(char in "!@#$%^&*_+" for char in password):
        return False
    return True
```

![Complete password strength checker function logic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3PZWEGAP3A8KKAMZ5K439.jpg)
[00:09:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Testing the Function]** The speaker tests the function by passing a string that lacks certain required elements.
    - For example, a password like `"WeakPwd"` might fail if it lacks a digit or a special character.
    - In the demonstration, a password containing only uppercase and lowercase letters without digits or special characters is expected to return `False`.

```python
print(is_strong_password("WeakPwd"))
```

[00:10:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Testing the Password Strength Checker

- The completed function is tested with various inputs to verify that all validation rules work correctly in tandem.
- **[Test Case 1: Weak Password]** `"WeakPwd"`
    - This fails because it lacks a digit and a special character.
    - Result: `False`
- **[Test Case 2: Strong Password]** `"Str0ngPwd!"`
    - This passes because it meets all criteria: length $\ge$ 8, contains a digit (`0`), a lowercase letter, an uppercase letter, and a special character (`!`).
    - Result: `True`

![Testing is_strong_password with different inputs](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3QTQCGJ3AYZ21H68KZPEX.jpg)
[00:10:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(char.isdigit() for char in password):
        return False
    if not any(char.islower() for char in password):
        return False
    if not any(char.isupper() for char in password):
        return False
    if not any(char in '!@#$%&*+_' for char in password):
        return False
    return True

# calling the function
print(is_strong_password("WeakPwd"))
print(is_strong_password("Str0ngPwd!"))
```

- **[Key Takeaway]** A single function can effectively manage multiple layers of validation by returning `False` as soon as any single requirement is not met.

[00:11:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Real-World Application: Shopping Cart Total Cost

- **[Goal]** To create a function that calculates the total cost of all items within a shopping cart.
- The cart is modeled as a list of dictionaries to handle multiple items, where each dictionary represents a single product with its own attributes.

```python
def calculate_total_cost(cart):
    pass
```

![Example 3: Calculate the Total Cost of Items in a Shopping Cart](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3RTRE97FTWC6DA971YNXE.jpg)
[00:11:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Data Structure]** The `cart` variable is implemented as a list containing dictionaries for each item:
    - Each dictionary holds key-value pairs such as `name` and `price`.

```python
cart = [
    {"name": "item1", "price": 10},
    {"name": "item2", "price": 20}
]
```

[00:12:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Real-World Application: Shopping Cart Total Cost

- To simulate a real-world shopping cart, a list of dictionaries is used.
- Each dictionary in the list represents a single product with three specific attributes: `name`, `price`, and `quantity`.

![Example cart data structure with Apple and Banana](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3SQYEFEQ8FW6EA5Y67G8D.jpg)
[00:12:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def calculate_total_cost(cart):
    pass

# Example cart data
cart = [
    {'name': 'Apple', 'price': 0.5, 'quantity': 4},
    {'name': 'Banana', 'price': 0.3, 'quantity': 6},
    {'name': 'Orange', 'price': 0.7, 'quantity': 3}
]
```

- **[Data Structure Breakdown]**
    - **List**: The outer container `cart` holds all the items.
    - **Dictionaries**: Each item (e.g., Apple, Banana, Orange) is a dictionary providing a structured way to store the item's details.
    - **Attributes**:
        - `name`: A string representing the product name.
        - `price`: A float representing the cost per unit.
        - `quantity`: An integer representing how many units are being purchased.

[00:13:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

#### Implementing the Calculation Logic

- **[Goal]** Iterate through the cart and accumulate the total cost.
- Initialize a `total_cost` variable to `0` to serve as an accumulator.
- Use a `for` loop to traverse each `item` dictionary within the `cart` list.
- For each item, multiply its `price` by its `quantity` and add the result to `total_cost` using the `+=` operator.

![Implementing the total cost calculation logic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3TJ5352WSHS0936V363KT.jpg)
[00:13:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def calculate_total_cost(cart):
    total_cost = 0
    for item in cart:
        total_cost += item['price'] * item['quantity']
    return total_cost

# Example cart data
cart = [
    {'name': 'Apple', 'price': 0.5, 'quantity': 4},
    {'name': 'Banana', 'price': 0.3, 'quantity': 6},
    {'name': 'Orange', 'price': 0.7, 'quantity': 3}
]
```

[00:14:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Implementing the Calculation Logic

- The function iterates through the `cart` list, accessing each item's `price` and `quantity` to update a running total.

```python
def calculate_total_cost(cart):
    total_cost = 0
    for item in cart:
        total_cost += item['price'] * item['quantity']
    return total_cost
```

![Implementation of the total cost calculation loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3VG76EFGBRR1T235NT1MC.jpg)
[00:14:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Execution]** To see the result, the function is called with the `cart` data, and the returned value is printed.

```python

# Example cart data
cart = [
    {'name': 'Apple', 'price': 0.5, 'quantity': 4},
    {'name': 'Banana', 'price': 0.3, 'quantity': 6},
    {'name': 'Orange', 'price': 0.7, 'quantity': 3}
]

# calling the function
total_cost = calculate_total_cost(cart)
print(total_cost)
```

- **[Output]** The final result for this specific cart is `5.899999999999999` (due to floating-point precision).

---

[00:15:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Palindrome Detection Example

- **[Concept]** A palindrome is a string that reads the same from both the front and the back.
    - Example: "ABA" is a palindrome because it is identical when read forwards or backwards.
- **[Goal]** Create a function that takes a string as input and determines whether it is a palindrome by comparing the original characters to their reversed sequence.

![Outline showing upcoming examples including Palindrome check](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3WCTXJTG833618CCWT4XK.jpg)
[00:15:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:16:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Palindrome Detection Implementation

To check if a string is a palindrome (reads the same forwards and backwards), the input must first be normalized to ensure that case sensitivity and whitespace do not interfere with the comparison.

- **Normalization Steps**:
    - Convert the string to lowercase using `.lower()`.
    - Remove spaces using `.replace(" ", "")`.
- **Reversal Technique**:
    - Use Python's slicing syntax `[::-1]` to create a reversed version of the normalized string.
- **Comparison**:
    - Compare the normalized string with its reversed counterpart using the `==` operator.

![Implementation of the is_palindrome function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3XF3TQF52K8ZPZN55XWFJ.jpg)
[00:16:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def is_palindrome(s):
    s = s.lower().replace(" ", "")
    return s == s[::-1]
```

- **[Logic Flow]**:
    1. Input string `s` is processed.
    2. `s.lower()` handles case insensitivity.
    3. `.replace(" ", "")` removes spaces so phrases like "race car" are correctly identified as palindromes.
    4. `s[::-1]` generates the reverse.
    5. The function returns `True` if they match, otherwise `False`.

[00:17:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Palindrome Detection Implementation

- **[Logic]** To check if a string is a palindrome, the function compares the string to its reverse after normalizing it.
    - Normalization involves converting the string to lowercase and removing all spaces.

![Palindrome detection function and test cases](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3YAHZTMZQGVAP10KYR1VE.jpg)
[00:17:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def is_palindrome(s):
    s = s.lower().replace(" ", "")
    return s == s[::-1]

print(is_palindrome("A man a plan a canal Panama"))
print(is_palindrome("hello"))
```

- **[Test Cases]**
    - **Palindrome**: "A man a plan a canal Panama" returns `True` because the characters are identical forwards and backwards once spaces are removed.
    - **Non-Palindrome**: "hello" returns `False` because the reversed sequence does not match the original.

---

### Example 5: Calculate the factorials of a number using recursion

[00:18:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Palindrome Detection Results

Testing the `is_palindrome` function with different inputs demonstrates the effectiveness of the slicing and normalization logic:

- **[Test Case 1]** `"A man a plan a canal Panama"` returns `True` (correctly identifies the phrase as a palindrome).
- **[Test Case 2]** `"Hello"` returns `False` (correctly identifies it is not a palindrome).

![Output of palindrome detection tests](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3ZFEEPGCSVJEFJSKJ25GY.jpg)
[00:18:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

---

### Factorial Using Recursion

#### Recursion Concept

- **Definition**: Recursion occurs when a function calls itself within its own body.

#### Factorial Logic

- **Mathematical Definition**: The factorial of a number is the product of all positive integers less than or equal to that number.
    - Example: $$5! = 5 \times 4 \times 3 \times 2 \times 1$$
- **Recursive Approach**: To calculate a factorial, the function will call itself with a decremented value until it reaches a base case.

![Starting definition of factorial function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P3ZFEEZHF5BXRPQ5WM14KH.jpg)
[00:19:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:19:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Calculating Factorials Using Recursion

Recursion is used to solve the problem of finding a factorial by having a function call itself with a progressively smaller value.

![Implementation of the factorial function using recursion](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P401YWER9TXEHTNJRBATEP.jpg)
[00:19:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def factorial(n):
    if n == 0:
        return 1
    else:
        return n * factorial(n-1)
```

- **[The Logic]**
    - **Base Case**: If `n == 0`, the function returns `1`. This is crucial to stop the recursion from continuing indefinitely.
    - **Recursive Step**: If `n` is not 0, the function returns `n * factorial(n-1)`.
- **[Execution Flow for&#32;`factorial(5)`]**
    - The process cascades down until it reaches the base case:
        - `5 * factorial(4)`
        - `4 * factorial(3)`
        - `3 * factorial(2)`
        - `2 * factorial(1)`
        - `1 * factorial(0)`
    - Once `factorial(0)` returns `1`, the values are multiplied back up the chain to produce the final result.

```python
print(factorial(5))

# Output: 120
```

[00:20:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Recursion Summary

- **[Core Mechanic]** Recursion involves a function calling itself within its own body.
- **[Termination]** The function continues to execute its recursive calls until a specific condition is met, preventing infinite loops.

---

### Example 6: A Function To Read A File and count the frequency of each word

- **[Objective]** Create a function that reads the contents of a text file and determines how many times each individual word appears.
- **[Setup]** The example uses a sample text file (`sample.txt`) containing the following content:
    - "Hello, how are you? My name is Krish."

![Example 6 heading in editor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P41MX0YN92CK05SYQWW36P.jpg)
[00:20:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:21:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Reading Files and Counting Word Frequency

To count the frequency of each word in a file, the most efficient and safe way to handle the file is by using the `with open()` function.

![Implementing a function to count word frequency from a file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P42YASGRCZ68XJ0AKE2V0V.jpg)
[00:21:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def count_word_frequency(file_path):
    word_count = {}
    with open(file_path, 'r') as file:
        for line in file:
            words = line.split()
```

- **[The&#32;`with`&#32;Statement]**
    - Using `with open(...) as file:` is the recommended approach for reading files.
    - It manages the file resource automatically, ensuring the file is properly closed after the code block finishes.
- **[File Modes]**
    - The `open()` function accepts a mode parameter.
    - `'r'` is used for **read mode**, allowing the program to read the content of the file.
    - Other modes like `'w'` (write) and `'a'` (append) exist but will be covered in later sessions.
- **[Processing Content]**
    - The `for line in file:` loop allows for iterating through the file line by line.
    - `line.split()` is used to break each line into a list of individual words based on whitespace.

[00:22:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Implementation of Word Frequency Logic

- **[Parsing Lines into Words]**
    - The `split()` method is used on each line to retrieve a list of words.
    - `split()` works by using whitespace as the default delimiter to separate the string into individual elements.
- **[Word Normalization]**
    - To ensure accurate counting, words must be standardized using the following methods:
        - `.lower()`: Converts the word to lowercase so that capitalization does not result in duplicate entries (e.g., "Hello" and "hello" become identical).
        - `.strip()`: Removes leading and trailing characters, such as punctuation or extra whitespace, ensuring the core word is isolated.

```python
def count_word_frequency(file_path):
    word_count = {}
    with open(file_path, 'r') as file:
        for line in file:
            words = line.split()
            for word in words:
                word = word.lower().strip(',!?:;"\'")
                if word in word_count:
                    word_count[word] += 1
                else:
                    word_count[word] = 1
    return word_count
```

![Implementation of word normalization in count_word_frequency](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4346JNS19Z60T4ETG42DW.jpg)
[00:23:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:23:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Implementation of Word Frequency Logic

- **[Normalization]** To ensure words are counted accurately regardless of case or punctuation, each word is processed:
    - Converted to lowercase using `.lower()`
    - Stripped of common punctuation marks like `',', '?', ':', '!'` using `.strip()`
- **[Counting with&#32;`.get()`]** The dictionary `.get()` method is used to manage the word counts:
    - `word_count.get(word, 0)`
    - **[How it works]** It looks for the `word` in the dictionary. If the word is not found, it returns the default value of `0` instead of raising an error.
    - The result is then incremented by `1` and reassigned to that word in the dictionary.

![Using the .get() method for word frequency counting](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P44VM3CK25ZWS4CK322GK3.jpg)
[00:24:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def count_word_frequency(file_path):
    word_count = {}
    with open(file_path, 'r') as file:
        for line in file:
            words = line.split()
            for word in words:
                word = word.lower().strip(',?!:;\"')
                word_count[word] = word_count.get(word, 0) + 1
    return word_count
```

### Example 7: Validate Email Address

[00:24:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Calling the Word Frequency Function

- **[Executing the Function]**
    - To use the `count_word_frequency` function, call it with the target file's path as a string argument.
    - The result (the dictionary of word counts) can be assigned to a variable for later use or printed directly.

```python
filepath = 'sample.txt'
word_frequency = count_word_frequency(filepath)
print(word_frequency)
```

- **[Critical Note on Indentation]**
    - In Python, indentation is a fundamental requirement for defining code blocks (like those inside functions, loops, or `with` statements).
    - Incorrect indentation is a common source of errors when implementing logic.

[00:25:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Debugging UnboundLocalError

- **[The Error]** An `UnboundLocalError` occurs when the code attempts to access a local variable that has not been assigned a value.
- **[The Cause]** In the word frequency function, the loop was incorrectly written as `for words in word:`.
    - Because `word` was the variable being defined within the loop, the interpreter could not find a pre-existing `word` to iterate over.
- **[The Fix]** The loop must iterate over the list of words created by `split()`, so the syntax should be `for word in words:`.

```python

# Corrected loop logic
for word in words:
    word = word.lower().strip(',!?:;\"\'\"')
    word_count[word] = word_count.get(word, 0) + 1
```

### Final Implementation: Word Frequency Counter

- **[Functionality]** The function reads a file, normalizes each word (lowercase and stripped of punctuation), and counts occurrences using a dictionary.
- **[Execution Example]** Calling `count_word_frequency('sample.txt')` results in a dictionary mapping each unique word to its frequency.

![Complete count_word_frequency function implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P466J5KETWXVAP8RK3938Y.jpg)
[00:26:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def count_word_frequency(file_path):
    word_count = {}
    with open(file_path, 'r') as file:
        for line in file:
            words = line.split()
            for word in words:
                word = word.lower().strip(',!?:;\"\'\"')
                if word in word_count:
                    word_count[word] += 1
                else:
                    word_count[word] = 1
    return word_count

filepath = 'sample.txt'
word_frequency = count_word_frequency(filepath)
print(word_frequency)
```

- **[Output Analysis]**
    - Given a sample file, the output is a dictionary like: `{'hello': 1, 'world': 1, 'push': 2, ...}`.
    - This confirms the function correctly identifies and counts words, including handling repeated words like "push".

[00:26:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[The Problem]** When collecting data like email subscriptions, it is necessary to validate that the input matches a correct format (e.g., `username@domain.com`) to prevent invalid data entry.
- **[Implementation via Regular Expressions]** The task is solved using Python's `re` module to match the input string against a predefined pattern.

![Email validation function using regular expressions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P46MS8FKZ1A80W4C0JS2NR.jpg)
[00:26:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
import re

# Email validation function
def is_valid_email(email):
    """This function checks if the email is valid."""
    pattern = r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
    return re.match(pattern, email) is not None

# Calling the function
print(is_valid_email("test@example.com")) # Output: True
print(is_valid_email("invalid-email")) # Output: False
```

- **[Pattern Breakdown]**
    - The `pattern` variable contains a regular expression string that defines the structure of a valid email.
    - `re.match(pattern, email)` checks if the provided `email` string conforms to that pattern.
    - The function returns `True` if a match is found and `False` otherwise.

[00:27:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Implementing Email Validation with Regular Expressions

- **[Regular Expressions]** To validate the format of an email, the `re` module is imported to use regular expression patterns.
- **[Pattern Breakdown]** The regex pattern used is `r'[a-zA-Z0-9._-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9.-]+$'`:
    - `[a-zA-Z0-9._-]+`: Matches the username part (letters, numbers, dots, underscores, or hyphens).
    - `@`: Matches the literal "@" symbol.
    - `[a-zA-Z0-9-]+`: Matches the domain name.
    - `\.[a-zA-Z0-9.-]+$`: Matches the dot followed by the top-level domain (e.g., .com, .net) at the end of the string.
- **[Implementation]** The function `is_valid_email(email)` uses `re.match(pattern, email)` to check if the input string conforms to the pattern. If a match is found, it returns `True`; otherwise, it returns `False`.

![Email validation function implementation using regex](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4839A0196WSDNFQDHCEDB.jpg)
[00:27:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
import re

# Email validation function
def is_valid_email(email):
    """This function checks if the email is valid."""
    pattern = r'[a-zA-Z0-9._-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9.-]+$'
    return re.match(pattern, email) is not None

# Calling the function
print(is_valid_email("test@example.com")) # Output: True
print(is_valid_email("invalid-email"))   # Output: False
```

- **[Testing Results]**
    - Valid inputs like `test@example.com` return `True`.
    - Invalid inputs like `invalid-email` return `False`.

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

---

[← Previous](./Python-Prerequisites-Part-04.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-06.md)
