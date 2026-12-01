# Python Prerequisites: Part 6 of 9

[← Previous](./Python-Prerequisites-Part-05.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-07.md)

## Lambda Functions in Python

![Definition and syntax of Lambda functions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P48E29HV4YYB57RSD0GMEN.jpg)
[00:00:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Definition]** Lambda functions are small, anonymous functions defined using the `lambda` keyword.
    - **Anonymous** means the function does not have a formal name.
- **[Key Characteristics]**
    - They can accept any number of arguments.
    - They are restricted to having only one expression (one single piece of logic).
    - They are commonly used for short, quick operations or as arguments passed into higher-order functions.
- **[Syntax]**

```python
lambda arguments: expression
```

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Comparing Regular Functions and Lambda Functions

- **[Standard Function Definition]** A traditional function requires the `def` keyword, a specific name, defined parameters, and an explicit `return` statement.

```python
def addition(a, b):
    return a + b

addition(2, 3) # Output: 5
```

- **[Lambda Function Concept]** Lambda functions are also known as anonymous functions because they are functions without a name.
- **[When to use]** They are ideal for situations where you need a small, simple function that contains only one expression or logic operation.
- **[Comparison]** Instead of writing a wholesome function definition, a lambda function can handle the task more concisely if there is just one expression, even if there are multiple parameters.

![Standard function definition for addition](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P49HBA13ZXTYX2Z71HEBP9.jpg)
[00:01:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Lambda Syntax Overview]**
    - The general syntax is: `lambda arguments: expression`
    - They can take any number of arguments but are limited to a single expression.
    - They are commonly used for short operations or as arguments to higher-order functions.

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Converting Regular Functions to Lambda Functions

- A standard function can be refactored into a lambda function to make it more concise
- **[Syntax]**

```python
lambda arguments: expression
```

        - `lambda`: The keyword that initiates the anonymous function
        - `arguments`: The inputs passed to the function (e.g., `a, b`)
        - `expression`: The single operation or task the function performs (e.g., `a + b`)
- **Assigning Lambda to a Variable**
    - While lambda functions are anonymous, you can assign them to a variable to call them later
    - This allows you to use the function without the `def` keyword

```python

# Converting a standard function to a lambda assigned to 'addition'
addition = lambda a, b: a + b

# Calling the lambda function
print(addition(2, 3))
```

![Calling an assigned lambda function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4AA3PZHAX00RDZG1YYC8X.jpg)
[00:02:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Verification]**
    - Using `type(addition)` will confirm that the variable holds a `<class 'function'>` type, even though it was defined via `lambda`.

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Calling Lambda Functions

- **[Execution]** To use a lambda function, call the variable name and pass the required arguments in parentheses.
- **[Automatic Evaluation]** The expression within the lambda is automatically evaluated based on the provided arguments.

```python
addition = lambda a, b: a + b
print(addition(5, 6))

# Output: 11
```

![Calling a lambda function with arguments](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4B3VTSN6QQZ2JA35H4WGM.jpg)
[00:03:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Creating a Conditional Function

- **[Purpose]** Standard functions can be used to implement logic like checking if a number is even.
- **[Logic]** Use the modulo operator `%` to check if the remainder of a number divided by 2 is equal to 0.

```python
def even(num):
    if num % 2 == 0:
        return True

even(24)

# Output: True
```

![Defining an even number check function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4B3VT36R11MBYQ6XDYC8B.jpg)
[00:03:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Refactoring Parity Check to Lambda

- A standard function used to check if a number is even can be converted into a lambda function for brevity
- **[Implementation]**

```python

# Standard function version
def even(num):
    if num%2==0:
        return True

# Lambda function version
even1 = lambda num: num%2==0

print(even1(12)) # Output: True
```

![Lambda function version of even check](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4C5HNWJGQDZ8BEE1CC75F.jpg)
[00:04:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Argument Naming]**
    - The names used for parameters in a lambda function (e.g., `num`, `a`, `b`, `x`) are entirely arbitrary
    - You can choose any identifier that makes sense for your specific logic

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Refactoring Addition to a Lambda Function

- **[Standard Function Approach]** A regular function can be defined using `def` to handle multiple parameters and return a result.

```python
def addition(x, y, z):
    return x + y + z

addition(12, 13, 14)

# Output: 39
```

- **[Lambda Function Approach]** The same logic can be condensed into a single line using `lambda`. This is useful for saving time and reducing verbosity for simple tasks.

```python
addition1 = lambda x, y, z: x + y + z

# Calling the lambda function
print(addition1(12, 13, 14))

# Output: 39
```

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Advanced Lambda Applications

- **[Power of Lambda]** While lambda functions are limited to a single expression, they can be used to perform complex operations on entire collections when combined with specific built-in functions.
- **[Upcoming Concepts]** To unlock more advanced features, it is necessary to understand:
    - `map()`: Used for applying a function to every item in a collection.
    - `filter()`: Used for selecting items from a collection based on a condition.

#### Preview: Using Lambda with `map()`

- **[Scenario]** Given a list of numbers (e.g., `[1, 2, 3, 4, 5, 6]`), a lambda function can be used to find the square of each number in a single line of code.

```python

## map() concept preview
numbers = [1, 2, 3, 4, 5, 6]

# Goal: find the square of each number
```

![Previewing the map() function with a list of numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4DZXAZFCBEEW0DZ5DWZ28.jpg)
[00:06:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Calculating Squares with Functions

- **[Single Value Approach]** A simple function can be defined to take one number and return its square using the exponentiation operator `**`.

```python

# nap()
numbers = [1, 2, 3, 4, 5, 6]

def square(number):
    return number**2

print(square(2))

# Output: 4
```

![Defining a function to square a number](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4EXB0QQN4KH1NPZ1B99E0.jpg)
[00:07:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[List Processing Approach]** To apply this logic to an entire list of numbers, the function must be refactored to accept the list as a parameter and use a `for` loop to iterate through each element.
    - The function iterates through the collection
    - It performs the operation on each item
    - It returns the resulting collection

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### The `map()` Function

- **[Definition]** `map()` is a built-in function that applies a given function to every item in an iterable (such as a list or any other collection).
- **[Parameters]** `map()` requires two primary arguments:
    - **Function**: The logic/operation to be applied to each element.
    - **Iterables**: The collection of items to be processed.

#### Using `map()` with `lambda` Functions

- Instead of defining a full function using `def`, you can pass a `lambda` function directly into `map()` for concise code.
- **[Example: Squaring Numbers]**
    - To square every number in a list, you can pass a lambda that takes `x` and returns `x**2`.

```python

# numbers = [1, 2, 3, 4, 5, 6]

# Goal: square each number
map(lambda x: x**2, numbers)
```

![Documentation for the map function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4FWS5GJS1569A5PRWW0DC.jpg)
[00:08:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[How it works]**
    - The lambda function `lambda x: x**2` defines the operation.
    - The `numbers` list provides the data.
    - `map()` iterates through `numbers`, applies the squaring logic to each, and returns a map object.

> **Note on the return type**: `map()` returns a map object, which is an iterator that computes the function using arguments from each of the iterables. It stops when the shortest iterable is exhausted.

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Using `map()` with Lambda Functions

- **[The&#32;`map()`&#32;Function]** Applies a specific function to every item in a provided collection (like a list).
- **[Lazy Loading]**
    - By default, `map()` returns a `map object` rather than a new list.
    - This object uses a **lazy loading** technique, meaning the elements are not fully initialized or computed until they are explicitly requested.
    - To view the actual transformed values, you must convert the map object into a list using the `list()` constructor.

![The map object being returned instead of a list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4G1K53VQ1W4W8ZAHZHMTB.jpg)
[00:09:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Practical Implementation]** Combining `list()`, `map()`, and `lambda` allows for concise data transformation.

```python

# map(-): applies a function to all items in a list
numbers = [1, 2, 3, 4, 5, 6]

def square(number):
    return number**2

# Using map with a lambda function to square every number
list(map(lambda x: x**2, numbers))

# Output: [1, 4, 9, 16, 25, 36]
```

![Converting a map object to a list to see the results](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4G1K6AA1Y4BS60A4HC2EJ.jpg)
[00:09:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Upcoming Concepts]**
    - `filter()`: A function used for selecting specific items from a collection based on a condition (to be covered in detail later).

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Definition]** Applies a given function to all items in an input list (or any other iterable)
    - It returns a `map object`, which is an iterator
    - It is particularly useful for transforming data in a list comprehensively

### Demonstrating Transformation with a `square` function

- To illustrate why `map()` is used, a custom function can be created to perform specific arithmetic on each element

```python
def square(x):
    return x * x
```

- **[Testing the function]** Calling the function with a single integer to verify the logic:
    - `square(4)` returns `16`
    - `square(10)` returns `100`

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Manual Transformation vs. `map()`

- **[The Manual Approach]** To apply an operation to every element in a list without `map()`, one must:
    - Create an empty list
    - Iterate through every element in the source list
    - Perform the operation on each element
    - Use the `.append()` method to add the result to the new list
- **[The&#32;`map()`&#32;Advantage]** Instead of writing multiple lines of boilerplate code for iteration and appending, `map()` can be used to directly apply a function to all items in an iterable.

```python

# Manual way (verbose)
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
new_list = []
for n in numbers:
    new_list.append(n * n)

# Using map (concise)

# list(map(lambda x: x*x, numbers))
```

![Defining a list of numbers for transformation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4JJMCS4YHSXS1VTMW7XQD.jpg)
[00:01:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Comparing the logic]**
    - The manual way requires managing the state of a new list and the loop mechanics.
    - `map()` abstracts these steps away, focusing only on the function to be applied and the data source.

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Mechanics of the `map()` Function

- **[Input Parameters]** The `map()` function typically requires two arguments:
    - The **function name** (the operation to perform).
    - The **iterable** (the collection of data to transform).
- **[Syntax Detail]** When passing the function as an argument, you do not use parentheses after the function name.

```python

# numbers is the iterable
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

# map(function, iterable)

# Note: 'square' is passed without brackets
map(square, numbers)
```

- **[Execution Flow]**
    - `map()` iterates through every number in the collection.
    - It calls the specified function for each individual element.
    - In the example, it applies the `square` operation to every number in the `numbers` list.
- **[Converting Results]**
    - Executing `map()` alone returns a `map object` (an iterator at a specific memory location).
    - To obtain the actual transformed values as a usable collection, wrap the call in the `list()` constructor.

```python

# Converting the map object to a list to see the squared values
list(map(square, numbers))
```

![Executing map() with a function and an iterable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4KEZZQBQTHJYGZK0BG6WZ.jpg)
[00:02:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Basic&#32;`map()`&#32;usage]** A standard function can be passed as the first argument to `map()` to transform an entire list
    - Example: `list(map(square, numbers))` applies the `square` function to every element in `numbers`

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
list(map(square, numbers))

# Output: [1, 4, 9, 16, 25, 36, 49, 64]
```

![Applying the square function to a list using map()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4MAEQZQH5X40QV4T074BC.jpg)
[00:03:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Combining&#32;`map()`&#32;and&#32;`lambda`]** For simple, single-expression operations, a `lambda` function can be used directly inside `map()` to make the code more concise
    - This eliminates the need to write a separate `def` block for a simple task

```python

# Using map with a lambda function for the same operation
list(map(lambda x: x**2, numbers))

# Output: [1, 4, 9, 16, 25, 36, 49, 64]
```

![Using map with a lambda function for concise transformation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4MAERVNJBRXKJ5K5FES2K.jpg)
[00:03:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Flexibility of Operations]** The lambda function passed to `map()` can perform any arbitrary operation, such as:
    - Squaring a number (`x * x`)
    - Adding a constant (`x + 10`)
    - Multiplication or division
- **[Implementation Example]**

```python

# Using a lambda function to square numbers in a list
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
list(map(lambda x: x*x, numbers))
```

![Using map() with a lambda function to square numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4NBRRZ1H47RAKE15KMKVR.jpg)
[00:04:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Resulting Output]**
    - The operation is applied to each element, yielding a new collection of transformed values.
    - Example output: `[1, 4, 9, 16, 25, 36, 49, 64]`

### Mapping Multiple Iterables

- **[The Concept]** Beyond single collections, it is possible to use `map()` to process multiple iterables simultaneously.
- **[Setup for demonstration]**

```python

### Map multiple iterables
numbers1 = [1, 2, 3]
```

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Mapping Multiple Iterables

- The `map()` function can accept multiple iterables to perform element-wise operations between them
    - The function passed to `map()` must be able to accept the same number of arguments as there are iterables being passed
    - In the example, the lambda function takes two parameters (`x` and `y`) because two lists are provided

```python
numbers1 = [1, 2, 3]
numbers2 = [4, 5, 6]

# Using map with two iterables and a lambda function that adds them
added_numbers = map(lambda x, y: x + y, numbers1, numbers2)
```

![Mapping multiple iterables with a lambda function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4P7KKW7FDBRT5RNDQG57F.jpg)
[00:05:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Key Behavior]**
        - `map(func, *iterables)` creates an iterator that computes the function using arguments from each of the iterables
        - **[Termination Condition]** The process stops automatically when the shortest iterable is exhausted

```mermaid
flowchart TD
    A[Start map with multiple iterables] --> B{Are all iterables exhausted?}
    B -- No --> C[Take next element from each iterable]
    C --> D[Apply function to elements]
    D --> B
    B -- Yes: Shortest list is finished --> E[Stop iteration]
```

[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Mapping Multiple Iterables (Continued)

- **[Implementation]** By providing a second list as an argument, `map()` can combine elements from both iterables using a lambda function

```python
numbers1 = [1, 2, 3]
numbers2 = [4, 5, 6]
added_numbers = list(map(lambda x, y: x + y, numbers1, numbers2))
print(added_numbers)

# Output: [5, 7, 9]
```

![Adding two lists element-wise using map()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4Q4FVE8WHKW598H0P3YJK.jpg)
[00:06:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Using `map()` for Type Conversion

- **[Converting Strings to Integers]** `map()` is highly effective for performing typecasting on every element in a collection at once
    - This is useful when dealing with data that arrives as strings but needs to be processed as numbers

```python

# map() to convert a list of strings to integers
str_numbers = ['1', '2', '3', '4', '5']
int_numbers = list(map(int, str_numbers))
print(int_numbers)

# Output: [1, 2, 3, 4, 5]
```

![Converting a list of strings to integers using map(int, ...)](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4Q4FVBDKW0G2VM0SJ0THW.jpg)
[00:06:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[How it works]** The `int` function is passed as the first argument to `map()`, applying it to each string in `str_numbers` to produce a new list of integers.

[00:07:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Using Built-in Functions with `map()`

- **[The Versatility of&#32;`map()`]** Beyond lambda functions, `map()` can accept any built-in Python function to perform transformations
    - For example, `int` can be used to convert a list of numeric strings into actual integers

```python

# map() to convert a list of strings to integers
str_numbers = ['1', '2', '3', '4', '5']
int_numbers = list(map(int, str_numbers))

print(int_numbers) # Output: [1, 2, 3, 4, 5]
```

- **[Critical Syntax Rule]** When passing a function to `map()`, do **not** use parentheses
    - **Correct**: `map(int, str_numbers)`
    - **Incorrect**: `map(int(), str_numbers)` (this would attempt to call the function immediately rather than passing it as a reference)

### Applying String Methods with `map()`

- **[Transforming Text]** You can use `map()` to apply string methods to an entire list of words to normalize or change their casing
- **[Implementation Example]**

```python
words = ['apple', 'banana', 'cherry']

# Applying the .upper() method to every word in the list
upper_words = list(map(str.upper, words))
```

![Applying the .upper() method using map()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4R0DM7BBNK6GTV97BX9SE.jpg)
[00:07:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Transforming Strings to Uppercase

- **[Implementation]** Using `str.upper` as the function passed to `map()` allows for a concise way to convert all elements in a list to uppercase.

```python
words = ['apple', 'banana', 'cherry']
upper_word = list(map(str.upper, words))
print(upper_word)

# Output: ['APPLE', 'BANANA', 'CHERRY']
```

### Mapping Over a List of Dictionaries

- **[The Problem]** When dealing with a list of dictionaries (e.g., a list of user profiles), you often need to extract a specific value from every dictionary in that list.
- **[The Solution]** You can define a helper function that takes a single dictionary as an argument and returns the desired value, then pass that function to `map()`.

```python

# Helper function to extract a name from a dictionary
def get_name(person):
    return person['name']

# Example of applying map to a list of dictionaries

# (Setup for the next steps)
people = [
    {'name': 'Alice', 'age': 25},
    {'name': 'Bob', 'age': 30}
]
```

![Defining a helper function to extract a value from a dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4RZ3JPSW6GHFHM4QBY22Z.jpg)
[00:08:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Using `map()` with Custom Functions on Dictionaries

- **[Extracting Data from Collections]** `map()` can be used to process a list of dictionaries by passing a function that targets a specific key
- **[Implementation Example]**

```python
def get_name(person):
    return person['name']

people = [
    {'name': 'Krish', 'age': 32},
    {'name': 'Jack', 'age': 33}
]

# Using map() to extract only the names from the list of dictionaries
names = list(map(get_name, people))
print(names)

# Output: ['Krish', 'Jack']
```

![Using map() to extract names from a list of dictionaries](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4T775QBDAK5W35RXHQQCR.jpg)
[00:10:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[The Process]**
    - A helper function `get_name` is defined to accept a dictionary and return the value associated with the `'name'` key
    - `map(get_name, people)` applies this logic to every dictionary within the `people` list
    - The resulting map object is converted to a `list` to make the extracted names accessible and printable

[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Conclusion: The Power of `map()`

- **[Versatility]** The `map()` function is a versatile tool for applying transformations to any iterable data structure
    - It works with regular functions
    - It works with `lambda` functions
    - It can handle multiple iterables simultaneously
- **[Efficiency & Readability]** Using `map()` allows for more efficient and readable code by performing transformations in a single line without the need for explicit manual loops

![Results of mapping a custom function over a list of dictionaries](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4V6PNZ2G4EMPMWPZ8X6H5.jpg)
[00:10:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

```python

# Example of extracting names from a list of dictionaries using map()
def get_name(person):
    return person['name']

people = [
    {'name': 'Krish', 'age': 32},
    {'name': 'Jack', 'age': 33}
]

print(list(map(get_name, people)))

# Output: ['Krish', 'Jack']
```

![Summary of the map() function's capabilities](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4V6PNY41V0FA10DSXDJX6.jpg)
[00:10:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

## The `filter()` Function in Python

![Definition of the filter() function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4VY4MYW9VM9MD9G7NNA6C.jpg)
[00:00:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

- **[Definition]** The `filter()` function constructs an iterator from elements of an iterable for which a provided function returns `True`.
- **[Purpose]** It is used to filter out items from a list (or any other iterable) based on a specific condition.

### Implementing a Condition for Filtering

- **[The Logic]** To use `filter()`, you first need a function that evaluates each element and returns a boolean (`True` or `False`).
- **[Example: Even Number Check]** A function can be defined to check if a number is even by using the modulo operator (`%`).

```python
def even(num):
    if num % 2 == 0:

# (Logic to return True if even)
```

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering Elements with `filter()`

- **[Core Purpose]** The `filter()` function is used to construct an iterator from elements of an iterable for which a specific function returns `True`.
- **[Problem Statement]** Given a list of elements, how can we efficiently filter out only the items that satisfy a specific condition?

![Defining a list of numbers to be filtered](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4WZ62AQ261JNZNEBEGSY2.jpg)
[00:01:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# A list of numbers to test against a condition
lst = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
```

- **[Manual Approach vs.&#32;`filter()`]**
    - A manual way would involve iterating through all elements in the list
    - Checking the condition for each element
    - Appending the elements that return `True` to a new list
    - `filter()` provides a more direct, built-in way to perform this task

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Using `filter()` with a Predicate Function

- **[Parameters]** The `filter()` function typically takes two arguments:
        - A function (the predicate) that defines the condition.
        - An iterable (the collection to be filtered).
- **[Logic]** The function is applied to each element in the iterable. Only elements that satisfy the condition (i.e., the function returns `True`) are included in the output.
- **[Implementation]** Because `filter()` returns a filter object (an iterator), you must wrap it in `list()` to view the resulting elements.

![Syntax for filter(function, iterable)](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4XY5TKA8E9SKW1PGYDKCM.jpg)
[00:02:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python
def even(num):
    if num % 2 == 0:
        return True

lst = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]

# Converting the filter object to a list to see the results
list(filter(even, lst))
```

![Executing filter() and converting to a list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4XY5VZ9CFCAN5AKKAHHXC.jpg)
[00:02:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

- **[Result]** In the example above, the output is a list containing only the even numbers from the original list:
    - `[2, 4, 6, 8, 10, 12]`

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering with `filter()` and `lambda`

- **[The Goal]** To extract specific items from a list (e.g., numbers greater than 5) using a single line of code.
- **[Implementation]** By passing a `lambda` function as the first argument to `filter()`, the condition can be defined inline.

![Filtering numbers greater than five using a lambda function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4YQ8X6HARSEW4AVAKCVGQ.jpg)
[00:03:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# goal: get numbers > 5

greater_than_five = list(filter(lambda x: x > 5, numbers))

# Result: [6, 7, 8, 9]
```

- **[Breakdown of the Lambda]**
    - `lambda x: x > 5`: The `x` represents the individual element being checked, and `x > 5` is the expression that returns `True` or `False`.
    - The `filter()` function applies this logic to every item in the `numbers` list.
    - `list()` is used to convert the resulting filter object back into a viewable list.

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering with Multiple Conditions

- **[Goal]** To filter an iterable based on more than one requirement (e.g., a number must be both even AND greater than a certain threshold).
- **[Implementation]** Use logical operators like `and` within the lambda expression to combine conditions.

![Filtering with a lambda function and multiple conditions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P4ZN26E1ER42QCH147S6VG.jpg)
[00:04:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# Numbers to be filtered
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Filter for numbers that are even AND greater than 5
even_and_greater_than_five = list(filter(lambda x: x % 2 == 0 and x > 5, numbers))

print(even_and_greater_than_five)
```

- **[Logic Breakdown]**
    - `x % 2 == 0`: Checks if the number is even.
    - `x > 5`: Checks if the number is greater than 5.
    - `and`: Ensures the element is only included if both parts are `True`.
- **[Result]** Given the input `[1, 2, 3, 4, 5, 6, 7, 8, 9]`, only `[6, 8]` would satisfy both conditions.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering with Multiple Conditions

- **[The Goal]** To extract elements from a list that satisfy more than one requirement (e.g., being both greater than a certain value AND being even).
- **[Implementation]** By using logical operators like `and` within the `lambda` expression, multiple predicates can be evaluated for each item.

![Filtering with multiple conditions using lambda and and](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P51R44T2YC9SN99THW616K.jpg)
[00:05:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Goal: get numbers > 5 AND even numbers
even_and_greater_than_five = list(filter(lambda x: x > 5 and x % 2 == 0, numbers))

print(even_and_greater_than_five)
```

- **[Logic Breakdown]**
    - `x > 5`: The first condition.
    - `and`: The logical operator requiring both sides to be `True`.
    - `x % 2 == 0`: The second condition (checking for evenness).
- **[Result]** For the list `[1, 2, 3, 4, 5, 6, 7, 8, 9]`, the output is `[6, 8]`.
    - `6` and `8` are the only numbers that are both greater than 5 and divisible by 2.
    - Other numbers like `7` are greater than 5 but odd, so they are excluded.

[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering Dictionaries with `filter()`

- **[The Goal]** To filter a list of dictionaries based on a specific value within each dictionary (e.g., finding people older than 25).
- **[Implementation]** The `filter()` function can be used alongside a `lambda` function that accesses a specific key in the dictionary to evaluate the condition.

![Filtering a list of dictionaries by age](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P519F7R2270A20V0EKWHV6.jpg)
[00:06:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# List of dictionaries representing people
people = [
    {'name': 'Krish', 'age': 32},
    {'name': 'Jack', 'age': 33}
]

# Filter to find people where age > 25

# Note: The speaker begins defining the function/logic here

# def age_greater_than_25(person):

# return person['age'] > 25
```

- **[Logic]**
    - The `lambda` (or a defined function) receives a single dictionary from the list as its argument.
    - It accesses the value using the key: `person['age']`.
    - It returns `True` if the value meets the condition, allowing `filter()` to include that dictionary in the result.

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering a List of Dictionaries

- **[The Goal]** To filter a collection of dictionaries based on a specific value within each dictionary (e.g., finding people older than 25).
- **[Implementation]** Define a helper function that accepts a single dictionary as an argument and returns a boolean based on the desired condition. This function is then passed to `filter()`.

![Filtering dictionaries by age using a custom function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P52RND4RRV89R9DQQ2626E.jpg)
[00:07:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# A list of dictionaries representing people
people = [
    {'name': 'Krish', 'age': 32},
    {'name': 'Jack', 'age': 33},
    {'name': 'John', 'age': 25}
]

# Helper function to check the condition
def age_greater_than_25(person):
    return person['age'] > 25

# Apply filter using the helper function
result = list(filter(age_greater_than_25, people))

print(result)
```

- **[Logic Breakdown]**
    - `def age_greater_than_25(person):`: The function takes one parameter, `person`, which represents an individual dictionary from the list.
    - `return person['age'] > 25`: The function accesses the value of the `'age'` key and evaluates if it is strictly greater than 25.
    - `filter(age_greater_than_25, people)`: The `filter()` function iterates through the `people` list, calling the helper function for each dictionary. Only those that return `True` are kept.
- **[Result]** The output is a list containing only the dictionaries where the age is greater than 25:
    - `[{'name': 'Krish', 'age': 32}, {'name': 'Jack', 'age': 33}]`

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Conclusions on `filter()`

- **[Core Purpose]** A powerful tool for creating iterators that filter items out of an iterable based on a specific function.
- **[Common Use Cases]**
    - Data cleaning
    - Filtering specific objects
    - Removing unwanted elements from lists and collections
- **[Benefits]** Provides more concise and efficient code for processing and manipulating collections in Python.

![Summary of filter() function conclusions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P53XBQ4RX0YXAFC8HF9ZRG.jpg)
[00:08:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

## Modules and Packages

- **[Purpose]** Modules and packages help organize and reuse code
    - This allows you to use existing functions instead of writing everything from scratch

### Importing Modules

- To use the functions within a module, you must first import it
- **[Example]** Importing the `math` module:

```python
import math
```

![Importing the math module in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P543KXQ4WPP29X3KNK4E0P.jpg)
[00:00:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Using Inbuilt Mathematical Functions

- Modules provide access to many inbuilt functions, particularly for mathematical operations
- **[Example]** Calculating a square root using the `math` module:

```python
import math
math.sqrt(16)
```

![Using math.sqrt() to find the square root of 16](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P55DEADS6WNTJBS9HNGD8J.jpg)
[00:01:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- Executing `math.sqrt(16)` returns `4.0`
- If a package (like `numpy`) is not already installed on the system, it must be installed before it can be imported via the `import` keyword

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing Specific Members from a Module

- You can import specific functions or constants directly from a module using the `from` keyword
- **[Benefit]** This allows you to call the functions directly by name without using the module prefix (e.g., calling `sqrt()` instead of `math.sqrt()`)
- **[Example]** Importing both `sqrt` and `pi` from the `math` module:

```python
from math import sqrt, pi

print(sqrt(16))
print(sqrt(25))
print(pi)
```

![Importing sqrt and pi from the math module](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P569RY1AHYBG9Y8R3404HP.jpg)
[00:02:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- When you use this syntax, you can access the imported members directly:
    - `sqrt(16)` returns `4.0`
    - `pi` returns the constant value (approximately `3.141592653589793`)

### Exploring Module Contents

- You can discover available functions and constants within a module by typing the module name followed by a dot in an interactive environment
- **[Example]** Typing `math.` in a Python shell/notebook will trigger autocomplete, showing available members such as:
    - `pow`
    - `pi`
    - `sqrt`
    - `isdecimal`
    - `isdigit`
    - (and many others)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing Specific Members from a Module

- Packages often contain multiple functions that can be used directly
- To import specific functions rather than the whole module, use the `from ... import ...` syntax
- **[Example]** Importing `sqrt` and `pi` from the `math` module:

```python
from math import sqrt, pi

print(sqrt(16))
print(sqrt(25))
print(pi)
```

![Importing specific functions from the math module](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5750ADSQ8GMBN4W6836PM.jpg)
[00:03:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Using Aliases for Modules

- An alias is a shorthand name given to a module to make it easier to reference in code
- **[Example]** Importing `numpy` with the alias `np`:

```python
import numpy as np
```

![Importing numpy with an alias](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5750BCGEHYQCWZE96BD13.jpg)
[00:03:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- Instead of writing the full module name (e.g., `numpy.array()`), you can use the alias (e.g., `np.array()`)
- **[Note]** NumPy is a library specifically used for creating and performing operations on arrays

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Handling Missing Modules

- When attempting to import a package that is not installed on the system, Python raises a `ModuleNotFoundError`
- **[Example]** Attempting to import `numpy` without prior installation:

```python
import numpy as np
```

![ModuleNotFoundError when importing numpy](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P58A139A808JJ5SAPKSFHW.jpg)
[00:04:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Why this happens]** While some packages are included by default in a Python environment, many external libraries must be manually installed

### Managing Dependencies with `requirements.txt`

- To ensure all necessary packages are available, you can create a `requirements.txt` file
- **[Process]**
    1. Create a file named `requirements.txt` in your project directory
    2. List the required packages inside the file (one per line)

![Contents of requirements.txt with ipykernel and numpy](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P58A133EG3REX2YG92TNXW.jpg)
[00:04:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

```text
ipykernel
numpy
```

- Once the file is saved, you can install all listed dependencies at once using the terminal
- **[Command]** Use `pip` with the `-r` flag to point to your requirements file:

```bash
pip install -r requirements.txt
```

![Installing requirements via terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P58A14JP495W58MV2PYT9J.jpg)
[00:04:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- This method is efficient for setting up environments and ensuring that all collaborators have the same library versions installed.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Installing Packages via requirements.txt

- Dependencies for a project can be listed in a file named `requirements.txt`
- **[Process]** To install all listed packages into the current virtual environment, use the `pip install` command followed by the filename in the terminal
- **[Example]** If `requirements.txt` contains:

```text
ipykernel
    numpy
```

  Running `pip install numpy` (or installing from the file) will download and install the specified libraries into the `venv` directory

![requirements.txt file contents](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P59436DVTQ59AM4K39CMGR.jpg)
[00:05:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Using NumPy

- Once a package like NumPy is installed, it can be imported into a Python script or notebook
- **[Example]** Importing NumPy with an alias and creating a basic array:

```python
import numpy as np

# Creating a simple array
print(np.array([1, 2, 3, 4]))
```

![Importing and using NumPy to create an array](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P59436SXVN428T2XJWR3T2.jpg)
[00:05:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- The output of `np.array([1, 2, 3, 4])` is a NumPy array object

### Importing All Members from a Module

- You can import every function, constant, and class from a module at once using the asterisk (`*`) wildcard
- **[Syntax]** `from module_name import *`
- **[Example]** Importing everything from the `math` module:

```python
from math import *
```

- **[Note]** This makes all members of the module available in the current namespace without needing a prefix (e.g., you can use `sqrt()` instead of `math.sqrt()`)

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing All Members Using Wildcard

- Using `from module import *` allows you to access all functions, classes, and constants within a module directly, without needing to use the module name as a prefix
- **[Example]** Importing everything from the `math` module:

```python
from math import *

print(sqrt(16))
print(pi)
```

![Using from math import * to access sqrt and pi directly](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5AEPK6H2ZQDECJ6SGW93D.jpg)
[00:06:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Result]** In this example, `sqrt(16)` returns `4.0` and `pi` returns `3.141592653589793` because the functions are available in the local namespace
- **[Note]** This syntax is a way to import a package or module so that all its contents are accessible immediately.

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Creating a Custom Package

- Just as you can import built-in libraries like `math`, you can create your own custom modules or packages to be used across different files in your project
- **[Process]** To create a package, you must organize your modules within a specific folder structure

![Creating a new package folder in the file explorer](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5B9Y5CBVKZNNAHXSPFBZM.jpg)
[00:07:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Requirement]** A folder must contain an `__init__.py` file to be recognized by Python as a package

![Creating the required __init__.py file inside the package folder](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5B9Y6F330YFENBFY3SJA3.jpg)
[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### The Role of `__init__.py`

- `__init__.py` is a special file used in Python to define packages
    - It is used to initialize the package's namespace

![__init__.py file with purpose comment](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5CXKQ9BX5WWK88JY2W8JW.jpg)
[00:08:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

```python
"""
__init__.py is a special file used in Python to define
packages and initialize their namespaces
"""
```

### Creating Module Files within a Package

- Once a package is set up, you can create individual module files within that directory to store logic
- **[Example]** Creating a `maths.py` file inside the `package` directory to define mathematical functions

![File explorer showing maths.py inside the package directory](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5CXKSTRZNM7PH9ZTB3NPG.jpg)
[00:08:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Defining Functions within a Module

- A module is simply a `.py` file within a package folder
- **[Example]** Creating an `addition` function in `maths.py`:

```python
def addition(a, b):
    return a + b
```

![Defining an addition function in maths.py](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5D2SQQAEV52YGM41EG8JX.jpg)
[00:09:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### The Role of `__init__.py` in Packages

- To initialize a folder as a Python package, it must contain an `__init__.py` file
- **[Note]** This file can be completely empty, but its presence is what defines the directory as a package
- Without this file, Python will not recognize the folder as a collection of modules

### Importing from a Custom Package

- Once a package is structured with `__init__.py` and modules, you can import specific functions from them into your main script
- **[Syntax]** `from package_name.module_name import function_name`
- **[Example]** To use the `addition` function from the `maths.py` module inside the `package` folder:

```python
from package.maths import addition

print(addition(5, 10))
```

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing from a Custom Package

- To use functions defined in a custom module, you use dot notation to navigate the package hierarchy
- **[Requirement]** The script must be in the same location (or a compatible path) relative to the package to successfully call the import
- **[Syntax 1]** Importing a specific function directly:
    - `from package.module import function_name`

```python
from package.maths import addition

# Calling the imported function
print(addition(2, 3))
```

- **[Result]** In the example above, `addition(2, 3)` returns `5` because the `addition` function was pulled directly from `package.maths` into the local namespace
- **[Syntax 2]** Importing the module itself:
    - `from package import module_name`

```python
from package import maths

# To call functions, you must now use the module prefix

# addition(2, 3) would fail here; you'd need maths.addition(2, 3)
```

![Visualizing the package structure and module contents](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5FD3EAD4JR91XS03DSWCD.jpg)
[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Calling Functions from a Package

Functions defined within a module inside a package can be accessed using different import styles:

- **Option 1: Importing a specific function directly from the module**
    - Syntax: `from package.module import function`
    - This allows you to call the function by its name alone.
- **Option 2: Importing the entire module**
    - Syntax: `from package import module`
    - This requires you to use dot notation (`module.function`) to call the function.

![Different import syntaxes for package functions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5ESS6W6Q845PWJKA77ESW.jpg)
[00:11:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

```python

# Option 1
from package.maths import addition
addition(2, 3)

# Option 2
from package import maths
maths.addition(2, 3)
```

### Expanding a Module

- You can add any number of custom functions to a module file to increase its utility.
- **[Example]** Adding a `subtraction` function to `maths.py`:

```python
def subtraction(a, b):
    return a - b
```

![Adding a subtraction function to maths.py](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5ESS6YNECMHSRDYT75B8R.jpg)
[00:11:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:12:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Testing Functions from a Custom Package

- To verify that functions in a custom module work as expected, it is best practice to create a dedicated test file
- **[Example]** Creating `test.py` to call functions from the `package.maths` module

![Creating test.py to import package functions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5HJTN7CBYHD92K2M3W0DK.jpg)
[00:12:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Import Syntax]** Using the asterisk (`*`) allows you to import all functions from a specific module at once:

```python
from package.maths import *
```

- **[Execution]** Once the test script is written, it can be executed via the terminal to see the results of the function calls

![Executing test.py in the terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5HJTNRN281JHM189N63D1.jpg)
[00:12:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Critical Requirement]** When running scripts that import from local packages, you must be inside the correct directory in your terminal (the parent directory of the package) to avoid import errors

```python

# Contents of test.py
from package.maths import *

print(addition(2, 3))
print(subtraction(4, 3))
```

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Executing Python Scripts via Terminal

- When running a `.py` file, ensure you have navigated to the correct directory using the `cd` command.
- **[Example]** Navigating to the `5-Modules` directory and running `test.py`:

```bash
cd 5-Modules
python test.py
```

![Terminal output after running test.py](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5HGP3NGG9DSFDN9HVV9MC.jpg)
[00:13:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- The terminal output confirms the successful execution of functions imported from the custom package:
    - `addition(2, 3)` returns `5`
    - `subtraction(4, 3)` returns `1`

### Sub-package Imports

- Beyond simple module imports, Python allows for importing from sub-packages within a larger package structure.

[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Creating Subpackages

- A subpackage is a package located inside another package, allowing for a hierarchical and organized directory structure.
- **[Requirement]** To make a subfolder a package that can be imported, it must contain an `__init__.py` file.

![Creating a subpackages folder inside the package directory](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5J1GVTRQCPZ8N36179CMR.jpg)
[00:14:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

1. Create a new folder inside the existing package (e.g., `subpackages`).
2. Add an `__init__.py` file inside the new folder to enable its use as a package.
3. Create new module files within this subpackage to house related functions.

#### Defining a Module in a Subpackage

- New modules can be added to the subpackage to perform specific operations.
- **[Example]** Creating `mult.py` inside `subpackages` to handle multiplication:

```python

# Inside package/subpackages/mult.py

def multiply(a, b):
    return a * b
```

![Defining a multiply function in mult.py](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5J1GVZ61A29378ZJ9KB9J.jpg)
[00:15:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing from a Subpackage

- You can organize code into deeper hierarchies by creating subpackages within a main package
- **[Requirement]** A folder is only recognized as a package if it contains an `__init__.py` file
- To access functions in a subpackage, you must include the subpackage name in your import statement

**[Syntax]**

`from package.subpackage.module import function_name`

![Importing a function from a subpackage using dot notation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5MX5KF2DJ8PMG1S35BT5E.jpg)
[00:15:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

```python

# Importing the multiply function from the subpackage
from package.subpackages.mult import multiply

# Calling the function
print(addition(2, 3))
print(subtraction(4, 3))
print(multiply(2, 3))
```

- In the example above, the path follows the hierarchy: `package` $\rightarrow$ `subpackages` $\rightarrow$ `mult.py` $\rightarrow$ `multiply` function

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Summary of Package Usage

- There are two primary categories of packages used in Python:
    - **Default/Open-source Packages**: Pre-installed or widely available libraries like `math` or `numpy`.
    - **Custom Packages**: Packages and modules defined by the user within their own directory structures.
- **[Example]** Final execution of `test.py` to verify functions from both `package.maths` and `package.subpackages.mult`:

```python
from package.maths import *
from package.subpackages.mult import multiply

print(addition(2,3))
print(subtraction(4,3))
print(multiply(4,5))
```

![Code in test.py calling multiple package functions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5M0B075E5B6W4C4ZBJTEM.jpg)
[00:16:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Execution Results]** Running `python test.py` in the terminal yields the following outputs:
    - `addition(2,3)` $\rightarrow$ `5`
    - `subtraction(4,3)` $\rightarrow$ `1`
    - `multiply(4,5)` $\rightarrow$ `20`

![Terminal output showing results of test.py execution](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5M0B09B98AMP8NPVC6P9A.jpg)
[00:16:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Python Standard Library Overview

- The Standard Library is a vast collection of modules and packages bundled with Python.
- **[Benefit]** It provides a wide range of functionalities immediately upon installation without needing to install external packages.

![Standard Library Overview notebook cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5KS4665ETZ8E4NE2XN2YC.jpg)
[00:00:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:00:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## Python Standard Library Overview

- A vast collection of modules and packages bundled with Python
    - Provides a wide range of functionalities out of the box

### The `array` Library

- Used to create arrays where items are restricted by a specific type code
- **[Syntax]** The `array.array()` constructor requires two primary parameters:
    - `typecode`: A single character representing the data type
    - `initializer`: An optional list, string, or iterable containing the initial elements

![Syntax and usage of array.array() in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5NZK7P3PM6D87BRTY4ZAW.jpg)
[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

```python
import array

# Creating an array of integers ('i') with an initializer
arr = array.array('i', [1, 2, 3, 4])
```

- **[Behavior]** These arrays behave much like lists, except the type of objects stored within them is constrained by the type code.

[00:01:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Using the `math` Module

- **[Example]** Calculating the square root of 16 and accessing the value of $\pi$:

```python
import math

print(math.sqrt(16))
print(math.pi)
```

![Using math.sqrt() and math.pi functions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5Q64QWCBGH1FXFKG39MR0.jpg)
[00:01:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:02:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Using the `random` Module

- The `random` module provides tools for generating random numbers and making random selections.

#### `random.randint(a, b)`

- Generates a random integer between the specified range $[a, b]$, including both endpoints.
- **[Example]**

```python
import random
  print(random.randint(1, 10))
```

    - If the input is `1`, it picks a single random integer between 1 and 10.

#### `random.choice(sequence)`

- Selects a single random element from a non-empty sequence (like a list or a string).
- **[Example]**

```python
import random
  print(random.choice(['apple', 'banana', 'cherry']))
```

    - This picks one value (e.g., 'cherry') from the provided collection.

![Using randint and choice from the random module](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5PRD6RD0NCMKVYTQTZE8S.jpg)
[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:03:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## The `os` Module

- A common library used for file and directory access
- Essential for tasks like file handling and various operating system operations

### File and Directory Access

![Using os.getcwd() to find current working directory](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5RDWVDTD7GMDR1CP2YFPX.jpg)
[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Getting the current path]** Use `os.getcwd()` (Get Current Working Directory) to identify the folder location where the current project is executing

```python
import os

# Get the current working directory
print(os.getcwd())
```

- **[Creating a directory]** Use `os.mkdir()` to create a new folder in the current working location

```python

# Create a new directory named 'test_dir'
os.mkdir('test_dir')
```

[00:04:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### File and Directory Access with the `os` Module

- The `os` module allows for interaction with the operating system, such as managing files and directories.
- **`os.mkdir(name)`**
    - Creates a new directory with the specified name.
    - **[Example]**

```python
import os

# Creating a new directory named 'test_dir'
os.mkdir('test_dir')
```

![Creating a directory using os.mkdir()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5RG6W5Q06YQS6YF8MCHQ5.jpg)
[00:04:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### High-Level File Operations with `shutil`

- For more advanced or high-level operations involving files and collections of files, the `shutil` module is used.
- **[Example]**

```python
import shutil

# Used for high-level operations on files and collections of files
```

![Importing shutil for high-level file operations](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5RG6WTK7EA72HKRNYCWQM.jpg)
[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:05:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### High-level File Operations with `shutil`

- The `shutil` module is used for high-level file operations and managing collections of files.
- **[Example]** Copying a file from one location to another:

```python
import shutil

# Copying source.txt to destination.txt
shutil.copyfile('source.txt', 'destination.txt')
```

![Using shutil.copyfile to copy files](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5STV4TKPXHQ4K9BMDFRYM.jpg)
[00:05:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

    - This operation effectively replicates the content of the source file into the destination file.
    - **[Note]** Ensure that the working directory contains the source file before running the command to avoid errors.

[00:06:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## Data Serialization

- The process of converting data structures into a format that can be easily stored or transmitted
- **[JSON]** JavaScript Object Notation is a vital format in web development
    - Used as the standard response type when interacting with APIs
    - Common when retrieving data from NoSQL databases

### Working with JSON

- The `json` library is used to handle serialization tasks
- **[Example]** Initializing data to be converted:

```python
import json

data = {'name': 'Krish', 'age': 25}
```

![Initializing data for JSON serialization](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5TAYQ5F7TZ7PTRVRJ2RQZ.jpg)
[00:07:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:07:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Data Serialization with `json`

- **[Serialization]** Converting a Python data structure (like a dictionary) into a JSON-formatted string
    - Use `json.dumps(data)` to perform this conversion
    - The resulting output is of type `str`

![Converting a dictionary to a JSON string using json.dumps()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5VCABF5E992S9RDBHB0T1.jpg)
[00:07:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

```python
import json

data = {'name': 'Krish', 'age': 25}

# Convert dictionary to JSON string
json_str = json.dumps(data)

print(json_str)
print(type(json_str))
```

- **[Deserialization]** Converting a JSON string back into a Python dictionary
    - Use `json.loads(json_string)` to parse a JSON string
    - This is essential when interacting with web APIs that return data in JSON format.

```python

# Example of converting JSON string back to a dictionary

# (Conceptually, as discussed)

# data_dict = json.loads(json_str)
```

[00:08:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Deserializing JSON Strings

- **[Converting back to Python]** Use `json.loads()` to transform a JSON-formatted string back into a Python dictionary or list
    - This is essential when working with APIs, as they typically return data in string format

```python
import json

data = {'name': 'Krish', 'age': 25}
json_str = json.dumps(data)

# Convert the JSON string back into a dictionary
parsed_data = json.loads(json_str)

print(parsed_data)
print(type(parsed_data))
```

![Converting JSON string back to a dictionary with json.loads()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5VXR1NP3BR729YR0Q6TA1.jpg)
[00:09:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Workflow Summary]**
    - `json.dumps(data)` $\rightarrow$ converts dictionary to `str` class
    - `json.loads(json_str)` $\rightarrow$ converts string back to `dict` class

[00:09:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## The `csv` Module

- A standard library used for reading and writing CSV (Comma Separated Values) files
- Essential for data manipulation tasks, often used alongside libraries like `pandas` later on

### Working with CSV Files

- To interact with a CSV file, the `csv` module must be imported
- The `with open()` statement is used to handle file operations safely
    - **[Parameters]** When using `open()`, you must specify:
        - The file name (e.g., `'example.csv'`)
        - The mode (e.g., `'w'` for writing, or `'w+'` for reading and writing)

```python
import csv

# Opening a file for writing
with open('example.csv', mode='w') as file:
    pass
```

![Initial syntax for importing csv and opening a file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5WY2E8ZR5V6RG90MA77Z0.jpg)
[00:09:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:10:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Writing to CSV Files

- The `csv` module can be used to write data into a file in a structured format
- **[Opening the file]** When opening a file for writing CSV data, it is important to use `newline=''` to ensure consistent line endings across different platforms

```python
import csv

# Open a file in write mode ('w') with newline='' to avoid extra blank lines
with open('example.csv', mode='w', newline='') as file:

# Create a writer object
    writer = csv.writer(file)
```

![Creating a csv writer object](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5XWQEG53RKNSZKJTR2X0P.jpg)
[00:10:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Writing data]** Use the `writerow()` method to add a single row of data to the file
    - The data for each row must be provided in the form of a list or a similar collection
    - You can write a header row first, followed by the actual data rows

```python
import csv

with open('example.csv', mode='w', newline='') as file:
    writer = csv.writer(file)

# Write the header row (column names)
    writer.writerow(['name', 'age'])

# Write a data row
    writer.writerow(['Krish', 32])
```

![Writing header and data rows using writerow()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5XWQF9MK123K5DBHPEYAZ.jpg)
[00:11:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:11:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Reading from CSV Files

- After writing data to a file, you can read it back by changing the file mode to `'r'`
- Use `csv.reader()` to create a reader object that allows you to iterate through the rows of the file

```python
import csv

# Writing to a CSV file
with open('example.csv', mode='w', newline='') as file:
    writer = csv.writer(file)
    writer.writerow(['name', 'age'])
    writer.writerow(['Krish', 32])

# Reading from the same CSV file
with open('example.csv', mode='r') as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
```

![Writing and then reading from a CSV file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5ZP8A03H24ZSY9Z5BXTZG.jpg)
[00:11:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:12:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Reading from CSV Files

- **[Reading data]** After writing to a file, you can read the contents back using `csv.reader` by changing the file mode from `'w'` to `'r'`

```python
import csv

# Open the file in read mode ('r')
with open('example.csv', mode='r') as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
```

![Reading CSV data using csv.reader()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5ZV5ZYSV6RDBESPMKXPWM.jpg)
[00:12:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- The output of the reader is an iterable where each `row` is represented as a list of strings

### The `datetime` Module

- A standard library used for working with dates and times
- **[Importing components]** You can import the entire module or specific classes/functions from it

```python

# Importing the datetime class and the timedelta class
from datetime import datetime, timedelta
```

![Importing datetime and timedelta from the datetime module](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P5ZV5ZW5VZA7FDRWVQDAVZ.jpg)
[00:13:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Getting current time]** The `datetime.now()` method is used to retrieve the current local date and time

```python

# Example of getting the current time
print(datetime.now())
```

[00:13:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Working with `datetime` and `timedelta`

- The `datetime` module provides classes for manipulating dates and times
- **[Current Time]** `datetime.now()` returns the current local date and time
- **[Date Arithmetic]** The `timedelta` class is used to represent a duration or difference between two dates/times
    - This allows for adding or subtracting time intervals (days, seconds, etc.) from a `datetime` object

```python
from datetime import datetime, timedelta

now = datetime.now()
print(now)

# Calculate the time exactly one day ago
yesterday = now - timedelta(days=1)
print(yesterday)
```

![Calculating yesterday's date using timedelta](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P61DE02HG22ACXMKD3VN4F.jpg)
[00:14:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:14:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## The `time` Module

- A standard library used for handling time-related tasks
- **[Pausing execution]** The `time.sleep()` function allows a program to pause for a specific duration

```python
import time

print(time.time())

# Pause the program for 2 seconds
time.sleep(2)
print(time.time())
```

![Using time.sleep() to pause execution](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P61KSWC7TK6STM4NDBRZMK.jpg)
[00:15:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- When executed, the difference between the two printed timestamps will reflect the sleep duration (e.g., a 2-second gap).

[00:15:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## Regular Expressions

- A common library used to match specific patterns within a string or an entire dataset
- The library is imported using `import re`

### Pattern Matching with `re`

- **[The Concept]** You define a specific pattern (a rule) and then instruct the library to check if that pattern exists within a target text
- **[Example]** Using a pattern to find digits in a sentence:

```python
import re

# Define a pattern (e.g., r'\d+' matches one or more digits)
pattern = r'\d+'
text = 'There are 123 apples'

# Check if the pattern exists in the text
match = re.match(pattern, text)
```

![Defining a regular expression pattern and text](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P646HZVQDVH3VRB01R0W6X.jpg)
[00:16:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:16:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Searching with Regular Expressions

- The `re` module is used to perform pattern matching within text
- **[Pattern Matching]** `re.search(pattern, text)` scans through a string looking for the first location where the regular expression pattern produces a match

```python
import re

pattern = r'\d+'
text = 'There are 123 apples'
match = re.search(pattern, text)
print(match.group())
```

![Using re.search to find digits in a string](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P653W43363YEDYEM3BAG7N.jpg)
[00:16:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Extracting the Match]** Once a match is found, the `.group()` method is used to retrieve the specific part of the string that matched the pattern
    - In the example above, `\d+` matches one or more consecutive digits, so it returns `'123'`
- **[Behavior of&#32;`re.search()`]** The function stops after finding the first successful match

```python
import re

pattern = r'\d+'
text = 'There are 123 apples 456'
match = re.search(pattern, text)
print(match.group())
```

![re.search stopping after the first continuous digit match](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P653W4ND27CJ98YVFBW7YS.jpg)
[00:17:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- Even if there are more matches later in the string (like `'456'`), `re.search()` only returns the first occurrence (`'123'`)

[00:17:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Conclusion on the Python Standard Library

- The Standard Library is extensive, providing tools for almost any task imaginable
    - Includes capabilities ranging from file handling to web services
    - Covers data serialization to concurrent execution
- **[Key Takeaway]** Familiarizing yourself with the available modules and packages can significantly enhance your ability to write efficient and effective Python programs
- Continuous practice is essential to understanding how to apply these different libraries to various real-world scenarios

[00:00:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

---

[← Previous](./Python-Prerequisites-Part-05.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-07.md)
