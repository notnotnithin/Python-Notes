# Python Prerequisites Continued: Part 1 of 5

← Previous · [Index](./Python-Prerequisites-Continued.md) · [Next →](./Python-Prerequisites-Continued-Part-02.md)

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

![Function using return within a loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R703WP8ZG1FSMWY47W0KE4.jpg)
[00:01:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

    - If `square(3)` is called, the output is just `0`
    - Even though the loop is intended to iterate through `range(3)`, the function returns `0**2` and terminates before reaching the next elements
    - To achieve iterator-like behavior where we can traverse all elements, we need a different approach (generators using `yield`)

![Output of square(3) showing only the first value](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R703WPXT7FENGWQA44XR4S.jpg)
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

![Generator function using yield instead of return](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7137TP1M1GBBJR5CRFBQG.jpg)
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

![Iterating through the generator object with a for loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7137T8P471KBDJN1FD5Z1.jpg)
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

![Generators providing lazy evaluation by generating values on the fly](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R725FQMNVWYANJXBWZAM4Q.jpg)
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

![Storing a generator object in a variable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R72XFCS6SYA5C585K84Y7Q.jpg)
[00:04:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

- Each call to `next()` advances the generator to the next `yield` statement and returns that value
- This allows for manual control over when the next value is produced

[00:04:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Exhausting a generator

- If `next()` is called on a generator object that has no more elements to yield, Python raises a `StopIteration` error

![StopIteration error when generator is exhausted](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R73THWZ6K9B7YZENHM0C9F.jpg)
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

![Generator yielding multiple distinct values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R73THX3AMAPSHT8ARA576K.jpg)
[00:05:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

[00:05:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Consuming a generator object

- When a generator function is called, it does not execute the code immediately but returns a generator object at a specific memory location
- **[Method 1]** Manual retrieval with `next()`:
    - You can step through the generator one value at a time by calling `next()` on the generator variable
    - Each call returns the value from the corresponding `yield` statement
    - Once all `yield` statements have been executed, any subsequent call to `next()` will raise a `StopIteration` error

![Generator object returned by calling the function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R74Q4AVMA4WGBTHP1AE250.jpg)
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

![Practical example of using generators for large files](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R75MC0ST1528ZTC1CKTZ73.jpg)
[00:07:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

[00:07:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Implementation: Reading Large Files with Generators

- To read a file efficiently, use a generator function that yields each line individually
- **[Why?]** This avoids loading the entire file content into memory, processing only one line at a time
- **[Implementation Details]**
    - Use the `with open(...)` context manager to ensure the file is properly closed after reading
    - Iterate through the file object using a `for` loop
    - Use `yield line` to return the current line to the caller while pausing the function state

![Generator implementation for reading large files line by line](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R76JVBXSVBG7WQZZXGWSS4.jpg)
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

![Creating a large_file.txt for testing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R77G3Z9ZTZFE2VRQGD2H1H.jpg)
[00:09:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

[00:09:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062737#overview)

### Executing the `read_large_file` Generator

- **[Demonstration]** Calling the generator function with the path to the newly created `large_file.txt` allows for line-by-line processing
    - Using `print(line.strip())` within a loop ensures each line is displayed cleanly without extra whitespace
- **[Efficiency Observation]** The execution is extremely fast because the generator only retrieves one line at a time
    - **[Key Benefit]** The entire contents of the large file are never stored in memory simultaneously, which is the primary advantage of this approach

![Executing the read_large_file generator loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R78CJC0641MM5RNRYQ3PDP.jpg)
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

![Definition of Python decorators in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R79ZWM4S34YT9ZHQP82622.jpg)
[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Prerequisites for Understanding Decorators

To fully grasp how decorators work, two foundational concepts must be understood first:

- Function copy
- Closures

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Function Copy

- To understand decorators, one must first understand how functions can be treated as objects
- **[Function Copy]** A function can be assigned to a variable, allowing that variable to act as a reference to the original function

![Defining a welcome function in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7AWGDNCQW2TDQW35J899R.jpg)
[00:01:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

```python

# function copy
def welcome():
    return "Welcome to the advanced python course"
```

- Assigning the function to a variable:
    - By setting `welcome_var = welcome`, the variable `welcome_var` now holds a reference to the `welcome` function
    - Calling the variable `welcome_var()` will execute the original function logic

![Assigning a function to a variable and executing it](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7AWGE9840KSEQDVMQ9V34.jpg)
[00:01:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

### Persistence of Function Copies

- When a function is copied to a variable, the variable becomes a reference to that function object
- **[Key Insight]** Deleting the original function definition does not destroy the function if a reference is still held by another variable

![Demonstrating function persistence after deletion](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7BT9JQZ0SWYMRKQXW0RZ4.jpg)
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

![Defining a nested function for closures](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7DMTA0H1372ERYHN1Q71B.jpg)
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

![Implementing a parent function that returns a sub-function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7EVG9A3DAVPBV3Q745XXE.jpg)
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

![NameError when calling an undefined function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7EVG9CGXEABHX14GR6ATF.jpg)
[00:05:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- Once the parent function is correctly called, it returns the sub-function, which can then be executed to produce the desired output.

![Successful execution of the returned sub-function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7EVGA0QSJSKH0DTD2R5XZ.jpg)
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

![Implementation of a closure returning a sub-function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7FF955W3PQEEKPH5WECJZ.jpg)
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

![Nested function accessing parent scope variables](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7FF9610CBB792QFYJQQ44.jpg)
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

![Implementation of a closure with a parent scope variable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7GQK81H23GRD752Y71T2R.jpg)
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

![Modifying parent function to accept a message for the closure](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7GQK8A3X10Q4FXM87KV4A.jpg)
[00:08:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Common Error] TypeError**
    - Passing an argument to the parent function when it is defined to take zero positional arguments causes a `TypeError`.
    - Example: `main_welcome("Welcome everyone")` fails if `main_welcome()` is defined without parameters.

```python

# This results in a TypeError:

# TypeError: main_welcome() takes 0 positional arguments but 1 was given
main_welcome("Welcome everyone")
```

![TypeError when passing an argument to a zero-argument parent function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7GQK87H8XKPVPYJWPDC2D.jpg)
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

![Passing a function as an argument to a closure](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7HB0QK6DW3A5MYAS53MCV.jpg)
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

![Calling the passed function inside the nested sub-function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7HB0SS3N6S3ECEH0BQ61N.jpg)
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

![Executing the closure with a custom message passed through the parent function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7J9GTF6XTK4YJDSTAVJBX.jpg)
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

![Code attempting to pass the len function to the closure](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7K535BKQRVTA9M6ZNNYG4.jpg)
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

![Traceback showing the TypeError: 'int' object is not callable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7K53506FFCYFTVDVPN871.jpg)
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

![Modified closure to accept both a function and a list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7M3Z35EYXZ1EJT80Z7QGP.jpg)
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

![Successful execution of the closure with injected list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7M3Z4WDT8E458WWJ8W3HQ.jpg)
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

![Manual decorator construction using closure structure](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7N0MARB738M43HE6Z3VPB.jpg)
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

![Execution output showing the closure wrapping the custom function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7NZHVYHNQ1S3SBQZCYR20.jpg)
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

![Applying the decorator symbol to a function definition](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7Q55JX0HHJ2SZN1MEM9XV.jpg)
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

![Implementation of a basic decorator with a nested wrapper function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7RS936YTMN2F4ARTRHX9W.jpg)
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

![Applying @my_decorator to the say_hello function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7SYEYW75X07J5D3RGEQQX.jpg)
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

![Implementation of a decorator that accepts arguments using *args and **kwargs](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7TM8YH80ACAKWFTZX3DP1.jpg)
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

![Nested structure of a decorator factory](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7VFWETJ22V5CDYT397JKS.jpg)
[00:19:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062771#overview)

- **[Applying the Decorator]** When using a decorator that requires arguments, the syntax involves calling the outer function with the desired value before the `@` symbol.

```python
@repeat(3)
def say_hello():
    print("Hello")
```

![Applying the @repeat(3) decorator to say_hello](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7VFWESVHCCS3TP85ZGZGE.jpg)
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

![Execution output of say_hello decorated with repeat(3)](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7WC99HRDZSG10VH82R1W0.jpg)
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

![Summary of decorator functionality and topics covered](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7WB7CWF9YNECYHKB9P5CE.jpg)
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

![NumPy overview in Jupyter Notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7XM5ZKJCKWHNZF90273T3.jpg)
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

![Installing NumPy via pip in a Jupyter Notebook cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R7YHZDHR8C6N572H922Q8R.jpg)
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

![Creating a 1D NumPy array from a list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R80DFNVAXJ66S54FWE4DM6.jpg)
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

![Checking the shape of a 1D array](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R80DFND897XWZZQ9T4E5ZV.jpg)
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

![TypeError when calling .shape as a function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R81E5MMHY5BCKGM7TBPQ40.jpg)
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

![Correct usage of the reshape method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R827ZHJ0KTWE9317BH66C8.jpg)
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

![Output of a reshaped 2D array](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R827ZHRK24C75V4K321YSN.jpg)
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

![ValueError when reshaping with mismatched element count](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R835J4DBVQ3TRAXPA56P83.jpg)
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

![Creating a 2D array with nested lists and checking its shape](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8421018178KTVQ7GMRQ2T.jpg)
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

![Documentation for np.arange function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R85AS3EWD3JVAKAHAX79BS.jpg)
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

![Documentation and parameters for np.ones()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R85Z4S54QB610D6343T1AP.jpg)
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

![Identity matrix created with np.eye(3)](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8787V79P8AJTSVTGE80PB.jpg)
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

![Summary of NumPy array attributes and their outputs](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8787VKE064AKW6SQCVZAP.jpg)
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

![NumPy array attributes and platform-dependent output](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R88135DKPMZAW8C61ZR6FB.jpg)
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

![Code demonstrating element-wise addition of two NumPy arrays](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R88WMF7YDMMC0HAK42K9RD.jpg)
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

![Element-wise arithmetic operations in NumPy](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R89VBY9FNV3JHNC2ZHJCCE.jpg)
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

![Implementing square root using np.sqrt() on a NumPy array](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8AR0JGPSXVQYWK9J5AKRZ.jpg)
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

![Implementation of various NumPy universal functions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8BR98XJFPY700WZK0YY4H.jpg)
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

![Output of a 2D NumPy array showing rows and columns](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8DBQWCMMYDZJNSTH9ANQ0.jpg)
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

![Accessing an element using row and column indexing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8EK8QVCQHF9T3V6X45ZK3.jpg)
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

![Code showing arr00 to access the first element](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8EK8QH0MY38X3KYBDTAZW.jpg)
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

![Slicing rows and columns to extract a sub-array](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8F8H71ET8ACVZWG3QWTY7.jpg)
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

![Output of slicing the first two columns of a 2D array](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8G2VX2HB3B0916GN2SACZ.jpg)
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

![Slicing a 2D array with row and column ranges](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8GZK2FNBXA7HKK2730YVP.jpg)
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

![Code demonstrating how to assign a new value to a specific array element](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8HX2J1BVJT5D7R6DQ0B94.jpg)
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

![Implementation of data normalization using NumPy](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8KQ0DE3C9FXB0WRZS90NT.jpg)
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

![Calculating mean, median, standard deviation, and variance](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8KQ0DC1YF3FZPCB7CBWYS.jpg)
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

![Logical comparison on a NumPy array resulting in a boolean array](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8MNFV6X54CY6Q2ZQ3TEGZ.jpg)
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

![Filtering elements greater than 5 using boolean indexing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8NMFSRVMT8TBXNDRXA6N1.jpg)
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

![ValueError when using 'and' with multiple array conditions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8NMFSRRJZV7F4EA713GD7.jpg)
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

![Correct usage of bitwise AND with parentheses in NumPy](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8PKJC8FGZ7FWNE6YYQGD2.jpg)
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

![Pandas definition and primary data structures](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8QR8NSSH9HZAAKD26505Y.jpg)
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

![Terminal showing installation of packages from requirements.txt](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8SVQBF3J5PQ4G62HPZQG0.jpg)
[00:02:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Process]** The terminal will automatically check and install the necessary libraries (e.g., NumPy, Pandas)
- Once the installation process completes, the libraries are available for use in your Python environment

### Verifying Pandas Installation

- After installation, you can confirm the library is ready by attempting to import it in your notebook

```python
import pandas as pd
```

![Importing pandas as pd in a notebook cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8SVQBF5T74P47M0BVBNCF.jpg)
[00:03:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Note]** Using `as pd` is a common convention that provides a shorter alias for the library.

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Pandas Series

- A one-dimensional object that can hold any data type
- **[Analogy]** It is similar to a single column in a table

![Definition of Pandas Series](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8TPPQ10HEAX3ZNVC1GEMA.jpg)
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

![Creating a Pandas Series from a list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8TPPQGMDPFZRK6FTSXMH5.jpg)
[00:03:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Key Details]**
    - `import pandas as pd`: Imports the library using the standard `pd` alias to simplify syntax.
    - `pd.Series(data)`: The `Series` function is a constructor that takes a data structure (like a list) and converts it into a Pandas Series object.

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

---

← Previous · [Index](./Python-Prerequisites-Continued.md) · [Next →](./Python-Prerequisites-Continued-Part-02.md)
