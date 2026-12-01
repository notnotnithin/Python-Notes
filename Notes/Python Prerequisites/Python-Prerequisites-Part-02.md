# Python Prerequisites: Part 2 of 9

[← Previous](./Python-Prerequisites-Part-01.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-03.md)

## Introduction to Operators

- Operators are used to perform various types of operations in Python
    - This includes mathematical operations
    - This includes logical operations
- **[Why use them?]** Because writing any functional Python code requires the ability to manipulate data and evaluate conditions through these operations.

### Video Roadmap: Operators

![Video outline for Python operators](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWTN5SHXHARW51RK89NV7M.jpg)
[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

- **Introduction to Operators**
- **Arithmetic Operators**
        - Addition
        - Subtraction
        - Multiplication
        - Division
        - Floor Division
        - Modulus
        - Exponentiation
- **Comparison Operators**
        - Equal to
        - Not equal to
        - Greater than
        - Less than
        - Greater than or equal to
        - Less than or equal to
- **Logical Operators**
        - AND
        - OR
        - NOT
- **Practical Examples and Common Errors**

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### Arithmetic Operations

- **[Jupyter Notebook Shortcut]**
    - Press `Esc` then `A` to automatically add a new cell above the current one.
- **Basic Arithmetic Example**
    - Creating variables and performing addition.
    - **Example Implementation**

```python

## Arithmetic Operation
a = 10
b = 15
result = a + b
print(result)
```

![Arithmetic operation code in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWVJEKCC054WAR6YECA8EJ.jpg)
[00:01:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

- The output of the code above is `25`.

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### Additional Arithmetic Operations

- Building on previous addition examples, other basic operations can be performed using different operators
- **[Examples of operations]**
    - Subtraction: `a - b`
    - Multiplication: `a * b`
    - Division: `a / b`
    - Floor Division: `a // b` (uses a double slash)

![Implementing various arithmetic operations in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWWF1W5GRXWZ2T34X7A7NC.jpg)
[00:02:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

```python
a = 10
b = 5

add_result = a + b
sub_result = a - b
mult_result = a * b
div_result = a / b
floor_div_result = a // b

print(add_result)
print(sub_result)
print(mult_result)
print(div_result)
print(floor_div_result)
```

- **Division vs. Floor Division**
    - Division (`/`) returns a standard division result
    - Floor division (`//`) uses the double slash notation and will be discussed further to explain its specific behavior and why it is used

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### Remaining Arithmetic Operators

Beyond basic addition, subtraction, multiplication, division, and floor division, Python supports other arithmetic operations:

- **Modulus Operation** (`%`)
    - Returns the remainder of a division operation
    - **Example Implementation**

```python
a = 10
b = 5

# ... previous operations ...
modulus_result = a % b # modulus operation
```

- **Exponentiation Operation** (`**`)
    - Used to raise a number to the power of another
    - **Example Implementation**

```python
exponent_result = a ** b
```

![Implementing modulus and exponentiation in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWXANCJ0BRM28SVQTB29GJ.jpg)
[00:03:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### Finalizing Arithmetic Operations

- **Exponentiation Operation** (`**`)
    - Used to raise a number to the power of another
    - **Example Implementation**

```python
a = 10
b = 5

# ... previous operations ...
exponent_result = a ** b  # Exponentiation
```

- **Displaying Multiple Results**
    - To view all calculated values at once, multiple `print()` statements can be used to display the results sequentially in the console.
    - **Example Implementation**

```python
a = 10
b = 5

add_result = a + b        # addition
sub_result = a - b       # subtraction
mult_result = a * b      # multiplication
div_result = a / b       # division
floor_div_result = a // b # floor division
modulus_result = a % b   # modulus operation
exponent_result = a ** b # Exponentiation

print(add_result)
print(sub_result)
print(mult_result)
print(div_result)
print(floor_div_result)
print(modulus_result)
print(exponent_result)
```

![Printing multiple arithmetic results in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWYAVB2AWX09BXT2SZY5MP.jpg)
[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

- **Console Output**
    - Executing the code above produces the following results:

| Variable | Value |
| --- | --- |
| `add_result` | 15 |
| `sub_result` | 5 |
| `mult_result` | 50 |
| `div_result` | 2.0 |
| `floor_div_result` | 2 |
| `modulus_result` | 0 |
| `exponent_result` | 100000 |

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### Deep Dive into Division and Modulus

- **Modulus Operation** (`%`)
    - Returns the remainder of a division operation
    - **Example**:
        - `10 % 5` results in `0` because 5 divides into 10 perfectly with no remainder.
- **Exponentiation Operation** (`**`)
    - Raises a number to the power of another
    - **Example**:
        - `10 ** 5` results in `100000`.
- **Division (`/`) vs. Floor Division (`//`)**
    - **Division (`/`)**: Performs standard division and typically returns a floating-point number.
    - **Floor Division (`//`)**: Returns the largest possible integer that is less than or equal to the result (the "floor" value).
    - **Comparison Example**:

| Operation | Code | Result |
| --- | --- | --- |
| Standard Division | `21 / 5` | `4.2` |
| Floor Division | `21 // 5` | `4` |

![Comparison of standard division and floor division outputs](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWZB4PGHECYFF0PHV3R8PT.jpg)
[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### Comparison Operators

- Comparison operators are used to evaluate the relationship between two values
- The first operator introduced is the equality operator (`==`)
- **Example Implementation**

```python

## Comparison Operators

## ==
a = 10
b = 10

result = (a == b)
```

![Setting up equality comparison in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX08TH9KG7SM504NCQ06CN.jpg)
[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### == (Equality Operator)

- Compares the values contained within two identifiers
    - If the values are identical, it returns `True`
    - If the values differ, it returns `False`
- Can be applied across various different data types

#### Equality with Strings

- String comparison is case-sensitive
- Comparing strings with different capitalization results in `False`

```python
str1 = "Krish"
str2 = "krish"

str1 == str2
```

![String equality comparison showing case sensitivity](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX11TEH01NZ9K64Q87SBKW.jpg)
[00:08:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### != (Not Equal To Operator)

- Denoted by the `!=` symbol
- Returns `True` if the values being compared are not equal
- Returns `False` if the values are identical
- Like the equality operator, it is case-sensitive when comparing strings

```python
str3 = "Krish"
str4 = "krish"

str3 != str4
```

![Not equal to comparison with different casing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX1YCXGJFM1Q3EC0HJ4A7T.jpg)
[00:09:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### > (Greater Than Operator)

- A comparison operator used to check if the value on the left is strictly larger than the value on the right
- Returns `True` if the condition is met, otherwise returns `False`

```python
num1 = 45
num2 = 55

num1 > num2
```

![Greater than comparison returning False](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX2WAVX9HV8VMF6YT9BXN6.jpg)
[00:09:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### < (Less Than Operator)

- Used to check if the value on the left is strictly smaller than the value on the right
- Returns `True` if the left value is less than the right value, and `False` otherwise

[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### >= (Greater Than or Equal To Operator)

- Checks if the value on the left is either strictly greater than OR equal to the value on the right
- Like all comparison operations, it results in a Boolean value (`True` or `False`)

```python

# greater than or equal to
number1=45
number2=45

print(number1 >= number2)
```

![Greater than or equal to comparison returning True](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX3XTG6BS77BF621Y3RA5A.jpg)
[00:11:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### <= (Less Than or Equal To Operator)

- Checks if the value on the left is either strictly less than OR equal to the value on the right
- Returns `True` if at least one of the conditions is met

```python

# less than or equal to
number1=45
number2=45

print(number1<=number2)
```

```python

# less than or equal to
number1=44
number2=45

print(number1<=number2)
```

![Less than or equal to comparison with 44 and 45 returning True](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX4T8EV0ZGP4AC1PEH9P7S.jpg)
[00:11:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### Logical Operators

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

- Used to combine or manipulate Boolean values
- The three primary logical operators are:
    - `and`
    - `not`
    - `or`

#### The `and` Operator

- Similar to digital logic principles
- Returns `True` only if **both** conditions being compared are `True`
- If either condition (or both) is `False`, the entire expression evaluates to `False`

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

- Returns `True` only if **both** conditions being compared are `True`
- If either condition (or both) is `False`, the entire expression evaluates to `False`

```python

# And, Not, OR
X=True
Y=True

result = X and Y
print(result)
```

![Executing 'and' operation with two True values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX6N3Z1HK0XK9SFA8CS3YG.jpg)
[00:13:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

```python

# And, Not, OR
X=True
Y=False

result = X and Y
print(result)
```

![Executing 'and' operation where one value is False](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX6N40MZ5NS05C96N2NW5H.jpg)
[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

#### The `and` Operator (Continued)

- The `and` operator evaluates to `False` only when both variables are `False`
- In all other scenarios, it returns `True`:
    - If one variable is `True` and the other is `False` $\rightarrow$ `True`
    - If both variables are `True` $\rightarrow$ `True`

```python

# And, Not, OR
X=False
Y=True

result = X and Y
print(result)
```

```python

# And, Not, OR
X=False
Y=False

result = X and Y
print(result)
```

![Executing 'and' operation where both values are False](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX7JY0XAGHH4XCDFK34XHD.jpg)
[00:14:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

#### The `not` Operator

- Acts as the reverse of a Boolean variable
- It inverts the current Boolean state (e.g., `True` becomes `False`, and `False` becomes `True`)

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

- Acts as the inverse of any Boolean variable
- It flips the current Boolean state
    - If a variable is `True`, `not` makes it `False` $\rightarrow$ `False` $
    - If a variable is `False`, `not` makes it `True` $\rightarrow$ `True`

```python

# Not operator
X=True

not X
```

### Simple Calculator Implementation

- A practical example combining multiple arithmetic and logical operations
- Uses `float(input())` to ensure user input is treated as a decimal number for precision

```python

# Simple calculator
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

# Performing arithmetic operations
addition = num1 + num2
subtraction = num1 - num2
multiplication = num1 * num2
division = num1 / num2
floor_division = num1 // num2
modulus = num1 % num2
exponentiation = num1 ** num2

# Displaying results
print("Addition:", addition)
print("Subtraction:", subtraction)
print("Multiplication:", multiplication)
print("Division:", division)
print("Floor Division:", floor_division)
print("Modulus:", modulus)
print("Exponentiation:", exponentiation)
```

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

### Arithmetic Operations Summary

- A review of various arithmetic operations and their respective outputs in Python

```python
print("Addition:", addition)
print("Subtraction:", subtraction)
print("Multiplication:", multiplication)
print("Division:", division)
print("Floor Division:", floor_division)
print("Modulus:", modulus)
print("Exponentiation:", exponentiation)
```

| Operation | Result |
| --- | --- |
| Addition | 16.0 |
| Subtraction | 8.0 |
| Multiplication | 48.0 |
| Division | 3.0 |
| Floor Division | 3.0 |
| Modulus | 0.0 |
| Exponentiation | 20736.0 |

![Final output of arithmetic operations in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX8KKBDBMABERMPH70X60F.jpg)
[00:16:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

## Control Flow

Control flow is a new major topic in Python that follows the study of variables, data types, and operators.

- It encompasses two main concepts:
    - Conditional statements
    - Loops

### Conditional Statements Roadmap

![Video outline for conditional statements](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NX9VN618DCJ917GT2C87D6.jpg)
[00:00:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Introduction to Conditional Statements**
- **`if`&#32;Statement**
- **`else`&#32;Statement**
- **`elif`&#32;Statement**
- **Nested Conditional Statements**
- **Practical Examples**
    - Real-world use cases
- **Common Errors and Best Practices**

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### The `if` Statement

- Evaluates a specific condition
    - If the condition is `True`, the associated block of code is executed
    - If the condition is `False`, the block is skipped
- **[Pre-requisite]** Always ensure the correct kernel (linked to your virtual environment) is selected in the IDE before running code

```python

# if statement
age = 20

if age >= 20:

# code to execute if condition is True
```

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Executing an `if` Statement

- The code inside an `if` block only runs if the evaluated condition is `True`
- **[Requirement]** Proper indentation is necessary to define the code block that belongs to the `if` statement

```python

# if statement
age = 20

if age >= 18:
    print("You are allowed to vote in the elections")
```

![Implementing an if statement with indentation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXBK169V6A8BMN4D3EBW3T.jpg)
[00:02:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Execution Flow Example**:
    - The condition `age >= 18` is evaluated
    - Since `age` is 20, the condition is `True`
    - The indented `print` statement executes, resulting in the output: `You are allowed to vote in the elections`

```text
You are allowed to vote in the elections
```

![Output of the if statement execution](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXBK16XYBQWMXK81NRJB64.jpg)
[00:02:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### The `if` Statement (Continued)

- **Core Logic**: An `if` statement evaluates a condition to determine the execution flow
    - If the condition evaluates to `True`, the associated block of code is executed
    - If the condition evaluates to `False`, the block is skipped

```python

# if statement
age = 20

if age >= 18:
    print("You are allowed to vote in the elections")
```

- **Example Walkthrough**:
    - Condition: `age >= 18`
    - Evaluation: Since `age` is 20, the condition is `True`
    - Result: The indented `print` statement executes, outputting: `You are allowed to vote in the elections`

### The `else` Statement

- The next conditional statement to be covered is the `else` statement

[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- Executes a specific block of code only if the condition in the preceding `if` statement evaluates to `False`
- **[Purpose]** It provides a way to handle the "otherwise" scenario, ensuring that code is executed even when the primary condition is not met

```python

# else statement
age = 16

if age >= 18:
    print("You are allowed to vote in the elections")
else:

# code to execute if the condition in the if statement is False
```

![Explanation of the else statement functionality](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXDE8EB8ZFXZHW6NN56ZEH.jpg)
[00:04:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Example Walkthrough (Failure Case)**:
    - Condition: `age >= 18`
    - Variable: `age = 16`
    - Evaluation: Since 16 is not greater than or equal to 18, the condition is `False`
    - Result: The `if` block is skipped, and the code moves to the `else` block

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Handling False Conditions with `else`

- When an `if` condition evaluates to `False`, the program simply skips the indented block and continues execution.
- **[Problem]** If no alternative logic is provided, nothing happens for that specific condition.
- **[Solution]** Use an `else` statement to define a default block of code to run when the `if` condition is not satisfied.

```python

# else statement
age = 16

if age >= 18:
    print("You are eligible for voting")
else:
    print("You are a minor")
```

![Implementing an else statement to handle false conditions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXEA2TXFD5QMFM7MTBWK6N.jpg)
[00:05:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Example Walkthrough (False Case)**:
    - Variable: `age = 16`
    - Condition: `age >= 18` is `False`
    - Result: The program jumps to the `else` block and executes `print("You are a minor")`

```text
You are a minor
```

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### The `elif` Statement

- The `elif` statement is used to check multiple conditions
    - It stands for "else if"
    - It allows the program to evaluate a new condition if the previous `if` (or `elif`) condition was `False`

```python

# elif statement

# The elif statement allows you to check multiple conditions. It stands for 'else if'
```

![Introduction to the elif statement in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXF8T53BFM9QDXDHHXYSQ9.jpg)
[00:06:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Multi-Condition Logic with `elif` and `else`

- The `elif` statement allows you to check multiple specific conditions one after another
    - It only evaluates the next `elif` if the previous `if` or `elif` condition was `False`
- The `else` statement serves as the final fallback
    - **[Purpose]** It executes a block of code if **none** of the preceding `if` or `elif` conditions are met

```python

# conditional statements
age = 20

if age < 13:
    print("You are a child")
elif age < 18:
    print("You are a teenager")
else:
    print()
```

![Implementing multiple conditions with elif and else](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXG52S9DX89Z5BDCB45SN4.jpg)
[00:07:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Example Walkthrough (Age Categorization)**:
    - **Case 1 (Child)**: If `age` is 10, the first condition `age < 13` is `True` $\rightarrow$ prints "You are a child"
    - **Case 2 (Teenager)**: If `age` is 15, the first condition is `False`, so it checks `age < 18`. This is `True` $\rightarrow$ prints "You are a teenager"
    - **Case 3 (Default/Else)**: If `age` is 20, both `age < 13` and `age < 18` are `False` $\rightarrow$ the program executes the `else` block

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Sequential Evaluation of `elif` Blocks

- The `elif` statement allows the program to check multiple specific conditions in a sequence
    - If the first `if` condition is `False`, Python checks the first `elif` block
    - If that `elif` condition is also `False`, it continues to the next `elif` (if any) or the `else` block

```python

# elif

# The elif statement allows you to check multiple conditions. It stands for "else if"

age=20

if age<13:
    print("You are a child")
elif age<18:
    print("You are a teenager")
else:
    print("You are an adult")
```

![elif statement code block in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXH5ETQCRMSPZ1ZGED3FFZ.jpg)
[00:08:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Example Walkthrough (Age 17)**:
    - **Initial State**: `age = 17`
    - **Step 1**: Check `if age < 13`. Since $$17 < 13$$ is `False`, the program skips the first print statement.
    - **Step 2**: Check `elif age < 18`. Since $$17 < 18$$ is `True`, the program executes the code block inside this `elif` statement.
    - **Result**: The output is `You are a teenager`

```text
You are a teenager
```

![Output of elif execution for age 17](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXH5ET2AWGC2TMMN240EF7.jpg)
[00:08:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Nested Conditional Statements

- A scenario where one conditional statement is placed inside another conditional block
    - **[Purpose]** This allows for more complex, multi-layered logic where a second condition is only checked if the first one is met (or not met, depending on the structure).

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Creating Nested Logic

- You can place one or more `if`, `elif`, or `else` statements inside another `if`, `elif`, or `else` statement
    - **[Purpose]** This creates nested conditional statements, allowing for more complex, multi-layered decision-making processes.

```python

# Nested Conditional Statements

# You can place one or more if, elif, or else statements inside another if, elif, or else statement to create nested conditional statements.
```

![Markdown cell explaining nested conditional statements](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXJ2AF2WG67THPAVT3B9E9.jpg)
[00:09:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Implementing Complex Conditional Logic

- Using `input()` with `int()` to capture and convert user input
    - Since `input()` always returns a string, it must be wrapped in `int()` to perform numeric comparisons.

```python

# Nested Conditional Statements

# You can place one or more if, elif, or else statements inside another if, elif, or else statement to create nested conditional statements.

## number even, odd, negative

num=int(input("Enter the number"))

if num>=0:
    print("The number is positive")
    if num%2==0:
        print("The number is even")
```

![Code implementing input and positive number check](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXJX0XCGPR8R1MZ1YM57DP.jpg)
[00:10:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Logic Breakdown**:
    - **Input**: `num=int(input("Enter the number"))` captures a number from the user.
    - **First Condition**: `if num>=0:` checks if the number is positive (or zero).
    - **Nested Condition**: Inside the positive block, `if num%2==0:` uses the modulus operator to check if the number is even.
        - The modulus operator (`%`) returns the remainder of a division.
        - If `num % 2` equals `0`, the number is even.

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- You can place one or more `if`, `elif`, or `else` statements inside another `if`, `elif`, or `else` statement to create complex logic
- **[Example]** Checking if a number is positive, and then further checking if it is even or odd:

```python
num=int(input("Enter the number"))

if num>=0:
    print("The number is positive")
    if num%2==0:
        print("The number is even")
    else:
        print("The number is odd")
else:
    print("The number is negative")
```

![Nested conditional logic for positive even/odd numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXKXT8A3DY0KSPYYBKTX24.jpg)
[00:11:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Logic Flow**:
    - The outer `if num>=0:` block determines if the number is positive.
    - If the outer condition is `True`, the program enters the nested block to evaluate `if num%2==0:`.
    - The inner `else:` handles the case where the number is positive but not even (i.e., odd).
    - The outer `else:` handles the case where the initial condition (`num>=0`) was `False` (i.e., the number is negative).

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Refining Conditional Logic for Zero and Negative Numbers

![Refined conditional logic to include zero or negative check](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXMSYSHMYG6C02NGC6TSYP.jpg)
[00:12:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Logic Improvement**: Instead of just checking `num >= 0`, the condition can be split to more clearly distinguish between positive numbers and those that are zero or negative.
- **Implementation**:

```python
num=int(input("Enter the number"))

if num>0:
    print("The number is positive")
    if num%2==0:
        print("The number is even")
    else:
        print("The number is odd")
else:
    print("The number is zero or negative")
```

- **[Crucial] Indentation Management**:
    - When nesting `if`, `elif`, or `else` statements, you must strictly manage indentation.
    - Failure to maintain the correct indentation level will result in a `IndentationError`.
- **Execution Result**:
    - Inputting `12` results in:
        - `The number is positive`
        - `The number is even`

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

#### Handling Negative Inputs in Conditional Logic

- **[Execution Test]** When the input is a negative number (e.g., `-1`):
    - The condition `if num > 0:` evaluates to `False`.
    - The program skips the entire positive/even/odd block.
    - The logic jumps directly to the final `else:` block.
    - **Output**: `The number is zero or negative`

![Execution results for positive and negative inputs](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXNQA0G3A5V17AM9ABMYGC.jpg)
[00:13:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Summary of Logic Flow**:
    - `if num > 0` $\rightarrow$ Handles all positive integers.
    - `else` $\rightarrow$ Handles everything else (zero and negative numbers).

### Importance of Indentation

- **[Crucial]** Errors in conditional logic frequently stem from improper indentation.
- Correct indentation is required to define which statements belong to which `if`, `elif`, or `else` block.
- Incorrect indentation will result in logical errors or `IndentationError` exceptions.

[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Practical Example: Leap Year Detection

- **Problem**: Determine if a given year is a leap year.
- **Definition of a Leap Year**: Any year that is divisible by four (i.e., the remainder when divided by 4 is zero).
- **Approach**: Use nested conditional statements to implement this logic.

![Leap year determination using nested conditional statements](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXPK86SK5ZHCCQ3TND6MFP.jpg)
[00:14:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Initial Implementation Steps**:
    - Capture user input for the year and convert it to an integer.
    - Check the condition using the modulus operator (`%`).

```python

## Practical Examples

## Determine if a year is a leap year using nested conditional statement

year=int(input("Enter the year"))

if year%4 == 0:

# Logic to confirm leap year goes here
    pass
```

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Leap Year Detection Logic Completion

![Leap year nested conditional logic implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXQK58CHEJ152RFHFND3R0.jpg)
[00:15:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- To fully implement leap year detection, multiple nested conditions must be checked:
    - First, check if the year is divisible by 4 (`year % 4 == 0`)
    - If true, check if the year is also divisible by 100 (`year % 100 == 0`)
    - If that is also true, check if the year is divisible by 400 (`year % 400 == 0`)
- A year is confirmed as a leap year only if all these specific conditions are met sequentially through the nested blocks.

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Completing the Leap Year Logic

- To provide feedback when the conditions for a leap year are not met, an `else` block is added
- This ensures the program explicitly tells the user if the input year is not a leap year

```python
year=int(input("Enter the year"))

if year%4==0:
    if year%100==0:
        if year%400==0:
            print(year, "is a leap year")
        else:
            print(year, "is not a leap year")
    else:
        print(year, "is a leap year")
else:
    print(year, "is not a leap year")
```

![Completed leap year detection logic with else blocks](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXRCPD7013FP3MKSDHRM8V.jpg)
[00:16:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **[Note]** Future sessions will explore different methods of print formatting.

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Leap Year Logic Execution Test

- Testing the completed logic with a non-leap year demonstrates how the nested structure handles inputs that fail the initial condition.

```python
year=int(input("Enter the year"))

if year%4==0:
    if year%100==0:
        if year%400==0:
            print(year,"is a leap year")
        else:
            print(year,"is not a leap year")
    else:
        print(year,"is a leap year")
else:
    print(year,"is not a leap year")
```

![Complete leap year detection code implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXSE20J9VBY8E82HHN9BRY.jpg)
[00:17:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **[Execution Example]**
    - Input: `2022`
    - Result: `2022 is not a leap year`
    - This occurs because `2022 % 4` is not `0`, triggering the outermost `else` block.

[00:19:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

To create a functional calculator, the program must capture user input for two numbers and the desired mathematical operation, then use conditional logic to process the request.

```python

# Simple Calculator program

# Take user input
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
operation = input("Enter operation (+, -, *, /): ")

# Perform the requested operation
if operation == '+':
    result = num1 + num2
elif operation == '-':
    result = num1 - num2
elif operation == '*':
    result = num1 * num2
elif operation == '/':
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error! Division by zero."
else:
    result = "Invalid operation."

print("Result:", result)
```

![Simple calculator code structure with user input and conditional logic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXV636JXX9RVE4R7NES7TD.jpg)
[00:19:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **[Implementation Details]**
    - `float(input(...))` is used for the numbers to allow for decimal calculations.
    - The `operation` is captured as a string to match against operator symbols.
    - **[Error Handling]**
        - To prevent a crash during division, a nested `if num2 != 0:` check is used to handle the division-by-zero case.
        - An `else` block at the end of the `if-elif` chain catches any input that doesn't match the four supported operators.
- **[Execution Example]**
    - Input 1: `12`
    - Input 2: `24`
    - Operation: `+`
    - Result: `36.0`

[00:20:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Practice Example: Tiered Ticket Pricing

- A logic-based problem to practice conditional statements: determine ticket prices based on age and whether the person is a student.

```python

### Determine the ticket price based on age and whether the person is a student.

# Ticket pricing based on age and student status

# Take user input
age = int(input("Enter your age: "))
is_student = input("Are you a student? (yes/no): ").lower()

# Determine ticket price
if age < 5:
    price = "Free"
elif age <= 12:
    price = "$10"
elif age <= 17:
    if is_student == 'yes':
        price = "$12"
    else:
        price = "$15"
elif age <= 64:
    if is_student == 'yes':
        price = "$18"
    else:
        price = "$25"
else:
    price = "$20"

print("Ticket Price:", price)
```

![Ticket pricing logic based on age and student status](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXW49ZBG0QRXVDZBEF9B0S.jpg)
[00:20:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **[Logic Breakdown]**
    - **Age < 5**: Price is "Free"
    - **Age&#32;**$\le$**&#32;12**: Price is "$10"
    - **Age&#32;**$\le$**&#32;17**:
        - If a student: "$12"
        - If not a student: "$15"
    - **Age&#32;**$\le$**&#32;64**:
        - If a student: "$18"
        - If not a student: "$25"
    - **All other ages**: Price is "$20"
- **[Key Implementation Detail]**
    - `.lower()` is used on the `is_student` input to ensure that comparisons like `== 'yes'` work regardless of whether the user types "Yes", "YES", or "yes".

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

## Loops

![Video outline for loops](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXX6KFWMXYH787W8XPN6KZ.jpg)
[00:00:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **Video Outline**:
    - Introduction to Loops
    - for Loop
        - Iterating over a range
        - Iterating over a string
    - while Loop
    - Loop Control Statements
        - break
        - continue
        - pass
    - Nested Loops
    - Practical Examples and Common Errors

### Introduction to for Loops

- A for loop is used to iterate over a sequence of numbers
- It allows for repetitive execution of code based on the elements within a sequence

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Iterating with `range()`

- A `for` loop can be used to iterate through a sequence of numbers generated by the `range()` function
- The variable `i` is used as a temporary variable to hold each value in the sequence during each iteration

```python

## for loop
for i in range(5):
    print(i)
```

![for loop using range(5) to print numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXY5ZGJQW9F3D36BH5FQ48.jpg)
[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[How&#32;`range()`&#32;works]**
    - `range(5)` generates a sequence of numbers starting from 0 up to (but not including) 5
    - This results in the sequence: `0, 1, 2, 3, 4`
    - When the loop runs, it prints each number in the sequence one by one

```text
0
1
2
3
4
```

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Customizing `range()` Sequences

- The `range()` function generates a sequence where the last number specified is not included in the iteration
    - For example, `range(5)` produces `0, 1, 2, 3, 4` (a total of 5 elements)
    - This behavior aligns with Python's standard indexing, which starts at zero
- You can specify a custom start and stop value using `range(start, stop)`
    - The sequence begins at the `start` value and goes up to, but does not include, the `stop` value

```python

## for loop with custom range
for i in range(1, 6):
    print(i)
```

![Documentation for range function and custom range execution](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXZ0RCK36GQ210VH3BPZZN.jpg)
[00:02:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Example:&#32;`range(1, 6)`]**
        - Starts at `1` and ends at `5` (since `6` is excluded)
        - Output:

```text
1
2
3
4
5
```

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### The `range()` Function Syntax

- The `range()` function can take up to three parameters to control the sequence generation
- **Syntax breakdown:**
    - `start`: The first number in the sequence (inclusive)
    - `stop`: The number at which the sequence ends (exclusive)
    - `step`: The increment value between each number in the sequence

![Range function syntax and parameters](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NXZX8RJYPRZ6QVRSDF5J82.jpg)
[00:03:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Default behavior]**
    - If the `step` parameter is omitted, it defaults to `1`
    - This means the sequence increments by one number at a time

### Using the `step` Parameter

- The `step` parameter allows you to specify the increment size for the sequence
- **[Example:&#32;`range(1, 10, 2)`]**
    - Starts at `1`
    - Ends before `10`
    - Increments by `2` at each step

```python
for i in range(1, 10, 2):
    print(i)
```

- **[Example:&#32;`range(1, 10, 1)`]**
    - Starts at `1`
    - Ends before `10`
    - Increments by `1` (the default)

```python
for i in range(1, 10, 1):
    print(i)
```

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Skipping Numbers with `step`

- The `step` parameter determines the increment between each number in the sequence
- **[Example:&#32;`range(1, 10, 2)`]**
    - Instead of traversing every number, the loop jumps 2 steps ahead at a time
    - This results in skipping one number between each printed value

```python
for i in range(1, 10, 2):
    print(i)
```

![Output of for loop with step size 2](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY0VYKR0SRER7S5B5KG8BZ.jpg)
[00:04:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Iterating Backwards with `range()`

- By using a negative value for the `step` parameter, you can generate a descending sequence of numbers
- **[Example:&#32;`range(10, 1, -1)`]**
    - Starts at `10`
    - Ends before `1` (so the last number is `2`)
    - Decrements by `1` at each step

```python
for i in range(10, 1, -1):
    print(i)
```

![Descending range sequence with step -1](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY1RVA7N5FZT11V5Q8FBEH.jpg)
[00:05:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Example:&#32;`range(10, 1, -2)`]**
    - Starts at `10` and decrements by `2` at each step
    - Produces the sequence: `10, 8, 6, 4, 2`

```python
for i in range(10, 1, -2):
    print(i)
```

![Descending range sequence with step -2](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY1RVB24Z56P79CRHFE8BZ.jpg)
[00:05:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Traversing Strings

- Strings are iterable data structures in Python
- This means you can use a `for` loop to traverse through a string and access each individual character one by one

```python

# strings
str="Krish Naik"
```

![Defining a string variable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY1RVB4F81R9J6XPN19R2X.jpg)
[00:05:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Traversing Strings with a `for` loop

- A string is a data structure consisting of a collection of characters
- Because it is a collection, you can use a `for` loop to traverse through it
    - This allows you to access and print every character (including spaces) within the string one by one

```python

# strings
str="Krish Naik"

for i in str:
    print(i)
```

![Traversing a string using a for loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY3G82ESV7Z5J6NMSHX3WH.jpg)
[00:06:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

## while loop

- A `while` loop is a control flow statement that continues to execute as long as a given condition is `True`.
- It will keep running the code block inside it unless and until the condition becomes `False`.

```python

# while loop

# The while loop continues to execute as long as the condition is True.

count = 0
while count < 5:

# code block goes here
```

![Definition of a while loop in a code cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY3NN41FWKD8B2H43JEQQM.jpg)
[00:07:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Implementing a Functional `while` Loop

To make a `while` loop useful and prevent it from running forever, you must update the control variable within the loop body.

- **[The Increment Step]**
    - Inside the loop, you must modify the variable used in the condition (e.g., `count = count + 1`)
    - This ensures that the condition eventually evaluates to `False`, allowing the loop to terminate

```python

# while loop

# The while loop continues to execute as long as the condition is True.

count = 0
while count < 5:
    print(count)
    count = count + 1
```

![Implementing a while loop with an increment statement](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY4G12ERSJRAJ4MGNZ1S2G.jpg)
[00:08:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Execution Flow]**
    - The loop checks if `count < 5`. If `True`, it executes the block
    - It prints the current value of `count`
    - It increments `count` by 1
    - The process repeats with the new value of `count` until the condition is no longer met
- **[Example Execution Output]**

```text
0
1
2
3
4
```

![Output of the while loop execution](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY4G1228Z1H5VYXNDHJCNT.jpg)
[00:08:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Termination of a `while` Loop

A `while` loop continues to run as long as the specified condition is `True`. Once the condition evaluates to `False`, the loop terminates and the program continues with the code following the loop block.

- **[Example: Loop Termination]**
    - The condition `count < 5` is checked at the start of each iteration
    - As `count` increments, it eventually reaches `5`
    - At that point, `5 < 5` is `False`, causing the loop to exit

```python
count = 0
while count < 5:
    print(count)
    count = count + 1
```

![While loop execution with count incrementing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY5DV3R7Z0Z3TWE2VDQQ5B.jpg)
[00:09:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Output]**

```text
0
1
2
3
4
```

### Using Modulo in `while` Conditions

The modulo operator (`%`) can be used within a `while` loop condition to execute code based on mathematical properties, such as checking if a number is even or odd.

- **[Example: Checking for even numbers]**
    - The condition `count % 2 == 0` checks if the remainder of `count` divided by `2` is zero
    - This is a common way to identify even numbers during iteration

```python
count = 0
while count % 2 == 0:
    print(count)

# Note: logic to update count would go here to avoid infinite loop
```

![Using modulo operator in a while loop condition](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY5DV32HYVXNAY23BM7Z6Q.jpg)
[00:09:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Avoiding Infinite Loops in `while` Loops

When using a `while` loop with a specific condition, such as checking for even numbers using the modulo operator, failing to update the control variable will result in an infinite loop.

- **[The Infinite Loop Problem]**
    - If the condition is `count % 2 == 0` and `count` is never changed, the condition remains `True` forever, and the loop never stops

```python
count = 0
while count % 2 == 0:
    print(count)
```

- **[The Solution: Incrementing the Variable]**
    - To prevent an infinite loop, you must include an increment statement (e.g., `count = count + 1`) within the loop body
    - This ensures the loop eventually terminates when the condition becomes `False`

```python
count = 0
while count % 2 == 0:
    print(count)
    count = count + 1
```

- **[Execution Result]**
    - In this specific example, the loop runs only once
    - It prints `0`, then increments `count` to `1`
    - On the next check, `1 % 2 == 0` is `False`, so the loop exits

```text
0
```

![While loop with modulo condition and increment](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY6CC1QJ6PFNATN41142FF.jpg)
[00:10:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Loop Control Statements

- The next topic involves statements used to change the execution of a loop.

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

Loop control statements allow you to alter the normal flow of a loop's execution.

### The `break` Statement

- The `break` statement is used to exit a loop prematurely
    - This means the loop will stop running even if its condition is still `True` or it hasn't finished iterating through its sequence

```python

# Loop Control Statements

# break

# The break statement exits the loop prematurely
```

![Definition of the break statement in code comments](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY7A095NDP3C5SGPZ41ETP.jpg)
[00:11:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Example: Using&#32;`break`&#32;in a&#32;`for`&#32;loop]**
        - A `break` can be placed inside a loop that iterates over a sequence, such as a `range()` object or a list

```python
for i in range(10):

# break logic would go here
    pass
```

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Using `break` to Exit a Loop

The `break` statement can be used inside a loop to stop the iteration entirely and exit the loop block immediately.

- **[Example: Breaking out of a&#32;`for`&#32;loop]**
    - In a loop iterating through `range(10)`, we can check if the current value `i` is equal to `5`
    - If `i == 5` is `True`, the `break` statement is triggered, and the loop terminates
    - If the condition is not met, the loop continues to print the current value

```python

# Loop Control Statements

# break

# The break statement exits the loop prematurely

for i in range(10):
    if i == 5:
        break
    print(i)
```

![Using break statement in a for loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY85H7H86Q1Q9TH8WJ3F5W.jpg)
[00:12:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Execution Flow]**
    - The loop iterates through `0, 1, 2, 3, 4`
    - When `i` reaches `5`, the `if i == 5` condition becomes `True`
    - The `break` command executes, exiting the loop
    - The value `5` is never printed
- **[Output]**

```text
0
1
2
3
4
```

![Output of for loop with break at i=5](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY85H8HKN6PSHXS4GV5RWV.jpg)
[00:13:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### The `continue` Statement

- The `continue` statement is used to skip the current iteration of a loop
    - When encountered, the loop stops executing the remaining code in the current block for that specific iteration
    - It then immediately jumps to the next iteration of the loop

```python

# Loop Control Statements

# continue

# The continue statement skips the current iteration and continues with the next.

for i in range(10):
    if i % 2 == 0:
        continue
    print(i)
```

![Implementation of the continue statement in a for loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NY92MYKRANZAG0BFKS2BK0.jpg)
[00:14:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Example: Skipping even numbers]**
    - In a loop iterating through `range(10)`, if the condition `i % 2 == 0` (checking if `i` is even) is met, the `continue` statement is triggered
    - This causes the loop to skip the `print(i)` command for that specific value of `i` and move to the next number in the range

[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

#### Example: Printing only odd numbers

By using the `continue` statement inside a conditional block, you can skip specific iterations of a loop.

```python

# continue

# The continue statement skips the current iteration and continues with the next.

for i in range(10):
    if i % 2 == 0:
        continue
    print(i)
```

![Code implementing continue to print odd numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYA3B1JWST5NPSG6812C6E.jpg)
[00:14:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Logic Breakdown]**
    - The loop iterates through numbers in `range(10)` (0 to 9)
    - The condition `if i % 2 == 0` checks if the current number `i` is even
    - If the number is even, `continue` is executed, skipping the `print(i)` statement for that iteration
    - If the number is odd, the `if` condition is `False`, and the loop proceeds to `print(i)`
- **[Resulting Output]**
    - The output displays only the odd numbers from the range:

```text
1
3
5
7
9
```

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### The `pass` Statement

- The `pass` statement is a null operation
    - It does nothing when executed
    - It is essentially a placeholder that tells Python, "I don't want to do anything here right now"

```python

# pass

# The pass statement is a null operation; it does nothing.

for i in range(5):
    if i == 3:
        pass
    print(i)
```

- **[Logic Breakdown]**
    - The loop iterates through `range(5)` (0 to 4)
    - When `i` equals `3`, the `if` condition is met, and the `pass` statement is executed
    - Because `pass` does nothing, the loop simply continues to the next line, which is `print(i)`
    - Consequently, the number `3` is still printed, as `pass` does not skip the iteration like `continue` does
- **[Resulting Output]**

```text
0
1
2
3
4
```

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Comparing `continue` and `pass` in Loops

- **[Behavioral Difference]**
    - `continue` is used to skip the rest of the current loop iteration and jump straight to the next one
    - `pass` is a null operation; it acts as a placeholder that performs no action, allowing the loop to proceed to the very next line of code within the same iteration

```python

# continue

# The continue statement skips the current iteration and continues with the next.

for i in range(10):
    if i % 2 == 0:
        continue
    print(i)
```

```python

# pass

# The pass statement is a null operation; it does nothing.

for i in range(5):
    if i == 3:
        pass
    print(i)
```

![Code demonstrating the pass statement in a loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYBWBPEZRYWWW7QS0R375A.jpg)
[00:16:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Logic Breakdown of&#32;`pass`]**
    - When `i == 3`, the `pass` statement is executed
    - Because `pass` does nothing, the program immediately moves to the next line, which is `print(i)`
    - This results in the value `3` still being printed, unlike `continue` which would have skipped it
- **[Resulting Output for&#32;`pass`]**

```text
0
1
2
3
4
```

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Practical Use Cases for Loop Control

- **`pass`&#32;as a Placeholder**
    - Useful for defining empty functions or blocks of code that you intend to implement later
    - It allows the code to remain syntactically correct without performing any action
- **Summary of Loop Control Statements**
    - `break`: Used to exit a loop prematurely when a specific condition is met
    - `continue`: Used to skip the remainder of the current iteration and move to the next one
    - `pass`: A null operation used as a placeholder to avoid errors in empty blocks

### Nested Loops

- A nested loop is simply a loop located inside another loop
- The outer loop controls the number of times the inner loop will run in its entirety

```python

# Nested loops

# a loop inside a loop
```

[00:18:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Using F-Strings for Formatted Output

- **[Definition]** F-strings (formatted string literals) are a way to embed variable values directly into a string
    - This provides a clean and readable way to display multiple variables in a single print statement
- **[Syntax]** To use an f-string, prefix the string with `f` and place variables inside curly braces `{}`

```python

# Nested loops

# a loop inside a loop

for i in range(3):
    for j in range(2):
        print(f"i={i} and j={j}")
```

![F-string implementation in a nested loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYDRHNGJE29KWBP101CYDX.jpg)
[00:18:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Execution Logic of the Nested Loop Example]**
        - The outer loop iterates through `i` in `range(3)` (values 0, 1, 2)
        - For every single iteration of the outer loop, the inner loop iterates through `j` in `range(2)` (values 0, 1)
        - The f-string combines these values into a readable output for each step of the process

```text
i=0 and j=0
i=0 and j=1
i=1 and j=0
i=1 and j=1
i=2 and j=0
i=2 and j=1
```

[00:19:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Nested Loop Execution Flow

- **[Execution Pattern]** The inner loop runs to completion for every single step of the outer loop
    - For each value of the outer loop variable, the inner loop executes all its iterations

```python

# Nested loops

# a loop inside a loop
for i in range(3):
    for j in range(2):
        print(f"i={i} and j={j}")
```

![Nested loop code implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYEMR6583MPF3Y642M0GST.jpg)
[00:19:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Step-by-Step Trace]**
    - **Iteration 1 of outer loop (`i=0`):**
        - Inner loop runs for `j=0`
        - Inner loop runs for `j=1`
    - **Iteration 2 of outer loop (`i=1`):**
        - Inner loop runs for `j=0`
        - Inner loop runs for `j=1`
    - **Iteration 3 of outer loop (`i=2`):**
        - Inner loop runs for `j=0`
        - Inner loop runs for `j=1`

![Output trace of the nested loop execution](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYEMR7QWXK7DF7789M1CR1.jpg)
[00:19:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

```text
i=0 and j:0
i=0 and j:1
i=1 and j:0
i=1 and j:1
i=2 and j:0
i=2 and j:1
```

[00:20:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Practical Exercise: Sum of First N Natural Numbers

- **[Objective]** Calculate the sum of the first $N$ natural numbers.
- **[Methods]** The exercise will be implemented using two different loop types to compare their usage:
    - `while` loop
    - `for` loop

![Exercise setup for calculating the sum of N natural numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYFCGPRAPD2AFZAE7KNY3D.jpg)
[00:20:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:21:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Implementation using a `while` loop

- **[Initialization]** Before starting the loop, two variables are defined:
    - `n = 10`: The upper limit for the natural numbers.
    - `sum = 0`: An accumulator variable used to store the running total.
    - `count = 1`: A counter variable that tracks the current natural number being processed.
- **[Loop Logic]** The loop continues as long as the `count` is less than or equal to `n`
    - In each iteration, the current `count` is added to the `sum` (`sum = sum + count`)
    - The `count` is then incremented by 1 (`count = count + 1`) to move to the next natural number

```python

# Examples - Calculate the sum of first N natural numbers using a while and for loop

## while loop

n = 10
sum = 0
count = 1

while count <= n:
    sum = sum + count
    count = count + 1
```

![While loop implementation for sum of N natural numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYGG1099K66Z1FDP4FZB67.jpg)
[00:21:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:22:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Sum of first 10 natural numbers

- The code uses a `while` loop to iterate from 1 up to $N$
    - `n = 10` defines the upper limit
    - `sum = 0` acts as the accumulator
    - `count = 1` is the starting point for the loop
- **Loop Logic**
    - The condition `while count <= n` ensures the loop runs until the counter exceeds $N$
    - `sum = sum + count` adds the current value of `count` to the running total
    - `count = count + 1` increments the counter to move to the next number

```python

# Examples- Calculate the sum of first N natural numbers using a while and for loop

## while loop
n = 10
sum = 0
count = 1

while count <= n:
    sum = sum + count
    count = count + 1

print("Sum of first 10 natural number:", sum)
```

- **Execution Result**
    - For $N=10$, the output is `55`
    - This represents the sum: $$1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 + 10 = 55$$

[00:23:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Sum of first N natural numbers using a `for` loop

- The same result (sum of first 10 natural numbers = 55) can be achieved more concisely using a `for` loop
- **[Why use it?]** Because the `range()` function automatically handles the sequence and the incrementing, eliminating the need for a manual `count = count + 1` step

```python

# Examples- Calculate the sum of first N natural numbers using a while and for loop

## while loop
n = 10
sum = 0
count = 1

while count <= n:
    sum = sum + count
    count = count + 1

print("Sum of first 10 natural number:", sum)

## for loop
n = 10
sum = 0

for i in range(11):
    sum = sum + i

print("Sum of first 10 natural number:", sum)
```

- **Loop Details**
    - `range(11)` is used to include numbers from 0 up to 10
    - The variable `i` automatically takes on the next value in the sequence during each iteration
    - `sum = sum + i` accumulates the value of `i` into the total

[00:24:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Example: Displaying Prime Numbers between 1 and 100

- **[Definition]** A prime number is a number that is divisible only by 1 or the number itself.
- The goal is to iterate through numbers from 1 to 100 and identify which ones meet this criteria.

```python

# Example- Prime numbers between 1 and 100
for num in range(1, 101):
    if num > 1:

# Logic to check for primality will go here
        for i in range(2, num):
            pass # Placeholder for divisibility check
```

![Code structure for identifying prime numbers between 1 and 100](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYK81S96MX8Z2H18EWJEQQ.jpg)
[00:24:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **Implementation Strategy**
    - Use a `for` loop with `range(1, 101)` to check every number from 1 up to (but not including) 101.
    - **[Condition]** Since prime numbers must be greater than 1, an `if num > 1:` check is necessary.
    - **[Nested Loop]** To check if `num` is prime, a second `for` loop is used to test divisibility by all integers from 2 up to `num` (using `range(2, num)`).

> **Note:** The speaker suggests pausing the video here to attempt the implementation of the primality check logic independently before seeing the full solution.

[00:25:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Prime Number Detection Implementation

- **[Primality Logic]** To determine if a number is prime, we check if it is divisible by any integer between 2 and the number itself.
    - If a divisor is found (`num % i == 0`), we use the `break` statement to exit the inner loop immediately.
    - **[Why use break?]** Once we find a single divisor, we know the number is not prime, so there is no need to continue checking other potential divisors.

```python

# Example- Prime numbers between 1 and 100
for num in range(1, 101):
    if num > 1:
        for i in range(2, num):
            if num % i == 0:
                break
        else:
            print(num)
```

![Logic for detecting prime numbers using break and else](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYMECNWAMVC28NCRCQYP3C.jpg)
[00:25:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **The&#32;`for...else`&#32;Construct**
    - In Python, a `for` loop can have an `else` block.
    - The `else` block executes **only if the loop completes normally** (i.e., it goes through the entire range without hitting a `break`).
    - **[In this context]** If the inner loop finishes without finding a divisor (no `break` was triggered), the `else` block runs and prints the number because it must be prime.

```mermaid
flowchart TD
    A[Start Outer Loop: num] --> B{"is num > 1?"}
    B -- No --> A
    B -- Yes --> C["Start Inner Loop: i in range 2 to num"]
    C --> D{"num % i == 0?"}
    D -- Yes --> E[break]
    D -- No --> F{"Inner Loop Finished?"}
    F -- No --> C
    F -- Yes --> G["Execute else block: print num"]
    E --> A
    G --> A
```

[00:26:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Prime Number Detection Output

- **[Logic Flow]**
    - If `num % i == 0` is true: the `break` statement is triggered, exiting the inner loop.
    - If the loop finishes without hitting `break`: the `else` block executes, printing the number as a prime.

```python

# Example- Prime numbers between 1 and 100
for num in range(1, 101):
    if num > 1:
        for i in range(2, num):
            if num % i == 0:
                break
        else:
            print(num)
```

![Prime number detection code implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYN5X7AH29RQM2JEB0MK5Y.jpg)
[00:27:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **Program Output**
    - The code successfully identifies prime numbers in the range:
    - `2, 3, 5, 7, 11, 13, 17, 19, 23, 29, ...`

![Output of prime number detection program](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYN5X7TRF8W7J4XATFX15E.jpg)
[00:26:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:27:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Conclusion: The Power of Loops

- Loops are highly powerful constructs in Python
    - They allow for the execution of a code block multiple times
    - By combining `for` and `while` loops with control statements like `break`, `continue`, and `pass`, you can efficiently handle a wide range of programming tasks.

![Summary of the power of Python loops](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYNSTZNDSVT2RPBSP92GHJ.jpg)
[00:27:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Video Outline: Loops

- **1. Introduction to Loops**
- **2. for Loop**
        - Iterating over a range
        - Iterating over a string
- **3. while Loop**
- **4. Loop Control Statements**
        - `break`
        - `continue`
        - `pass`

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

---

[← Previous](./Python-Prerequisites-Part-01.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-03.md)
