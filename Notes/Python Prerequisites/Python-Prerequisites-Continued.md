---
title: "Course: Complete Agentic AI Bootcamp With LangGraph and Langchain | Udemy"
description: Learn to build real-world AI agents, multi-agent workflows, and autonomous apps with LangGraph and LangChain
author: Udemy
source: https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview
created: "2026-12-01"
tags:
  - hover-notes
  - udemy
transcript: "[[hover-notes-transcripts/Python-Prerequisites-Continued (transcript)|Transcript]]"
hovernotes-id: doc_2f392c8e-1a99-4daf-95b0-a2bbca48f0af
---

[00:00:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Limitations of using `return` in a loop

- A standard function using `return` inside a loop will only provide the first element and then stop
    - This happens because `return` immediately exits the function execution
- **[Example]** Attempting to square numbers using `return`:

```python
def square(n):
      for i in range(n):
          return i**2
```

![Function using return within a loop](hover-notes-images/screenshot-01M8R703WP8ZG1FSMWY47W0KE4.jpg)
[00:01:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

    - If `square(3)` is called, the output is just `0`
    - Even though the loop is intended to iterate through `range(3)`, the function returns `0**2` and terminates before reaching the next elements
    - To achieve iterator-like behavior where we can traverse all elements, we need a different approach (generators using `yield`)

![Output of square(3) showing only the first value](hover-notes-images/screenshot-01M8R703WPXT7FENGWQA44XR4S.jpg)
[00:01:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

[00:01:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Using the `yield` keyword

- `yield` transforms a function into a generator
    - Unlike `return`, `yield` creates a local variable and saves the current value
    - It allows the function to pause its execution and resume where it left off
- **[Example]** Converting the `square` function to a generator:

```python
def square(n):
    for i in range(n):
        yield i**2
```

![Generator function using yield instead of return](hover-notes-images/screenshot-01M8R7137TP1M1GBBJR5CRFBQG.jpg)
[00:01:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

- Calling the function returns a generator object rather than the computed values
    - `square(3)` results in: `<generator object square at 0x0000022FF2A0>`
- To retrieve the actual values, you must iterate through the generator object
    - This is typically done using a `for` loop:

```python
for i in square(3):
    print(i)
```

- **[Result]** This produces the expected sequence of squared numbers through iteration

![Iterating through the generator object with a for loop](hover-notes-images/screenshot-01M8R7137T8P471KBDJN1FD5Z1.jpg)
[00:02:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

[00:02:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Lazy evaluation in generators

- `yield` enables values to be generated "on the fly"
- **[Why it matters]** This is known as lazy evaluation, which means the entire series of values is not stored in memory at once
    - Instead, values are generated and passed to the calling function only when requested
- **[Execution Flow]** When the loop requests the next value:

        1. The function resumes from where it last paused
        2. The operation (e.g., `i**2`) is performed
        3. `yield` saves the state and returns the value
        4. The process repeats for the next element in the range

![Generators providing lazy evaluation by generating values on the fly](hover-notes-images/screenshot-01M8R725FQMNVWYANJXBWZAM4Q.jpg)
[00:03:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

[00:03:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Manual iteration with `next()`

- While a `for` loop is the most common way to consume a generator, you can also manually request the next item
- **[Method]** Store the generator object in a variable and use the `next()` function on that variable
- **[Example]** Manual retrieval of elements:

```python
a = square(3)

next(a) # Returns 0
next(a) # Returns 1
next(a) # Returns 4
```

![Storing a generator object in a variable](hover-notes-images/screenshot-01M8R72XFCS6SYA5C585K84Y7Q.jpg)
[00:04:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

- Each call to `next()` advances the generator to the next `yield` statement and returns that value
- This allows for manual control over when the next value is produced

[00:04:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Exhausting a generator

- If `next()` is called on a generator object that has no more elements to yield, Python raises a `StopIteration` error

![StopIteration error when generator is exhausted](hover-notes-images/screenshot-01M8R73THWZ6K9B7YZENHM0C9F.jpg)
[00:04:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Yielding multiple values

- **[New Capability]** A generator function is not limited to yielding values from a loop; it can also yield multiple individual values directly
- This allows a single generator to produce a sequence of different, non-sequential data points
- **[Example]** A generator yielding specific integers:

```python
def my_generator():
    yield 1
    yield 2
    yield 3
```

![Generator yielding multiple distinct values](hover-notes-images/screenshot-01M8R73THX3AMAPSHT8ARA576K.jpg)
[00:05:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

[00:05:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Consuming a generator object

- When a generator function is called, it does not execute the code immediately but returns a generator object at a specific memory location
- **[Method 1]** Manual retrieval with `next()`:
    - You can step through the generator one value at a time by calling `next()` on the generator variable
    - Each call returns the value from the corresponding `yield` statement
    - Once all `yield` statements have been executed, any subsequent call to `next()` will raise a `StopIteration` error

![Generator object returned by calling the function](hover-notes-images/screenshot-01M8R74Q4AVMA4WGBTHP1AE250.jpg)
[00:05:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

- **[Method 2]** Automated iteration with a `for` loop:
    - A `for` loop provides a cleaner way to iterate through all yielded values automatically
    - The loop internally handles the `next()` calls and stops when the `StopIteration` error is raised

```python
gen = my_generator()
for val in gen:
    print(val)
```

- **[Key takeaway]** While values are generated on the fly during iteration, the generator object itself maintains the state of the function's execution.

[00:06:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Practical Example: Reading Large Files

- **[Key Use Case]** Generators are particularly useful for reading large files
    - They allow you to process one line at a time
    - This prevents the entire file from being loaded into memory, which is crucial for efficiency when dealing with massive datasets

![Practical example of using generators for large files](hover-notes-images/screenshot-01M8R75MC0ST1528ZTC1CKTZ73.jpg)
[00:07:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

[00:07:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Implementation: Reading Large Files with Generators

- To read a file efficiently, use a generator function that yields each line individually
- **[Why?]** This avoids loading the entire file content into memory, processing only one line at a time
- **[Implementation Details]**
    - Use the `with open(...)` context manager to ensure the file is properly closed after reading
    - Iterate through the file object using a `for` loop
    - Use `yield line` to return the current line to the caller while pausing the function state

![Generator implementation for reading large files line by line](hover-notes-images/screenshot-01M8R76JVBXSVBG7WQZZXGWSS4.jpg)
[00:08:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

```python
def read_large_file(file_path):
    with open(file_path, 'r') as file:
        for line in file:
            yield line
```

- **[Usage]** When this function is called, it returns a generator object. Each iteration of the caller's loop will trigger the next line to be read and yielded.

[00:08:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Setting Up the Practical Demonstration

- To test the `read_large_file` generator, a text file named `large_file.txt` is created
- **[Simulation Method]** Large amounts of text are pasted into the file to simulate a real-world large dataset
    - In this case, text regarding the President of India is used to populate the file

![Creating a large_file.txt for testing](hover-notes-images/screenshot-01M8R77G3Z9ZTZFE2VRQGD2H1H.jpg)
[00:09:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

[00:09:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Executing the `read_large_file` Generator

- **[Demonstration]** Calling the generator function with the path to the newly created `large_file.txt` allows for line-by-line processing
    - Using `print(line.strip())` within a loop ensures each line is displayed cleanly without extra whitespace
- **[Efficiency Observation]** The execution is extremely fast because the generator only retrieves one line at a time
    - **[Key Benefit]** The entire contents of the large file are never stored in memory simultaneously, which is the primary advantage of this approach

![Executing the read_large_file generator loop](hover-notes-images/screenshot-01M8R78CJC0641MM5RNRYQ3PDP.jpg)
[00:10:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

```python
for line in read_large_file(file_path):
    print(line.strip())
```

### Iterators vs. Generators

- The speaker begins to distinguish between the two concepts
    - While related, they have distinct implementation characteristics
    - Iterators often involve the explicit use of an iterator keyword/mechanism

[00:10:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Key Differences: Iterators vs. Generators

- **Generators**
    - Use the `yield` keyword
    - **[Mechanism]** They save the local variable state and return values one by one to wherever the function was called
    - **[Benefit]** Helps in writing fast and compact code
- **Iterators**
    - Typically require the use of an iterator keyword/mechanism
    - **[Efficiency]** Generally considered more efficient than generators in Python

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

## Decorators

- A powerful and flexible feature in Python
- **[Core Purpose]** Allows for modifying the behavior of a function or a class method
    - This is achieved without modifying the actual source code of the function or method itself

![Definition of Python decorators in a notebook](hover-notes-images/screenshot-01M8R79ZWM4S34YT9ZHQP82622.jpg)
[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Prerequisites for Understanding Decorators

To fully grasp how decorators work, two foundational concepts must be understood first:

- Function copy
- Closures

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Function Copy

- To understand decorators, one must first understand how functions can be treated as objects
- **[Function Copy]** A function can be assigned to a variable, allowing that variable to act as a reference to the original function

![Defining a welcome function in Python](hover-notes-images/screenshot-01M8R7AWGDNCQW2TDQW35J899R.jpg)
[00:01:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

```python

# function copy
def welcome():
    return "Welcome to the advanced python course"
```

- Assigning the function to a variable:
    - By setting `welcome_var = welcome`, the variable `welcome_var` now holds a reference to the `welcome` function
    - Calling the variable `welcome_var()` will execute the original function logic

![Assigning a function to a variable and executing it](hover-notes-images/screenshot-01M8R7AWGE9840KSEQDVMQ9V34.jpg)
[00:01:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Persistence of Function Copies

- When a function is copied to a variable, the variable becomes a reference to that function object
- **[Key Insight]** Deleting the original function definition does not destroy the function if a reference is still held by another variable

![Demonstrating function persistence after deletion](hover-notes-images/screenshot-01M8R7BT9JQZ0SWYMRKQXW0RZ4.jpg)
[00:02:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

```python

# function copy
def welcome():
    return "Welcome to the advanced python course"

wel = welcome
wel()

del welcome

# The reference 'wel' still points to the original function object
wel()
```

- Even after `del welcome` is executed, `wel()` continues to work and returns the original string because the function object exists in memory as long as `wel` points to it.

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Closures

- A very important topic related to decorators
- Closures are a concept found in various programming languages, such as C# and Java

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- A closure is essentially a function nested inside another function
- **[Structure]** This involves defining a sub-function within the scope of a parent function

![Defining a nested function for closures](hover-notes-images/screenshot-01M8R7DMTA0H1372ERYHN1Q71B.jpg)
[00:04:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

```python

# closures
def main_welcome():
    msg = "Welcome"
    def sub_welcome_method():
        print("Welcome to the advanced python course")
```

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Returning Nested Functions for Closures

- To create a closure, the parent function must return the nested function object itself
    - This allows the returned object to be assigned to a variable and called later

![Implementing a parent function that returns a sub-function](hover-notes-images/screenshot-01M8R7EVG9A3DAVPBV3Q745XXE.jpg)
[00:05:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

```python

# closures
def main_welcome():
    msg = "Welcome"
    def sub_welcome_method():
        print("Welcome to the advance python course")
        print("Please learn these concepts properly")
    return sub_welcome_method
```

- **[Common Error]** Returning `sub_welcome_method()` (with parentheses) calls the function immediately and returns its result (which is `None`), rather than returning the function object itself.

![NameError when calling an undefined function](hover-notes-images/screenshot-01M8R7EVG9CGXEABHX14GR6ATF.jpg)
[00:05:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- Once the parent function is correctly called, it returns the sub-function, which can then be executed to produce the desired output.

![Successful execution of the returned sub-function](hover-notes-images/screenshot-01M8R7EVGA0QSJSKH0DTD2R5XZ.jpg)
[00:05:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

```python

# Correct usage
welcome_closure = main_welcome()
welcome_closure()

# Output:

# Welcome to the advance python course

# Please learn these concepts properly
```

[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Closure Execution Process

- When the parent function is called, it returns the nested function object.
- The returned object can then be executed to access the logic and variables within the nested scope.

```python

# closures
def main_welcome():
    msg = "Welcome"
    def sub_welcome_method():
        print("Welcome to the advance python course")
        print("Please learn these concepts properly")
    return sub_welcome_method
```

![Implementation of a closure returning a sub-function](hover-notes-images/screenshot-01M8R7FF955W3PQEEKPH5WECJZ.jpg)
[00:06:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Execution Flow]** Calling `main_welcome()` returns `sub_welcome_method`, which maintains its connection to the environment in which it was created.

### Accessing Parent Scope in Closures

- A key feature of closures is the ability of the nested function to access variables defined in the parent function's scope.
- Even if a variable like `msg` is local to the parent function, the nested sub-function can still reference and use it.

```python

# closures
def main_welcome():
    msg = "Welcome"
    def sub_welcome_method():
        print("Welcome to the advance python course")
        print("Please learn these concepts properly")
    return sub_welcome_method
```

![Nested function accessing parent scope variables](hover-notes-images/screenshot-01M8R7FF9610CBB792QFYJQQ44.jpg)
[00:06:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Variable Access and Dynamic Scope in Closures

- In a closure, any variable defined in the parent function (outside the sub-function) is accessible within the sub-function's scope.
- This allows the nested function to use variables that were part of its creation environment during runtime.

```python

# closures functions
def main_welcome():
    msg = "Welcome"
    def sub_welcome_method():
        print("Welcome to the advance python course")
        print(msg)
        print("Please learn these concepts properly")
    return sub_welcome_method
```

![Implementation of a closure with a parent scope variable](hover-notes-images/screenshot-01M8R7GQK81H23GRD752Y71T2R.jpg)
[00:07:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Dynamic Scope Access]** By modifying the parent function to accept a message, the sub-function can print that specific message at runtime.

```python

# closures functions
def main_welcome(msg):
    def sub_welcome_method():
        print("Welcome to the advance python course")
        print(msg)
        print("Please learn these concepts properly")
    return sub_welcome_method
```

![Modifying parent function to accept a message for the closure](hover-notes-images/screenshot-01M8R7GQK8A3X10Q4FXM87KV4A.jpg)
[00:08:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Common Error] TypeError**
    - Passing an argument to the parent function when it is defined to take zero positional arguments causes a `TypeError`.
    - Example: `main_welcome("Welcome everyone")` fails if `main_welcome()` is defined without parameters.

```python

# This results in a TypeError:

# TypeError: main_welcome() takes 0 positional arguments but 1 was given
main_welcome("Welcome everyone")
```

![TypeError when passing an argument to a zero-argument parent function](hover-notes-images/screenshot-01M8R7GQK87H8XKPVPYJWPDC2D.jpg)
[00:07:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Passing Functions as Arguments to Closures

- A closure can be designed to accept a function as a parameter, allowing the nested sub-function to execute that passed function.
- The return type of the parent function remains the nested sub-function.

```python

# closures functions
def main_welcome(func):
    def sub_welcome_method():
        print("Welcome to the advance python course")
        print(func)
        print("Please learn these concepts properly")
    return sub_welcome_method
```

![Passing a function as an argument to a closure](hover-notes-images/screenshot-01M8R7HB0QK6DW3A5MYAS53MCV.jpg)
[00:08:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Executing the Passed Function]** To execute the logic of the passed function within the closure, you call it inside the sub-function (e.g., `print(func())`).

```python

# closures functions
def main_welcome(func):
    def sub_welcome_method():
        print("Welcome to the advance python course")
        print(func())
        print("Please learn these concepts properly")
    return sub_welcome_method
```

![Calling the passed function inside the nested sub-function](hover-notes-images/screenshot-01M8R7HB0SS3N6S3ECEH0BQ61N.jpg)
[00:08:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Using Built-in Functions]** You can pass built-in Python functions, such as `print`, as arguments to the parent function.

```python

# Passing the built-in print function
main_welcome(print)()
```

- **[Function as an Object]** When a function is passed as an argument, it behaves like any other object. For example, if you pass `print`, the closure can interact with it just like a variable.

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Passing Arguments to the Injected Function

- To make a closure more dynamic, the parent function can accept additional parameters that are passed into the injected function when it is executed.
- This allows the passed function (like `print`) to handle specific data provided at the time of the closure's creation.

```python

# closures functions
def main_welcome(func, func_args):
    def sub_welcome_method():
        print("Welcome to the advance python course")
        func(func_args)
        print("Please learn these concepts properly")
    return sub_welcome_method
```

- **[Dynamic Execution]** In the example above, when `main_welcome(print, "Welcome everyone to this tutorial")()` is called:
    - The `print` function is passed as `func`.
    - The string `"Welcome everyone to this tutorial"` is passed as `func_args`.
    - Inside the sub-function, `func(func_args)` effectively executes `print("Welcome everyone to this tutorial")`.

```python

# Passing a function with arguments to the closure
main_welcome(print, "Welcome everyone to this tutorial")()
```

![Executing the closure with a custom message passed through the parent function](hover-notes-images/screenshot-01M8R7J9GTF6XTK4YJDSTAVJBX.jpg)
[00:09:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Flexibility]** This pattern allows the user to define exactly what data the injected function should operate on, making the closure a highly reusable template for different behaviors.

[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Encountering TypeErrors with Built-in Functions

- The speaker attempts to pass the built-in `len` function as the `func` argument to the closure to see how it behaves.
- **[The Error]** Executing the closure with `len` and a list results in a `TypeError: 'int' object is not callable`.

```python

# Attempting to pass the len function
main_welcome(len, [1, 2, 3, 4, 5, 6])
```

![Code attempting to pass the len function to the closure](hover-notes-images/screenshot-01M8R7K535BKQRVTA9M6ZNNYG4.jpg)
[00:10:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Why this happens]** Based on the previous implementation of the closure, the sub-function is written as:
    - `func(func_args)`
- When `len` is passed as `func` and `[1, 2, 3, 4, 5, 6]` is passed as `func_args`:
    - The code executes `len([1, 2, 3, 4, 5, 6])`, which returns the integer `6`.
    - However, the sub-function's logic in the previous steps (as seen in the traceback) involves calling `func()` without arguments or in a way that treats the return value as a function.
    - Specifically, in the provided traceback, the error occurs because the code is attempting to call an integer as if it were a function.

```text
TypeError: 'int' object is not callable
```

![Traceback showing the TypeError: 'int' object is not callable](hover-notes-images/screenshot-01M8R7K53506FFCYFTVDVPN871.jpg)
[00:10:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Resolving the TypeError with Argument Injection

- **[Testing the Built-in]** The speaker verifies that the `len` function works correctly when called independently with a list:

```python
len([1, 2, 3, 4, 5, 6])

# Returns 6
```

- **[The Problem]** The error occurred because the previous closure implementation was trying to call the result of `len()` (an integer) as if it were a function, rather than calling the `len` function itself with the list as an argument.
- **[The Fix: Injecting Data]** To fix this, the parent function is modified to accept a second parameter, `lst`, which is then passed into the injected function `func` inside the sub-function.

![Modified closure to accept both a function and a list](hover-notes-images/screenshot-01M8R7M3Z35EYXZ1EJT80Z7QGP.jpg)
[00:11:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

```python
def main_welcome(func, lst):
    def sub_welcome_method():
        print("Welcome to the advance python course")
        print(func(lst))
        print("Please learn these concepts properly")
    return sub_welcome_method
```

- **[Execution]** When calling the modified closure, the function `len` is passed as the first argument, and the list `[1, 2, 3, 4, 5]` is passed as the second:

```python

# Now the sub-function calls len([1, 2, 3, 4, 5]) correctly
main_welcome(len, [1, 2, 3, 4, 5])()
```

![Successful execution of the closure with injected list](hover-notes-images/screenshot-01M8R7M3Z4WDT8E458WWJ8W3HQ.jpg)
[00:12:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Result]** The output now correctly prints the length of the list:
    - `Welcome to the advance python course`
    - `5`
    - `Please learn these concepts properly`

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Versatility of Closures

- Closures are highly flexible because they allow for:
    - Passing methods into other methods
    - Passing parameters as methods
    - Using multiple injected elements within the nested scope

### Introduction to Decorators

- **[Prerequisite]** A solid understanding of closures is necessary before moving on to decorators
- Decorators are described as a powerful concept for modifying or enhancing function behavior

#### Manual Decorator Creation Attempt

- To understand how decorators work, the speaker begins by attempting to construct one manually, starting with the existing closure structure:

```python

# Starting with the closure structure to build a decorator
def main_welcome(func):
    def sub_welcome_method():
        print("Welcome to the advance python course")
        func("Welcome everyone to this tutorial")
        print("Please learn these concepts properly")
    return sub_welcome_method
```

![Manual decorator construction using closure structure](hover-notes-images/screenshot-01M8R7N0MARB738M43HE6Z3VPB.jpg)
[00:13:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Executing Injected Functions via Closures

- To demonstrate the power of passing functions as arguments, a new custom function is defined:

```python
def coure_introduction():
    print("This is an advanced python course")
```

- **[Execution]** When this function is passed to the `main_welcome` closure, the closure's internal logic triggers the execution of `coure_introduction`:

```python
main_welcome(coure_introduction)
```

![Execution output showing the closure wrapping the custom function](hover-notes-images/screenshot-01M8R7NZHVYHNQ1S3SBQZCYR20.jpg)
[00:14:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Result]** The output shows the closure's own messages surrounding the output of the injected function:
    - `Welcome to the advance python course`
    - `This is an advanced python course`
    - `Please learn these concepts properly`

[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Applying Decorator Syntax

- **[Goal]** To execute the wrapper logic (the messages from the closure) automatically whenever a specific function is called, without having to call the wrapper function manually.
- **[Mechanism]** This is achieved using the `@` symbol, which is the syntax for applying a decorator.

#### Using the `@` Symbol Syntax

- By placing `@main_welcome` directly above the function definition, `coure_introduction` is automatically passed as an argument to `main_welcome`.

```python
@main_welcome
def coure_introduction():
    print("This is an advanced python course")
```

![Applying the decorator symbol to a function definition](hover-notes-images/screenshot-01M8R7Q55JX0HHJ2SZN1MEM9XV.jpg)
[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[How it works]**
    - `main_welcome` acts as a separate method that takes a function as a parameter.
    - Inside `main_welcome`, there is a sub-method that executes the passed function.
    - The `@` syntax automates the process of passing `coure_introduction` into `main_welcome`.
- **[Result]** When `coure_introduction()` is called, it now triggers the entire wrapped sequence:
    - `Welcome to the advance python course`
    - `This is an advanced python course`
    - `Please learn these concepts properly`

[00:15:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### The Core Concept and Advantages of Decorators

- **Definition**: Decorators are a specialized tool used to modify or enhance the behavior of a function or class method.
- **[Key Advantage] Non-Invasive Modification**: They allow for the addition of new functionality to existing code without requiring any changes to the actual source code of the original function. This preserves the integrity of the original logic while extending its capabilities.

```mermaid
flowchart TD
    A["Original Function"]
    B["Decorator Wrapper"]
    A --> B
    B --> C["Pre-execution Logic"]
    C --> D["Original Function Execution"]
    D --> E["Post-execution Logic"]
```

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Summary of Decorator Mechanics

- **[The Mechanism]** When using the `@` syntax, the decorated function is automatically passed as an argument to the decorator function.
- **[The Result]** The target function is executed within the scope of the wrapper method, allowing for the execution of pre- and post-execution logic without changing the original function's code.

### Introduction to Manual Decorator Implementation

- **[New Example]** Creating a basic decorator to demonstrate the underlying structure of the wrapper pattern.

```python

# Decorator
def my_decorator(func):
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper
```

![Implementation of a basic decorator with a nested wrapper function](hover-notes-images/screenshot-01M8R7RS936YTMN2F4ARTRHX9W.jpg)
[00:16:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Applying a Decorator to a Function

- **[New Example]** Using a basic decorator to wrap a simple function that prints a message.

```python

# Decorator
def my_decorator(func):
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")
```

![Applying @my_decorator to the say_hello function](hover-notes-images/screenshot-01M8R7SYEYW75X07J5D3RGEQQX.jpg)
[00:17:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Execution Flow]** When `say_hello()` is called, the following sequence occurs:
    1. The logic inside the `wrapper` before `func()` runs (printing the "before" message).
    2. The original `say_hello` function executes (printing "Hello!").
    3. The logic inside the `wrapper` after `func()` runs (printing the "after" message).
- **[Result]** The output of calling `say_hello()` is:
    - `Something is happening before the function is called.`
    - `Hello!`
    - `Something is happening after the function is called.`

[00:18:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Decorators with Arguments

- **[The Challenge]** A basic decorator only works for functions with no arguments. To make a decorator truly versatile, it must be able to accept any number of positional and keyword arguments.
- **[The Solution]** Use `*args` and `**kwargs` within the `wrapper` function to capture and pass through all arguments to the original function.

```python

# Decorators With arguments
def repeat(n):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(n):
                func(*args, **kwargs)
        return wrapper
    return decorator
```

![Implementation of a decorator that accepts arguments using *args and **kwargs](hover-notes-images/screenshot-01M8R7TM8YH80ACAKWFTZX3DP1.jpg)
[00:19:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[How it works]**
    - The outer function `repeat(n)` takes the number of times to repeat.
    - The `decorator` function receives the target `func`.
    - The `wrapper` function uses `*args` and `**kwargs` to intercept any arguments passed during the call.
    - Inside the loop, `func(*args, **kwargs)` ensures the original function receives exactly what was passed to the wrapper.

[00:19:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Implementing Decorators with Configuration Arguments

- **[The Structure]** To pass arguments to a decorator itself (e.g., how many times to repeat), you need three levels of nested functions:
    1. An outer function to accept the configuration parameter (e.g., `n`).
    2. A middle function (the actual decorator) that accepts the target `func`.
    3. An inner `wrapper` function that handles the execution and passes `*args` and `**kwargs` to the target function.

```python

# Decorators With arguments
def repeat(n):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(n):
                func(*args, **kwargs)
        return wrapper
    return decorator
```

![Nested structure of a decorator factory](hover-notes-images/screenshot-01M8R7VFWETJ22V5CDYT397JKS.jpg)
[00:19:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Applying the Decorator]** When using a decorator that requires arguments, the syntax involves calling the outer function with the desired value before the `@` symbol.

```python
@repeat(3)
def say_hello():
    print("Hello")
```

![Applying the @repeat(3) decorator to say_hello](hover-notes-images/screenshot-01M8R7VFWESVHCCS3TP85ZGZGE.jpg)
[00:19:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Execution Flow]** When `say_hello()` is called:
    - `repeat(3)` is executed first, which returns the `decorator` function configured with `n=3`.
    - This `decorator` is then applied to `say_hello`.
    - When the resulting decorated function is called, the `wrapper` executes, running the `say_hello` logic in a loop `n` times.

[00:20:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Execution of the `repeat(3)` Decorator

- **[Output]** When calling the decorated function, the logic inside the `wrapper` executes based on the configuration provided to the decorator.

```python
@repeat(3)
def say_hello():
    print("Hello")

say_hello()
```

![Execution output of say_hello decorated with repeat(3)](hover-notes-images/screenshot-01M8R7WC99HRDZSG10VH82R1W0.jpg)
[00:20:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Result]** Calling `say_hello()` produces the following output:
        - Hello
        - Hello
        - Hello
    - This occurs because the `range(n)` loop inside the `wrapper` runs three times, calling the original `say_hello` function on each iteration.

### Conclusion: The Power of Decorators

- **[Core Purpose]** Decorators are powerful tools in Python used for extending and modifying the behavior of functions and methods.
- **[Key Advantages]**
        - They provide a clean and readable way to add functionality.
        - Common use cases include:
                - Logging
                - Timing execution
                - Access control
        - They allow these additions to be made without changing the original source code.

[00:21:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Conclusion: Decorators in Python

- **[Core Definition]** Decorators are a powerful and flexible feature in Python that allows for modifying the behavior of a function or class method.
    - They are commonly used to add functionality to functions or methods without modifying their actual code.

![Summary of decorator functionality and topics covered](hover-notes-images/screenshot-01M8R7WB7CWF9YNECYHKB9P5CE.jpg)
[00:21:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Key Takeaways]**
        - Decorators extend and modify the behavior of functional methods.
        - They can be used for a wide variety of purposes in real-world projects.

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

## NumPy for Data Analysis

- **[Context]** Transitioning from advanced Python concepts (like decorators) to the field of Data Analysis.
- **[Data Analysis Ecosystem]** Key libraries used for this purpose include:
    - NumPy
    - Pandas
    - Visualization libraries (e.g., Matplotlib, Seaborn)

### Introduction to NumPy

![NumPy overview in Jupyter Notebook](hover-notes-images/screenshot-01M8R7XM5ZKJCKWHNZF90273T3.jpg)
[00:00:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Core Definition]** A fundamental library for scientific computing in Python.
- **[Primary Capabilities]**
    - Provides support for arrays and matrices.
    - Includes a collection of mathematical functions to operate on these data structures.
    - Enables very fast mathematical and matrix operations.
- **[Importance]** Highly critical for data analysis and even used extensively within deep learning models.

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Installing NumPy

- NumPy is not installed by default when creating a new environment
- **[Installation Methods]**
    - **Via requirements file**:
        - Add `numpy` to your `requirements.txt` file
        - Run `pip install -r requirements.txt` in the terminal
    - **Directly in Jupyter Notebook**:
        - Use the `!` prefix to run shell commands within a cell
        - Example:

```python
!pip install numpy
```

![Installing NumPy via pip in a Jupyter Notebook cell](hover-notes-images/screenshot-01M8R7YHZDHR8C6N572H922Q8R.jpg)
[00:01:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Importing NumPy

- To use the library, it must first be imported
- **[Using an Alias]** It is common practice to import NumPy using the alias `np` to avoid typing the full name repeatedly

```python
import numpy as np
```

### Creating NumPy Arrays

- NumPy allows for the creation of various array structures
- **Creating a 1D Array**
    - A one-dimensional array can be initialized by calling the `np.array()` method
    - Example setup:

```python
ar1 = np.array([1, 2, 3, 4, 5])
```

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **Creating a 1D Array**
    - Use the `np.array()` function to convert a list into a NumPy array
    - Example:

```python
import numpy as np

# create array using numpy

# create a 1D array
arr1 = np.array([1, 2, 3, 4, 5])
print(arr1)
```

![Creating a 1D NumPy array from a list](hover-notes-images/screenshot-01M8R80DFNVAXJ66S54FWE4DM6.jpg)
[00:03:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Data Type]** Unlike a standard Python list, a NumPy array is an `ndarray` object
    - You can verify this using `type()`
    - Output: `<class 'numpy.ndarray'>`
- **Inspecting Array Dimensions**
    - The `.shape` attribute returns a tuple representing the dimensions of the array
    - For a 1D array with 5 elements, `.shape` returns `(5,)`

```python
print(arr1.shape)
```

![Checking the shape of a 1D array](hover-notes-images/screenshot-01M8R80DFND897XWZZQ9T4E5ZV.jpg)
[00:03:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Understanding Array Dimensions and Reshaping

- **[1D Array Shape]** When an array is single-dimensional, the `.shape` attribute returns a tuple with a single value, followed by a comma
    - Example: `(5,)` indicates a 1D array with 5 elements
    - The blank space after the comma signifies there are no additional dimensions (no rows or columns defined)
- **Reshaping Arrays**
    - To change the structure of an array (e.g., from 1D to 2D), the `.reshape()` method should be used
    - **[Common Error]** Attempting to call `.shape` as if it were a method will result in a `TypeError` because `.shape` is an attribute, not a function

```python

# Incorrect attempt to change dimensions
arr2 = np.array([1, 2, 3, 4, 5])
arr2.shape(1, 5)  # This will raise a TypeError
```

![TypeError when calling .shape as a function](hover-notes-images/screenshot-01M8R81E5MMHY5BCKGM7TBPQ40.jpg)
[00:04:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Error Details]**
    - Error: `TypeError: 'tuple' object is not callable`
    - This happens because `arr2.shape` returns a tuple, and you cannot use parentheses `()` to call a tuple.

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Correcting the Reshape Error

- **[The Fix]** To change the dimensions of an array, use the `.reshape()` method rather than calling `.shape` as a function
    - Calling `.shape(1, 5)` results in a `TypeError: 'tuple' object is not callable` because `.shape` is an attribute, not a method

```python

# Correct way to change dimensions
arr2 = np.array([1, 2, 3, 4, 5])
arr2.reshape(1, 5)
```

![Correct usage of the reshape method](hover-notes-images/screenshot-01M8R827ZHJ0KTWE9317BH66C8.jpg)
[00:05:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Identifying Array Dimensions

- **[Visual Identification]** You can determine the number of dimensions in a NumPy array by counting the number of opening and closing brackets
    - **1D Array**: Has one set of brackets, e.g., `[1, 2, 3, 4, 5]`
    - **2D Array**: Has two sets of nested brackets, e.g., `[[1, 2, 3, 4, 5]]`
    - **3D Array**: Has three sets of nested brackets
- **Interpreting Reshape Parameters**
    - Reshaping an array of 5 elements into `(1, 5)` creates a 2D array with:
        - 1 row
        - 5 columns

```python

# Example of a 2D array with 1 row and 5 columns
print(arr2.reshape(1, 5))

# Output: array([[1, 2, 3, 4, 5]])
```

![Output of a reshaped 2D array](hover-notes-images/screenshot-01M8R827ZHRK24C75V4K321YSN.jpg)
[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Constraints of Reshaping

- The total number of elements must remain the same after a reshape operation
    - If an array has 5 elements, you cannot reshape it into a (1, 4) shape because $$1 \times 4 \neq 5$$
    - Attempting this will raise a `ValueError`

```python

# This will fail because total elements don't match (5 != 4)
arr2 = np.array([1, 2, 3, 4, 5])
arr2.reshape(1, 4)
```

![ValueError when reshaping with mismatched element count](hover-notes-images/screenshot-01M8R835J4DBVQ3TRAXPA56P83.jpg)
[00:06:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[The Rule]** The product of the new dimensions must equal the original size
        - For a 5-element array, a valid reshape would be `(1, 5)` because $$1 \times 5 = 5$$

```python

# Correct reshape for 5 elements
arr2.reshape(1, 5)

# Output: array([[1, 2, 3, 4, 5]])
```

### Creating 2D Arrays Directly

- Instead of reshaping a 1D array, you can create a 2D array from the start by passing a nested list to `np.array()`

```python

# Creating a 2D array using a list within a list
arr2 = np.array([[1, 2, 3, 4, 5]])

# Checking the shape of the newly created 2D array
print(arr2.shape)

# Output: (1, 5)
```

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Creating Multi-Dimensional Arrays with Nested Lists

- You can define a 2D array directly by passing a list of lists to `np.array()`
    - Each inner list represents a single row in the array

```python

# Creating a 2D array with two rows
arr2 = np.array([[1, 2, 3, 4, 5], [2, 3, 4, 5, 6]])

# Checking the shape of the 2D array
print(arr2.shape)

# Output: (2, 5)
```

![Creating a 2D array with nested lists and checking its shape](hover-notes-images/screenshot-01M8R8421018178KTVQ7GMRQ2T.jpg)
[00:08:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Interpreting the Shape]** The output `(2, 5)` indicates:
    - 2 rows
    - 5 columns
- **[Visual Identification]** The dimensionality can be seen by counting the nested brackets:
    - `[[ ... ]]` indicates a 2D array (two sets of brackets)
    - `[[[ ... ]]]` would indicate a 3D array

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Generating Arrays with `np.arange()`

- Instead of manually defining lists, you can use the built-in `np.arange()` function to create arrays with a sequence of numbers

```python

# Using np.arange to create an array
import numpy as np

# Example of generating an array with a specific range and step
arr = np.arange(0, 10, 2)
print(arr)

# Output: array([0, 2, 4, 6, 8])
```

- **[Parameters of&#32;`np.arange()`]**
    - `start`: The beginning of the interval (included)
    - `stop`: The end of the interval (excluded)
    - `step`: The spacing between values

![Documentation for np.arange function](hover-notes-images/screenshot-01M8R85AS3EWD3JVAKAHAX79BS.jpg)
[00:08:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[How&#32;`step`&#32;works]**
    - The `step` parameter determines the increment between each element
    - In `np.arange(0, 10, 2)`, the function starts at 0 and skips every other number, resulting in `[0, 2, 4, 6, 8]`

```python

# Creating an array with a step of 2
arr = np.arange(0, 10, 2)
print(arr)

# Output: array([0, 2, 4, 6, 8])
```

- **[Reshaping Generated Arrays]**
    - Once an array is generated via `np.arange()`, it can be reshaped into different dimensions as long as the element count remains consistent

```python

# Generating 6 elements and reshaping to 2x3
arr = np.arange(0, 12, 2)
reshaped_arr = arr.reshape(2, 3)
print(reshaped_arr)
```

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Reshaping 1D Arrays to 2D

- The `.reshape()` method allows you to convert a single-dimension array into a multi-dimensional one by specifying the desired rows and columns
- **[Example]** Reshaping an array into 5 rows and 1 column:

```python

# Example of reshaping to 5 rows, 1 column
arr = np.arange(0, 10, 2).reshape(5, 1)
print(arr)

# Output might look like:

# [[0]

# [2]

# [4]

# [6]

# [8]]
```

### NumPy Inbuilt Functions

- **`np.ones()`**
    - Creates a new array of a given shape and type, filled entirely with the value `1`
    - **[Parameters]**
        - `shape`: An integer or sequence of integers (e.g., `(3, 4)`) representing the new array's dimensions
        - `dtype`: (Optional) The desired data type for the array (defaults to `numpy.float64`)

```python

# Creating a 2D array with 3 rows and 4 columns filled with ones
arr_ones = np.ones((3, 4))
print(arr_ones)
```

![Documentation and parameters for np.ones()](hover-notes-images/screenshot-01M8R85Z4S54QB610D6343T1AP.jpg)
[00:09:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Practical Use Case]** In deep learning, functions like `np.ones()` or `np.zeros()` are essential for initializing parameters, such as setting initial weights or biases to specific values.

```python

# Example output of np.ones((3, 4))

# [[1. 1. 1. 1.]

# [1. 1. 1. 1.]

# [1. 1. 1. 1.]]
```

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Identity Matrices with `np.eye()`

- An identity matrix is a square matrix where all diagonal elements are `1` and all other elements are `0`
- **[How to create it]** Use the `np.eye()` function

```python

# Creating a 3x3 identity matrix
arr = np.eye(3)
print(arr)

# Output:

# [[1. 0. 0.]

# [0. 1. 0.]

# [0. 0. 1.]]
```

![Identity matrix created with np.eye(3)](hover-notes-images/screenshot-01M8R8787V79P8AJTSVTGE80PB.jpg)
[00:10:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Inspecting NumPy Array Attributes

When working with arrays, several attributes are used to understand their structure and properties:

| Attribute | Description |
| --- | --- |
| `.shape` | Returns the dimensions of the array (e.g., `(2, 3)`) |
| `.ndim` | Returns the number of dimensions (e.g., `2`) |
| `.size` | Returns the total number of elements in the array |
| `.dtype` | Returns the data type of the elements (e.g., `int64`) |
| `.itemsize` | Returns the size of each element in bytes |

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])

print("Array:\n", arr)
print("Shape:", arr.shape)               # Output: (2, 3)
print("Number of dimensions:", arr.ndim) # Output: 2
print("Size (number of elements):", arr.size) # Output: 6
print("Data type:", arr.dtype)           # Output: int64
print("Item size (in bytes):", arr.itemsize) # Output: 8
```

![Summary of NumPy array attributes and their outputs](hover-notes-images/screenshot-01M8R8787VKE064AKW6SQCVZAP.jpg)
[00:10:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### NumPy Platform Dependency

- The specific data type (`dtype`) and the number of bytes used per element (`itemsize`) may vary depending on the operating system or platform being used
    - For example, an integer might be `int32` on one system and `int64` on another

```python

# Example output showing platform-specific attributes

# Array: [[1, 2, 3], [4, 5, 6]]

# Shape: (2, 3)

# Number of dimensions: 2

# Size (number of elements): 6

# Data type: int32 (may vary based on platform)

# Item size (in bytes): 4
```

![NumPy array attributes and platform-dependent output](hover-notes-images/screenshot-01M8R88135DKPMZAW8C61ZR6FB.jpg)
[00:11:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Vectorized Operations

- NumPy allows for performing operations on entire arrays at once rather than looping through individual elements
- This capability is a core strength of the library for efficient data processing

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

Vectorized operations allow for performing mathematical operations on entire arrays at once, which is much more efficient than iterating through elements with loops.

#### Element-wise Addition

- Adding two arrays of the same shape results in a new array where each element is the sum of the corresponding elements from the input arrays.

```python

## Numpy Vectorized Operation
arr1 = np.array([1, 2, 3, 4, 5])
arr2 = np.array([10, 20, 30, 40, 50])

## Element Wise addition
print("Addition:", arr1 + arr2)
```

![Code demonstrating element-wise addition of two NumPy arrays](hover-notes-images/screenshot-01M8R88WMF7YDMMC0HAK42K9RD.jpg)
[00:12:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:13:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Element-wise Arithmetic Operations

- NumPy performs operations element-by-element across arrays
    - For example, in addition, the element at index 0 of `arr1` is added to the element at index 0 of `arr2`
- Standard arithmetic operators work directly on NumPy arrays:
    - Subtraction: `arr1 - arr2`
    - Multiplication: `arr1 * arr2`
    - Division: `arr1 / arr2`
- **[Why this matters]** This vectorized approach is the "best thing about NumPy" because it allows for complex mathematical operations to be applied to entire datasets efficiently and concisely.

```python

## Numpy Vectorized Operation
arr1 = np.array([1, 2, 3, 4, 5])
arr2 = np.array([10, 20, 30, 40, 50])

## Element Wise addition
print("Addition:", arr1 + arr2)

## Element Wise Subtraction
print("Subtraction:", arr1 - arr2)

## Element-wise multiplication
print("Multiplication:", arr1 * arr2)

## Element-wise division
print("Division:", arr1 / arr2)
```

![Element-wise arithmetic operations in NumPy](hover-notes-images/screenshot-01M8R89VBY9FNV3JHNC2ZHJCCE.jpg)
[00:13:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Universal Functions (ufuncs)

- Functions that apply an operation to every element in an array
- **[Why use them?]** They allow for efficient, element-wise mathematical transformations across the entire dataset

#### Square Root and Exponent

- `np.sqrt()`: Calculates the square root for each element in the array
- The speaker also notes the availability of an exponent function for array operations

```python

## Universal Function
arr = np.array([2, 3, 4, 5, 6])

## square root
print(np.sqrt(arr))

## Exponent
```

![Implementing square root using np.sqrt() on a NumPy array](hover-notes-images/screenshot-01M8R8AR0JGPSXVQYWK9J5AKRZ.jpg)
[00:14:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

#### Additional Universal Functions

- Beyond square roots, NumPy supports many other mathematical functions that apply to every element in an array:
    - **Exponential**: `np.exp(arr)` calculates $e$ raised to the power of each element
    - **Sine**: `np.sin(arr)` calculates the sine of each element
    - **Natural Log**: `np.log(arr)` calculates the natural logarithm of each element
- **[Why this matters]** Just like basic arithmetic, these functions are vectorized, meaning they are highly efficient and avoid the need for manual loops over array elements.

```python

## Universal Function
arr = np.array([2, 3, 4, 5, 6])

## square root
print(np.sqrt(arr))

## Exponential
print(np.exp(arr))

## Sine
print(np.sin(arr))

## natural log
print(np.log(arr))
```

![Implementation of various NumPy universal functions](hover-notes-images/screenshot-01M8R8BR98XJFPY700WZK0YY4H.jpg)
[00:15:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Array Slicing and Indexing

- The next topic covers how to access specific elements or sub-sections of an array
- To demonstrate, a two-dimensional array is being constructed using nested lists

```python

# Creating a 2D array for slicing demonstration
arr = np.array([[1, 2, 3, 4], [5, 6, 7, 8]])
```

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Accessing Elements in 2D Arrays

- To create a 2D array, a nested list must be passed to `np.array()`
- The structure consists of rows and columns (e.g., 3 rows and 4 columns)

```python

# Creating a 2D array for slicing demonstration
arr = np.array([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])
print("Array \n", arr)
```

![Output of a 2D NumPy array showing rows and columns](hover-notes-images/screenshot-01M8R8DBQWCMMYDZJNSTH9ANQ0.jpg)
[00:18:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Common Error]** Passing multiple separate lists as individual arguments to `np.array()` instead of a single nested list results in a `TypeError`
    - Incorrect: `np.array([1, 2, 3, 4], [5, 6, 7, 8])`
    - Correct: `np.array([[1, 2, 3, 4], [5, 6, 7, 8]])`
- The goal is to learn how to pick up or access a single element from this specific array structure.

[00:18:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Indexing Rows and Columns in 2D Arrays

- To retrieve a specific element, you must provide both the row index and the column index
- **[Crucial Rule]** Indexing in Python always starts at zero
- When accessing an element, you must focus on the specific index for both the row and the column

```python

# Example: Accessing the value '1' from the 2D array

# The value '1' is in the first row (index 0) and the first column (index 0)
print(arr[0][0])
```

![Accessing an element using row and column indexing](hover-notes-images/screenshot-01M8R8EK8QVCQHF9T3V6X45ZK3.jpg)
[00:18:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- In the example array:
    - The first row is at index `0`
    - The second row is at index `1`
    - The third row is at index `2`
- The same logic applies to columns (e.g., the first column is index `0`)

```python

# Accessing the element '1' in a 3x4 array

# arr[row_index][column_index]
print(arr[0][0])
```

![Code showing arr00 to access the first element](hover-notes-images/screenshot-01M8R8EK8QH0MY38X3KYBDTAZW.jpg)
[00:18:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:19:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Slicing Multiple Rows and Columns

- Slicing allows for retrieving sub-sections of an array rather than just single elements
- The colon operator (`:`) is used to define ranges within the indices

#### Extracting Specific Row and Column Ranges

- To select multiple rows, you can specify a starting index and use the colon to indicate "until the end"
- To isolate specific columns within those rows, you apply a second slice for the column dimension

```python

# Target: Retrieve elements 7, 8, 11, 12

# These are in the 2nd and 3rd rows, and the 3rd and 4th columns

# arr[start_row:end_row, start_col:end_col]
print(arr[1:, 2:])
```

![Slicing rows and columns to extract a sub-array](hover-notes-images/screenshot-01M8R8F8H71ET8ACVZWG3QWTY7.jpg)
[00:19:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Breakdown of&#32;`arr[1:, 2:]`]**:
    - `1:` selects all rows from index 1 to the end (the 2nd and 3rd rows)
    - `2:` selects all columns from index 2 to the end (the 3rd and 4th columns)

[00:20:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Advanced Slicing with Column Ranges

- Slicing can be used to select a specific block of columns across multiple rows
- The colon operator (`:`) defines the range: `start_index:end_index` (where the `end_index` is exclusive)

```python

# Example: Selecting the first two columns (index 0 and 1)

# Using 0:2 means starting at 0 and stopping BEFORE 2
print(arr[0:2, 0:2])
```

![Output of slicing the first two columns of a 2D array](hover-notes-images/screenshot-01M8R8G2VX2HB3B0916GN2SACZ.jpg)
[00:20:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Logic Check]** To select elements 3, 4, 7, and 8 from the previous example:
    - These are located in the first two rows (indices 0 and 1)
    - They are located in the last two columns (indices 2 and 3)
    - Therefore, the slice would target `arr[0:2, 2:]`

[00:21:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Advanced Slicing Techniques

- Slicing can be expanded to target specific subsets of data by combining different ranges for rows and columns.
- You can use a comma to separate the row slice from the column slice.

```python

# Target: Retrieve elements 3, 4, 7, 8

# These are in the 1st and 2nd rows, and 3rd and 4th columns

# Using a comma to separate row and column slices
print(arr[0:2, 2:])
```

![Slicing a 2D array with row and column ranges](hover-notes-images/screenshot-01M8R8GZK2FNBXA7HKK2730YVP.jpg)
[00:21:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Flexibility]** This mechanism allows you to pick up any specific combination of elements by adjusting the start and end indices for each dimension.
- **[Example]** To target elements like 6, 7, and 10, you would identify their specific row and column indices and apply the slice accordingly:
    - If 6 and 7 are in the second row (index 1) and 10 is in the third row (index 2)
    - And they occupy specific columns, the slice would be adjusted to capture that specific block.

[00:22:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Modifying Array Elements

- Beyond just retrieving data through slicing and indexing, you can use the same indexing syntax to modify or replace existing elements in an array.
- **[How it works]** By assigning a new value to a specific index, you overwrite the current value at that position.

```python

# Modify array elements
arr[0,0] = 100
print(arr)
```

![Code demonstrating how to assign a new value to a specific array element](hover-notes-images/screenshot-01M8R8HX2J1BVJT5D7R6DQ0B94.jpg)
[00:22:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- In the example above, the element at the first row and first column (index `0,0`) is changed to `100`.
- This capability extends to more complex modifications, such as replacing entire segments or ranges of numbers using slices (e.g., `arr[0:2, 0:2] = new_values`).

[00:23:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Replacing Array Segments with Slicing

- Beyond single elements, you can use slicing to modify entire segments of an array at once.
- By assigning a value to a slice, every element within that range is updated to the new value.

```python

# Modify array elements
arr[0,0]=100
print(arr)

# Replacing all elements from the second row onwards with 100
arr[1:]=100
print(arr)
```

```python

# Output after modifications:
[[100   2   3   4]
 [100 100 100 100]
 [100 100 100 100]]
```

### Statistical Concepts: Normalization

- Normalization is a crucial preprocessing step, particularly in machine learning.
- **[Definition]** It is the process of transforming data so that it has a mean of zero and a standard deviation of one.

```python

## statistical concepts--Normalization

# to have a mean of 0 and standard deviation of 1
data = np.array([1, 2, 3, 4, 5])

# Calculate the mean and standard deviation
mean = np.mean(data)
std_dev = np.std(data)

# Normalize the data
normalized_data = (data - mean) / std_dev
print("Normalized data:", normalized_data)
```

[00:24:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Normalization Implementation

- Normalization transforms data so that it follows a standard normal distribution
    - The resulting data has a mean of zero and a standard deviation of one
- **[Formula]** The process involves subtracting the mean from each data point and dividing by the standard deviation

```python

# to have a mean of 0 and standard deviation of 1
data = np.array([1, 2, 3, 4, 5])

# Calculate the mean and standard deviation
mean = np.mean(data)
std_dev = np.std(data)

# Normalize the data
normalized_data = (data - mean) / std_dev
print("Normalized data:", normalized_data)
```

![Implementation of data normalization using NumPy](hover-notes-images/screenshot-01M8R8KQ0DE3C9FXB0WRZS90NT.jpg)
[00:24:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[Output]** For the array `[1, 2, 3, 4, 5]`, the normalized output is approximately `[-1.41421356, -0.70710678, 0., 0.70710678, 1.41421356]`

### Basic Statistical Operations

- NumPy provides built-in functions to quickly calculate various statistical metrics from an array

```python
data = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

# Mean
mean = np.mean(data)
print("Mean:", mean)

# Median
median = np.median(data)
print("Median:", median)

# Standard deviation
std_dev = np.std(data)
print("Standard Deviation:", std_dev)

# Variance
variance = np.var(data)
print("Variance:", variance)
```

![Calculating mean, median, standard deviation, and variance](hover-notes-images/screenshot-01M8R8KQ0DC1YF3FZPCB7CBWYS.jpg)
[00:25:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **Key functions used:**
        - `np.mean()`: Calculates the arithmetic mean
        - `np.median()`: Finds the middle value of the data
        - `np.std()`: Calculates the standard deviation
        - `np.var()`: Calculates the variance

[00:25:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Logical Operations on Arrays

- Logical operations can be applied directly to NumPy arrays to evaluate conditions element-wise
- This is a foundational concept that is also heavily used when working with the Pandas library later on

```python

# Creating data for logical operation
data = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

# Applying a logical comparison
print(data > 5)
```

![Logical comparison on a NumPy array resulting in a boolean array]

![Logical comparison on a NumPy array resulting in a boolean array](hover-notes-images/screenshot-01M8R8MNFV6X54CY6Q2ZQ3TEGZ.jpg)
[00:26:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- **[How it works]** When a comparison like `data > 5` is executed, NumPy checks every individual element in the array against the condition
- **[Result]** The operation returns a new array of the same shape containing boolean values:
    - `True` if the element satisfies the condition
    - `False` if it does not

In the example `data > 5`:

- The output is `array([False, False, False, False, False, True, True, True, True, True])`

[00:26:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Filtering Arrays with Boolean Indexing

- You can use the boolean array generated by a comparison to retrieve only the elements that satisfy a specific condition
- **[How it works]** By passing the boolean array as an index to the original data array (`data[data > 5]`), NumPy returns only the elements where the condition evaluated to `True`

```python

# Retrieving elements that meet a condition
data[data > 5]

# Output: array([6, 7, 8, 9, 10])
```

![Filtering elements greater than 5 using boolean indexing](hover-notes-images/screenshot-01M8R8NMFSRVMT8TBXNDRXA6N1.jpg)
[00:26:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- This technique is essential for data analysis, particularly when working with DataFrames in Pandas

### The Ambiguity Error with Python's `and` Operator

- Attempting to combine multiple conditions using Python's built-in `and` operator on NumPy arrays results in a `ValueError`
- **[Why it fails]** Python's `and` expects a single truth value, but an array contains multiple elements. The truth value of an array with more than one element is considered ambiguous because it is unclear if the operation should return `True` only if *all* elements are true, or if *any* element is true

```python

# This causes a ValueError
data[data >= 5 and data < 8]

# ValueError: The truth value of an array with more than one element is ambiguous.
```

![ValueError when using 'and' with multiple array conditions](hover-notes-images/screenshot-01M8R8NMFSRRJZV7F4EA713GD7.jpg)
[00:26:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

- To perform element-wise logical operations across multiple conditions, one should use bitwise operators like `&` (AND) or `|` (OR) instead of the Python keywords `and` and `or`.

[00:27:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Using Bitwise Operators for Multiple Conditions

- To combine multiple conditions in a NumPy array, you must use bitwise operators instead of the Python `and` keyword
    - Use `&` for logical AND
    - Use `|` for logical OR
- **[Crucial Step]** Always wrap each individual condition in parentheses
    - This prevents the interpreter from getting confused about the order of operations and ensures the logic is applied correctly to the array elements

```python

# Correct way to combine multiple conditions
data[(data >= 5) & (data <= 8)]

# Output: array([5, 6, 7, 8])
```

![Correct usage of bitwise AND with parentheses in NumPy](hover-notes-images/screenshot-01M8R8PKJC8FGZ7FWNE6YYQGD2.jpg)
[00:27:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

[00:28:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065731#overview)

### Looking Ahead

- NumPy is a fundamental library for scientific computing in Python
    - It provides support for arrays and matrices
    - It is used extensively in machine learning contexts
- The next topic of study will be the Pandas library

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

## Pandas

- A powerful data manipulation library in Python
    - Widely used for data analysis and data cleaning
- **[Primary Data Structures]** Pandas provides two fundamental structures:
        - **Series**: A one-dimensional array-like object
        - **DataFrame**: A two-dimensional, size-mutable, and potentially heterogeneous tabular data structure with labeled axes (rows and columns)

![Pandas definition and primary data structures](hover-notes-images/screenshot-01M8R8QR8NSSH9HZAAKD26505Y.jpg)
[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Series vs. DataFrame

- **Series**: A one-dimensional, array-like object
    - Can be created by converting a one-dimensional array into a Series
- **DataFrame**: A two-dimensional, size-mutable, and potentially heterogeneous tabular data structure
    - **Heterogeneous** means it can contain different types of elements (e.g., integers, strings, floats) within the same structure
    - Uses labeled axes (rows and columns)
    - Can be created by converting a two-dimensional array into a DataFrame

### Setting Up Pandas

- Before working with the library, it must be installed via the project's dependency file
- **[Action]** Add `pandas` to your `requirements.txt` file and install it using the terminal

```bash

# Example of installing from requirements.txt in terminal
pip install -r requirements.txt
```

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Installing Pandas via Requirements File

- To install Pandas along with other project dependencies, use the terminal within your activated virtual environment
- **[Action]** Run the following command to install all packages listed in the `requirements.txt` file

```bash
pip install -r requirements.txt
```

![Terminal showing installation of packages from requirements.txt](hover-notes-images/screenshot-01M8R8SVQBF3J5PQ4G62HPZQG0.jpg)
[00:02:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Process]** The terminal will automatically check and install the necessary libraries (e.g., NumPy, Pandas)
- Once the installation process completes, the libraries are available for use in your Python environment

### Verifying Pandas Installation

- After installation, you can confirm the library is ready by attempting to import it in your notebook

```python
import pandas as pd
```

![Importing pandas as pd in a notebook cell](hover-notes-images/screenshot-01M8R8SVQBF5T74P47M0BVBNCF.jpg)
[00:03:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Note]** Using `as pd` is a common convention that provides a shorter alias for the library.

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Pandas Series

- A one-dimensional object that can hold any data type
- **[Analogy]** It is similar to a single column in a table

![Definition of Pandas Series](hover-notes-images/screenshot-01M8R8TPPQ10HEAX3ZNVC1GEMA.jpg)
[00:03:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Implementation]** To create a Series, import the library with an alias and use the `pd.Series()` constructor

```python
import pandas as pd

# Defining the data
data = [1, 2, 3, 4, 5]

# Creating the Series
series = pd.Series(data)

print(series)
```

![Creating a Pandas Series from a list](hover-notes-images/screenshot-01M8R8TPPQGMDPFZRK6FTSXMH5.jpg)
[00:03:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Key Details]**
    - `import pandas as pd`: Imports the library using the standard `pd` alias to simplify syntax.
    - `pd.Series(data)`: The `Series` function is a constructor that takes a data structure (like a list) and converts it into a Pandas Series object.

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Series Structure and Dictionary Creation

- A Series consists of data values and an associated index
    - When created from a list, Pandas assigns default integer indexes (starting from 0)
    - You can visualize a Series as a single column in a table

![Output of a Pandas Series showing values and default index](hover-notes-images/screenshot-01M8R8VE5NAW6JE3EWSD859546.jpg)
[00:04:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Implementation]** Beyond lists, a Series can also be constructed from a dictionary

```python
import pandas as pd

# Creating a Series from a dictionary
data = {'a': 1, 'b': 2}
series = pd.Series(data)

print(series)
print(type(series))
```

- **[Key Detail]** The resulting object type is `pandas.core.series.Series`

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Implementation]** You can pass a dictionary to the `pd.Series()` constructor to define both the data and the index simultaneously

```python
import pandas as pd

# Defining the data as a dictionary
data = {'a': 1, 'b': 2, 'c': 3}

# Creating the Series from the dictionary
series_dict = pd.Series(data)

print(series_dict)
```

![Output of a Series created from a dictionary](hover-notes-images/screenshot-01M8R8WCXXGW4K1E0M90PFVRHK.jpg)
[00:05:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Key Detail]** Unlike a Series created from a list, which uses a default integer index (0, 1, 2...), a Series from a dictionary uses the dictionary's keys as the index
    - In the example above, the index becomes `a`, `b`, and `c` instead of `0`, `1`, and `2`

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Customizing Series Indexes

- **[Implementation]** You can specify a custom index for a Series by passing an `index` parameter to the `pd.Series()` constructor

```python
import pandas as pd

# Defining the data as a list
data = [10, 20, 30]

# Defining custom indexes
index = ['a', 'b', 'c']

# Creating the Series with custom indexes
series = pd.Series(data, index=index)

print(series)
```

![Creating a Pandas Series with custom indexes](hover-notes-images/screenshot-01M8R8XDC85650BMHR87Q4ZNGC.jpg)
[00:07:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Key Rule]** The number of elements in the `index` list must match the number of elements in the data list
    - If you have 3 data values, you must provide exactly 3 index labels
- **[Practical Use Case]** Pandas is essential for data manipulation tasks, such as:
    - Reading large datasets from files (e.g., Excel)
    - Exploring data through different Series structures
    - Performing complex data transformations

[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Pandas Series and DataFrames

- **[Implementation]** A Series can be created by explicitly passing both the data and the index to the `pd.Series()` constructor

```python
import pandas as pd

data = [10, 20, 30]
index = ['a', 'b', 'c']

# Creating the Series with data and index arguments
series = pd.Series(data, index=index)

print(series)
```

![Creating a Series with data and index arguments](hover-notes-images/screenshot-01M8R8YABWDCKXZ9NMYZKVV3EQ.jpg)
[00:07:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Definition]** A Series is a one-dimensional, array-like object that can hold any data type, behaving similarly to a single column in a table
- **[Definition]** A DataFrame is a two-dimensional, mutable, and potentially heterogeneous tabular data structure that uses labeled axes (rows and columns) for access

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Pandas DataFrames

- **[Definition]** A DataFrame is a two-dimensional data structure that can contain multiple rows and columns
    - This distinguishes it from a Series, which is strictly one-dimensional (a single column)
- **[Analogy]** A DataFrame behaves like a table in a database or an Excel spreadsheet, containing various columns and rows of data

![Example of tabular data in a CSV file](hover-notes-images/screenshot-01M8R8Z75FCV4G51XJS8C1WS9K.jpg)
[00:08:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Implementation]** DataFrames can be created from various sources, such as:
    - Reading external files like CSV or Excel
    - Constructing them manually using a dictionary of lists

### Creating a DataFrame from a Dictionary of Lists

- **[Implementation]** To create a DataFrame from a dictionary, where each key represents a column name and the value is a list of data for that column:

```python

# Example structure for creating a DataFrame
import pandas as pd

data = {
    'Column1': [val1, val2, val3],
    'Column2': [val4, val5, val6]
}

df = pd.DataFrame(data)
```

![Code snippet for creating a DataFrame from a dictionary of lists](hover-notes-images/screenshot-01M8R8Z75GFS3QM5NRJAS7SD3A.jpg)
[00:08:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Creating a DataFrame with Multiple Columns

- **[Implementation]** To build a DataFrame representing multiple rows and columns, use a dictionary where each key is a column label and each value is a list of data points:

```python

# Defining data with multiple columns (Name and Age)
data = {
    'Name': ['Krish', 'John', 'Jack'],
    'Age': [25, 30, 45]
}

# Creating the DataFrame
df = pd.DataFrame(data)
```

![Code implementation of a DataFrame from a dictionary with Name and Age columns](hover-notes-images/screenshot-01M8R905H24TB9DSN71K9SNN8H.jpg)
[00:09:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Requirement]** Consistency in data length is essential
    - Each list in the dictionary must have the same number of elements
    - For example, if the 'Name' column has three entries, the 'Age' column must also have exactly three entries to form a valid table

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Detailed DataFrame Construction from a Dictionary

- **[Implementation]** To represent a more complex dataset with multiple attributes, the dictionary values are lists containing data for each individual record:

```python

# Creating a DataFrame with Name, Age, and City columns
data = {
    'Name': ['Krish', 'John', 'Jack'],
    'Age': [25, 30, 45],
    'City': ['Bangalore', 'New York', 'Florida']
}

df = pd.DataFrame(data)
```

![Code structure for a multi-column DataFrame dictionary](hover-notes-images/screenshot-01M8R90Z0BF0WFTR65KQ555EJY.jpg)
[00:10:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Data Mapping]** The resulting DataFrame organizes the data into a tabular format where:
    - Each **Key** (e.g., 'Name', 'Age', 'City') becomes a column header.
    - Each **Index** in the lists corresponds to a specific row:
        - Row 0: Krish, 25, Bangalore
        - Row 1: John, 30, New York
        - Row 2: Jack, 45, Florida

| Name | Age | City |
| --- | --- | --- |
| Krish | 25 | Bangalore |
| John | 30 | New York |
| Jack | 45 | Florida |

![Visual representation of the constructed DataFrame data](hover-notes-images/screenshot-01M8R90Z0DDFZM9BAFWQF61MQQ.jpg)
[00:10:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Verifying DataFrame Properties

- **[Inspection]** After constructing a DataFrame, you can print it to see its tabular structure and use `type()` to confirm its class:

```python

# Creating the DataFrame
df = pd.DataFrame(data)

# Printing the DataFrame and its type
print(df)
print(type(df))
```

![Output of printing a DataFrame and its type](hover-notes-images/screenshot-01M8R91Y6TGWVTMRF09ZYXVYT6.jpg)
[00:11:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Structure]** The printed output displays the data in a row-and-column format with a zero-based index, much like an Excel spreadsheet:

|  | Name | Age | City |
| --- | --- | --- | --- |
| 0 | Krish | 25 | Bangalore |
| 1 | John | 30 | New York |
| 2 | Jack | 45 | Florida |

- **[Type Identification]** Running `type(df)` returns `<class 'pandas.core.frame.DataFrame'>`, confirming it is a specialized Pandas object.

### Converting DataFrames to NumPy Arrays

- **[Interoperability]** While DataFrames are useful for tabular data, you can convert them into NumPy arrays when you need to perform array-based operations:

```python
import numpy as np

# Converting the DataFrame to a NumPy array
arr = np.array(df)
print(arr)
```

![Converting a DataFrame to a NumPy array](hover-notes-images/screenshot-01M8R91Y6VFA2Q41ES043MA043.jpg)
[00:12:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Creating a DataFrame from a List of Dictionaries

- **[Alternative Construction]** Instead of mapping columns to lists, you can create a DataFrame from a list where each element is a dictionary representing a row:

```python

# Create a list of dictionaries (each dictionary is a row)
data = [
    {'Name': 'Krish', 'Age': 25, 'City': 'Bangalore'},
    {'Name': 'John', 'Age': 30, 'City': 'New York'},
    {'Name': 'Jack', 'Age': 45, 'City': 'Florida'}
]

# Construct the DataFrame
df = pd.DataFrame(data)
print(df)
```

- **[Data Mapping]** In this approach:
    - Each **Dictionary** in the list becomes a **Row**.
    - Each **Key** in the dictionary becomes a **Column Header**.

|  | Name | Age | City |
| --- | --- | --- | --- |
| 0 | Krish | 25 | Bangalore |
| 1 | John | 30 | New York |
| 2 | Jack | 45 | Florida |

[00:13:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Single Row Representation in List of Dictionaries

- **[Row Construction]** To represent a single record (one row) in a list of dictionaries, create a dictionary where each key corresponds to a column name:

```python

# Creating a single row of data as a dictionary
data = [
    {'Name': 'Krish', 'Age': 32, 'City': 'Bangalore'}
]

# Construct the DataFrame
df = pd.DataFrame(data)
print(df)
```

![Constructing a single row dictionary for a DataFrame](hover-notes-images/screenshot-01M8R93TJ01MM0YPRK77D1NV11.jpg)
[00:13:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Mapping]**
    - `Name`: 'Krish'
    - `Age`: 32
    - `City`: 'Bangalore'
- **[Scaling to Multiple Rows]** By repeating this dictionary structure within a list, you can define multiple rows, where each dictionary becomes a distinct entry in the DataFrame:

```python

# A list containing multiple row dictionaries
data = [
    {'Name': 'Krish', 'Age': 32, 'City': 'Bangalore'},
    {'Name': 'Krish', 'Age': 32, 'City': 'Bangalore'},
    {'Name': 'Krish', 'Age': 32, 'City': 'Bangalore'}
]

df = pd.DataFrame(data)
```

![List containing multiple row dictionaries](hover-notes-images/screenshot-01M8R93TJ0KS9YC84XR04K6ZDT.jpg)
[00:13:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Modifying List-of-Dictionary Data

- **[Updating Records]** You can manually alter the values within the list of dictionaries before passing them to the `pd.DataFrame()` constructor to change the resulting table contents:

```python

# Modified list of dictionaries
data = [
    {'Name': 'Krish', 'Age': 32, 'City': 'Bangalore'},
    {'Name': 'John', 'Age': 34, 'City': 'Bangalore'},
    {'Name': 'Bappy', 'Age': 32, 'City': 'Bangalore'},
    {'Name': 'Jack', 'Age': 32, 'City': 'Bangalore'}
]

# Construct the DataFrame
df = pd.DataFrame(data)
print(df)
```

![Output of the modified DataFrame showing updated Name and Age values](hover-notes-images/screenshot-01M8R94RS36MS967WE5QNYHFT6.jpg)
[00:14:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Real-world Data Sourcing]**
    - Manual construction is primarily used for small-scale examples.
    - In practical applications, data is typically ingested from larger, external sources such as:
        - CSV files
        - Excel files

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Reading Data from CSV Files

- **[Ingesting External Data]** While manual construction is useful for testing, real-world datasets are typically loaded from files. Pandas provides specialized functions to read these formats into DataFrames:
    - `pd.read_csv()`: Used for Comma-Separated Values files.
    - `pd.read_excel()`: Used for Excel spreadsheets.
- **[Implementation]** To load a CSV file named `sales_data.csv`, use the following command:

```python

# Loading a CSV file into a DataFrame
df = pd.read_csv('sales_data.csv')
```

![Using pd.read_csv to load a file](hover-notes-images/screenshot-01M8R95NGVHHJFSNBWDFRRD37H.jpg)
[00:15:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Inspecting Data]** After loading a dataset, a common first step is to inspect the top few rows to ensure the data was parsed correctly:

```python

# View the first five rows of the DataFrame
print(df.head())
```

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Inspecting DataFrame Contents

- **[Previewing Records]** Once a DataFrame is loaded, you can quickly inspect its structure and content using built-in methods:
    - `df.head(n)`: Returns the first `n` rows of the DataFrame. If no number is provided, it defaults to the top 5 records.
    - `df.tail(n)`: Returns the last `n` rows of the DataFrame. If no number is provided, it defaults to the last 5 records.

```python

# Viewing the top 5 records
print(df.head())

# Viewing the last 5 records
print(df.tail())
```

![Using df.head() to view the top of the DataFrame](hover-notes-images/screenshot-01M8R96KD7W668YPYK0QPZ5DAX.jpg)
[00:16:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

![Using df.tail() to view the bottom of the DataFrame](hover-notes-images/screenshot-01M8R96KD7DXN35NE6N2J2SK2F.jpg)
[00:16:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Data Structure]**
    - The output displays the column names (e.g., Transaction ID, Date, Product Category) and the corresponding row values.
    - Each row is associated with a default integer index (e.0.g., 0, 1, 2, 3, 4).

### Accessing Data from a DataFrame

- **[Data Extraction]** After inspecting the general structure, the next step in data analysis is learning how to access specific subsets of information within the DataFrame.

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Column Selection in DataFrames

- **[Column Extraction]** You can access all elements belonging to a specific column by passing the column name as a string inside square brackets.
    - **[Implementation]** To retrieve the 'Name' column from a DataFrame `df`:

```python

# Accessing a specific column by name
df['Name']
```

![Accessing the 'Name' column from a DataFrame](hover-notes-images/screenshot-01M8R97FKPD08KF1V1PPY1EGHE.jpg)
[00:17:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Data Type Transformation]**
    - When you select a single column from a DataFrame, the resulting object is a **Pandas Series**, not a DataFrame.
    - This is because a Series represents a single dimension of data (one column) along with its index.

```python

# Output of selecting a single column
0    Krish
1     John
2     Jack
Name: Name, dtype: object
```

![Result of selecting a single column as a Series](hover-notes-images/screenshot-01M8R97FKPG55Y5BD9QT90QPV2.jpg)
[00:17:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:18:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Label-based vs. Integer-based Indexing

To access specific elements or subsets within a DataFrame, Pandas provides two primary indexing methods:

- **`.loc`&#32;(Label-based indexing)**
    - Used to access data using the actual **labels** (names) of the rows and columns.
    - **[Example]** Accessing the element at row index 0 and column 'Name':

```python

# Using label-based indexing
df.loc[0, 'Name']
```

- **`.iloc`&#32;(Integer-based indexing)**
    - Used to access data using the **integer position** (numerical index), regardless of the labels.
    - **[Example]** Accessing the element at the first row and first column (position 0, 0):

```python

# Using integer-position indexing
df.iloc[0, 0]
```

![Using df.loc0, 'Name' to access a specific cell](hover-notes-images/screenshot-01M8R98DA9SHZHJV92F141QFWR.jpg)
[00:18:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Comparison Table]**

| Feature | `.loc` | `.iloc` |
| --- | --- | --- |
| **Primary Reference** | Labels/Names (e.g., 'Name', 'Age') | Integer Positions (e.g., 0, 1, 2) |
| **Use Case** | When you know the specific name of the column or row index label | When you want to select data based on its physical location in the table |

![Result of using df.iloc0, 0 to get the first element](hover-notes-images/screenshot-01M8R98DAAXR95JWJT00Y7FWN7.jpg)
[00:18:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:19:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Accessing Elements with `.iloc`

- **[Integer-based Selection]** The `.iloc` method is used to access specific elements by their integer position (row and column index).
    - **[Row and Column Access]** You can specify both the row and column index to retrieve a specific value.
        - **[Example]** Accessing the element at row 0, column 1:

```python

# Accessing element at row 0, column 1
df.iloc[0, 1]
```

![Accessing element at row 0, column 1 with .iloc](hover-notes-images/screenshot-01M8R99CHN63HGZ256C7BWWQ25.jpg)
[00:19:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Handling Missing Indices]**
    - Attempting to access an index that does not exist in the DataFrame will result in a `KeyError`.

```python

# This results in a KeyError if index 0 is not found
df.iloc[0]
```

![KeyError when accessing a non-existent index](hover-notes-images/screenshot-01M8R99CHN58M3RCV5Q0C1E8BX.jpg)
[00:19:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Comparison:&#32;`.iloc`&#32;vs&#32;`.loc`&#32;for Column Access]**
    - While `.iloc` focuses on integer positions for both rows and columns, `.loc` is primarily used for label-based indexing.
    - **[Row-only vs. Row-and-Column]**
        - When using `.iloc`, specifying a single index (e.g., `df.iloc[0]`) retrieves the entire row at that position.
        - To target a specific column within that row, a second index is required (e.g., `df.iloc[0, 2]`).

```python

# Accessing row 0, column 2 using integer position
df.iloc[0, 2]
```

![Retrieving value at row 0, column 2 using .iloc](hover-notes-images/screenshot-01M8R99CHNPD6ZXR5MKGR3E44R.jpg)
[00:19:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Summary of Indexing Logic]**

| Method | Access Type | Primary Use Case |
| --- | --- | --- |
| `.iloc` | Integer-based | When you want to select data based on its physical/numerical position (0, 1, 2...) |
| `.loc` | Label-based | When you want to select data using the actual names/labels (e.g., 'Name', 'City') |

[00:20:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Accessing Specific Elements in DataFrames

- **[Column Selection]** You can retrieve an entire column by passing its label as a string to the DataFrame indexer.
    - **[Example]** Selecting the 'Name' column:

```python

# Returns a Pandas Series containing all names
df['Name']
```

- **[Row Selection via Index]** You can access a specific row by its integer position using `.iloc`.
    - **[Example]** Accessing the first row (index 0):

```python

# Returns the first row as a Series
df.iloc[0]
```

![Retrieving the first row using .iloc0](hover-notes-images/screenshot-01M8R9A9C3K9X2R5TYD4FQK77J.jpg)
[00:21:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[High-Performance Scalar Access with&#32;`.at`]**
    - **[Purpose]** The `.at` accessor is used when you want to access a single, specific value at a particular row/column intersection.
    - **[Usage]** It is optimized for speed when you only need one scalar value rather than a whole slice or row.
    - **[Example]** Accessing the 'Age' value for the row at index 1:

```python

# Accessing a specific cell using label-based scalar access
df.at[1, 'Age']
```

![Using .at to access a specific cell value](hover-notes-images/screenshot-01M8R9A9C381DQGVVMWDNVGNWY.jpg)
[00:20:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

| Method | Scope | Return Type |
| --- | --- | --- |
| `df['Column']` | Entire Column | Pandas Series |
| `df.iloc[i]` | Entire Row | Pandas Series |
| `df.at[i, 'Col']` | Single Cell | Scalar (e.g., int, str) |

[00:21:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### High-Performance Scalar Access with `.at` and `.iat`

- **[Label-based Access with&#32;`.at`]** Use `.at` to quickly retrieve a single value using its row label and column name.
    - **[Example]** Accessing the age at index 1:

```python

# Returns 30
df.at[1, 'Age']
```

    - **[Example]** Accessing the name at index 2:

```python

# Returns 'Jack'
df.at[2, 'Name']
```

![Using .at to access 'Jack' by label](hover-notes-images/screenshot-01M8R9B6BCVAHYW22PW4SAP96A.jpg)
[00:21:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Integer-based Access with&#32;`.iat`]** The `.iat` accessor is the integer-based counterpart to `.at`, used when you want to access a specific cell using its numerical position (row index, column index).
    - **[Usage]** Requires two integers: the row position and the column position.
    - **[Example]** Accessing the value at row 2, column 2:

```python

# Attempting to access via integer position
df.iat[2, 2]
```

- **[Common Error:&#32;`KeyError`]** Using `.iat` with incorrect indices or attempting to pass labels where integers are expected can result in a `KeyError`.

```python

# Resulting error when indexing fails
KeyError: (2, 2)
```

![KeyError resulting from incorrect .iat indexing](hover-notes-images/screenshot-01M8R9B6BCZNX395105XVFA09F.jpg)
[00:22:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:22:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Integer-based Scalar Access with `.iat`

- **[Usage]** The `.iat` accessor allows for retrieving a single scalar value using integer-based indexing for both the row and the column.
- **[Example]** Accessing the value at the second row and second column (index 2, 2):

```python

# Accessing a specific cell using integer-based scalar access
df.iat[2, 2]
```

![DataFrame showing integer-based access context](hover-notes-images/screenshot-01M8R9C2W5PTDTJY8ERM6NX77Z.jpg)
[00:22:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Result]** In the provided example, accessing index `[2, 2]` returns `'Florida'`.

---

### Data Manipulation with DataFrames

- **[Concept]** Data manipulation involves changing, adding, or transforming data within a DataFrame to prepare it for analysis.
- **[Next Steps]** A common task is adding a new column to an existing dataset.

```python

## Data Manipulation with DataFrame
```

![Heading for Data Manipulation with DataFrame](hover-notes-images/screenshot-01M8R9C2W5FFH6WP1B3XF0A8GY.jpg)
[00:23:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:23:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Adding a New Column

- A new column can be added by assigning a list of values to a new column name using the bracket notation
    - The length of the list must match the number of rows in the existing DataFrame

```python

# Adding a new column named 'Salary'
df['Salary'] = [50000, 60000, 70000]
df
```

![Adding a 'Salary' column to the DataFrame](hover-notes-images/screenshot-01M8R9D16XAXBVMDDHQE9CTB2G.jpg)
[00:23:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Removing a Column

- The `.drop()` method can be used to remove specific columns from a DataFrame

```python

# Removing the 'Salary' column
df.drop('Salary')
```

[00:24:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Using the `axis` Parameter in `.drop()`

- Attempting to drop a column using `df.drop('Salary')` without specifying an axis will result in a `KeyError`
    - This happens because the default value for `axis` is `0`
    - `axis=0` instructs Pandas to search for the label in the **row index** rather than the column index
- To remove a column, you must explicitly set `axis=1` to tell Pandas to look in the column index

```python

# This will fail because it looks for a row named 'Salary'
df.drop('Salary')

# This correctly removes the 'Salary' column
df.drop('Salary', axis=1)
```

![KeyError when dropping a column without specifying axis](hover-notes-images/screenshot-01M8R9DW12CMGF2Z0W4MAR6S4D.jpg)
[00:24:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **Axis Summary**:
    - `axis=0`: Operates on rows (default)
    - `axis=1`: Operates on columns

[00:25:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Making Changes Permanent with `inplace=True`

- By default, operations like `.drop()` are temporary
    - They return a new DataFrame with the changes applied but do not modify the original variable
- To modify the existing DataFrame permanently, use the `inplace=True` parameter

```python

# This removes the 'Salary' column permanently from df
df.drop('Salary', axis=1, inplace=True)
df
```

![Permanent column removal using inplace=True](hover-notes-images/screenshot-01M8R9ERKYRMTGYJHJWYD0KA7K.jpg)
[00:25:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Performing Arithmetic on Columns

- You can perform arithmetic operations on an entire column at once
    - This applies the operation to every element in that column (vectorized operation)

```python

# Increasing every value in the 'Age' column by 1
df['Age'] = df['Age'] + 1
```

![Incrementing all values in the Age column](hover-notes-images/screenshot-01M8R9ERKZTGMPPJ79AQC06TDW.jpg)
[00:26:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:26:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Updating Column Values Permanently

- To apply an arithmetic operation and have it reflected in the DataFrame, the result must be assigned back to the column
    - Simply calculating `df['Age'] + 1` does not change the original DataFrame; you must use `df['Age'] = df['Age'] + 1`

```python

# Add age to the column
df['Age'] = df['Age'] + 1
df
```

![Updating the Age column in a DataFrame](hover-notes-images/screenshot-01M8R9FRQ5D75N9HCGVRQ4MJX0.jpg)
[00:26:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Dropping Rows by Index

- The `.drop()` method can be used to remove rows by specifying their index label
- Like column removal, dropping rows is a temporary operation unless `inplace=True` is used

```python

# This is a temporary operation; df remains unchanged
df.drop(0)

# This removes the row at index 0 permanently
df.drop(0, inplace=True)
df
```

![Permanently dropping a row using index and inplace=True](hover-notes-images/screenshot-01M8R9FRQ5RETWGV0CTW2RG1Y6.jpg)
[00:27:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:27:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Essential DataFrame Attributes and Methods

To understand the structure and contents of a loaded DataFrame, several built-in attributes and methods can be used for quick inspection.

#### Viewing Data Samples

- Use `.head(n)` to view the first $n$ rows of the DataFrame
    - This is useful for getting a quick sense of the data format and column contents

```python

# View the first five rows
df.head(5)
```

![Using df.head(5) to view the first five rows](hover-notes-images/screenshot-01M8R9GQXSJPVANS2VZHKBMCG1.jpg)
[00:27:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

#### Inspecting Data Types

- Use `.dtypes` to check the data type of each column
    - This helps identify if columns are stored as integers, floats, or objects (strings)

```python

# Display the data types of each column
df.dtypes
```

#### Generating Statistical Summaries

- Use `.describe()` to produce a statistical summary of the numeric columns in the DataFrame
    - This provides key metrics such as count, mean, standard deviation, minimum, maximum, and quartiles

```python

# Get a statistical summary of the DataFrame
df.describe()
```

![Statistical summary generated by df.describe()](hover-notes-images/screenshot-01M8R9GQXVDQPTX2ZEH4ZFPFW6.jpg)
[00:28:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

| Statistic | Description |
| --- | --- |
| **count** | Number of non-null observations |
| **mean** | Arithmetic average |
| **std** | Standard deviation (measure of data dispersion) |
| **min** | Minimum value |
| **25%** | 25th percentile (first quartile) |
| **50%** | 50th percentile (median) |
| **75%** | 75th percentile (third quartile) |
| **max** | Maximum value |

[00:28:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Interpreting Statistical Summaries

The `df.describe()` method provides a comprehensive statistical breakdown of all numeric columns in a DataFrame. While some metrics might be mathematically valid but contextually irrelevant (e.g., the mean of a `Transaction ID`), others are vital for understanding the dataset's characteristics.

![Output of df.describe() showing statistical metrics](hover-notes-images/screenshot-01M8R9HKK0TS8K9P97JE608G3Z.jpg)
[00:28:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

#### Key Metrics in the Summary

- **count**: The number of non-null entries in the column
- **mean**: The arithmetic average of the values
- **std**: The standard deviation, representing the dispersion or spread of the data
- **min**: The smallest value in the column
- **25%**: The first quartile (25th percentile)
- **50%**: The median (50th percentile)
- **75%**: The third quartile (75th percentile)
- **max**: The largest value in the column

#### Practical Application

- In a sales dataset, metrics like the mean and standard deviation for `Unit Price` or `Total Revenue` are more meaningful for analysis than the mean of an ID column.
- These summaries help identify the range of values and potential outliers before performing more complex data manipulation.

[00:29:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Introduction to Pandas

Pandas is a powerful Python library widely used for data analysis and data cleaning. It provides two primary data structures:

- **Series**
    - A one-dimensional, array-like object
- **DataFrame**
    - A two-dimensional, size-mutable, and potentially heterogeneous tabular data structure with labeled axes (rows and columns)

```python
import pandas as pd
```

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Data Manipulation and Analysis with Pandas

- Pandas is a critical library for various data science tasks
    - Exploratory Data Analysis (EDA)
    - Feature engineering
    - Handling missing values

### Loading Datasets

To begin analysis, data is typically loaded from a CSV file using the `read_csv` function.

```python
import pandas as pd

df = pd.read_csv('data.csv')
```

![Loading a CSV file into a DataFrame](hover-notes-images/screenshot-01M8R9JN5NWC4MS8H9HX5MT55E.jpg)
[00:00:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Inspecting DataFrames

To get a sense of the data contained within a DataFrame, you can inspect its rows using the following methods:

- **`df.head(n)`**
    - Fetches the first `n` rows of the DataFrame
    - Defaults to 5 rows if no argument is provided
- **`df.tail(n)`**
    - Fetches the last `n` rows of the DataFrame
    - Useful for checking the end of a dataset or seeing the most recent entries

#### Statistical Overview

- **`df.describe()`**
    - Generates a statistical summary of the numeric columns in the DataFrame
    - Provides insights into the distribution, central tendency, and spread of the data

![Statistical summary output from df.describe()](hover-notes-images/screenshot-01M8R9KP41GKFJ1VXAW4DH7GVQ.jpg)
[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Analyzing Column Data Types

- **`df.describe()`&#32;behavior**
    - Only performs statistical analysis on numeric columns
    - Non-numeric columns (like `Date`, `Category`, `Product`, or `Region`) are ignored in the summary output
    - For example, in the current dataset, only `Value` and `Sales` are analyzed
- **`df.dtypes`**
    - Used to inspect the specific data type of every column in the DataFrame
    - This is essential for identifying if columns need conversion (e.g., converting an `object` type to a `datetime` type)

```python
df.dtypes
```

![Output of df.dtypes showing column data types](hover-notes-images/screenshot-01M8R9MFBY0Z59YHYT5J5RER3P.jpg)
[00:02:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

| Column | Data Type |
| --- | --- |
| Date | object |
| Category | object |
| Value | float64 |
| Product | object |
| Sales | float64 |
| Region | object |

> **Note**: In Pandas, the `object` type often represents strings.

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Handling Missing Values

When working with datasets, it is common to encounter missing values. Pandas provides built-in methods to detect these.

#### Detecting Null Values

- **`df.isnull()`**
    - Returns a DataFrame of the same shape as the original, containing boolean values
    - `True`: Indicates a missing value is present at that position
    - `False`: Indicates a valid value exists

![Boolean mask from df.isnull() showing missing values](hover-notes-images/screenshot-01M8R9NGYVW7CEYC4V9NXV0WXZ.jpg)
[00:03:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Identifying Missing Values with `.any()`

While `df.isnull()` provides a boolean mask for the entire DataFrame, you can use the `.any()` method to aggregate these results and find if any missing values exist in specific dimensions.

#### Checking Columns (Default Behavior)

By default, `.any()` operates on `axis=0`, checking each column to see if it contains any `True` (missing) values.

```python
df.isnull().any()
```

![Output of df.isnull().any() showing column-wise missing values](hover-notes-images/screenshot-01M8R9PD6XPVVWMEGNBR20B4SF.jpg)
[00:04:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

| Column | Result |
| --- | --- |
| Date | False |
| Category | False |
| Value | True |
| Product | True |
| Sales | False |
| Region | False |

- **`True`** indicates the column contains at least one missing value (e.g., `Value` and `Product`).
- **`False`** indicates the column is complete.

#### Checking Rows

To check for missing values with respect to each row, use `axis=1`.

```python
df.isnull().any(axis=1)
```

- **`axis=1`**: Evaluates the condition across the columns for every individual row.
- This is useful for identifying specific records that are incomplete.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Counting Missing Values

To find out exactly how many missing values exist in each column, you can chain the `.sum()` method to the `.isnull()` mask.

```python
df.isnull().sum()
```

![Summing missing values per column](hover-notes-images/screenshot-01M8R9QB0PQ1NBYZ5SJMVT5A1B.jpg)
[00:05:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

| Column | Count |
| --- | --- |
| Date | 0 |
| Category | 0 |
| Value | 3 |
| Product | 4 |
| Sales | 0 |
| Region | 0 |

- Because `.isnull()` returns `True` (which evaluates to `1`) for missing entries and `False` (which evaluates to `0`) for valid ones, `.sum()` effectively counts the total number of missing values per column.

### Filling Missing Values

Once missing values are identified, they often need to be replaced with a placeholder or a specific value to prevent errors during analysis. This process is known as filling or imputation.

#### Using `.fillna()`

The `.fillna()` method allows you to replace all `NaN` (Not a Number) entries in a DataFrame with a value of your choice.

```python
df.fillna(0)
```

![Filling missing values with zero](hover-notes-images/screenshot-01M8R9QB0PGZ1HV5A9JWMAZCYD.jpg)
[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[How it works]** By passing `0` as an argument, every instance of a missing value in the DataFrame is replaced with `0`.
- This ensures that columns like `Value` and `Product`, which previously contained missing data, now have complete numeric or placeholder entries.

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Advanced Imputation Strategies

#### Imputing with the Mean

While filling missing values with `0` is a simple approach, it may not be appropriate for all datasets. For numerical columns, replacing missing values with the **mean** of that specific column can be a more effective way to handle data without significantly altering the distribution.

- **[Why use the mean?]** It helps maintain the central tendency of the column's data.
- **[Best Practice]** When performing replacements, create a copy of the DataFrame to avoid unintended side effects on your original dataset.

```python

# Example concept for filling missing values with the mean
df_filled['Sales_fill'] = df['Sales'].fillna(df['Sales'].mean())
```

![Starting to implement filling missing values with the mean](hover-notes-images/screenshot-01M8R9R6Q1H4K25YBKHFP20H62.jpg)
[00:07:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Implementing Mean Imputation

To apply the strategy of filling missing values with the mean, you can use the `.fillna()` method combined with the `.mean()` method of a specific column.

```python
df['Sales_fillNA'] = df['Sales'].fillna(df['Sales'].mean())
```

![Implementation of mean imputation in a DataFrame](hover-notes-images/screenshot-01M8R9S46E943VKRQ9Y3MEK9FH.jpg)
[00:07:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[How it works]**
    - `df['Sales'].mean()` calculates the average value of the `Sales` column.
    - `.fillna(...)` takes that calculated mean and applies it specifically to every `NaN` entry found in the `Sales` column.
    - The result is assigned to a new column named `Sales_fillNA` to preserve the original data.
- **[Understanding NaN]**
    - `NaN` stands for "Not a Number," which is how Pandas represents missing or null values in a dataset.

![DataFrame showing replaced NaN values with the mean](hover-notes-images/screenshot-01M8R9S46FWPW7ATK34GT8N202.jpg)
[00:07:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

| Date | Category | Value | Product | Sales | Region | Sales\_fillNA |
| --- | --- | --- | --- | --- | --- | --- |
| 2023-01-01 | A | 28.0 | Product1 | 754.0 | East | 754.000000 |
| 2023-01-02 | B | 39.0 | Product3 | 110.0 | North | 110.000000 |
| 2023-01-03 | C | 32.0 | Product2 | 398.0 | East | 398.000000 |
| 2023-01-04 | B | 8.0 | Product1 | 522.0 | East | 522.000000 |
| 2023-01-05 | B | 26.0 | Product3 | 869.0 | North | 869.000000 |
| 2023-01-06 | A | 54.0 | Product1 | 936.0 | West | 936.000000 |
| 2023-01-07 | C | 89.0 | Product1 | 488.0 | West | 488.000000 |
| 2023-01-08 | A | 37.0 | Product2 | 772.0 | West | 772.000000 |
| 2023-01-09 | A | 22.0 | Product2 | 834.0 | West | 834.000000 |

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Transitioning to Exploratory Data Analysis (EDA)

- EDA involves more complex operations than simple imputation
    - Includes working with time-series data
    - Often requires combining Pandas and NumPy with visualization libraries
- **[Goal]** To perform a comprehensive analysis of the dataset's patterns and characteristics

### Data Type Inspection and Conversion

- Before analysis, it is crucial to check the data types of each column using `df.dtypes`
- **[Problem]** Many columns may be loaded as `object` types (which typically represent strings) even when they should be numerical or temporal
    - For example, a 'Category' or 'Product' column might be an `object`
    - A 'Date' column might also be loaded as an `object` instead of a `datetime64` type
- **[Action]** These columns must be converted to their appropriate types (e.g., numerical or datetime) to perform mathematical operations or time-based analysis

| Column | Dtype |
| --- | --- |
| Date | object |
| Category | object |
| Value | float64 |
| Product | object |
| Sales | float64 |
| Region | object |
| Sales\_fillNA | float64 |
| dtype | object |

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Renaming Columns in a DataFrame

- Use the `df.rename()` function to change specific column names
- **[How to use it]** Pass a dictionary to the `columns` parameter where the key is the old name and the value is the new name

```python

# Renaming 'Date' to 'Sale Date'
df.rename(columns={'Date': 'Sale Date'})
```

![Using df.rename to change column names with a dictionary](hover-notes-images/screenshot-01M8R9TZ83AC6SYYAGSRSPANBT.jpg)
[00:09:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Troubleshooting Column Renaming

- **[Error]** `TypeError: 'set' object is not callable`
    - This occurs when the dictionary syntax is incorrect (e.g., forgetting the colon `:` between keys and values, which causes Python to interpret the braces as a set instead of a dictionary)
- **[Correct Syntax]** Use a dictionary with key-value pairs to map old names to new names

```python

# Correct usage with key-value pairs
df.rename(columns={'Sale Date': 'Sales Date'})
```

![Correctly renaming 'Sale Date' to 'Sales Date' using a dictionary](hover-notes-images/screenshot-01M8R9VT8NVVJTSV5DZBCHH3MG.jpg)
[00:10:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Changing Data Types

- After renaming, it is often necessary to change the data types of columns to ensure they are suitable for analysis
- **[Example]** Converting a column from `float64` or `object` to a different type to facilitate specific mathematical or temporal operations

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Combining Imputation and Type Conversion

- You can chain methods to handle missing values and change data types in one step
- **[Process]** Calculate the mean of a column, use it to fill `NaN` values, and then convert the entire column to a specific type (e.g., `int`)

```python

# Fill missing values with the mean and convert to integer
df['Value_new'] = df['Value'].fillna(df['Value'].mean()).astype(int)
```

![Combining fillna and astype in a single line](hover-notes-images/screenshot-01M8R9WRGZ98XCPBRP6PP8ERJ5.jpg)
[00:12:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[Result]** This ensures that the new column is both complete (no missing values) and has the appropriate data type for mathematical operations or memory efficiency

| Sales Date | Category | Value | Product | Sales | Region | Sales\_fillNA | Value\_new |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2023-01-01 | A | 28.0 | Product1 | 754.0 | East | 754.0 | 28 |
| 2023-01-02 | B | 39.0 | Product3 | 110.0 | North | 110.0 | 39 |
| 2023-01-03 | C | 32.0 | Product2 | 398.0 | East | 398.0 | 32 |
| 2023-01-04 | B | 8.0 | Product1 | 522.0 | East | 522.0 | 8 |
| 2023-01-05 | B | 26.0 | Product3 | 869.0 | North | 869.0 | 26 |

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Applying Functions with `.apply()`

- The `.apply()` method allows you to apply a custom function to every element in a specific column
- **[Example]** Creating a new column where each value is double the original value using a `lambda` function

```python

# Create a new column 'New Value' by doubling the 'Value' column
df['New Value'] = df['Value'].apply(lambda x: x * 2)
```

![Applying a lambda function using .apply() to double values](hover-notes-images/screenshot-01M8R9XQH6YZ05P0MBBRXXKT1Q.jpg)
[00:12:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[Workflow]**
    1. Define the operation (e.g., `x * 2`)
    2. Use `.apply()` on the target column
    3. Assign the result to a new column name to preserve the original data

![DataFrame output showing the new 'New Value' column](hover-notes-images/screenshot-01M8R9XQH7K2Q9HQW47GHAT2ZY.jpg)
[00:13:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Data Aggregating and Grouping

- A core component of full-fledged Exploratory Data Analysis (EDA)
- **[Concept]** The process of aggregating data relative to specific columns to summarize information
- **[Goal]** To perform statistical or descriptive operations on subsets of data (e.g., finding the mean, sum, or count for specific categories)

[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Grouping and Aggregating Data

- **[Concept]** Grouping data allows you to segment a dataset into categories and then perform mathematical operations on each segment independently.
- **[Method]** Using `df.groupby('column_name')` to create groups based on unique values in a specified column.
- **[Aggregation]** Once grouped, you can apply functions like `.mean()`, `.sum()`, or `.count()` to a specific column within those groups.

```python

# Group by 'Product' and calculate the mean of the 'Value' column
grouped_mean = df.groupby('Product')['Value'].mean()
print(grouped_mean)
```

![Grouping by Product and calculating mean of Value](hover-notes-images/screenshot-01M8R9ZGWVKQGVE8G0NZ9BADJ1.jpg)
[00:15:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[Workflow]**
    1. Select the column to group by: `.groupby('Product')`
    2. Select the numerical column to aggregate: `['Value']`
    3. Apply the aggregation function: `.mean()`

[00:15:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Multi-Variable Grouping

- **[Concept]** You can group data by more than one categorical variable at once to create more specific segments.
- **[Method]** Pass a list of column names to the `.groupby()` method.

```python

# Group by both 'Product' and 'Region' and then calculate the mean of 'Value'
df.groupby(['Product', 'Region'])['Value'].sum()
```

![Grouping by multiple columns: Product and Region](hover-notes-images/screenshot-01M8RA0F9XCYG914WSJKH655BV.jpg)
[00:16:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Using Different Aggregation Functions

- **[Concept]** Instead of calculating the average, you can use other mathematical operations to summarize grouped data.
- **[Example]** Using `.sum()` to find the total sales per product and region.

```python

# Group by 'Product' and 'Region' and calculate the sum of 'Value'
group_sum = df.groupby(['Product', 'Region'])['Value'].sum()
print(group_sum)
```

![Summing values grouped by Product and Region](hover-notes-images/screenshot-01M8RA1D9DQZAFKT07WVCSPA8V.jpg)
[00:16:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[Workflow]**
    - Group by multiple columns: `.groupby(['Product', 'Region'])`
    - Select the target column: `['Value']`
    - Apply the summation: `.sum()`
- **[Comparison]**
    - `.sum()` provides the total amount (e.g., total sales per segment)
    - `.mean()` provides the average amount (e.g., average sale per segment)

```python

# Group by 'Product' and 'Region' and calculate the mean of 'Value'
df.groupby(['Product', 'Region'])['Value'].mean()
```

![Calculating mean values grouped by Product and Region](hover-notes-images/screenshot-01M8RA1D9DX471EZ70W426GP2W.jpg)
[00:16:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Aggregating Multiple Functions

- **[Concept]** Instead of applying just one statistical operation, you can perform several different aggregations at the same time on the same grouped data.
- **[Method]** After using `.groupby()`, call the `.agg()` method and pass a list of the desired functions (e.g., `['mean', 'sum', 'count']`).

```python

# Apply multiple aggregation functions to the 'Value' column, grouped by 'Region'
grouped_agg = df.groupby('Region')['Value'].agg(['mean', 'sum', 'count'])
print(grouped_agg)
```

![DataFrame output showing multiple aggregated statistics by Region](hover-notes-images/screenshot-01M8RA29FDKH3PVWS61XNDZ4S8.jpg)
[00:17:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[Example Output Structure]**
    - The resulting DataFrame will have one row per group (e.g., East, North, South, West).
    - Each group will have multiple columns, one for each function provided in the list:
        - `mean`: The average value for that region.
        - `sum`: The total value for that region.
        - `count`: The number of records for that region.

| Region | mean | sum | count |
| --- | --- | --- | --- |
| East | 42.307692 | 550.0 | 13 |
| North | 37.666667 | 339.0 | 9 |
| South | 62.000000 | 496.0 | 8 |
| West | 61.588235 | 1047.0 | 17 |

[00:18:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Merging and Joining DataFrames

- **[Concept]** Pandas provides a set of operations to merge and join different DataFrames together, which is conceptually similar to operations performed in SQL.
- **[Setup]** To demonstrate these operations, sample DataFrames are created with specific keys and values.

```python

# Create sample DataFrames for merging demonstration
df1 = pd.DataFrame({'Key': ['A', 'B', 'C'], 'Value1': [1, 2, 3]})
df2 = pd.DataFrame({'Key': ['A', 'B', 'D'], 'Value2': [4, 5, 6]})

print(df1)
print(df2)
```

![Creating sample DataFrames df1 and df2 for merging](hover-notes-images/screenshot-01M8RA3DRPC4ZFKK0GSDGB6J1D.jpg)
[00:19:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:19:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Merging DataFrames on a Specific Key

- **[Concept]** You can combine two different DataFrames into one by matching values in a specific column, known as a key.
- **[Method]** Use the `pd.merge()` function, specifying the two DataFrames you want to join and the column name to merge on.

```python

# Merge df1 and df2 on the 'Key' column
merged_df = pd.merge(df1, df2, on='Key')
```

![Starting to merge DataFrames on the 'Key' column](hover-notes-images/screenshot-01M8RA45GNZ2D0MX6D2Y1MGQ54.jpg)
[00:19:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[Parameters of&#32;`pd.merge()`]**
    - `left`: The first (left) DataFrame.
    - `right`: The second (right) DataFrame.
    - `how`: The type of merge to perform (e.g., inner, outer, left, right).
    - `on`: The column name(s) to join on.
    - `left_on` / `right_on`: Used if the key columns have different names in each DataFrame.
    - `suffixes`: A tuple of strings to append to overlapping column names.

![Parameters available for the pd.merge function](hover-notes-images/screenshot-01M8RA45GP5RGMS46CY6K13N8B.jpg)
[00:19:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:20:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Performing Specific Joins with `pd.merge()`

- **[Concept]** Beyond basic merging, you can control exactly how the DataFrames are joined by specifying the key column and the join type.
- **[Method]** Use the `on` parameter to define the column to match on, and the `how` parameter to specify the join logic (such as an inner join).

```python

# Merge df1 and df2 on the 'Key' column using an inner join
pd.merge(df1, df2, on='Key', how='inner')
```

![Executing an inner merge on the 'Key' column](hover-notes-images/screenshot-01M8RA51CX17YJP75K3WE9V5W3.jpg)
[00:21:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[Breakdown of the operation]**
    - `df1` and `df2`: The two DataFrames being merged.
    - `on='Key'`: Tells Pandas to look at the 'Key' column in both DataFrames to find matches.
    - `how='inner'`: Ensures that only keys present in *both* DataFrames are included in the resulting DataFrame.

| Key | Value1 | Value2 |
| --- | --- | --- |
| A | 1 | 4 |
| B | 2 | 5 |

[00:21:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Comparing Inner and Outer Joins

- **[Inner Join]** Only retains rows where the join key exists in both the left and right DataFrames.
    - In the example, only keys 'A' and 'B' are kept because they are common to both `df1` and `df2`.

```python

# Performing an inner join
pd.merge(df1, df2, on='Key', how='inner')
```

![Inner join output showing only matching keys A and B](hover-notes-images/screenshot-01M8RA60BQ5EP7G4GXBYSG9MN4.jpg)
[00:21:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

| Key | Value1 | Value2 |
| --- | --- | --- |
| A | 1 | 4 |
| B | 2 | 5 |

- **[Outer Join]** Retains all keys from both DataFrames, regardless of whether they have a match in the other.
    - If a key exists in one DataFrame but not the other, Pandas fills the missing values with `NaN` (Not a Number).

```python

# Performing an outer join
pd.merge(df1, df2, on='Key', how='outer')
```

![Outer join output showing all keys with NaN for missing values](hover-notes-images/screenshot-01M8RA60BQ213BHRA7692RZ230.jpg)
[00:21:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

| Key | Value1 | Value2 |
| --- | --- | --- |
| A | 1.0 | 4.0 |
| B | 2.0 | 5.0 |
| C | 3.0 | NaN |
| D | NaN | 6.0 |

[00:22:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Left Outer Join

- **[Concept]** In a left outer join, the left DataFrame (`df1`) is given priority. All keys from the left DataFrame are retained in the resulting set.
- **[Behavior]** If a key exists in the left DataFrame but not in the right, the resulting columns from the right DataFrame will contain `NaN` for those rows.

```python

# Performing a left outer join
pd.merge(df1, df2, on='Key', how='left')
```

![Executing a left outer join on the 'Key' column](hover-notes-images/screenshot-01M8RA6XVQXZFPWN81G06RNJ85.jpg)
[00:23:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

| Key | Value1 | Value2 |
| --- | --- | --- |
| 0 A | 1 | 4.0 |
| 1 B | 2 | 5.0 |
| 2 C | 3 | NaN |

- **[Comparison of Join Types]**
    - **Outer Join**: Considers every row and key from both DataFrames. If there is no match, it returns `NaN`.
    - **Left Outer Join**: Focuses on the keys available in the left DataFrame, prioritizing them over the right.

[00:23:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Right Outer Join

- **[Concept]** In a right outer join, the right DataFrame (`df2`) is given priority. All keys from the right DataFrame are retained in the resulting set.
- **[Behavior]** If a key exists in the right DataFrame but not in the left, the resulting columns from the left DataFrame will contain `NaN` (Not a Number) for those rows.

```python

# Performing a right outer join
pd.merge(df1, df2, on='Key', how='right')
```

| Key | Value1 | Value2 |
| --- | --- | --- |
| A | 1.0 | 4 |
| B | 2.0 | 5 |
| D | NaN | 6 |

- **[Summary of Join Types]**
    - **Left Outer Join**: Prioritizes keys from the left DataFrame (`df1`).
    - **Right Outer Join**: Prioritizes keys from the right DataFrame (`df2`).
    - **Outer Join**: Retains all keys from both DataFrames.

[00:24:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Practice and Next Steps

- **[Practice Recommendation]** Replicate the data aggregation operations demonstrated in the lesson
    - Specifically, practice using `groupby` on columns like 'Product'
    - Calculate various metrics, such as average sales per product or location
- **[Upcoming Topic]** The next phase of learning will focus on Exploratory Data Analysis (EDA), which will build upon these data manipulation and aggregation skills.

[00:00:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Reading Data from Different Sources

- **[Reading JSON from a String]** To read JSON data that is currently stored as a string rather than a physical file, you can use the `io.StringIO` class.
    - `io.StringIO` wraps a string into a file-like object that Pandas functions can interact with.
    - `pd.read_json()` is then used to parse this object into a DataFrame.

![Reading JSON data from a string using StringIO](hover-notes-images/screenshot-01M8RA9D8CSBGABEVNH3Z9VG9F.jpg)
[00:00:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

```python
import pandas as pd
from io import StringIO

# JSON data stored as a string
Data = {"employee_name": "James", "email": "james@gmail.com", "job_profile": [{"title1": "Team Lead", "title2": "Sr. Developer"}]}

# Convert string to file-like object and read as JSON
pd.read_json(StringIO(Data))
```

- **[Resulting DataFrame]** After executing the command, the JSON structure is converted into a tabular format with columns for `employee_name`, `email`, and `job_profile`.

![DataFrame output from reading JSON string](hover-notes-images/screenshot-01M8RA9D8CP1C9R8ZSTCQ0Z1AH.jpg)
[00:00:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Converting DataFrames to JSON

- **[Using&#32;`to_json()`]** You can convert an existing DataFrame back into a JSON string using the `to_json()` method.
    - This is useful when you need to export your processed data for use in other applications or web services.

```python

# Convert the DataFrame back into a JSON format
df.to_json()
```

![Converting a DataFrame back to JSON format](hover-notes-images/screenshot-01M8RAAD6EM7KX6SHJZRC4283D.jpg)
[00:01:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[The&#32;`orient`&#32;Parameter]** The `to_json()` method includes a critical parameter called `orient` that determines the layout of the JSON string.
    - **[Default Behavior]** If no parameter is provided, the default orientation is based on the index (`orient='index'`).
    - This results in a structure where the top-level keys are the index values (e.g., "0").

| Key | Value |
| --- | --- |
| "0" | {"employee\_name": "James", "email": "james@gmail.com", ...} |

[00:02:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### JSON Orientation Details

- **[Default Index-Based Orientation]** When `to_json()` is called without arguments, it defaults to `orient='index'`.
    - This structure uses the column names as the primary keys, and the values are objects where the keys are the row indices.
    - For example, a row with index `0` will be represented as `"0": { ... }` within the column's value.

![Default index-based JSON output from to_json()](hover-notes-images/screenshot-01M8RABJ87WRG1KH2S4YWSTKN8.jpg)
[00:02:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

```python

# Default behavior results in an index-oriented JSON string
df.to_json()
```

- **[The&#32;`orient`&#32;Parameter Options]** The `orient` parameter allows you to change how the JSON is structured.
    - By inspecting the method's parameters, various options are available to customize the output format.

![Available parameters for the to_json method](hover-notes-images/screenshot-01M8RABJ87WBN5Z1HDME6CRW0B.jpg)
[00:02:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

| Parameter | Description |
| --- | --- |
| `orient` | Determines the layout of the JSON string (e.g., `index`, `records`, `columns`, etc.) |
| `compression` | Specifies the compression format |
| `date_format` | Defines how dates are formatted |
| `indent` | Sets the indentation level for pretty-printing |

[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Reading CSV Data from a URL

- **[Using&#32;`pd.read_csv()`&#32;with a URL]** You can pass a direct web link to the `pd.read_csv()` function to load a dataset into a DataFrame without downloading it manually first.
- **[Handling Files Without Headers]** If the CSV file does not contain a header row (the first row of data), you must specify `header=None`.
    - **[Result of&#32;`header=None`]** Pandas will automatically assign default integer-based indexes for both the columns (0, 1, 2...) and the rows (0, 1, 2...).

![Code for reading a CSV from a URL without a header](hover-notes-images/screenshot-01M8RADCZ4KWE3J43ETG2VYT3S.jpg)
[00:04:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

```python

# Reading a CSV file from a URL with no header
df = pd.read_csv("https://archive.ics.uci.edu/ml/machine-learning-databases/wine/wine.data", header=None)

# Inspecting the first few rows
df.head()
```

![DataFrame output showing default integer column and row indexes](hover-notes-images/screenshot-01M8RADCZ4JG2E72ESB5WFXG9W.jpg)
[00:04:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

|  | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

| 0 | 14.23 | 1.71 | 2.43 | 15.6 | 127 | 2.80 | 3.06 | 0.28 | 2.29 | 5.64 | 1.02 | 3.92 | 1065 |
| 1 | 13.20 | 1.78 | 2.14 | 11.2 | 100 | 2.65 | 2.76 | 0.26 | 1.28 | 4.38 | 1.05 | 3.40 | 1050 |
| 2 | 13.16 | 2.36 | 2.67 | 18.6 | 101 | 2.80 | 3.24 | 0.30 | 2.81 | 5.68 | 1.03 | 3.17 | 1185 |

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Exporting Data to CSV

- **[Converting DataFrames to CSV]** You can save a DataFrame as a CSV file within your current directory using the `to_csv()` method.

```python

# Converting a DataFrame to a CSV file
df.to_csv("wine.csv")
```

![Code for converting a DataFrame to a CSV file](hover-notes-images/screenshot-01M8RAE5SBMXXR2X9E6PS5X2VB.jpg)
[00:05:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Reading Data from HTML

- **[Extracting Tables from Web Pages]** Pandas can read data directly from HTML files or URLs, which is particularly useful for scraping tables from websites.

![An HTML table from the FDIC website](hover-notes-images/screenshot-01M8RAE5SBS3752RVWASNNX0QA.jpg)
[00:05:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Extracting Tables from Web Pages]** Pandas can read data directly from HTML files or URLs, which is particularly useful for scraping tables from websites.

```python
url = "https://www.fdic.gov/bank/individual/failed/banklist.html"
df = pd.read_html(url)
```

- **[Handling Missing Dependencies]** Using `pd.read_html()` may trigger a `ModuleNotFoundError` if the required parsing library is not installed.
    - **[Error Example]** `ImportError: Missing optional dependency 'lxml'. Use pip to install lxml.`
    - **[Resolution]** Install the dependency via the terminal using:

```bash
pip install lxml
```

![ImportError for missing lxml dependency](hover-notes-images/screenshot-01M8RAF2D8YQ9WDYK4DK51J4HS.jpg)
[00:06:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

![Attempting to read HTML with pd.read_html](hover-notes-images/screenshot-01M8RAF2D9MDBAV5W9VTR01J0R.jpg)
[00:06:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

![Installing the lxml library via pip](hover-notes-images/screenshot-01M8RAF2D999Q0HTM3DYYS2J75.jpg)
[00:07:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Additional Web Scraping Dependencies

- **[Resolving Parsing Errors]** Even after installing `lxml`, `pd.read_html()` may still fail if other HTML parsing libraries are missing.
    - **[Error Example]** `ModuleNotFoundError: No module named 'html5lib'`
    - **[Resolution]** Install `html5lib` via the terminal:

```bash
pip install html5lib
```

![Terminal showing installation of html5lib](hover-notes-images/screenshot-01M8RAFXETMWGFT6TAT2R55G4N.jpg)
[00:07:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Further Dependencies]** Some websites may require `beautifulsoup4` for successful parsing.
    - **[Resolution]** Install `beautifulsoup4` via the terminal:

```bash
pip install beautifulsoup4
```

![Terminal showing installation of beautifulsoup4](hover-notes-images/screenshot-01M8RAFXEVD52JE4N0FZ6G7DBW.jpg)
[00:08:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Outcome]** Once all necessary dependencies are installed, `pd.read_html()` can successfully extract tables from a URL, though it may return an empty list if no HTML tables are detected on the page.
    - **[Result Example]** `No tables found`

[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Accessing Tables from `pd.read_html()`

- **[Retrieving Tables from a URL]** Using `pd.read_html()` on a URL returns a list containing all HTML tables found on that page.

```python
url = "https://www.fdic.gov/bank/individual/failed/banklist.html"
df = pd.read_html(url)
```

- **[Accessing Specific Tables]** Because the result is a list, you must specify which table you want to convert into a DataFrame using an index.
    - **[Example]** `df[0]` extracts the first table from the list.

![DataFrame output from first table in FDIC list](hover-notes-images/screenshot-01M8RAGVX3EW9DA6V8E3AGHPV5.jpg)
[00:08:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Versatility]** This method is not limited to government sites; it can be used to scrape tables from various HTML sources, including Wikipedia pages.

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Filtering Tables with `match` in `pd.read_html()`

- **[Targeting Specific Tables]** When a webpage contains multiple tables, `pd.read_html()` returns a list of all of them. To avoid manually checking every table in the list, you can use the `match` parameter to filter for a specific table based on its content.
    - **[How it works]** The `match` parameter accepts a string. Pandas will search the text content of the tables on the page and only return the ones that contain that string.

```python
url = "https://en.wikipedia.org/wiki/Mobile_country_code"

# Use match to find the table containing the word 'country'
df_list = pd.read_html(url, match="country")
```

![Using the match parameter in pd.read_html to target a specific table](hover-notes-images/screenshot-01M8RAHNS6RGSX4DE2FTM0HHG6.jpg)
[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Refining `pd.read_html()` Output

- **[Removing Default Headers]** When scraping HTML, the resulting DataFrame might include the table's header row as the first row of data (index 0).
    - **[Resolution]** Use the `header=0` parameter to instruct Pandas to use the first row of the HTML table as the column names.

```python
url = "https://en.wikipedia.org/wiki/Mobile_country_code"

# Use match to find the table and header=0 to set column names
df_list = pd.read_html(url, match="Country", header=0)
```

![Using header=0 in pd.read_html to set column names](hover-notes-images/screenshot-01M8RAJNJBPS2RRG0R80MBC5W4.jpg)
[00:10:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Result]** This ensures the DataFrame structure is clean, with column names like `Mobile country code`, `Country`, `ISO`, etc., instead of having the header text as a data entry.

### Working with Excel Files

- **[Introduction to Excel Data]** Beyond HTML and CSV, Pandas is frequently used to handle Excel spreadsheets (`.xlsx` files).
- **[File Access]** In a typical workflow, an Excel file (e.g., `sample_data.xlsx`) can be opened directly from the file explorer to begin data analysis.

[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Preparing Excel Data for Analysis

- **[Manual Data Entry]** To create a dataset for practice, a new Excel spreadsheet can be initialized with specific columns and rows.
    - **[Structure]** For example, creating columns for `Name` and `Age` and populating them with sample entries (e.g., Krish: 32, Jack: 34, John: 31).

```text
| Name | Age |
| :--- | :--- |
| Krish| 32  |
| Jack | 34  |
| John | 31  |
```

![Manually creating a dataset in Excel](hover-notes-images/screenshot-01M8RAKG92G4PEGTAHDKCD015C.jpg)
[00:11:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Saving the File]** Once the data is entered, the file must be saved with a recognizable extension (e.g., `.xlsx`) within a specific project directory to ensure it can be easily loaded into a Python environment.
    - **[Example Filename]** `data.xlsx`

![Excel spreadsheet with Name and Age columns](hover-notes-images/screenshot-01M8RAKG92KXEA0ZPSTZ1S21W7.jpg)
[00:11:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:12:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Reading Excel Files

- **[Loading Data]** Pandas can read Excel spreadsheets using the `pd.read_excel()` function.
    - **[Parameters]** The function accepts the filename (e.g., `data.xlsx`) as the first argument.
    - **[Sheet Selection]** A second parameter, `sheet_name`, can be used to specify which sheet to read. If not provided, it defaults to the first sheet.

```python
pd.read_excel('data.xlsx', sheet_name='Sheet1')
```

![Parameters for pd.read_excel function](hover-notes-images/screenshot-01M8RAMGVAD62S399CFV90HFPF.jpg)
[00:12:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Handling Dependencies]** Attempting to read an Excel file may result in a `ModuleNotFoundError` if the necessary engine is not installed.
    - **[Common Error]** A frequent error is the absence of the `openpyxl` library.
    - **[Resolution]** Install the missing dependency via the terminal using `pip install openpyxl`.

```text
ModuleNotFoundError: No module named 'openpyxl'
```

![ModuleNotFoundError for missing openpyxl dependency](hover-notes-images/screenshot-01M8RAMGVA2CVPJ5N0WS2R2H7T.jpg)
[00:12:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Successful Execution]** Once the dependency is installed, the file can be loaded into a DataFrame, displaying the expected columns and rows.

```python

# After installing openpyxl
pd.read_excel('data.xlsx')
```

![DataFrame output after reading Excel file](hover-notes-images/screenshot-01M8RAMGVAA1PZA268RJPHGEP8.jpg)
[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:13:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Python Pickle Files

- **[Definition]** A pickle file is used for the process of converting a Python object into a byte stream.
    - **[Purpose]** This allows for:
            - Storing objects in a file or database
            - Maintaining state across different sessions
            - Transporting data over a network

![Google search result defining pickle in Python](hover-notes-images/screenshot-01M8RANEX51GWB7Z7K8GN75K8P.jpg)
[00:13:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Serialization Process]** Converting a DataFrame into a pickle format allows for quick saving and loading of complex data structures.

```python

# Converting a DataFrame to a pickle file
df_excel.to_pickle('df_excel.pkl')
```

![Code demonstrating DataFrame conversion to pickle](hover-notes-images/screenshot-01M8RANEX5FHHSXXYC9BPX0374.jpg)
[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Characteristics]** Because the data is serialized into a byte stream, the resulting file is not human-readable (it cannot be opened and viewed like a standard text or Excel file).

[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Reading Pickle Files

- **[Usage]** A previously saved pickle file can be loaded back into a DataFrame using `pd.read_pickle()`.

```python

# Reading a pickle file
pd.read_pickle('df_excel.pkl')
```

![Parameters and usage of pd.read_pickle](hover-notes-images/screenshot-01M8RAPKWCY597MP81RYEFC4SY.jpg)
[00:14:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Machine Learning Application]** Pickle files are particularly useful in machine learning projects for saving trained models to disk so they can be reused later without retraining.

### Exploring Other Pandas Reading Methods

- Pandas provides a wide array of specialized functions to read data from various sources. Examples include:
    - `pd.read_csv()`
    - `pd.read_sql()`
    - `pd.read_sql_query()`
    - `pd.read_xml()`
    - `pd.read_html()`
    - `pd.read_json()`

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

## Python Logging

![Introduction to Python Logging](hover-notes-images/screenshot-01M8RAQ72ZSZFDY7H7622WV7JR.jpg)
[00:00:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **[Definition]** Logging is a crucial aspect of any application, providing a way to track events, errors, and operational information.
- **[Purpose]** It is necessary for end-to-end projects to log everything happening during execution, such as:
    - Warnings
    - Errors
- **[Benefit]** Logging allows developers to understand and debug applications by reviewing the recorded errors when they occur.

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Configuring Python Logging

- Python provides a built-in `logging` module that offers a flexible framework for emitting log messages.
- **[Configuration]** To set up the initial logging behavior, use the `basicConfig` function.
- **[Logging Levels]** Different levels of severity can be assigned to logs to control the granularity of information captured:
    - `DEBUG`: Used for detailed information, typically of interest only when diagnosing problems (useful during development).
    - `ERROR`: Used to indicate that a more serious problem has occurred.

```python
import logging

# Configure the basic logging settings
logging.basicConfig(level=logging.DEBUG)
```

![Code for configuring logging level to DEBUG](hover-notes-images/screenshot-01M8RARB3H9KQDGJVM02XTWTZ9.jpg)
[00:01:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Emitting Log Messages

- Once the basic configuration is set, you can emit messages at different severity levels using specific functions within the `logging` module.
- **[Common Logging Methods]**
    - `logging.debug()`: Used for detailed diagnostic information.
    - `logging.info()`: Used for general confirmation that things are working as expected.
    - `logging.warning()`: Used to indicate that something unexpected happened, or a problem might occur in the near future (e.g., 'disk space low').
    - `logging.error()`: Used to indicate that a more serious problem has occurred, and the software may not be able to perform some functions.

![Code demonstrating different logging levels](hover-notes-images/screenshot-01M8RAS93E41QHZFQPKH2KYTTF.jpg)
[00:02:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```python
import logging

# Configure the basic logging settings
logging.basicConfig(level=logging.DEBUG)

# Log messages
logging.debug("This is a debug message")
logging.info("This is an info message")
logging.warning("This is a warning message")
logging.error("This is an error message")
```

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Additional Logging Levels

- **[New Level]** `CRITICAL` is a higher severity level than `ERROR`, used for extremely serious issues that may cause the program to stop functioning.

```python
import logging

# Configure the basic logging settings
logging.basicConfig(level=logging.DEBUG)

# Log messages with different severity levels
logging.debug("This is a debug message")
logging.info("This is an info message")
logging.warning("This is a warning message")
logging.error("This is an error message")
logging.critical("This is a critical message")
```

![Code demonstrating all logging severity levels](hover-notes-images/screenshot-01M8RAT5TWXWHDFXB0852X363K.jpg)
[00:03:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **[Default Log Structure]** When logs are emitted, the default output includes several key pieces of metadata:
    - Date and Time
    - Logger name (e.g., `root`)
    - Severity level (e.g., `DEBUG`, `INFO`, `CRITICAL`)
    - The actual log message

![Default log output structure in terminal](hover-notes-images/screenshot-01M8RAT5TWEZFCFMG0ZEE60ZJZ.jpg)
[00:03:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```text
2024-06-19 12:14:39 - root - DEBUG - This is a debug message
2024-06-19 12:14:39 - root - INFO - This is an info message
2024-06-19 12:14:39 - root - WARNING - This is a warning message
2024-06-19 12:14:39 - root - ERROR - This is an error message
2024-06-19 12:14:39 - root - CRITICAL - This is a critical message
```

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Python Logging Severity Overview

Python's logging module utilizes several levels to categorize the severity of events:

![Summary of Python logging levels](hover-notes-images/screenshot-01M8RAVGQJGB228H033XKAB4JE.jpg)
[00:04:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **DEBUG**: Detailed information, typically only of interest when diagnosing problems.
- **INFO**: Confirmation that things are working as expected.
- **WARNING**: An indication that something unexpected happened or indicative of a potential problem in the near future (e.g., 'disk space low'). The software remains operational.
- **ERROR**: A serious problem where the software is unable to perform certain functions.
- **CRITICAL**: A very serious error, indicating that the program itself may be unable to continue running.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Configuring Logging Behavior

- **[Customizing Output]** The default log display can be modified to control how information is presented.
- **`logging.basicConfig()`** is used to define the initial configuration for the logging system.
    - **`level`**: Specifies the minimum severity level to be captured (e.g., `logging.DEBUG`).
    - **`format`**: Defines the structure of the log message, such as including specific date and time patterns.

```python
import logging

# Configuring the logging system
logging.basicConfig(level=logging.DEBUG, format='...')
```

#### `basicConfig` Parameters

- The function accepts several keyword arguments to define the logger's behavior:
    - `filename`: The file to which log messages are sent.
    - `filemode`: The mode in which the file is opened (e.g., 'a' for append).
    - `format`: A string defining the structure of the log message.
    - `datefmt`: The format used for the date and time in the log.
    - `level`: The threshold for the logging level.
    - `stream`: The stream to which log messages are sent (e.g., `sys.stdout`).
    - `handlers`: A list of handler objects to be used.
    - `force`: A boolean that, if set to `True`, allows reconfiguring the root logger even if it already has handlers.

> `logging.basicConfig` is a convenience method intended for use by simple scripts to perform a one-shot configuration of the logging package.

[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Customizing Log Message Formats

- **[Formatting Logs]** The structure of a log message can be customized to include specific metadata, making logs more informative.
- **`format`&#32;parameter**: Uses placeholders (format specifiers) to define what information is included in each log entry.

```python

# Example of a custom log format
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s-%(name)s-%(levelname)s-%(message)s'
)
```

![Custom log format using placeholders](hover-notes-images/screenshot-01M8RAWVHVAX73X2382E8PJQSA.jpg)
[00:06:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

#### Common Format Placeholders

- `%(asctime)s`: The human-readable time when the log entry was created.
- `%(name)s`: The name of the logger used to log the call.
- `%(levelname)s`: The text logging level for the message (e.g., DEBUG, INFO).
- `%(message)s`: The actual log message provided by the user.

#### Date Formatting with `datefmt`

- **`datefmt`&#32;parameter**: Allows for granular control over how the `%(asctime)s` timestamp is displayed.
- It uses standard `strftime` directives.
    - `%%Y`: Represents the year in four-digit format.
    - `%%m`: Represents the month.
    - `%%d`: Represents the day.

[00:07:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Fixing Logging Level Errors

- **[Common Error]** Attempting to use lowercase method names as arguments for `level` in `basicConfig` results in an `AttributeError`.
    - Error: `AttributeError: module 'logging' has no attribute 'debug'`
    - **[Solution]** Use the uppercase constant `logging.DEBUG` instead of `logging.debug`.

```python

# Incorrect
logging.basicConfig(level=logging.debug)

# Correct
logging.basicConfig(level=logging.DEBUG)
```

### Applying Configuration

- When `basicConfig` is executed with a defined `level`, `format`, and `datefmt`, the subsequent log calls will follow that specific structure.
- **Example Configuration**:
    - `level`: Sets the threshold (e.g., `logging.DEBUG`).
    - `format`: Defines the message structure using placeholders like `%(asctime)s`, `%(name)s`, `%(levelname)s`, and `%(message)s`.
    - `datefmt`: Defines the timestamp appearance (e.g., `'%Y-%m-%d %H:%M:%S'`).

![Code demonstrating full logging configuration and message emission](hover-notes-images/screenshot-01M8RAXSNTSKKCZP8PC7914T2Q.jpg)
[00:08:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Logging to a File

- To save log details in a separate file rather than just the terminal, use the `filename` parameter in `logging.basicConfig()`.
- **`filemode`&#32;parameter**: Determines how the file is opened.
    - Using `'w'` (write mode) will overwrite the file each time the program runs.

```python

# Redirecting logs to a file
logging.basicConfig(
    filename='app.log',
    filemode='w',
    level=logging.DEBUG,
    format='%(asctime)s-%(name)s-%(levelname)s-%(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)
```

![Logging configuration with filename and filemode](hover-notes-images/screenshot-01M8RAYPBHDFA7R10BFV2XBQKQ.jpg)
[00:08:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

#### Configuration Persistence

- `logging.basicConfig()` only works the first time it is called in a session.
- If you attempt to re-configure logging with a new `basicConfig` call, the changes will be ignored because the root logger already has handlers attached.
- **[Workaround]** To apply a new configuration during development, you must restart the Python kernel.

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Verifying File-Based Logging

- When `filename='app.log'` is specified, the logging system creates the file if it does not exist.
- All log messages emitted through various severity levels are appended to this file.

![Code configuring logging to write to app.log](hover-notes-images/screenshot-01M8RAZKTBGFX7NM8WHPYWZJ90.jpg)
[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```python
import logging

logging.basicConfig(
    filename='app.log',
    filemode='w',
    level=logging.DEBUG,
    format='%(asctime)s-%(name)s-%(levelname)s-%(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)

# log messages with different severity levels
logging.debug("This is a debug message")
logging.info("This is an info message")
logging.warning("This is a warning message")
logging.error("This is an error message")
logging.critical("This is a critical message")
```

- **[Observation]** After execution, the `app.log` file appears in the file explorer and contains the formatted log entries.
- **[Behavior]** Subsequent calls to `logging.debug()`, `logging.info()`, etc., will continue to write into the same `app.log` file as the program runs.

[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Managing Logging Configurations

- **[Critical]** Once `logging.basicConfig()` is called, subsequent calls will be ignored in the same session.
    - To apply a new configuration, you must **restart the Python kernel**.

#### Modularizing Logging

- Instead of configuring logging within every script, it is better practice to create a dedicated module for it.
- This can be done by creating a `logs` directory and a `logger.py` file to centralize the configuration.

```text
logs/
└── logger.py
```

![Project explorer showing logs directory and logger.py file](hover-notes-images/screenshot-01M8RB0HJ5PCP1A4SDDZMVDYM0.jpg)
[00:10:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

[00:11:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Reusing Logging Configurations via Modules

- To avoid re-configuring logging in every new file, you can import the configured logger from a central module.
- **[Implementation]** Create a utility file (e.g., `logger.py`) that contains the `logging.basicConfig()` setup, then import it into your main application scripts.

![Importing custom logger in a new script](hover-notes-images/screenshot-01M8RB1ED3SJ0DS0EY8XNKP1ZN.jpg)
[00:11:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```python

# test.py
from logger import logging

def add(a, b):
    logging.debug(f"The addition result is {a + b}")
    return a + b
```

- By using `from logger import logging`, the `test.py` script inherits the file-based logging and formatting rules defined in `logger.py`.
- **[Benefit]** This ensures that all logs from different parts of the project are directed to the same file (e.g., `app.log`) and follow a uniform structure.

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Verifying Modular Logging Execution

- **[Implementation]** To test the centralized logging, call the function within the script and add an additional log message to track the execution flow.

```python

# test.py
from logger import logging

def add(a, b):
    logging.debug(f"The addition operation is taking place")
    logging.debug("The addition function is called")
    return a + b

add(10, 50)
```

![Executing test.py to verify logging](hover-notes-images/screenshot-01M8RB2C5WZF01XA61R9RH0KYP.jpg)
[00:12:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **[Execution]** When running the script via the terminal, ensure you are in the correct directory where the script and the `logs` folder reside.

```bash
cd logs
python test.py
```

- **[Observation]** After running the command, the terminal shows the script executing, and the `app.log` file will be updated with the debug messages, confirming the module is working as intended.

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **[Execution]** To run a specific script, navigate to the directory containing the file using the `cd` command in the terminal.

```bash
cd logs
python test.py
```

- **[Observation]** Even if the terminal does not display immediate output from the function calls, the logging configuration directs the messages to the log file.
- **[Verification]** Open the `app.log` file to confirm that the debug messages were recorded correctly.

![Contents of app.log showing debug messages](hover-notes-images/screenshot-01M8RB3E1ADNW35DE2QSWG12F0.jpg)
[00:13:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```text
19 12:29:57 - root - DEBUG - The addition function is called
2 19 12:29:57 - root - DEBUG - The addition operation is taking place
```

- The log entries include a timestamp, the logger name (`root`), the severity level (`DEBUG`), and the actual message, confirming the modular setup is functioning as intended.

[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Summary of Python Logging

- **[Key Takeaway]** Always ensure `logging.basicConfig()` is called to define how logs are handled (file destination, format, etc.).
- Once configured in a central module, the logging setup can be reused anywhere in the project by importing the configured `logging` object.
- **[Severity Levels]** You can use various levels to categorize the importance of messages:
    - `DEBUG`: Detailed information, typically of interest only when diagnosing problems.
    - `INFO`: Confirmation that things are working as expected.
    - `WARNING`: An indication that something unexpected happened, or indicative of some problem in the near future (e.g. ‘disk space low’). The software is still working as expected.
    - `ERROR`: Due to a more serious problem, the software has not been able to perform some function.
    - `CRITICAL`: A very serious error, indicating that the program itself may be unable to continue running.

![Final log file content with debug messages](hover-notes-images/screenshot-01M8RB460QY6E1G134AP2JJVWT.jpg)
[00:14:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

## Logging with Multiple Loggers

![Logging with Multiple Loggers overview](hover-notes-images/screenshot-01M8RB4WYN4Q6SN5EV31D1DGZP.jpg)
[00:00:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

- **[Concept]** Instead of using a single global logger, you can create multiple logger instances for different parts or modules of your application.
- This isolation helps in managing logs more effectively by distinguishing which module produced a specific log message.

### Creating a Module-Specific Logger

- To create a logger for a specific module, use the `logging.getLogger()` method.
- **[Example]** To create a logger specifically for a module named `module1`:

```python
import logging

## create a logger for module1
logger1 = logging.getLogger("module1")
```

![Code creating a logger for module1](hover-notes-images/screenshot-01M8RB4WYNZXH762WVD74HV2JZ.jpg)
[00:00:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Configuring Multiple Loggers with Different Levels

- **[Example]** Setting up distinct loggers for different modules to control their specific verbosity levels:

```python
import logging

## create a logger for module1
logger1 = logging.getLogger("module1")
logger1.setLevel(logging.Debug)

## create a logger for module 2
logger2 = logging.getLogger("module2")
logger2.setLevel(logging.WARNING)
```

![Code configuring separate loggers for module1 and module2](hover-notes-images/screenshot-01M8RB5TXF1JZJRZKPJ1JH54SM.jpg)
[00:01:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Global Logging Configuration with `basicConfig`

- `logging.basicConfig()` can be used to define a global configuration for all loggers in an application.
- It allows you to specify the severity level, the message format, and the date format.
- **[Example]** Configuring the global logger with a specific format and date format:

```python
import logging

# create a logger for module1
logger1 = logging.getLogger("module1")
logger1.setLevel(logging.DEBUG)

# create a logger for module 2
logger2 = logging.getLogger("module2")
logger2.setLevel(logging.WARNING)

# Configure logging settings
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)
```

![Code configuring global logging settings with basicConfig](hover-notes-images/screenshot-01M8RB6SC72FB7N68TFK46FP2P.jpg)
[00:02:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Common Error: Case Sensitivity in Logging Levels

- Logging levels must be written in **uppercase** constants (e.g., `logging.DEBUG`, `logging.INFO`, `logging.WARNING`, `logging.ERROR`, `logging.CRITICAL`).
- Using lowercase (e.g., `logging.debug`) will result in an `AttributeError` because `debug` is a method used to emit a message, not a level constant.

```python

# This will cause an AttributeError
logger1.setLevel(logging.debug)

# Correct way:
logger1.setLevel(logging.DEBUG)
```

![AttributeError caused by using lowercase logging level](hover-notes-images/screenshot-01M8RB6SC7A1Q9EQK2FJ4XHZJA.jpg)
[00:02:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Emitting Log Messages

- Once configured, you can use the specific logger instances to emit messages at different severity levels.
- **[Example]** Using `logger1.debug()` to emit a message:

```python
logger1.debug("debug message")
```

![Emitting a debug message with logger1](hover-notes-images/screenshot-01M8RB6SC7A39X9PFH81MJ57P1.jpg)
[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Emitting Messages with Specific Loggers

- Individual logger instances can be used to categorize messages by severity.
- **[Example]** Using `logger1.debug()`, `logger2.warning()`, and `logger2.error()`:

```python

# log message with different loggers
logger1.debug("This is a debug message for module1")
logger2.warning("This is a warning message for module 2")
logger2.error("This is an error message")
```

![Code emitting messages with different loggers](hover-notes-images/screenshot-01M8RB7TPP73QD72AWVV19SQ4J.jpg)
[00:03:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

- When using specific loggers, the output includes the logger's name (e.g., `module1`, `module2`) rather than the default `root` logger.
- This makes it much easier to trace which module generated a specific event or error.

![Terminal output showing logs from specific modules](hover-notes-images/screenshot-01M8RB7TPQ67BF3XZHA7WF4FVC.jpg)
[00:03:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

| Timestamp | Logger Name | Level | Message |
| --- | --- | --- | --- |
| 2024-06-19 13:21:55 | module1 | DEBUG | This is a debug message for module1 |
| 2024-06-19 13:21:55 | module2 | WARNING | This is a warning message for module 2 |
| 2024-06-19 13:21:55 | module2 | ERROR | This is an error message |

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Summary of Multiple Loggers

- Instead of treating an entire application as a single module, you can define distinct loggers based on specific functionality or implementation details.
- **[Benefit]** This approach allows you to see messages more clearly and easily by identifying exactly which part of the system produced the log.
- **[Example]** Defining and using separate loggers for different modules:

```python
import logging

## create a logger for module1
logger1=logging.getLogger("module1")
logger1.setLevel(logging.DEBUG)

## create a logger for module 2
logger2=logging.getLogger("module2")
logger2.setLevel(logging.WARNING)

# Configure logging settings
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)

# log message with different loggers
logger1.debug("This is debug message for module1")
logger2.warning("This is a warning message for module 2")
logger2.error("This is an error message")
```

![Code implementing multiple loggers for different modules](hover-notes-images/screenshot-01M8RB8JWT8VTP41VRAWJ9WRPN.jpg)
[00:04:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

- **[Result]** The terminal output will clearly indicate the source module for each message:

| Timestamp | Logger Name | Level | Message |
| --- | --- | --- | --- |
| 2024-06-19 13:21:55 | module1 | DEBUG | This is debug message for module1 |
| 2024-06-19 13:21:55 | module2 | WARNING | This is a warning message for module 2 |
| 2024-06-19 13:21:55 | module2 | ERROR | This is an error message |

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Implementing Logging in an Application

- Setting up a central `app.py` to manage logging for the entire application
- Using `logging.basicConfig` to define global logging behavior

```python
import logging

# logging setting
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)
```

![Code implementing basic logging configuration in app.py](hover-notes-images/screenshot-01M8RB9CN2T8QRJAWBC3HSHD8B.jpg)
[00:00:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Key Parameters]**
    - `level`: Sets the threshold for which log messages are processed (e.g., `logging.DEBUG`)
    - `format`: Defines the structure of the log message using placeholders like `%(asctime)s`, `%(name)s`, `%(levelname)s`, and `%(message)s`
    - `datefmt`: Specifies the format for the timestamp
    - `file`: Can be used to direct log output to a specific file instead of the console

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Advanced Logging Configuration with Handlers

- To direct log output to specific destinations, use the `handlers` parameter within `logging.basicConfig`
- **[Handlers]** A list of handler objects that determine where log messages are sent
    - `logging.FileHandler("app1.log")`: Sends log messages to a specified file
    - `logging.StreamHandler()`: Sends log messages to a stream, such as the console/terminal

```python
import logging

# logging setting
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S',
    handlers=[
        logging.FileHandler("app1.log"),
        logging.StreamHandler()
    ]
)
```

![Using FileHandler and StreamHandler in basicConfig](hover-notes-images/screenshot-01M8RBA8771Q0PDS6ZY2ER3XQX.jpg)
[00:01:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Creating an Application-Specific Logger

- Instead of using the root logger, use `logging.getLogger("name")` to create a logger tied to a specific application or module
    - This allows for more precise control over log messages from different parts of the system

```python
import logging

# logging setting
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S',
    handlers=[
        logging.FileHandler("app1.log"),
        logging.StreamHandler()
    ]
)

# Create a specific logger for the application
logger = logging.getLogger("ArithmethicApp")

def add(a, b):
    result = a + b
    logger.debug(f"Adding {a} and {b}")
    return result
```

![Code creating an application-specific logger](hover-notes-images/screenshot-01M8RBB5YZMYS9A4GZHTN6A11Z.jpg)
[00:02:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Implementation Details]**
        - `logger = logging.getLogger("ArithmethicApp")`: Initializes a new logger instance named "ArithmethicApp"
        - Within functions, use the named `logger` (e.g., `logger.debug(...)`) to ensure the log message is attributed to the correct module/app name in the output

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Implementing Arithmetic Operations with Logging

To build a more robust application, various arithmetic functions are implemented, each utilizing the application-specific logger to record its progress and results.

- **[Subtraction]** Logs the result of $a - b$
- **[Multiplication]** Logs the result of $a * b$
- **[Division]** Includes error handling to manage division by zero

```python
def subtract(a, b):
    result = a - b
    logger.debug(f"Subtracting {a} - {b}")
    return result

def multiply(a, b):
    result = a * b
    logger.debug(f"Multiplying {a} * {b} = {result}")
    return result

def divide(a, b):
    try:
        result = a / b
        logger.debug(f"Dividing {a} / {b} = {result}")
        return result
    except ZeroDivisionError:
        logger.error("Division by zero error")
        return None
```

![Implementation of arithmetic functions with debug and error logging](hover-notes-images/screenshot-01M8RBC51F8C6C8PAT22275WHN.jpg)
[00:03:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Error Handling]** In the `divide` function, a `try...except` block is used to catch `ZeroDivisionError`. If caught, the logger emits an `error` level message, which is critical for identifying runtime issues in the application logs.

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Executing the Arithmetic Application

To verify the implementation of the arithmetic functions and the logging configuration, the functions are called sequentially with sample values.

```python

# Calling the arithmetic functions
add(10, 15)
subtract(15, 10)
multiply(10, 20)
divide(20, 10)
```

![Executing arithmetic functions in app.py](hover-notes-images/screenshot-01M8RBDAWPQKZYFAV8MZD1G2FV.jpg)
[00:04:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Execution Process]**
    - Navigate to the project directory in the terminal using `cd` (e.g., `cd docs`).
    - Run the application script (e.g., `python app.py`) to trigger the function calls and generate log output in both the console and the specified log file.
- **[Logger Usage]**
    - Inside the functions, the application-specific logger (e.g., `logger.debug(...)`) is used to ensure that even when functions are called from a main execution block, the logs correctly identify the source as `ArithmethicApp`.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Troubleshooting Logging Errors

While executing the arithmetic application, a `TypeError` is encountered during the logging process.

- **[Error Encountered]** `TypeError: not all arguments converted during string formatting`
    - This error occurs within the `add` function when attempting to log the result.
    - Although the log file (`app1.log`) is being created and some entries (like `subtracting` and `multiplying`) are appearing, the `add` function fails to complete its logging step.

```python

# The problematic code in app.py
def add(a, b):
    result = a + b
    logger.debug(f"Adding {a} + {b}, {result}") # Potential source of error
    return result
```

![Terminal error message showing TypeError during logging](hover-notes-images/screenshot-01M8RBE0P0NZW8QXSJ2M0D18MJ.jpg)
[00:05:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Root Cause Analysis]** The error message suggests a mismatch between the string being formatted and the arguments provided to the logger.
    - In Python's `logging` module, if a format string is used incorrectly with arguments, it can trigger this specific `TypeError` during the string interpolation phase.

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Resolving the Logging Syntax Error

- The `TypeError` and `SyntaxError` encountered earlier were due to improper f-string usage within the `logger.debug` call.
- **[The Fix]** Ensure the f-string is properly formatted with curly braces `{}` inside the parentheses of the logging method.

```python

# Corrected code in app.py
def add(a, b):
    result = a + b
    logger.debug(f"Adding {a} + {b} = {result}")
    return result
```

![Terminal showing SyntaxError: unterminated f-string literal](hover-notes-images/screenshot-01M8RBF9F5N7Y8MD06PWQBQ4BQ.jpg)
[00:06:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Debugging Tip]** Don't hesitate when encountering debug errors; resolving them is a critical part of the development process.

### Successful Execution and Log Verification

After correcting the syntax, running the application via `python app.py` produces the expected output in both the terminal and the log file.

![Terminal showing successful execution of arithmetic functions](hover-notes-images/screenshot-01M8RBF9F652XHKWNFCRHNVKMM.jpg)
[00:06:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Terminal Output]** The console displays the log messages with timestamps, the logger name (`ArithmethicApp`), the severity level (`DEBUG`), and the message.
- **[Log File Content]** Checking `app1.log` confirms that all messages, including those from the `add` function, were correctly recorded.
- **[Verification]** The log file entries match the terminal output, proving that the `FileHandler` is working alongside the `StreamHandler`.

| Timestamp | Logger Name | Level | Message |
| --- | --- | --- | --- |
| 2024-06-19 13:35:26 | ArithmethicApp | DEBUG | Adding 10 + 15 = 25 |
| 2024-06-19 13:35:26 | ArithmethicApp | DEBUG | Subtracting 15 - 10 = 5 |
| 2024-06-19 13:35:26 | ArithmethicApp | DEBUG | Multiplying 10 \* 20 = 200 |
| 2024-06-19 13:35:26 | ArithmethicApp | DEBUG | Dividing 20 / 10 = 2.0 |

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Verifying Error Logging in the Application

By intentionally triggering a runtime error, such as dividing by zero, the application's ability to capture and record critical failures can be verified.

- **[Triggering an Error]** Passing `0` as a divisor in the `divide` function:

```python
divide(20, 0)
```

- **[Result]** The application catches the `ZeroDivisionError` and uses the logger to record the event.

![Log file showing captured Division by zero error](hover-notes-images/screenshot-01M8RBFF2RT214VGXAXMXGFNDR.jpg)
[00:07:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Log Output]** The error is successfully written to `app1.log` with the `ERROR` severity level:

| Timestamp | Logger Name | Level | Message |
| --- | --- | --- | --- |
| 2024-06-19 13:36:12 | ArithmethicApp | ERROR | Division by zero error |

- **[Conclusion]** This demonstrates that logging is a vital practice for real-world applications to ensure that errors are not just lost in the terminal but are documented for later inspection.

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

## Pydantic

![Pydantic documentation home page](hover-notes-images/screenshot-01M8RBGEGDCFYASHW00TM9AQ3M.jpg)
[00:00:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

- A critical module for Python developers, specifically used for data validation
    - It is described as the most widely used data validation library for Python
- **[Why it is important]** Many modern frameworks rely on Pydantic for their core functionality
    - It is used extensively in frameworks like LangGraph
    - Learning it is considered an essential extension of general Python knowledge

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Why use Pydantic?

![Key features and advantages of Pydantic](hover-notes-images/screenshot-01M8RBHGF0S4KFGXP1R2MAEDE0.jpg)
[00:01:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

- **Fast and extensible**
    - It integrates seamlessly with linters and IDEs/brains
- **Powered by type hints**
    - Schema validation and serialization are controlled by type annotations
    - Results in less code to write and easier learning
- **High performance (Speed)**
    - The core validation logic is written in Rust
    - This makes it one of the fastest data validation libraries for Python
- **Flexible validation modes**
    - **Strict mode**: Data is not converted
    - **Lax mode**: Pydantic attempts to coerce data to the correct type
- **Broad Ecosystem and Support**
    - Supports standard library types like `dataclasses` and `TypedDicts`
    - Can emit JSON Schema for easy integration with other tools
    - Widely used in the ecosystem (e.g., FastAPI, huggingface, Django Ninja, SQLModel, and LangChain)

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Pydantic Popularity and Integration

- **Extensive PyPI Presence**
    - Approximately 8,000 packages on PyPI utilize Pydantic, demonstrating its widespread adoption in the Python community.
- **Framework Integration**
    - Beyond general use, it is a foundational component for specialized frameworks including:
        - FastAPI
        - Hugging Face
        - Django Ninja
        - SQLModel
        - LangChain
        - LangGraph (a primary focus for upcoming study material)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Practical Usage in Web Development

- Pydantic is frequently used when developing APIs
    - It can be used in applications built with Django, LangChain, or other frameworks
- **[FastAPI Integration]** FastAPI has Pydantic integrated internally
    - When building FastAPI applications, Pydantic is used to handle the data for different API endpoints

![FastAPI API endpoint example](hover-notes-images/screenshot-01M8RBKE1A3M6BFFFGPJPV5J77.jpg)
[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### API Response Formats

- When a front-end application hits an API endpoint (e.g., `/get-results`), the server sends back a response
- **[JSON Format]** The most common format for these responses is JSON (JavaScript Object Notation)
    - Data is structured as key-value pairs
    - This format allows the data to be easily read and displayed in web applications or on user machines

![API request and JSON response flow](hover-notes-images/screenshot-01M8RBMA4TH71R9JA0YCZPZS2M.jpg)
[00:04:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```json
{
  "name": "KRISH",
  "age": 35
}
```

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Data Type Validation in APIs

- API responses (like those from FastAPI) arrive as JSON containing various data types
    - Examples of common types include:
            - `str` (e.g., `"name": "KRISH"`)
            - `int` (e.g., `"age": 35`)
            - `float` (e.g., feature values)
            - `bool` (e.g., status flags)
- **[The Problem]** While data can be typecast, API responses are inherently dynamic and can return unexpected types
- **[The Solution]** Define a fixed set of rules (schemas) to enforce specific data types for each field
    - This ensures the application receives data in the expected format (e.g., ensuring a name is always a string and not an integer)

![Mapping API JSON response fields to specific data types](hover-notes-images/screenshot-01M8RBNFN15GBGAMJB5YKPVNKJ.jpg)
[00:05:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart LR
    A[FastAPI] -->|JSON Response| B[Data Types: str, int, float, bool]
    B --> C[Pydantic Schema Validation]
```

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### The Role of Pydantic in Data Validation

- **[The Problem: Type Mismatches]** API responses are dynamic and can return unexpected data types due to errors or changes in the source system
    - A field expected to be a `str` might arrive as an `int`
    - A field expected to be an `int` might arrive as a `str`
    - A field expected to be a `float` might arrive as a `bool`
- **[Limitation of Standard Classes]** If you use a normal Python class to handle these responses, automatic data validation does not occur
- **[The Solution: Pydantic]** Pydantic acts as a mechanism to validate data immediately upon receiving an API response
    - It ensures the data conforms to the defined schema before the rest of the application processes it

![Flow of API response data and potential type mismatches](hover-notes-images/screenshot-01M8RBPFTC7K4XTGKV6TKAPEPT.jpg)
[00:06:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart LR
    A[FASTAPI] -->|API's /get-results Response| B[JSON]
    B --> C{"Type Mismatch?"}
    C -->|Expected str, got int| D[Validation Error]
    C -->|Expected int, got str| D
    C -->|Expected float, got bool| D
    C -->|Correct Types| E[Valid Data]
    D -.->|Handled by| F[Pydantic]
    E -.->|Handled by| F
```

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Pydantic as a Data Validation Engine

- **[Sources of Data]** Data requiring validation can originate from various external or internal sources:
    - Third-party APIs
    - Internal databases
    - Large Language Models (LLMs)
    - Other applications
- **[The Necessity of Pydantic]** Without a validation module like Pydantic, it is not possible to guarantee that incoming data conforms to a required format
    - It enforces that specific fields must be of certain types (e.g., `str`, `int`, `float`, or `bool`)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Automated Content Generation Use Case

- **[The Goal]** Build an application to automatically convert YouTube videos into blog posts as soon as they are uploaded
- **[Tools]** LangChain or LangGraph can be used to orchestrate the multi-step workflow
- **[Workflow Steps]** The conversion process requires several distinct stages:
    1. Generate a Title
    2. Generate a Description
    3. Generate the main Content

![Use case: YouTube videos to blog generation workflow](hover-notes-images/screenshot-01M8RBR0SV5R8D9JERJGQ7QETB.jpg)
[00:08:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### YouTube to Blog Generation Workflow

- **[Goal]** Automate the conversion of uploaded YouTube videos into structured blog posts
- **[Orchestration]** Use LangChain or LangGraph to manage the multi-step process
- **[Workflow Definition]** A workflow defines the sequence of actions triggered by a specific event (e.g., a video upload)
    - **[Trigger]** The user provides a YouTube URL
    - **[Internal Logic]** Large Language Models (LLMs) are used to process the data at each stage
    - **[Output Tasks]** The workflow aims to generate three specific components:
        1. Title
        2. Description
        3. Conclusion

```mermaid
flowchart TD
    A[User provides YT URL] --> B[Workflow Triggered]
    B --> C[LLM Processing]
    C --> D[Generate Title]
    C --> E[Generate Description]
    C --> F[Generate Conclusion]
```

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Implementing the YouTube-to-Blog Workflow

- **[Initial Step]** The first requirement is to convert the YouTube video into a transcript
    - This can be achieved using various libraries within the LangChain ecosystem
- **[Data Structuring]** Because the transcript is an intermediate output that must be passed to subsequent nodes, it needs to be saved and structured
    - A data model will be created to hold the transcript data
    - This model will inherit from `Pydantic` to ensure the transcript conforms to the expected schema

![Workflow step: YouTube to Transcript using LangChain and Pydantic](hover-notes-images/screenshot-01M8RBSXWBTT14PAT7T8Z50TRF.jpg)
[00:10:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart LR
    A[YouTube Video] --> B[LangChain Library]
    B --> C[Transcript Output]
    C --> D[Pydantic Data Model]
```

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Defining the State Data Model with Pydantic

- **[Purpose]** To ensure that the data passed between different stages of the workflow (like the transcript) adheres to a strict schema
- **[Implementation]** Create a class that inherits from `Pydantic` to enforce type constraints
    - For the YouTube-to-blog workflow, a `State` class is used to hold the current status of the process
    - The `transcript` variable is explicitly typed as a string (`str`) because it contains the text description of the video content
- **[Data Validation]** By specifying types, Pydantic acts as a guardrail
    - If the module produces a value that does not match the defined type (e.g., an integer instead of a string), Pydantic will trigger an error

![Defining the State class with a transcript string field](hover-notes-images/screenshot-01M8RBTT1PEV93ACZ0TV60CBAQ.jpg)
[00:11:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```python
from pydantic import BaseModel

class State(BaseModel):
    transcript: str
```

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Expanding the State Data Model

- **[Workflow Expansion]** Once the transcript is generated, the next phase is converting that transcript into a blog
    - The blog generation process results in three distinct components:
        1. Title
        2. Description
        3. Conclusion
- **[Data Type Definition]** Since these components are text-based, they are all defined as strings (`str`) within the Pydantic model
- **[Purpose of Pre-defining Fields]** By adding these to the `State` class, we pre-define the exact data types the workflow will require as it progresses through different nodes

![Workflow expansion from transcript to blog components](hover-notes-images/screenshot-01M8RBVM082E3JRZZNS6R1SJPS.jpg)
[00:12:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart TD
    A[YT Video] --> B[Transcript]
    B --> C[Blog Generation]
    C --> D[Title: str]
    C --> E[Description: str]
    C --> F[Conclusion: str]
```

```python
from pydantic import BaseModel

class State(BaseModel):
    transcript: str
    title: str
    description: str
    conclusion: str
```

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Using Pydantic for Structured LLM Output

- **[The LLM's Role]** The LLM is responsible for the actual conversion of a transcript into a blog post
- **[Enforcing Structure]** The Pydantic model acts as a set of instructions for the LLM
    - It tells the LLM that the output must be structured according to the defined schema
    - It specifies that the `title`, `description`, and `conclusion` must all be strings (`str`)
- **[Benefits]** Using this approach enables automated and efficient internal data validation
    - As soon as the LLM provides the output, the system can immediately verify if the data types are correct

![Workflow showing LLM producing structured output via Pydantic](hover-notes-images/screenshot-01M8RBWYGEGJX14BSKMRF2YVMW.jpg)
[00:13:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart TD
    A[YT Video] --> B[Transcript]
    B --> C[Langchain]
    C --> D[LLM]
    D --> E["Structured Output (Pydantic)"]
    E --> F[Title: str]
    E --> G[Description: str]
    E --> H[Conclusion: str]
```

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Data Validation with Jupyter Notebooks

- **[Environment Setup]** A dedicated module named `1-Pydantic` is being used for the upcoming data validation exercises
- **[Notebook Initialization]** The workflow begins with an introductory Jupyter Notebook file: `intro.ipynb`
- **[Kernel Installation]** To run the notebook within the current environment, the `ipykernel` must be installed via pip

![Installing ipykernel in the terminal](hover-notes-images/screenshot-01M8RBXQ1DRA3Q26X3EB5EK7JV.jpg)
[00:00:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```bash
pip install ipykernel
```

- **[Workflow Goal]** Once the kernel is set, the notebook will be used to step-by-step demonstrate how the module can be applied to data validation tasks

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Basics: Creating and Using Models

![Markdown cell defining Pydantic basics](hover-notes-images/screenshot-01M8RBYQHFE2KXZNC1EJ2P4D27.jpg)
[00:01:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Core Functionality]** Pydantic models are the foundation of data validation in Python
    - They use Python type annotations to define the structure of data
    - They provide data validation at runtime
- **[Learning Objectives]** The upcoming exercises will cover:
    - Creating and using simple models
    - Inheriting from a `BaseModel` to implement data validation

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Resolving Pydantic Import Errors

- **[The Issue]** An error occurs when attempting to import Pydantic in a notebook if the library is not installed in the current environment
    - Example error: `Import "pydantic" could not be resolved` (Pylance)
- **[The Solution]** Use a `requirements.txt` file to manage and install necessary libraries
    - Create a `requirements.txt` file and add the required package name
    - Install the dependencies using the terminal

![requirements.txt file containing pydantic](hover-notes-images/screenshot-01M8RBZHG3YQESGARSXKMAK6PX.jpg)
[00:02:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```text
pydantic
```

- **[Installation Command]** Run the following in the terminal to install all packages listed in the requirements file:

```bash
pip install -r requirements.txt
```

![Terminal output showing successful installation of pydantic and its dependencies](hover-notes-images/screenshot-01M8RBZHG3Y7NQ2ZEN5S52C9GM.jpg)
[00:03:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Implementing a Basic Pydantic Model

- **[Importing the Base Class]** To create validation models, you must first import `BaseModel` from the `pydantic` library.

```python
from pydantic import BaseModel
```

- **[The Role of&#32;`BaseModel`]**
    - It serves as the base class for all Pydantic models
    - It provides the core logic required to perform data validation at runtime

![Pydantic BaseModel documentation tooltip](hover-notes-images/screenshot-01M8RC0EK54A09G1C041AWNNSC.jpg)
[00:03:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Creating a Custom Model]** To define a new data structure, create a class that inherits from `BaseModel` and specify fields using type annotations.

```python
class Person(BaseModel):
    name: str
```

![Defining a Person model inheriting from BaseModel](hover-notes-images/screenshot-01M8RC0EK6SBQSE8GET78612VR.jpg)
[00:04:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Defining Model Fields and Instantiation

- **[Defining Fields]** When a class inherits from `BaseModel`, you define its structure by specifying variable names and their corresponding types.
    - This tells Pydantic what kind of data to expect for each field
    - Example fields:
        - `name: str` (expects a string)
        - `age: int` (expects an integer)
        - `city: str` (expects a string)

![Defining Person model with typed fields](hover-notes-images/screenshot-01M8RC1EH8TTGD15AXXDDSWVH6.jpg)
[00:04:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel

class Person(BaseModel):
    name: str
    age: int
    city: str
```

- **[Creating an Instance]** Once the model is defined, you can create an instance by passing the field values as keyword arguments to the class constructor.

![Instantiating a Person model with data](hover-notes-images/screenshot-01M8RC1EH8GK166FX7EDHNWBVX.jpg)
[00:04:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
person = Person(name="Krish", age=35, city="Bangalore")
```

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Comparing Pydantic Models and Python Dataclasses

- **[Pydantic Model Output]** Printing a Pydantic model instance displays its contents as a structured object.

```python
from pydantic import BaseModel

class Person(BaseModel):
    name: str
    age: int
    city: str

person = Person(name="Krish", age=35, city="Bangalore")
print(person)
```

![Printing a Pydantic Person model instance](hover-notes-images/screenshot-01M8RC2CBGFXP9T22JWVHBJEE2.jpg)
[00:05:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Using Python Dataclasses]** Python provides a built-in `dataclass` decorator that can be used to create similar data-holding classes without inheriting from `BaseModel`.
    - This is useful when you only need to store data and don't require the strict runtime validation provided by Pydantic.

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
    age: int
    city: str

person = Person(name="Krish", age=35, city="Bangalore")
print(person)
```

![Implementing a Person class using the @dataclass decorator](hover-notes-images/screenshot-01M8RC2CBGHQF5AP2TMW9GVHZW.jpg)
[00:05:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Key Difference]**
    - **Pydantic**: Inherits from `BaseModel` and performs automatic data validation and type coercion at runtime.
    - **Dataclasses**: Uses a decorator (`@dataclass`) to automatically generate special methods (like `__init__` and `__repr__`) for a class, primarily for data storage without built-in validation logic.

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Runtime Validation

- **[Triggering a Validation Error]** Because the `Person` model defines `city` as a `str`, providing an integer instead of a string causes Pydantic to catch the mismatch during instantiation.

![Attempting to instantiate Person with an integer for city](hover-notes-images/screenshot-01M8RC4X69JET1D53DQS95MZB5.jpg)
[00:06:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
person1 = Person(name="Krish", age=35, city=12)
print(person1)
```

- **[The ValidationError]** When the code is executed, Pydantic raises a `ValidationError` rather than allowing the object to be created with incorrect types.

![Pydantic ValidationError output in terminal](hover-notes-images/screenshot-01M8RC4X6AJTB9HPGV10V9Z2T0.jpg)
[00:06:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Error Details]** The error message is highly descriptive, specifying:
    - The type of error: `ValidationError`
    - The field causing the issue: `city`
    - The reason: `Input should be a valid string`
    - The specific value provided: `input_value=12`
    - The expected type: `input_type=int` (indicating that an integer was provided where a string was expected)

![Detailed breakdown of the ValidationError message](hover-notes-images/screenshot-01M8RC4X6AA8GAECF9EPKHQ8JT.jpg)
[00:06:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Why this matters]** This automatic validation ensures that once a model instance is successfully created, you can trust that the data adheres strictly to your defined schema, preventing type-related bugs further down the application logic.

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Runtime Data Validation

- **[The Dataclass Limitation]** When using standard Python `dataclasses`, the class does not enforce type constraints during instantiation.
    - Passing a string (e.g., `"Bangalore"`) to a field expected to be an integer (e.g., `age`) will not trigger an error.
- **[Pydantic's Enforcement]** Unlike dataclasses, Pydantic models actively validate data types at runtime.
    - If the input data does not match the specified type in the model, Pydantic raises a `ValidationError`.
    - This ensures that the application only works with data that adheres to the expected schema.

![Pydantic ValidationError when passing incorrect types](hover-notes-images/screenshot-01M8RC48109Y8ZNVF001XKC1BP.jpg)
[00:07:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
class Person1(BaseModel):
    name: str
    age: int
    city: str

# This will cause a ValidationError because 'Bangalore' is passed to 'city' (correct),

# but if we passed a string to 'age', it would fail validation.
person1 = Person1(name="Krish", age=35, city="Bangalore")
```

![Traceback showing Pydantic ValidationError](hover-notes-images/screenshot-01M8RC481098YW09PF0DM8A96S.jpg)
[00:07:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Performance and Optional Fields

- **[High Performance]** Pydantic's data validation is highly efficient because the underlying engine is written in Rust.
- **[Handling Optional Fields]** Models can be designed to include fields that are not mandatory by using the `Optional` type from the `typing` module.

```python
from typing import Optional
```

![Importing Optional from typing](hover-notes-images/screenshot-01M8RC599G762S7ZWAGBFRAR8B.jpg)
[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Defining Models with Optional Fields

- **[Using&#32;`Optional`]** The `Optional` type from the `typing` module allows a field to accept `None` as a valid value.
- **[Assigning Default Values]** You can combine `Optional` with a default value to ensure the field has a specific state if not provided during instantiation.
    - `salary: Optional[float] = None`: This indicates the field is a float but can be omitted, in which case it defaults to `None`.
    - `is_active: Optional[bool] = True`: This indicates the field is a boolean that defaults to `True` if not explicitly provided.

![Pydantic model definition with Optional fields](hover-notes-images/screenshot-01M8RC630PHD1PRYJJHNC0S7AZ.jpg)
[00:09:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from typing import Optional
from pydantic import BaseModel

class Employee(BaseModel):
    id: int
    name: str
    department: str
    salary: Optional[float] = None  # Optional with default value
    is_active: Optional[bool] = True  # Optional with default True
```

- **[Behavior during instantiation]** When a model is created without these optional fields, Pydantic automatically fills them with their respective default values.

```python

# Example instantiation omitting optional fields
emp1 = Employee(id=1, name="John", department="IT")
print(emp1)

# Output: id=1 name='John' department='IT' salary=None is_active=True
```

![Output of instantiating an Employee with default optional values](hover-notes-images/screenshot-01M8RC630P29B0N3X0GQEFNVRQ.jpg)
[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Automatic Typecasting

- **[Automatic Conversion]** Pydantic can automatically cast values to the required type if the provided value is compatible.
    - For example, passing an integer (e.g., `60000`) to a field defined as `Optional[float]` will result in the value being stored as a floating-point number (`60000.0`).

```python

# Example of automatic typecasting to float
emp2 = Employee(id=2, name="Jane", department="HR", salary=60000, is_active=False)
print(emp2)

# Output: id=2 name='Jane' department='HR' salary=60000.0 is_active=False
```

![Output showing automatic float conversion for salary](hover-notes-images/screenshot-01M8RC7229Z06SW9QV4170ZYZF.jpg)
[00:10:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Definition Summary

- **`Optional[type]`**: Indicates the field can be `None`.
- **Default values**: Setting a default (e.g., `= None` or `= True`) makes the field optional during instantiation.
- **Validation**: Pydantic still validates types even for optional fields when a value is explicitly provided.

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Models with List Fields

- **[Using List types]** Pydantic can validate fields that contain collections of specific types by using `List` from the `typing` module.
    - For example, `students: List[str]` ensures the field is a list and that every element within that list is a string.

![Pydantic model definition with Liststr field](hover-notes-images/screenshot-01M8RC7W8C903CMFESV1QT8Z23.jpg)
[00:11:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel
from typing import List

class Classroom(BaseModel):
    room_number: str
    students: List[str]  # A list containing only strings
    capacity: int
```

- **[Validation behavior]** Even when using complex types like lists, Pydantic applies its standard data validation to all variables within the model.

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Collection Typecasting and Validation

- **[Typecasting with Tuples]** Pydantic is flexible with collection types; if a field is defined as a `List`, providing a `tuple` will still work because Pydantic automatically casts the tuple into a list.

![Pydantic casting a tuple to a list](hover-notes-images/screenshot-01M8RC8T8KY4ZPZ132S0QBP7HZ.jpg)
[00:12:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python

# Providing a tuple instead of a list
classroom = Classroom(
    room_number="A101",
    students=("Alice", "Bob", "Charlie"),
    capacity=30
)
print(classroom)

# Output: room_number='A101' students=['Alice', 'Bob', 'Charlie'] capacity=30
```

- **[Validation Errors]** Passing an incompatible type (like a `dict`) to a field expecting a collection of strings will trigger a `ValidationError`.
- **[Error Handling]** To prevent a program from crashing when encountering invalid data, validation attempts can be wrapped in a `try-except` block.

```python
try:
    invalid_val = Classroom(
        room_number="A101",
        students={"Alice": "Bob"}, # Incorrect type: dictionary instead of list/tuple
        capacity=30
    )
except Exception as e:
    print(e)
```

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Validation Errors

- **[Triggering Errors]** If data provided during instantiation does not match the defined types in the Pydantic model, a `ValidationError` is raised.
    - In the example, passing `1, 2, 3` (integers) to the `students` field (which expects `List[str]`) causes the error.

![Pydantic code attempting to pass integers to a string list field](hover-notes-images/screenshot-01M8RC9QJY1XB8PP0NJ4YGVE7C.jpg)
[00:13:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
try:
    invalid_val = Classroom(
        room_number="A1",
        students=[1, 2, 3],  # Incorrect type: integers instead of strings
        capacity=30
    )
except ValueError as e:
    print(e)
```

- **[Error Details]** The resulting error message is highly descriptive, helping to identify exactly what went wrong:
    - It identifies the specific object: `1 validation error for Classroom`.
    - It points to the problematic field: `students.1` (the second element in the list).
    - It specifies the nature of the mismatch: `Input should be a valid string`.
    - It provides context on the input received: `input_value=123, input_type=int`.

![Detailed Pydantic ValidationError message in terminal](hover-notes-images/screenshot-01M8RC9QJZW0FPP5X2BW686VBB.jpg)
[00:13:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

> **Note**: While the code uses `except ValueError`, Pydantic specifically raises a `ValidationError`. In many contexts, `ValidationError` is a subclass of `ValueError`, but catching the specific Pydantic error is best practice for precise error handling.

[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Models with Nested Models

- **[Complex Structures]** Pydantic allows for modeling complex, hierarchical data by nesting one `BaseModel` inside another.
- **[Implementation]** To create a nested model, define a separate class inheriting from `BaseModel` and use that class as a type hint for a field in a parent class.

![Implementation of nested Address and Customer models](hover-notes-images/screenshot-01M8RCAM3P2Y9KXJAPWGCR91KY.jpg)
[00:14:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel

class Address(BaseModel):
    street: str
    city: str
    zip_code: str

class Customer(BaseModel):
    customer_id: int
    name: str
    address: Address  # Nested model

# Creating a customer with nested address
customer = Customer(
    customer_id=1,
    name="Emma",
    address={
        "street": "123 Main St",
        "city": "Boston",
        "zip_code": "02108"
    }
)

print(customer)
```

- **[Data Input]** When instantiating the parent model, the nested field can be passed as a dictionary. Pydantic will automatically validate the dictionary against the nested model's schema and convert it into an instance of that nested class.

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Coercion]** Pydantic automatically converts compatible data types to match the defined model schema.
    - For example, if a field is defined as `int` but a string (e.g., `"02108"`) is provided, Pydantic will successfully typecast it to an integer.

### Pydantic Field Customization and Constraints

- **[Beyond Type Hints]** The `Field` function enhances model fields by providing capabilities that standard type hints cannot.
- **[Capabilities]** Using `Field` allows a developer to specify:
    - Validation rules (constraints on values)
    - Default values
    - Aliases (mapping different names to the same field)

![Pydantic Fields: Customization and Constraints overview](hover-notes-images/screenshot-01M8RCBJ5WWBM728TVFR8Y57FA.jpg)
[00:16:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Implementing Custom Validation with `Field`

- **[Beyond Type Hints]** While standard type hints handle basic type validation, the `Field` function allows for more granular control over field constraints.
- **[Validation Rules]** `Field` can be used to define specific rules such as:
    - Minimum/maximum length for strings
    - Minimum/maximum values for numbers
    - Other specific data constraints

![Defining Item model with min_length constraint](hover-notes-images/screenshot-01M8RCCGF8ST885XC5ZQZH48PF.jpg)
[00:17:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel, Field

class Item(BaseModel):
    name: str = Field(min_length=3)
```

- **[Usage]** In the example above, the `name` field is constrained to have a minimum length of 3 characters. If a string shorter than this is provided, Pydantic will raise a validation error.

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Advanced Constraints with `Field`

- **[String Constraints]** For string fields, `Field` can enforce specific length requirements:
    - `min_length`: The minimum number of characters allowed.
    - `max_length`: The maximum number of characters allowed.

```python
from pydantic import BaseModel, Field

class Item(BaseModel):
    name: str = Field(min_length=2, max_length=50)
```

- **[Numerical Constraints]** For numeric types like `float` or `int`, `Field` can define valid ranges using comparison operators:
    - `gt`: Greater than
    - `lt`: Less than
    - `ge`: Greater than or equal to
    - `le`: Less than or equal to

![Defining Item model with numeric range constraints](hover-notes-images/screenshot-01M8RCDDYK58EPR0TMFD7D4817.jpg)
[00:17:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
class Item(BaseModel):
    name: str = Field(min_length=2, max_length=50)
    price: float = Field(gt=0, lt=1000)
```

- **[Layered Validation]** These specific constraints are applied on top of the standard type validation (e.g., ensuring a value is a `float`) provided by the type hint.

[00:18:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Further Field Customization

- **[Required Fields with Constraints]** A field can be made required while simultaneously enforcing specific numerical bounds using `Field`.
- **[Example: Quantity Constraint]** In the following example, `quantity` is an integer that must be greater than or equal to 0.

![Defining Item model with quantity constraint](hover-notes-images/screenshot-01M8RCEAS30GGT6PZDEG6A7HGC.jpg)
[00:18:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel, Field

class Item(BaseModel):
    name: str = Field(min_length=2, max_length=50)
    price: float = Field(gt=0, le=1000)
    quantity: int = Field(ge=0)
```

- **[Validation in Action]** When the model is instantiated with valid data, it works perfectly:
    - `item = Item(name="Book", price=29.99, quantity=10)`
- **[Triggering Validation Errors]** If a value is provided that violates a constraint, Pydantic raises a `ValidationError`.
    - **[Example]** Setting `price=-1` violates the `gt=0` (greater than 0) constraint.

![ValidationError when price is negative](hover-notes-images/screenshot-01M8RCEAS32G5331M52N44DRAS.jpg)
[00:18:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```text
ValidationError: 1 validation error for Item
price
  Input should be greater than 0 [type=greater_than, input_value=-1, input_type=int]
```

[00:19:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Expanding Field Metadata

- **[Additional Metadata]** Beyond validation constraints, `Field` can be used to provide extra information about a field:
    - `description`: A string that explains what the field represents, useful for schema documentation.
    - `default`: A value that is used if no value is provided during instantiation.
- **[Example: User Model with Metadata]** The following model demonstrates using `description` and `default` values.

![User model with description and default values](hover-notes-images/screenshot-01M8RCF979ZJQ2B36J0RC1NVJN.jpg)
[00:19:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel, Field

class User(BaseModel):
    username: str = Field(..., description="Unique username for the user")
    age: int = Field(default=18, description="User age, defaults to 18")
    email: str = Field(default_factory=lambda: "user@example.com", description="Default email address")
```

- **[Default Values and Optionality]**
    - Fields with a `default` or `default_factory` are effectively optional during model instantiation.
    - **[Example: Instantiation]**
        - `user1 = User(username="alice")` results in `age=18` and the default email.
        - `user2 = User(username="bob", age=25, email="bob@domain.com")` overrides the defaults with specific values.
- **[Default Factory]**
    - `default_factory` is used to provide a callable (like a `lambda` function) that generates a new default value every time the model is instantiated, which is useful for dynamic defaults like timestamps or unique IDs.

[00:20:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### The Purpose of Field Metadata

- **[Why include metadata?]** While `description` and `default` provide clarity in code, their primary programmatic value is for schema generation.
- **[The&#32;`.schema()`&#32;method]** This method is used to extract the model's structure, including all defined properties, descriptions, and types.
    - **[Example: Schema Output]** Calling `print(User.schema())` produces a dictionary-like structure containing the metadata defined in the `Field` objects.

![Generating model schema using User.schema()](hover-notes-images/screenshot-01M8RCG9PYN40XTQQM7141FJXK.jpg)
[00:20:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python

# Example output structure from User.schema()
{
    "title": "User",
    "type": "object",
    "properties": {
        "username": {"type": "string", "description": "Unique username for the user"},
        "age": {"default": 18, "type": "integer", "description": "User age, defaults to 18"},
        "email": {"default": "user@example.com", "description": "Default email address"}
    }
}
```

- **[Deprecation Note]** The `.schema()` method is deprecated in Pydantic V2.0 and is slated for removal in V3.0. Users should migrate to using `model_json_schema()` instead.

[00:21:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Generating JSON Schemas with Pydantic

- **[Using&#32;`model_json_schema()`]** Pydantic provides a built-in method to export the model's structure as a JSON schema.
    - This schema includes all defined fields, their types, and any associated metadata like `description`.
    - **[Why it matters]** It allows developers to automatically generate documentation, helping them understand exactly what an API request should look like.

![Generating JSON schema from a Pydantic User model](hover-notes-images/screenshot-01M8RCH1C83G270F83C4R3GT57.jpg)
[00:21:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python

# Generating the schema for the User model
print(User.model_json_schema())
```

- **[Example Schema Output]** The resulting dictionary contains a structured representation of the model:

```json
{
  "properties": {
    "username": {
      "description": "Unique username for the user",
      "title": "Username",
      "type": "string"
    },
    ...
  }
}
```

[00:00:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

## Getting Started with LangChain and OpenAI

- **[Series Overview]** This module focuses on the integration of LangChain with various tools and models to build functional applications.
- **[Core Tools to be Covered]**
    - LangChain
    - LangSmith
    - LangServe
- **[Model Options]**
    - **OpenAI Models**: The primary focus for building the sample application.
    - **Open-source Models**: Can be used via **Ollama** as an alternative if an OpenAI API key is not available.

![Quickstart overview for LangChain, LangSmith, and LangServe](hover-notes-images/screenshot-01M8RCHW8TKJCWZPCPY33V9WGD.jpg)
[00:00:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

- **[Quickstart Objectives]**
    - Get setup with LangChain, LangSmith, and LangServe
    - Use basic and common LangChain components: prompt templates, models, and output parsers
    - Build a simple application with LangChain
    - Trace applications with LangSmith
    - Serve applications with LangServe

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### LangChain Series Roadmap and Tooling

- **[Learning Path]** The series will progress from basic setups to advanced implementations, covering:
    - **LangChain**: Building applications using prompt templates, models, and output parsers.
    - **LangSmith**: Essential for debugging and monitoring through application tracing.
    - **LangServe**: Converting applications into production-ready APIs.
- **[Model Implementation]**
    - **OpenAI**: The initial focus for building sample applications (requires an API key and credits).
    - **Alternative Models**: The series will explore various models to ensure flexibility in development.

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### LangSmith Overview

- **[Purpose]** Helps transition LLM applications from the prototype stage to production
- **[Ecosystem Context]** Part of the broader LangChain suite used for building Generative AI applications

![LangSmith: Get your LLM app from prototype to production](hover-notes-images/screenshot-01M8RCKRMPS5YNYS09RYPGKTRY.jpg)
[00:02:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:03:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### LangSmith Dashboard Features

- **[Core Functionalities]** The LangSmith interface provides a centralized hub for managing the development lifecycle:
    - **Projects**: Used for organizing and monitoring different application runs.
    - **Datasets & Testing**: Allows for uploading custom datasets and running experiments (e.g., running a prompt chain over a dataset).
    - **Annotation Queues**: Enables adding human feedback to LLM projects to improve quality.
    - **Prompts**: A playground to manage and organize various prompts.
- **[Deployment & Future Features]**
    - **LangGraph API Deployment**: A feature for deploying applications.
    - **Hosted Services**: Currently listed as "coming soon"; users can sign up for access to be notified when available.

[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Obtaining an OpenAI API Key

- **[Requirement]** An OpenAI API key is necessary to power the models used within the application
- **[Setup Process]**
    - Navigate to the OpenAI platform at `platform.openai.com`
    - Log in (e.g., using a Google account)
    - Locate the **API keys** section in the sidebar
    - Create a new secret API key
- **[Note]** Using the OpenAI API is not entirely free and requires an account with available credits

![OpenAI API keys management dashboard](hover-notes-images/screenshot-01M8RCNG6DN6AFVEDGHM8PWQ56.jpg)
[00:04:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Managing OpenAI Usage and Billing

- **[Usage Monitoring]** The dashboard allows for tracking cost activity and specific model usage (e.g., GPT-4o)
    - This helps in understanding which models are driving costs in your application
- **[Spending Controls]**
    - **Limits**: Users can set specific monthly spending limits to prevent unexpected costs
    - **Rate Limits**: The platform also enforces rate limits (e.g., TPM - Tokens Per Minute, RPD - Requests Per Day, RPM - Requests Per Minute) which vary by model
- **[Billing and Credits]**
    - **Credit Balance**: Users can monitor their current credit balance (e.g., 2.85 dollars)
    - **Topping Up**: If the balance is low, users can add more funds (e.g., 5 to 10 dollars) via the **Billing** section to ensure continuous API availability
    - **Payment Methods**: New payment methods can be uploaded under the **Payment methods** tab

![OpenAI usage cost dashboard showing monthly spend and model breakdown](hover-notes-images/screenshot-01M8RCPEXFZQPGSQPX84R7K8PV.jpg)
[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

![OpenAI rate limits for various models](hover-notes-images/screenshot-01M8RCPEXFV64969WK34YE4HE4.jpg)
[00:05:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

![OpenAI billing and credit balance management](hover-notes-images/screenshot-01M8RCPEXF0FC4SNH01JT7033P.jpg)
[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Project Environment Setup

- **[Core Libraries]** The project relies on several key components:
    - `langchain`: The primary library for building LLM applications
    - `ipykernel`: Required to attach the kernel to Jupyter Notebooks, enabling them to run within the project environment
- **[Configuration Management]**
    - A `.env` file will be created to store sensitive information, such as the OpenAI API key, to keep it out of the source code

```text

# requirements.txt
langchain
ipykernel
```

![Project file structure and requirements.txt](hover-notes-images/screenshot-01M8RCQADP5BHGQEX3VHSE0B3X.jpg)
[00:06:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Environment Variable Configuration

- **[Using .env Files]** A `.env` file is used to store sensitive credentials to keep them secure and out of the main source code
    - This allows for easy management of different API keys for different services

```text

# .env
OPENAI_API_KEY="your_openai_key_here"
LANGCHAIN_API_KEY="your_langchain_key_here"
```

![.env file with API key placeholders](hover-notes-images/screenshot-01M8RCRA390PQMMGM0KXN5XT4K.jpg)
[00:07:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### LangChain API Key and Monitoring

- **[Purpose of LangChain API Key]** The key is required to enable monitoring of the application's performance and activity
    - This allows developers to track requests, latency, and other metrics via the LangChain platform
- **[Locating the Key]**
    - Navigate to the LangChain platform
    - Go to **Settings** to find the **API keys** section
    - From here, you can view existing keys or create a new one to enable observability for your project

![LangChain API keys management interface](hover-notes-images/screenshot-01M8RCRA398DTNB6NRKJGQDARN.jpg)
[00:07:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Monitoring and Creating LangChain API Keys

- **[Purpose of Monitoring]** The LangChain API key is required to record and monitor all requests made to OpenAI within the LangChain portal
    - This facilitates debugging and performance tracking for the LLM applications being developed

![LangChain project dashboard showing run details and stats](hover-notes-images/screenshot-01M8RCS76694BDGTA1Z9N4TTMN.jpg)
[00:08:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

- **[Creating an API Key]**
    - Navigate to the **Settings** section in the LangChain platform
    - Select **API Keys**
    - Click **Create API Key**
    - Provide a description (e.g., "this will be my test key") to identify the key

![LangChain API Keys settings page](hover-notes-images/screenshot-01M8RCS766AE4MXHE3S3HQ531X.jpg)
[00:08:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

![Dialog for creating a new LangChain API key](hover-notes-images/screenshot-01M8RCS76695KWPDV6SN7MF3D7.jpg)
[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Configuring the LangChain Project

- **[Updating .env]** The LangChain API key is pasted into the `.env` file to allow the application to connect to the LangChain platform
- **[Defining a Project Name]** A specific project name is added to the environment variables to organize and track activities within the LangChain dashboard

```text

# .env
OPENAI_API_KEY="..."
LANGCHAIN_API_KEY="lsv2_pt_6fed0cc1663f47ebffb714a0301208d_09f7e90afe"
LANGCHAIN_PROJECT="GenAIAppwithOpenAI"
```

![Updating .env with API keys and project name](hover-notes-images/screenshot-01M8RCT1DEMA9HCRPDEV4FZ210.jpg)
[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Project Dependencies and Environment Loading

- **[Required API Keys]** The project relies on three specific environment variables:
    - `LANGCHAIN_API_KEY`
    - `LANGCHAIN_PROJECT`
    - `OPENAI_API_KEY`
- **[Adding&#32;`python-dotenv`]**
    - The library `python-dotenv` is added to `requirements.txt` to enable the loading of variables from the `.env` file into the runtime environment.
    - This is essential for accessing the stored API keys within Jupyter notebooks or `.py` files.

```text

# requirements.txt
langchain
python-dotenv
```

![requirements.txt file with dependencies](hover-notes-images/screenshot-01M8RCV1GSDKGBMTDK4JDZNBTR.jpg)
[00:10:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

- **[Note on Jupyter Kernels]** `ipykernel` is not added to `requirements.txt` because it is specific to the Jupyter notebook environment and does not need to be part of the general project dependencies.

[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Installing Project Dependencies

- **[Environment Setup]** The speaker activates the virtual environment and runs the installation command to ensure all required libraries are present in the local environment.

```bash
pip install -r requirements.txt
```

![Terminal showing successful installation of requirements](hover-notes-images/screenshot-01M8RCW652XAZN404FTSN9BMZ4.jpg)
[00:11:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

- **[Verification]** The terminal confirms that `langchain` and `python-dotenv` have been successfully installed.

### LangChain Quickstart Overview

- **[Core Components]** The upcoming workflow will utilize the most fundamental elements of the LangChain framework:
    - Prompt templates
    - Models
    - Output parsers
- **[Tooling]** The setup involves working with three main services:
    - **LangChain**: The core framework
    - **LangSmith**: For debugging and monitoring
    - **LangServe**: For deploying applications

![LangChain Quickstart roadmap and components](hover-notes-images/screenshot-01M8RCW653RDXA91VEZJ5T48W1.jpg)
[00:11:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Folder Organization]** To keep the workspace clean, a single root folder will be created for the entire project, with subfolders potentially used for specific endpoints.
- **[Opening the Project in VS Code]** There are two primary ways to open the project folder in the code editor:
    - **Method 1: File Explorer**
        - Right-click on the desired folder in the Windows File Explorer.
        - Select "Open with Code" from the context menu.
    - **Method 2: Command Prompt/Terminal**
        - Navigate to the project directory path using the command prompt.
        - Use the `code` command to launch the editor directly at that location.

```bash

# Example of opening the current directory in VS Code via terminal
code .
```

![VS Code context menu options](hover-notes-images/screenshot-01M8RCX583S5924XCG70P3K3NM.jpg)
[00:00:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

[00:01:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Setting Up the Project Environment

- **[Opening VS Code]** The project directory is opened in VS Code using the terminal command:

```bash
code .
```

![VS Code opened in the LangChain project directory](hover-notes-images/screenshot-01M8RCY0PQFCXSTB2G62EX176E.jpg)
[00:01:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Virtual Environment]** A dedicated virtual environment must be created for the LangChain project.
    - **[Why?]** This ensures that all LangChain-related packages and dependencies are isolated and do not conflict with other projects or global Python installations.

[00:02:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Opening the Terminal in VS Code

- **[Manual Method]** You can open a new terminal through the top menu bar:
    - Click on **Terminal**
    - Select **New Terminal**
- **[Keyboard Shortcut]** To increase efficiency, use the following shortcut:
    - `Ctrl` + \`\` \` \`\` (backtick)
- **[Terminal Shell Options]** Depending on your operating system (Windows, Mac, etc.), you can choose from various terminal profiles:
    - PowerShell
    - Git Bash
    - Command Prompt
    - JavaScript Debug Terminal

![Available terminal shell options in VS Code](hover-notes-images/screenshot-01M8RCYY9J25537R1RP8J275MX.jpg)
[00:02:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

[00:03:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Creating a Virtual Environment with Conda

- **[Command Execution]** A new virtual environment is created using the `conda create` command in the terminal:

```bash
conda create -p venv python=3.10 -y
```

![Creating a virtual environment via Conda terminal](hover-notes-images/screenshot-01M8RD082XS8J1D1R72Y686M8K.jpg)
[00:03:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Command Breakdown]**
    - `-p venv`: Specifies the prefix/path where the environment will be created (in this case, a folder named `venv`).
    - `python=3.10`: Forces the environment to use Python version 3.10.
    - `-y`: Automatically answers "yes" to all prompts during the installation process.
- **[Python Version Selection]**
    - **[Why 3.10?]** It is chosen because most stable libraries are currently compatible with it.
    - **[Note on 3.12]** While Python 3.12 is available, it is still undergoing significant developments and may not yet be as stable for all specific library requirements.

[00:04:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Managing Project Dependencies

- **[Creating requirements.txt]** A file is created to list the specific libraries needed for the project to ensure consistency across different environments.
    - The speaker adds `langchain` to the file as a primary dependency.

```text
langchain
```

- **[Activating the Virtual Environment]** Once the environment (e.g., `venv`) is created, it must be activated in the terminal to ensure that any subsequent installations or executions use the isolated environment rather than the global Python installation.
    - Using Conda, the activation command follows this structure:

```bash
conda activate E:\UDemy Final\Langchain\venv
```

![Terminal command to activate the Conda virtual environment](hover-notes-images/screenshot-01M8RD0Y50YHZYRRCWKF53RDHM.jpg)
[00:05:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Installing Dependencies via requirements.txt

- **[Batch Installation]** Instead of installing packages one by one, all dependencies listed in the `requirements.txt` file can be installed simultaneously using the `-r` flag.

```bash
pip install -r requirements.txt
```

![Terminal output showing package installation from requirements.txt](hover-notes-images/screenshot-01M8RD1R8YFSJHN798DDDFVYWH.jpg)
[00:05:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Automatic Resolution]** Running this command automatically fetches and installs all necessary sub-packages and core components, such as:
    - `langchain`
    - `langchain-core`
    - `langsmith`

### Setting up Jupyter Notebook Kernels

- **[Installing ipykernel]** To ensure that Jupyter Notebooks can interface correctly with a specific virtual environment, the `ipykernel` package must be installed.

```bash
pip install ipykernel
```

- **[Purpose]** `ipykernel` allows the user to select and use the dedicated virtual environment as the active kernel within a Jupyter Notebook file, ensuring the notebook has access to all project-specific libraries.

[00:06:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Virtual Environment Setup Summary

- **[Environment Creation]** The project uses Conda to create an isolated virtual environment with a specific Python version.
    - Command used:

```bash
conda create -p venv python=3.10 -y
```

- **[Project Structure & Dependencies]** The development environment is organized with a `requirements.txt` file to manage necessary libraries.
    - Current dependencies include:
        - `langchain`
        - `ipykernel` (to enable Jupyter Notebook integration)

![requirements.txt file content in VS Code](hover-notes-images/screenshot-01M8RD2KGVEZW1TWMK90FVS031.jpg)
[00:06:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Next Steps]**
    - Creating a `.env` file to securely manage environment variables (like API keys).
    - Transitioning from basic setup to developing end-to-end projects using LangChain.

[00:00:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Important Components of LangChain

- To build Generative AI applications, several key components are used to manage the flow of data and model interactions.
- **[Core Example]** Retrieval Augmented Generation (RAG) is a primary architecture used in these applications.

#### Retrieval Augmented Generation (RAG) Workflow

![RAG workflow diagram showing Load, Split, Embed, and Store stages](hover-notes-images/screenshot-01M8RD54KC63ZZ2R494YJ3J2Z0.jpg)
[00:00:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

- The RAG process follows a specific pipeline to transform raw data into a format suitable for model retrieval:
    - **Load**: Bringing in the initial data/documents.
    - **Split**: Breaking the loaded data into smaller, manageable chunks.
    - **Embed**: Converting those text chunks into numerical vector representations.
    - **Store**: Saving the embeddings into a specialized database for efficient retrieval during the generation phase.

[00:01:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### RAG in Practice: Using External Data Sources

- **[Concept]** RAG allows a Generative AI application to interact with external, unstructured data sources to provide contextually accurate responses.
- **[Example Scenario]** Using a massive collection of PDF files as the primary knowledge base.
    - The user submits a query to the Gen AI application.
    - The application searches through the entire data source (e.g., thousands of PDFs).
    - The relevant information is retrieved to generate the final response.

![RAG workflow with PDF data source and user query interaction](hover-notes-images/screenshot-01M8RD656RV05FTG1H5Y0ARR79.jpg)
[00:01:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

```mermaid
flowchart TD
    A[Data Source: PDF Files] --> B[RAG Pipeline]
    B --> C[Gen AI Application]
    D[User Query] --> C
    C -->|Retrieves context from| B
    C -->|Generates response| D
```

[00:02:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Developing a Generative AI Application with RAG

- **[Goal]** To build an application that allows users to interact with large, unstructured datasets (like a massive collection of PDFs) through natural language conversation.
- **[Process]** The development involves understanding and utilizing specific LangChain components at each step of the pipeline.

#### The RAG Interaction Loop

![Interaction between user query, Gen AI, and data source](hover-notes-images/screenshot-01M8RD6ZPZSCCE8JR2Z1B9QN0Y.jpg)
[00:02:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

- The application facilitates a continuous loop of information exchange:
    - The **User** submits a **Query**.
    - The **Gen AI** application processes the query.
    - The application retrieves relevant context from the **Data Source** (e.g., PDF files).

```mermaid
flowchart LR
    A[Data Source: PDF] --> B[Gen AI Application]
    B --> C[User Query]
    C --> B
    B -->|Retrieves Context| A
```

#### The RAG Development Pipeline

- Before the model can answer, the data must move through a structured pipeline:
    - **Load**: The first step is to ingest the dataset from its various sources.
    - **Split**: Breaking data into smaller chunks.
    - **Embed**: Converting text to vectors.
    - **Store**: Saving vectors in a database.
    - **Retrieve**: Fetching the relevant chunks when a query is made.

[00:03:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Data Ingestion and Splitting in RAG

- **[Data Sources]** RAG applications can ingest a wide variety of data formats:
    - PDF files
    - Excel files
    - JSON files
    - Images
    - Videos
    - URLs
- **Data Ingestion** is considered the most important initial component in the LangChain framework
- **Data Splitting** follows the ingestion phase
    - The purpose is to divide the loaded data into smaller, more manageable chunks for the pipeline to process

```mermaid
flowchart LR
    A[Data Ingestion: Load] --> B[Data Splitting: Split]
    B --> C[Embedding: Embed]
    C --> D[Storage: Store]
```

[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### The Necessity of Data Splitting

- **[The Problem]** LLMs have a limited **context size** (or context window)
    - This is a restriction on how much information the model can process at one time
    - Models like OpenAI, Google Gemini Pro, or open-source models (e.g., Llama 3) all have these constraints
- **[The Solution]** Data must be broken down into smaller pieces
    - Data is converted into text chunks or document chunks
    - This allows the model to selectively pick specific parts of the data to answer a query without exceeding its capacity

![LLM context size limitation](hover-notes-images/screenshot-01M8RD8QR5Q81VS3VKK6BNPY6T.jpg)
[00:04:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

```mermaid
flowchart LR
    A[Large Data Source] --> B[Data Splitting]
    B --> C[Small Text/Document Chunks]
    C --> D[LLM Context Window]
```

[00:05:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Data Splitting as Data Transformation

- **[The Process]** Splitting is essentially a data transformation technique
    - It takes large datasets (which could contain thousands of periods of data) and divides them into smaller text chunks
    - This transformation is the second critical component of the RAG pipeline

### Text Embedding

- **[The Step]** Embedding is the third major stage in the pipeline
- **[Definition]** Text embedding involves taking the entire text and converting it into a different format (vectors) to be processed by the system

[00:06:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Text Embedding and Similarity Search

- **[The Goal]** To enable the system to find relevant information, text must be converted into vectors
    - This transformation is known as **embedding**
- **[Why Vectors?]** Vectors allow for the use of mathematical algorithms to perform **similarity search**
    - **Cosine Similarity** is a key algorithm used to compare vectors
    - By comparing the vectors of a user's query against the vectors of the stored text chunks, the system can identify which chunks have a similar context or meaning
    - This similarity is what allows the system to retrieve the most relevant context for the LLM

![RAG pipeline showing text to vector transformation](hover-notes-images/screenshot-01M8RDAP07RACWM1QF2CCKTFP3.jpg)
[00:06:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

- **[Embedding Providers]** Different models offer different embedding techniques:
    - **OpenAI**: Proprietary embeddings
    - **HuggingFace**: A wide variety of open-source embedding models
    - **Google**: Gemini Pro embeddings

[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Vector Store Database

- **[The Fourth Step]** After text is converted into vectors (embeddings), those vectors must be stored in a specialized system
- **[Why a Vector Store?]** Vectors cannot be kept in a standard local format; they require a dedicated database to facilitate efficient searching and retrieval
- **[Definition]** This specialized database is known as a **Vector Store DB**

![RAG pipeline showing the Vector Store stage](hover-notes-images/screenshot-01M8RDBJ8K7CET5W6MPSQ8S2TJ.jpg)
[00:07:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

- **[Examples of Vector Store DBs]**
    - **FAISS**
    - **Chroma DB**
    - **Astra DB**

```mermaid
flowchart LR
    A[Data Sources] --> B[Data Ingestion/Load]
    B --> C[Data Transformation/Split]
    C --> D[Embedding/Text to Vectors]
    D --> E[("Vector Store DB")]
    E -.-> F[Similarity Search]
    F --> G[Gen AI/LLM]
```

[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Querying the Vector Store

- **[The Interaction]** Once text is stored in the Vector Store DB, it can be queried directly
    - **[The Process]** A user query is compared against the stored vectors using **similarity search**
    - **[The Result]** The response from this search is not the final answer, but rather the **context information** required for the LLM to generate a response

![Flow of query and context information in RAG](hover-notes-images/screenshot-01M8RDCQGZMZH3JS1NK32T65EY.jpg)
[00:08:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Expanding the RAG Pipeline (Module 2)

- **[Transition]** The initial four-step process (Load, Split, Embed, Store) constitutes the first module
- **[Module 2 Components]** The next phase of the pipeline introduces user interaction and prompt management:
    - **User Questions**: Handling real-time queries from the user
    - **Prompt Design**: Creating separate, specialized prompts to guide the LLM in using the retrieved context to formulate an answer

```mermaid
flowchart TD
    subgraph Module_1 [Module 1: Data Ingestion]
        A[Data Sources] --> B[Load]
        B --> C[Split]
        C --> D[Embed]
        D --> E[("Vector Store DB")]
    end

    subgraph Module_2 [Module 2: User Interaction]
        F[User Question] --> G[Similarity Search]
        E -.-> G
        G --> H[Context Information]
        H --> I[Prompt + Context]
        I --> J[LLM]
        J --> K[Final Answer]
    end
```

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Prompt Design and AI Persona

- **[The Role of a Prompt]** A prompt acts as a set of instructions or a message that defines how an AI assistant should behave
    - **[Persona Assignment]** You can use prompts to assign a specific role to the model, such as instructing it to "act as an AI researcher"
- **[Combining Question and Prompt]** In the RAG pipeline, the user's question is not sent alone; it is combined with a prompt template
    - **[The Workflow]** The user question is used to search the vector store for context, and then both the retrieved context and the original question are merged with the prompt to be sent to the LLM

![RAG pipeline overview with prompt and AI assistant components](hover-notes-images/screenshot-01M8RDDDAC2VBKSJYFPTB521T7.jpg)
[00:09:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

```mermaid
flowchart TD
    A[Question] --> B[Retrieve Context from Vector Store]
    B --> C[Combine Question + Context + Prompt]
    C --> D[LLM]
    D --> E[Final Answer]
```

[00:10:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Core Components for Vector Store Querying

To successfully retrieve context information from a vector store, two primary components must be understood:

- **Document Stuff Load Chain**: A component used to handle how retrieved documents are packaged/loaded.
- **Retrieval Chain**:
    - Acts as the interface responsible for querying the vector store database.
    - It essentially encompasses the document stuffing process as part of its workflow.

![RAG workflow components including Retrieval Chain and AI Assistant](hover-notes-images/screenshot-01M8RDF5KDKS804TT120HG9ZEE.jpg)
[00:10:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### The Complete RAG Cycle

- **[The Process]** The entire cycle involves transforming a user query into a final response through the following steps:
    - **Querying**: The user submits a question/query.
    - **Retrieval**: The system searches the Vector Store DB to find data similar to the query within the source documents (e.g., a PDF).
    - **Context Extraction**: The most relevant information (context) is picked up based on that similarity.
    - **Augmentation**: The retrieved context is combined with a specific prompt template.
    - **Generation**: The combined prompt and context are sent to the LLM to generate the final output response.

![The complete RAG cycle workflow](hover-notes-images/screenshot-01M8RDF7PQAK08NYY5AGXDJHTG.jpg)
[00:11:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

```mermaid
flowchart LR
    A[Question] --> B[Retrieve Context from Vector Store DB]
    B --> C[Context Info]
    C --> D[Prompt Template + Context Info]
    D --> E[LLM]
    E --> F[Output Response]
```

- **[Upcoming Topics]**
    - Exploring different types of data sources
    - The mechanics of dividing data into chunks (Data Chunking)

[00:12:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Upcoming LangChain Components

- **Embedding Techniques**
    - Responsible for the process of converting text data into vectors
    - Various techniques will be explored, including those for both open-source models and proprietary ones
- **Vector Databases**
    - Used to store the generated embeddings for efficient retrieval
    - Examples include FAISS, ChromaDB, and AstraDB
- **Retrieval Chain**
    - A critical component used to query the vector database to find relevant context

![Important components of LangChain and RAG workflow](hover-notes-images/screenshot-01M8RDGCTST68G1RNQMK8DD3EE.jpg)
[00:12:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

[00:00:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Data Ingestion

- Also referred to as **Document Loaders** in LangChain.
- The process of loading a dataset from a specific source (e.g., various file types) and converting it into a usable document format for the application.
- This serves as the first step in the RAG pipeline, enabling the transition from raw data to a structured format ready for transformation.

[00:01:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Jupyter Notebook Setup

- **[Kernel Selection]** When working with `.ipynb` files, it is essential to select the correct virtual environment as the kernel
    - This is achieved by installing `ipykernel` within the specific environment
    - This ensures the notebook has access to all project-specific packages (e.g., LangChain)

![High-level overview of RAG components and flow](hover-notes-images/screenshot-01M8RDJ95MGHXG4M6Y8XKX8YJY.jpg)
[00:01:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Utilizing Documentation

- Developing with LangChain requires a habit of frequently reading the official documentation
    - The documentation contains all necessary details and features
    - **[Challenge]** The information can sometimes feel scattered, requiring careful navigation to find specific modules or features

[00:02:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Document Loaders

- Document loaders are the specific tools used for **Data Ingestion**.
- They provide various methods to load data from different types of sources into the application.
- **[Supported Data Sources]** Examples of sources that can be loaded include:
    - Tables
    - CSV files
    - Web-based data
    - Hugging Face datasets
    - Images

![LangChain Document Loaders features table](hover-notes-images/screenshot-01M8RDK6YW1F4MNN05JVTJAX0H.jpg)
[00:02:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:03:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Data Ingestion Techniques

- **[Approach]** While the official LangChain documentation offers an exhaustive list of available loaders, practical development often focuses on a few common types.
- The first technique demonstrated is the **Text Loader**, which is specifically used to load data from `.txt` files.

### Using TextLoader

- To use a text loader, you first need a source file (e.g., a `.txt` file) within your project directory.
- Example setup:
    - Directory: `data_ingestion/`
    - File: `speech.txt`

![Project directory structure showing speech.txt](hover-notes-images/screenshot-01M8RDM46FSS90E3DQQ3XH6JSN.jpg)
[00:04:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:04:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- The `TextLoader` is used to load content from `.txt` files into the application.
- **[Implementation]** To use it, import from the `langchain_community` module.

![TextLoader implementation in a Jupyter Notebook](hover-notes-images/screenshot-01M8RDN2VE5K0BAMG8M6DYH5B5.jpg)
[00:04:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

```python
from langchain_community.document_loaders import TextLoader

loader = TextLoader("speech.txt")

# This allows loading the speech.txt file created in the project directory
```

- **[Note]** The project directory contains various file types for testing, including `.txt`, `.pdf`, and `.xml` files.

### Installing Community Packages

- Because `TextLoader` is part of the community integrations, the `langchain-community` package must be installed.
- **[Workflow]**
    1. Ensure the terminal is active within the correct virtual environment (`venv`).
    2. Add `langchain-community` to the `requirements.txt` file.
    3. Run the installation command via the terminal.

```text
langchain
python-dotenv
ipykernel
langchain-community
```

![Installing requirements in the terminal](hover-notes-images/screenshot-01M8RDN2VEN225RAWQE75Y0JSA.jpg)
[00:05:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- Use the command `pip install -r requirements.txt` in the terminal to install all dependencies at once.

[00:05:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Initializing TextLoader

- **[Importing]** To access document loaders, you must import them from the `langchain_community.document_loaders` module.
- **[Initialization]** Once imported, the loader must be initialized by passing the path to the target file.

```python

# Text Loader
from langchain_community.document_loaders import TextLoader

TextLoader("speech.txt")
```

![Initializing TextLoader with a file path](hover-notes-images/screenshot-01M8RDNYB79TA5VS3Y773CA9H1.jpg)
[00:06:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[File Path]** The path provided to the loader must point to an existing file in the project directory, such as `speech.txt`.
- **[Note]** While the official LangChain website lists many different types of loaders, they are all accessible through the `langchain_community.document_loaders` package.

[00:06:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Loading Document Content

- **[Initialization]** Simply initializing the `TextLoader` creates a loader object at a specific memory location, but it does not yet read the file content.
- **[Execution]** To actually convert the file's text into a usable document, you must call the `.load()` method.

```python

# Text Loader
from langchain_community.document_loaders import TextLoader

loader = TextLoader("speech.txt")

# This converts the file content into a Document object
text_documents = loader.load()

# Display the loaded content
text_documents
```

![Initializing TextLoader in a notebook](hover-notes-images/screenshot-01M8RDPWEZQ56RYT2J31EFDXW6.jpg)
[00:06:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Document Structure]** After calling `.load()`, the resulting object is a list of `Document` objects. Each document contains two key attributes:
    - `page_content`: The actual text extracted from the file.
    - `metadata`: A dictionary containing information about the source (e.g., `{'source': 'speech.txt'}`).

![Structure of a loaded LangChain Document](hover-notes-images/screenshot-01M8RDPWEZJGC261KRWYV9Y500.jpg)
[00:07:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:07:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Reading PDF Files

- **[Importing]** To handle PDF documents, you must import the `PyPDFLoader` from the `langchain_community.document_loaders` module.
- **[Initialization]** The loader is initialized by passing the filename of the target PDF.

```python

# Reading a PDF File
from langchain_community.document_loaders import PyPDFLoader

PyPDFLoader('attention.pdf')
```

![Implementing PyPDFLoader in a notebook](hover-notes-images/screenshot-01M8RDQVM8EKWVZ23XY70PV3NH.jpg)
[00:07:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Example]** In this demonstration, the file `attention.pdf` (a research paper titled "Attention is all you need") is used as the data source.

[00:08:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Resolving PyPDFLoader Dependencies

- **[The Error]** When attempting to load a PDF using `PyPDFLoader`, a `ModuleNotFoundError` may occur if the underlying `pypdf` library is not installed in the environment.

```python

# Reading a PDF File
from langchain_community.document_loaders import PyPDFLoader

PyPDFLoader('attention.pdf')
```

![ImportError: pypdf package not found](hover-notes-images/screenshot-01M8RDRT8H7591EBAV3QGXY23R.jpg)
[00:08:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[The Fix]** To resolve this, add `pypdf` to the project's `requirements.txt` file and run the installation command in the terminal.

```bash
pip install -r requirements.txt
```

- **[Verification]** Once installed, the loader can successfully process the file and return a list of `Document` objects containing the extracted text.

```python

# Loading the documents after dependency installation
loader = PyPDFLoader('attention.pdf')
docs = loader.load()
docs
```

![Successfully loaded Document objects from PDF](hover-notes-images/screenshot-01M8RDRT8H1FCC02FQGD6NAQ5F.jpg)
[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Document Content]** The loaded documents contain the text from the PDF, such as:
    - `page_content`: The extracted text from the research paper.
    - `metadata`: Information regarding the source.

[00:09:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Return Type]** The `load()` method returns a `list` of `Document` objects.
    - Each element in the list represents an individual page from the PDF.
- **[Document Structure]** Each `Document` object consists of two primary attributes:
    - `page_content`: The actual string of text extracted from that specific page.
    - `metadata`: A dictionary containing contextual information, such as the `source` file and the `page` number.

```python

# Checking the structure of the loaded documents
type(docs) # Returns <class 'list'>
type(docs[0]) # Returns langchain_core.documents.base.Document
```

![Inspecting the Document object type in Python](hover-notes-images/screenshot-01M8RDSQC0T96S3YZM41VDE0B4.jpg)
[00:09:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Granularity]** Because the PDF is processed page-by-page, the list contains one `Document` per page (e.g., page 1, page 2, etc.), allowing for precise tracking of where content originated within the source file.

[00:10:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Web-Based Loader

- **[Purpose]** Used to load and read content directly from a given website URL.
- **[Implementation]** The loader is imported from the `langchain_community.document_loaders` module.

```python
from langchain_community.document_loaders import WebBaseLoader
```

![Importing WebBaseLoader in VS Code](hover-notes-images/screenshot-01M8RDTHN3ZT78ZNCRJGJXD1NZ.jpg)
[00:10:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Workflow]**
    - Provide a website URL to the loader.
    - The loader extracts the text content from that specific webpage for use in downstream tasks like text splitting or embedding.

[00:11:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Using WebBaseLoader

- **[Purpose]** To load and extract content from a website URL into LangChain `Document` objects.
- **[Implementation]** The loader is initialized by passing a list of URLs to the `web_paths` parameter.

```python
from langchain_community.document_loaders import WebBaseLoader

# Initializing the loader with a specific website URL
loader = WebBaseLoader(web_paths=["https://lilianweng.github.io/posts/2023-06-23-agent/"])
```

![Initializing WebBaseLoader with a URL](hover-notes-images/screenshot-01M8RDVK3V0F3YG14WJDTZZ39M.jpg)
[00:12:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Potential Issue: USER\_AGENT Warning]** When executing the loader, a warning may appear stating that the `USER_AGENT` environment variable is not set.
    - This variable is used to identify your requests to the website.
    - To avoid this, consider setting the `USER_AGENT` environment variable in your environment configuration.

[00:12:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Loading Multiple URLs with `WebBaseLoader`

- **[Multi-URL Support]** The `web_paths` parameter accepts a sequence of strings, allowing you to pass multiple URLs at once.
    - By providing a list of URLs, the loader can process multiple web pages in one go.

```python
from langchain_community.document_loaders import WebBaseLoader

# Initializing the loader with multiple URLs in a list
loader = WebBaseLoader(web_paths=["https://lilianweng.github.io/posts/2023-06-23-agent/"])
```

- **[Extraction Process]** Once initialized, calling the `.load()` method triggers the content extraction.
    - This returns the full page content for each URL provided in the list.

```python

# Executing the load method to extract content
loader.load()
```

![Executing the load method to extract page content](hover-notes-images/screenshot-01M8RDWD52MYC3Z1CF37ZJH784.jpg)
[00:13:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Resulting Content]** The output contains the text content from the webpage, which can then be used for downstream tasks like text splitting or embedding.

[00:13:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Web Scraping Dependency: BeautifulSoup

- **[Requirement]** When using loaders designed for web scraping (like `WebBaseLoader`), the `beautifulsoup4` library is a necessary dependency.
- **[Installation]** To ensure the environment can handle scraping tasks, add `bs4` to the `requirements.txt` file and install it.

```text

# Adding dependency to requirements.txt
langchain
python-dotenv
ipykernel
langchain_community
bs4
```

![Adding bs4 to requirements.txt](hover-notes-images/screenshot-01M8RDXDANATEX54CBGKMCN899.jpg)
[00:13:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Verification]** After updating the requirements file, run the installation command in the terminal to sync the environment.

```bash
pip install -r requirements.txt
```

[00:14:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Targeted Content Extraction with `bs_kwargs`

- **[Problem: Excessive Data]** By default, `WebBaseLoader` extracts all text content from a webpage, including elements like posts, archives, search bars, tags, and footers.
- **[Solution: CSS Selectors]** You can use the `bs_kwargs` parameter to specify exactly which HTML classes you want to extract.
    - This is done by passing a dictionary to `web_paths` that contains the desired CSS selectors.

![WebBaseLoader initialization with bs_kwargs dictionary](hover-notes-images/screenshot-01M8RDY9SA8Y58DDGBKR0YDV5Y.jpg)
[00:15:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Example Scenario]** If you only want specific parts of a blog post, you can target classes such as:
    - `post-title` for the heading
    - `post-content` for the main body text
    - `post-header` for the top section

```python

# Example structure for passing specific classes via bs_kwargs
loader = WebBaseLoader(
    web_paths=["https://lilianweng.github.io/posts/2023-06-23-agent/"],
    bs_kwargs={"parse_only": "..."} # The speaker begins to demonstrate the dictionary format
)
```

![Code snippet showing bs_kwargs dictionary implementation](hover-notes-images/screenshot-01M8RDY9SBRE183X6B5QY9Q7QG.jpg)
[00:15:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:15:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Implementing Targeted Extraction with `SoupStrainer`

- **[Implementation]** To extract only specific parts of a webpage, use the `bs_kwargs` parameter in `WebBaseLoader` combined with `bs4.SoupStrainer`.
- **[Using&#32;`SoupStrainer`]** By importing `bs4` and using `bs4.SoupStrainer`, you can define a filter for specific HTML classes to be parsed.

![Implementing WebBaseLoader with SoupStrainer](hover-notes-images/screenshot-01M8RDZJTE4RTEHFN170H4HHNB.jpg)
[00:15:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

```python
from langchain_community.document_loaders import WebBaseLoader
import bs4

# Define the classes we want to extract
loader = WebBaseLoader(
    web_paths="https://lilianweng.github.io/posts/2023-06-23-agent/",
    bs_kwargs=dict(
        parse_only=bs4.SoupStrainer(
            class_=['post-title', 'post-content', 'post-header']
        )
    )
)
```

![WebBaseLoader using SoupStrainer for specific classes](hover-notes-images/screenshot-01M8RDZJTEVKVV01DRD5BNDS36.jpg)
[00:16:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Targeted Classes]** In the example, the loader is configured to retrieve only elements with the following classes:
    - `post-title`
    - `post-content`
    - `post-header`
- **[Benefit]** This approach ensures that only the desired information is retrieved from the URL, filtering out irrelevant webpage elements automatically.

[00:16:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Data Cleaning during Web Loading

- **[Cleaning with BeautifulSoup]** By using the `parse_only` parameter with `SoupStrainer`, you can extract only the specific HTML elements required, effectively cleaning the data as it is loaded.
    - This process helps remove unwanted noise like excessive newlines (`\n`) or irrelevant metadata.

![WebBaseLoader output showing cleaned content](hover-notes-images/screenshot-01M8RE0GYB09T6VKQPVMSWX6NM.jpg)
[00:16:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

```python
loader = WebBaseLoader(
    web_paths=["https://lilianweng.github.io/posts/2023-06-23-agent/"],
    bs_kwargs=dict(parse_only=bs4.SoupStrainer(
        class_=("post-title", "post-content", "post-header")
    ))
)
```

### Introduction to Research-Based Ingestion

- **[RAG Context]** Data ingestion techniques often rely on foundational research, such as the "Attention is all you need" paper, which introduced the Transformer architecture.
- **[Next Steps]** Exploring different data ingestion methods is essential for building effective RAG systems.

[00:17:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Using arXiv as a Data Source

- **[Requirement]** To interact with and load data directly from the arXiv repository, the `arxiv` Python package must be installed.
- **[Installation Process]**
    - Update the `requirements.txt` file to include `arxiv`.
    - Run the installation command in the terminal:

```bash
pip install -r requirements.txt
```

![arXiv paper page showing metadata and abstract](hover-notes-images/screenshot-01M8RE16AARBKVBPCT812JK4T9.jpg)
[00:17:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:18:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Using ArxivLoader for Precise Paper Retrieval

- **[Initialization]** To load a specific research paper, use the `ArxivLoader` and provide the unique arXiv ID as the search query.
- **[Example Workflow]**
    - Search for the paper (e.g., "Attention is all you need") to find its ID (e.g., `1605.08386`).
    - Pass this ID into the `query` parameter of the `ArxivLoader`.
    - Use `load_max_docs` to limit the number of documents retrieved.

```python
from langchain_community.document_loaders import ArxivLoader

docs = ArxivLoader(query="1605.08386", load_max_docs=2).load()
```

- **[Parameters]**
    - `query`: The specific arXiv ID or search term.
    - `load_max_docs`: Limits the number of documents returned to prevent overwhelming the context window.

[00:19:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Resolving Dependency Errors

- **[Problem]** An `ImportError` occurs when a required package is missing from the environment.
    - Example error: `ImportError: PyMuPDF package not found, please install it with 'pip install pymupdf'`
- **[Solution]** Install the missing dependency using `pip` in the terminal.

```bash
pip install pymupdf
```

![ImportError for PyMuPDF package](hover-notes-images/screenshot-01M8RE2XMM0WFJBJR6HZQVQ0SW.jpg)
[00:19:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Successful Document Loading with ArxivLoader

- After resolving dependencies, the `ArxivLoader` can successfully retrieve and load content from research papers.
- The loaded document contains the full text of the paper, which can then be used for downstream tasks like RAG.

```python
from langchain_community.document_loaders import ArxivLoader

docs = ArxivLoader(query="1706.03762", load_max_docs=2).load()
```

![Successfully loaded Arxiv document content](hover-notes-images/screenshot-01M8RE2XMMEN4TZS6858W34QS0.jpg)
[00:20:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:20:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Using Wikipedia as a Data Source

- **[Overview]** LangChain offers specialized document loaders for various sources like Excel, CSV, and Wikipedia.
- **[Installation]** To use the Wikipedia loader, the `wikipedia` package must be installed via terminal.

```bash
pip install wikipedia
```

- **[Implementation]** Use the `WikipediaLoader` from `langchain_community.document_loaders` to search for and load content based on a query.

```python
from langchain_community.document_loaders import WikipediaLoader

docs = WikipediaLoader(query="Generative AI", load_max_docs=2).load()
```

- **[Parameters]**
    - `query`: The topic or search term used to find information (e.g., "Generative AI").
    - `load_max_docs`: Limits the number of Wikipedia articles retrieved.

[00:21:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Inspecting WikipediaLoader Output

- **[Output Structure]** When using the `WikipediaLoader`, the resulting `docs` object contains `Document` objects with two primary components:
    - `page_content`: The actual text retrieved from the Wikipedia article.
    - `metadata`: Additional information, such as the `page_url` where the information was sourced.

![WikipediaLoader output showing page content and metadata](hover-notes-images/screenshot-01M8RE50XZYKMGGPQD2FES388J.jpg)
[00:21:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

```python
from langchain_community.document_loaders import WikipediaLoader

docs = WikipediaLoader(query="Generative AI", load_max_docs=2).load()
print(docs)
```

### Using APIs for Data Loading

- **[Concept]** While many loaders access public, free data (like Wikipedia), some specialized loaders require an API to access specific services.
- **[Example]** A `WeatherDataLoader` would be used to fetch real-time weather information.
    - **[Requirement]** Such loaders typically require an API key to authenticate and access the weather service data.

---

[00:22:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Summary of Document Loaders

- **[Overview]** LangChain includes a vast array of document loaders designed to ingest data from many different sources.
- **[Recommendation]** Users should explore the official documentation to find the most suitable loader for their specific data source.

### Next Steps: Document Processing

- Once documents are successfully loaded using the various loaders, the next phase involves processing and explaining the content of those documents.

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Data Transformation in LangChain

- **[Concept]** After data ingestion (loading documents), the next step is data transformation.
- **[The Goal]** To convert large documents into smaller, manageable chunks of text.
- **[Why chunking is necessary]**
    - Every Large Language Model (LLM) has a specific limitation regarding its context size.
    - Dividing documents into smaller chunks ensures the content can be processed within the model's constraints.

![RAG workflow showing data ingestion, transformation, and vector storage](hover-notes-images/screenshot-01M8RE6DNQF70APHHGVFH66AQ7.jpg)
[00:00:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

[00:01:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Text Splitting from Documents

- **[Loading a PDF]** To begin the transformation process, a PDF file must first be loaded into the application.
    - **[Example]** Using `PyPDFLoader` to ingest a file named `attention.pdf`.

![Loading a PDF file with PyPDFLoader](hover-notes-images/screenshot-01M8RE78EQH7PTDWP7N02B2V6N.jpg)
[00:01:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader('attention.pdf')
docs = loader.load()
docs
```

- **[The Transformation Goal]** Once the document is loaded, the next step is to convert the raw PDF content into text and then split that text into smaller chunks.

### How to Recursively Split Text by Characters

- **[Method]** One technique for data transformation is to take all the loaded documents and recursively split the text based on characters.

![Introduction to recursive character splitting technique](hover-notes-images/screenshot-01M8RE78ERSRZP6V917ARQD7XT.jpg)
[00:01:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

[00:02:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Installing Text Splitters

- **[Requirement]** To use different text splitting techniques, the `langchain-text-splitters` library is required.
- **[Installation Method]** The library can be installed by adding it to the `requirements.txt` file and running the installation command in the terminal.

```text
langchain
python-dotenv
ipykernel
langchain_community
pypdf
bs4
arxiv
pymupdf
wikipedia
```

- **[Terminal Workflow]**
    - The terminal can be opened via the VS Code menu (Terminal > New Terminal).
    - A faster way to toggle the terminal is using the keyboard shortcut `Ctrl + ^` (Control + Backspace/Tilde).

### Importing Text Splitters

- Once the installation is complete, the library can be imported into the notebook to begin the text splitting process.

```python
from langchain_text_splitters import ...
```

[00:03:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Recursive Character Text Splitting

- **[Implementation]** To split text into manageable pieces, use the `RecursiveCharacterTextSplitter` class.

![Importing RecursiveCharacterTextSplitter in a notebook](hover-notes-images/screenshot-01M8RE9G58CQWASFNRE2686DW7.jpg)
[00:03:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter
```

- **[Configuring the Splitter]** When initializing the splitter, two primary parameters control how the text is divided:
    - `chunk_size`: Defines the maximum number of characters (or tokens, depending on the splitter) in each chunk.
    - `chunk_overlap`: Defines the number of characters that overlap between two adjacent chunks. This helps preserve semantic context that might otherwise be lost at a hard split point.

![Configuring chunk_size and chunk_overlap](hover-notes-images/screenshot-01M8RE9G581ACMR9V5T8ZTMJYM.jpg)
[00:03:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50
)
```

- **[Parameter Details]**
    - `separators`: A list of strings used to split the text (defaults to a set of common characters like newline, space, etc.).
    - `is_separator_regex`: A boolean indicating if the separators should be treated as regular expressions.
    - `**kwargs`: Additional arguments allowed by the underlying splitter.

[00:04:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Configuring Recursive Character Text Splitting

- **[Parameter Tuning]** To control how the text is divided, two key parameters are used within the `RecursiveCharacterTextSplitter`:
    - `chunk_size`: The maximum number of characters allowed in each individual chunk (e.g., 500 characters).
    - `chunk_overlap`: The number of characters that overlap between consecutive chunks (e.g., 50 characters). This helps preserve context that might otherwise be lost at the split point.

![Configuring chunk size and overlap in RecursiveCharacterTextSplitter](hover-notes-images/screenshot-01M8READK37SVE37XH3XBXA0VT.jpg)
[00:04:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
```

- **[Creating Document Objects]** After defining the splitter, the `create_documents` method is used to perform the actual transformation.
    - This method takes the raw text data (e.g., from the `docs` variable) and returns a list of structured `Document` objects.

![Using create_documents method with the text splitter](hover-notes-images/screenshot-01M8READK38PH3KAFJ4PG3N4ZB.jpg)
[00:04:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
text_splitter.create_documents(docs)
```

- **[Resulting Output]** The output of this process is a list of documents, which can then be used in subsequent stages of the RAG pipeline, such as vector storage.

[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Troubleshooting `create_documents` Error

- **[The Error]** When attempting to use `create_documents` on a list of documents, a `TypeError` is raised.

![TypeError: expected string or bytes-like object](hover-notes-images/screenshot-01M8REAYYKMSTVDPNJZVB9BY4X.jpg)
[00:05:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```text
TypeError: expected string or bytes-like object
```

- **[Root Cause]** The function `create_documents` expects the input to be a string or a bytes-like object, but it is being passed a list of Document objects.
    - Checking the type of the first element in the list reveals it is a `langchain_core.documents.base.Document` object.

```python

# Checking the type of the documents list
type(docs[0])

# Output: langchain_core.documents.base.Document
```

- **[Key Distinction]**
    - `create_documents`: Use this when you have raw text (strings) that you want to turn into a list of Document objects.
    - `split_documents`: Use this when you already have a list of Document objects (e.g., from a `TextLoader`) and you want to split them into smaller chunks.

[00:06:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Splitting Existing Documents

- **[Using&#32;`split_documents`]** Instead of passing raw text to `create_documents`, you can pass a list of existing `Document` objects directly to `split_documents`.

```python
final_documents = text_splitter.split_documents(docs)
```

- **[Verifying the Output]** The resulting `final_documents` is a list of new `Document` objects, each containing a portion of the original content.

```python
print(final_documents[0])
print(final_documents[1])
```

- **[The Role of&#32;`chunk_overlap`]** The overlap parameter ensures that information at the boundary of a split is repeated in the subsequent chunk.
    - For example, if the text contains "University of Toronto", this phrase might appear at the end of `final_documents[0]` and again at the beginning of `final_documents[1]`.
    - This prevents the loss of context that occurs when a sentence or meaningful phrase is cut in half without any surrounding information.

![Inspecting split document content and overlap](hover-notes-images/screenshot-01M8REBV8EQE0Q5GHBM2MXXSZD.jpg)
[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

[00:07:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Mechanism]** The `RecursiveCharacterTextSplitter` works by recursively splitting text based on a hierarchy of characters.
- **[Context Preservation via Overlap]** The `chunk_overlap` parameter is used to repeat a specific number of characters from the end of one chunk at the beginning of the next.
    - For example, with a `chunk_overlap` of 50, the last 50 characters of one chunk will appear again at the start of the subsequent chunk.
    - This ensures that information at the split boundary is not lost and that the context remains intact for the LLM.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
final_documents = text_splitter.split_documents(docs)
```

- **[Workflow Example]** The speaker demonstrates preparing a new dataset by copying a file named `speech.txt` into a new data directory to facilitate the next steps of the ingestion process.

[00:08:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Extracting Content]** Calling the `.load()` method on a loader instance extracts the raw content from the source file and returns it as a list of `Document` objects.

```python
loader = TextLoader('speech.txt')
docs = loader.load()
```

![TextLoader initialization and loading content](hover-notes-images/screenshot-01M8REDQDZ3QME7BZ89HT3FKGT.jpg)
[00:08:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[The&#32;`Document`&#32;Object]** When a loader is executed, the default return type is a `Document` object. This object encapsulates the text content and associated metadata.
- **[Comparison: LangChain vs. Native Python]** While LangChain uses loaders to create `Document` objects, standard Python can read file content using the `with open()` pattern.

```python

# Standard Python file reading
with open('speech.txt') as f:
    speech = f.read()
```

| Feature | LangChain `TextLoader.load()` | Native Python `open().read()` |
| --- | --- | --- |
| **Return Type** | List of `Document` objects | A single string |
| **Metadata** | Included automatically | Not included |

[00:09:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Splitting Raw Text with `RecursiveCharacterTextSplitter`-

- **[Extracting Raw Text]** Instead of using a LangChain loader that returns `Document` objects, the speaker reads the file content directly into a string variable using native Python.

```python
with open('speech.txt') as f:
    speech = f.read()
```

- **[Configuring the Splitter for Small Elements]** Because the text contains many various elements, the speaker chooses a smaller `chunk_size` to ensure more granular processing.

```python
text_splitter = RecursiveCharacterTextSplitter(chunk_size=100, chunk_overlap=20)
final_documents = text_splitter.split_text(speech)
```

- **[Method Choice:&#32;`split_text`&#32;vs&#32;`split_documents`]**
    - `split_text` is used when the input is a raw string.
    - `split_documents` would be used if the input were a list of LangChain `Document` objects.

[00:10:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Converting Text to LangChain Documents

- **[The Importance of Document Objects]** Before converting text into vectors for a vector database, it is best practice to first transform raw text into LangChain `Document` objects.
    - This ensures the data has the necessary features and metadata support required by LangChain workflows.
- **[Using&#32;`create_documents`]** The `create_documents` method is used to take a list of strings (the split text) and wrap them into `Document` objects.

```python

# Assuming text_splitter is a RecursiveCharacterTextSplitter

# and speech is the raw string from the file
text_documents = text_splitter.create_documents([speech])

print(text_documents)
```

![Converting text to LangChain Document objects](hover-notes-images/screenshot-01M8REFM4Y9KM5TCY47MDDVZJK.jpg)
[00:11:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Resulting Type]** Executing `create_documents` returns a list of `Document` objects rather than simple strings.

```python

# Output example
[Document(page_content='...')]
```

![Output of create_documents showing Document objects](hover-notes-images/screenshot-01M8REFM4Z9SCNC6HFC5BV88XR.jpg)
[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

[00:11:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Adjusting Chunk Size for Granularity

- **[The Impact of Small Chunk Sizes]** Setting an extremely low `chunk_size` (e.g., 10) results in highly fragmented text where even single sentences are broken apart, losing all semantic meaning.

```python

# Experimenting with a very small chunk size
text_splitter = RecursiveCharacterTextSplitter(chunk_size=10, chunk_overlap=20)
text_documents = text_splitter.create_documents([speech])

print(text_documents[0].page_content)

# Output might be: "The world"
```

- **[Finding the Right Balance]** Increasing the `chunk_size` allows more continuous text to be captured in a single `Document` object, which is necessary for the LLM to understand the context.

![Comparing small vs larger chunk size outputs in VS Code](hover-notes-images/screenshot-01M8REGVVWBGZFAMFAA7VGRFS4.jpg)
[00:11:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Observation of Chunk Content]**
    - With a `chunk_size` of 10, the first document might only contain a few words.
    - With a larger `chunk_size` (e.g., 100 or more), the document captures full phrases or sentences, such as: "The world must be made safe for democracy. Its peace must be planted upon the tested foundations of..."

By iterating on the `chunk_size`, one can find the optimal granularity that balances the number of chunks with the amount of context preserved in each.

[00:12:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Verifying Output Type with `RecursiveCharacterTextSplitter`-

- **[Identifying String Output]** When using `split_text` instead of `create_documents`, the resulting elements are standard Python strings, not `Document` objects.
    - This is verified by checking `type(text[0])`.

```python
type(text[0])

# Output: <class 'str'>
```

![Verifying that split_text returns strings instead of Document objects](hover-notes-images/screenshot-01M8REHJ1MBD6WJHCB8S54HGS0.jpg)
[00:12:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Distinction Summary]**
        - `split_text` $\rightarrow$ Returns `str` (no metadata support).
        - `create_documents` $\rightarrow$ Returns `Document` objects (includes metadata).

### Upcoming Splitting Techniques

- Beyond the recursive character method, other ways to split data include:
        - Splitting by specific characters
        - Splitting by Markdown headers
        - Other specialized structural splitting methods