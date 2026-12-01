# Python Prerequisites: Part 9 of 9

[← Previous](./Python-Prerequisites-Part-08.md) · [Index](./Python-Prerequisites.md) · Next →

## Encapsulation

![Definition of encapsulation in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZYCJWGMZEN2VRKYJHMTGV.jpg)
[00:01:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- **[Definition]** Encapsulation is the concept of wrapping data (variables) and methods (functions) together as a single unit.
- **[Purpose]** It restricts direct access to some of the object's components
    - This acts as a means of preventing accidental interference and misuse of the data.
- **[Implementation]** Encapsulation can be achieved using **getter and setter methods**.

### Access Modifiers

- To manage how data is accessed, different levels of visibility can be used (similar to languages like C# or C++).
- One of the primary access types is **public**.

[00:02:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Access Modifiers

- In encapsulation, there are three important levels of access for variables:
    - Public
    - Protected
    - Private
- **[Public Variables]** These are instance variables that can be accessed directly.

```python
class Person:
    def __init__(self, name, age):
        self.name = name  ## public variables
        self.age = age    ## public variables
```

![Person class with public instance variables](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R005GJ28CMG273KETN1EFB.jpg)
[00:02:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

[00:03:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Public Variables

- In Python, instance variables created within a constructor are considered **public variables**
    - This means they can be accessed or called from outside the specific class
- **[Access Modifiers]** These are also referred to as public access modifiers

```python

## Encapsulation with Getter and Setter MEthods

## Public,protected,private variables

class Person:
    def __init__(self,name,age):
        self.name=name  ## public variables
        self.age=age    ## public variables

person=Person("Krish",34)
```

![Implementation of a Person class with public variables](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R0072263MCK6SJAYQXGDD2.jpg)
[00:03:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- Because these variables are public, they do not restrict direct access
    - For example, you can directly print a variable using the `object.variable` syntax

```python
person=Person("Krish",34)
print(person.name)

# Output: Krish
```

[00:04:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Inspecting Objects with `dir()`

- The `dir()` function can be used to see all the attributes and methods available within an object
    - This includes built-in methods (often denoted with double underscores, like `__init__`)
    - It also reveals custom instance variables defined in the class

![Using dir() to inspect object attributes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R017FEBVWVNCRAG9265W02.jpg)
[00:04:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Public Variables (Instance Variables)

- Variables that are accessible directly from anywhere in the program using the object instance
- In the provided example, `name` and `age` are public variables because they can be accessed and printed directly (e.g., `person.name`)
    - This is the opposite of encapsulation, which seeks to restrict such direct access

[00:05:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Accessing Public Variables from Outside

- Public variables (instance variables) can be accessed from anywhere in the program using the object syntax
    - This includes accessing them within standalone functions by passing the object as an argument

```python
def get_name(person):
    return person.name

person = Person("Krish", 34)
print(get_name(person))

# Output: Krish
```

![Accessing a public variable through a standalone function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R01ZR64S0M2ZSPAC2S69M4.jpg)
[00:05:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### The Need for Protected and Private Variables

- **[Why use them?]** To protect important data from interference or misuse
    - Some variables are sensitive and should not be changed once the object is initiated
    - Restricting access ensures that these variables can only be modified through specific controlled methods
    - This prevents accidental changes to data in later stages of a program's execution

[00:06:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Private Variables

- To prevent unauthorized access or accidental modification of sensitive data, variables can be defined as private.
- In Python, this is achieved by prefixing the variable name with a double underscore (`__`).

```python
class Person:
    def __init__(self, name, age):
        self.__name = name  ## private variables
        self.__age = age    ## private variables

person = Person("Krish", 34)

# Attempting to access a private variable directly will result in an AttributeError

# print(person.__name)
```

![Defining a Person class with private variables](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R03TKRMDHG8C321ANSA4SG.jpg)
[00:06:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

[00:07:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Defining Private Variables

- To define a private variable within a class, use a double underscore (`__`) prefix before the variable name
- **[Why use it?]** This hides the variable from direct access and makes it invisible to standard inspection tools like `dir()`

```python
class Person:
    def __init__(self, name, age, gender):
        self.__name = name      ## private variable
        self.__age = age        ## private variable
        self.gender = gender    ## public variable

person = Person("Krish", 34, "Male")
```

![Defining a Person class with private and public variables](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R03MV3Q0QVBRJJN2SVYD3Z.jpg)
[00:07:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Hiding Data from `dir()`

- When using `dir()` on an object, private variables (those with the `__` prefix) are not listed in the output
- Public variables, however, remain visible and accessible

```python

# If __name and __age are private, dir(person) will not show them
dir(person)
```

![Using dir() to show that private variables are hidden](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R03MV4D8R7N7RMRJJ1ZR9C.jpg)
[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- In the example, `gender` is a public variable because it does not have the double underscore prefix, making it accessible to the rest of the program

[00:08:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Name Mangling of Private Variables

- When a variable is defined with a double underscore prefix (e.g., `__name`), Python performs name mangling to make it harder to access from outside the class
    - The variable is internally renamed to include the class name
    - The format is `_ClassName__variableName`

![Internal representation of private variables via name mangling](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R23NYGA7DHZ6679GG00GYW.jpg)
[00:09:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

```python

# If __name and __age are private, dir(person) will show them as:
['_Person_age', '_Person_name', ...]
```

### Debugging Constructor Argument Errors

- Mismatching the number of arguments passed to `__init__` results in a `TypeError`

```python
class Person:
    def __init__(self, name, age, gender):
        self.__name = name
        self.__age = age
        self.gender = gender

# Error: Passing 4 arguments when __init__ expects 3 positional arguments
person = Person("Krish", 34, "Male")
```

![TypeError when passing incorrect number of arguments to __init__](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R23NYGH0HD0Q1RM31RB396.jpg)
[00:08:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- **[Error Detail]** `TypeError: Person.__init__() takes 3 positional arguments but 4 were given`

[00:09:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Attempting to Access Private Variables Outside the Class

- Even when using a standalone function to access a variable, private attributes remain inaccessible
- **[Result]** Attempting to access a private variable via its original name results in an `AttributeError` because the attribute does not exist under that specific name in the object's namespace

```python
class Person:
    def __init__(self, name, age, gender):
        self.__name = name      ## private variable
        self.__age = age        ## private variable
        self.gender = gender    ## public variable

person = Person("Krish", 34, "Male")

def get_name(person):
    return person.__name

get_name(person)
```

![Attempting to access private variable via function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2515WJ8V0052X007NHSCW.jpg)
[00:09:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- **[Error Detail]** `AttributeError: 'Person' object has no attribute '__name'`

```text
AttributeError: 'Person' object has no attribute '__name'

Traceback (most recent call last)
  File "<ipython-input-11>", line 11
    get_name(person)
  File "<ipython-input-11>", line 8
    return person.__name
AttributeError: 'Person' object has no attribute '__name'
```

[00:10:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### The Purpose of Restricting Access

- **[Why use it?]** To protect important attributes that should not be changed frequently
    - Encapsulation/access modifiers allow us to restrict certain variables so they cannot be directly accessed or seen by a common user
    - While a developer can still find these variables using name mangling (e.g., seeing `_Person_age` in `dir()`), the intention is to prevent accidental misuse or interference with critical data

```python
class Person:
    def __init__(self, name, age, gender):
        self.__name = name      ## private variable
        self.__age = age        ## private variable
        self.gender = gender    ## public variable

person = Person("Krish", 34, "Male")

def get_name(person):
    return person.__name

get_name(person)
```

![AttributeError when attempting to access private variable via function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R264B8S79NZ6QVSKP0CB5V.jpg)
[00:10:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- Attempting to access a private variable through a function results in an `AttributeError` because the attribute is not directly accessible in its original form
- Even though the mangled name is visible in `dir()`, accessing it directly is considered bad practice

[00:11:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Core Properties of Private Variables

- A private variable is defined by its inability to be accessed from outside the class
    - This restriction applies even to derived classes
- **[How to access them?]** Because they are hidden from external access, they must be accessed from *inside* the class
    - This is typically achieved using **getter** and **setter** methods

```python
class Person:
    def __init__(self, name, age, gender):
        self.__name = name      ## private variable
        self.__age = age        ## private variable
        self.gender = gender    ## public variable
```

[00:12:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Protected Variables

- Defined by using a single underscore (`_`) prefix before the variable name
- **[Access Rules]**
    - Cannot be accessed directly from outside the class
    - Can be accessed within a derived (child) class

```python
class Person:
    def __init__(self, name, age, gender):
        self._name = name      ## protected variable
        self._age = age        ## protected variable
        self.gender = gender    ## public variable
```

### Accessing Protected Variables in Derived Classes

- A derived class can access the protected attributes of its parent class

```python
class Employee(Person):
    def __init__(self, name, age, gender):
        super().__init__(name, age, gender)

    def get_details(self):

# Accessing protected variable from the parent class
        return self._name
```

![Implementing an Employee class that inherits from Person](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2830F9BRAWGNRJZ13VE2Q.jpg)
[00:12:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

[00:13:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Protected Variables and Inheritance

- To define a protected variable, use a single underscore (`_`) prefix before the variable name
- **[Access Rules]**
    - They cannot be accessed directly from outside the class
    - They **can** be accessed from within a derived (child) class

```python
class Person:
    def __init__(self, name, age, gender):
        self._name = name      ## protected variable
        self._age = age        ## protected variable
        self.gender = gender    ## public variable

class Employee(Person):
    def __init__(self, name, age, gender):
        super().__init__(self, name, age, gender)
```

![Implementing protected variables in Person and Employee classes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R29R4C01DG840VJJVKS22E.jpg)
[00:13:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- **[Using&#32;`super()`]**
    - In a derived class, `super().__init__(...)` is used to call the constructor of the parent class
    - This ensures that the protected attributes of the parent class are correctly initialized for the child instance

```python

# Example of instantiating the derived class
employee = Employee("Krish", 34, "Male")
```

![Instantiating an Employee object](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R29R4CM261H646G9H24X5T.jpg)
[00:13:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- Because `Employee` inherits from `Person`, it has access to the protected `_name` and `_age` attributes, but these remain hidden from the global scope.

[00:14:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Accessing Protected Variables from an Instance

- Protected variables can be accessed directly from an instance of the class, though this is generally discouraged as they are intended to be used within the class hierarchy

```python
class Person:
    def __init__(self, name, age, gender):
        self._name = name      ## protected variable
        self._age = age        ## protected variable
        self.gender = gender    ## public variable

class Employee(Person):
    def __init__(self, name, age, gender):
        super().__init__(name, age, gender)

employee = Employee("KRish", 34, "Male")
print(employee._name)
```

![Accessing a protected variable from an Employee instance](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R29V23FV8B7SMHHM7P9FP4.jpg)
[00:14:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- **[Common Error]** A `TypeError` can occur if the number of arguments passed to the object instantiation does not match the `__init__` method definition
    - For example, if the constructor expects `name`, `age`, and `gender`, but the call or the internal logic miscounts the positional arguments (including `self`), Python will raise an error indicating a mismatch between given and required arguments

[00:15:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Summary of Variable Access Levels

- Python does not enforce strict rules for access levels, but following these conventions is standard practice:
    - **Public variables**: Accessible from anywhere
    - **Protected variables**: Intended to be accessible only within the class and its derived classes
    - **Private variables**: Intended to be inaccessible from anywhere outside the class

### Encapsulation via Getters and Setters

- **[The Problem]** If a variable is private, it cannot be accessed directly from outside the class
- **[The Solution]** Encapsulation allows us to access and modify these private variables through methods defined *inside* the class, known as **getters** and **setters**

```python

## Encapsulation with getters and setters
```

![Starting implementation of encapsulation with getters and setters](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2B9GNZR8YGY3EZJM5E1PE.jpg)
[00:16:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

[00:16:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Encapsulation with Getter and Setter

- **[Aim of Encapsulation]** To restrict access to certain variables so they are not displayed or modified arbitrarily outside the class
- To achieve this, private variables are defined within the class constructor

```python
class Person:
    def __init__(self, name, age):
        self._name = name  ## Private access modifier or variable
        self._age = age    ## Private variable
```

- **[Accessing Private Variables]** Since private variables cannot be accessed directly from outside the class, getter methods are used to retrieve their values from within the class methods.

[00:17:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Encapsulation with Getter Methods

- To access private variables from within the class, getter methods are used
    - A getter method is a public method that returns the value of a private variable
    - This allows the class to expose specific data to the outside world while keeping the actual variable restricted

```python

# Encapsulation With Getter And Setter
class Person:
    def __init__(self, name, age):
        self.__name = name  ## Private access modifier or variable
        self.__age = age    ## Private variable

## getter method for name
    def get_name(self):
        return self.__name
```

![Implementation of a Person class with a getter method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2CD2KG1K8SY085RSMVE5N.jpg)
[00:17:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- **[The Washing Machine Analogy]** Encapsulation works like a washing machine
        - Users can interact with visible controls (like the start button or detergent drawer)
        - The complex internal mechanics are completely hidden from the user
        - In code, the getter method acts as the "visible control" for the hidden private data

[00:18:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Implementing Getter and Setter Methods

- **[Getter Methods]** Used to retrieve the value of a private variable from within the class
    - By calling a public getter method, we can access the data without exposing the private variable itself
- **[Setter Methods]** Used to change or update the value of a private variable
    - This allows for controlled modification of the internal state of the object

```python
class Person:
    def __init__(self, name, age):
        self._name = name  ## Private access modifier or variable
        self._age = age    ## Private variable

## getter method for name
    def get_name(self):
        return self._name

## setter method for name
    def set_name(self, name):
        self._name = name
```

![Implementation of Person class with getter and setter methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2DD3GD5MJ8J7FTRZGHF20.jpg)
[00:18:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

[00:19:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Validating Data with Setter Methods

- **[Data Integrity]** Setter methods allow for validation logic to be executed before a private variable is updated
    - This ensures that the object's state remains valid and logical
    - For example, an age should never be a negative number

```python

# Getter method for age
def get_age(self):
    return self.__age

# Setter method for age
def set_age(self, age):
    if age > 0:
        self.__age = age
    else:
        print("Age cannot be negative.")
```

![Implementation of setter method with age validation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2E3FDEMNASVQC5HR00DNB.jpg)
[00:19:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- **[Encapsulation Summary]** The primary variables are completely hidden from the outside world
    - Only specific, controlled functions (getters and setters) are exposed to the user

### Accessing and Modifying Private Data

- To interact with the encapsulated data, an instance of the class must be created and its public methods called

```python
person = Person("Krish", 34)

# Access and modify private data through public methods
```

[00:20:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Accessing and Modifying Private Variables via Getters and Setters

- Since private variables cannot be accessed directly from outside the class, public methods must be used to interact with them
- **[Workflow]**
    1. Instantiate the object
    2. Use getter methods to retrieve current values
    3. Use setter methods to request changes
    4. Use getter methods again to verify the change was successful

![Using getter and setter methods on a Person instance](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2FEXGS800VWAFXSQDB4CX.jpg)
[00:20:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

```python

# Access and modify private variables using getter and setter
person = Person("Krish", 34)

print(person.get_name())
print(person.get_age())

person.set_age(35)
print(person.get_age())
```

#### Testing Validation Logic

- When the setter method includes validation (e.g., checking if `age > 0`), attempting to set an invalid value will trigger the `else` block instead of updating the variable

```python

# Attempting to set an invalid age to trigger validation
person.set_age(-5)

# This will trigger the print("Age cannot be negative.") logic in the setter
```

[00:21:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Encapsulation in Action

- **[Validation Result]** Using the setter method ensures that invalid data is rejected
    - Setting age to 35 works as expected
    - Attempting to set age to -5 triggers the validation error: "Age cannot be negative."

```python

# Access and modify private data using getter and setter
print(person.get_name())
print(person.get_age())

person.set_age(35)
print(person.get_age())

person.set_age(-5)
```

![Executing setter validation in a notebook cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2GN7DE833YH8GRA7QM915.jpg)
[00:21:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Understanding Encapsulation

- **[Definition]** Encapsulation is the concept of wrapping data (variables) and methods (functions) together as a single unit
    - It restricts direct access to some of the object's components
    - **[Purpose]** This prevents accidental interference and misuse of the data
- **[Access Modifiers Recap]**
    - **Public**: Accessible from anywhere
    - **Protected**: Intended to be accessed only from the direct class and its subclasses
    - **Private**: Cannot be accessed directly from outside the class
- **[The Reality of Python Privacy]** Nothing in Python is truly "private" in a way that is impossible to bypass
    - Even with private variables, using `dir()` on an object will reveal all attributes, including those that have been name-mangled
    - This means a developer can still technically access them if they know the mangled name

[00:22:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- Encapsulation and abstraction are two fundamental principles of Object-Oriented Programming (OOP)
    - They help in designing robust, maintainable, and reusable code
- **Encapsulation**
    - Involves bundling data (variables) and methods (functions) together as a single unit
    - It restricts direct access to some of the object's components to prevent accidental interference and misuse of data
- **Abstraction**
    - Involves hiding complex implementation details and exposing only the necessary features

[00:00:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

## Abstraction

![Definition of abstraction in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2HBAEG49BHJ1S01813EGH.jpg)
[00:00:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

- Abstraction is a core pillar of Object-Oriented Programming (OOP)
- **[Definition]** It is the concept of hiding complex implementation details and showing only the necessary features of an object
- **[Purpose]** It helps in reducing programming complexity and effort

### Real-World Analogy: The Washing Machine

- When using a washing machine, a user only interacts with a simplified interface
    - Examples of necessary features include setting a timer or selecting a dry cycle
    - The user does not need to understand the complex internal mechanics to operate the machine successfully

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

### Abstraction in Real-World Contexts

![Definition of abstraction in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2JBS22NB6APP8C9JJD927.jpg)
[00:01:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

- **[Definition]** Abstraction is the concept of hiding the complex implementation details and showing only the necessary features of an object
    - **[Benefit]** This helps in reducing programming complexity and effort
- **[Real-World Analogies]**
        - **Washing Machine**: You interact with a simple button (the visible feature) to start the process, while the complex internal mechanics of how the clothes are washed remain completely hidden
        - **Mobile Phones / AC Remotes**: You use specific buttons to trigger actions without needing to understand the underlying electronics
        - **Computers**: Clicking a "shutdown" button or opening an application triggers a series of complex processes (like processor allocation) that are abstracted away from the user

[00:02:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

### Implementing Abstraction in Python

- **[Core Concept]** Abstraction allows developers to hide complex backend implementation details from the user, exposing only what is necessary
- **[Implementation Tool]** In Python, abstraction is implemented using the `abc` module (Abstract Base Classes)

#### Using the `abc` Module

- To create an abstract class, you must import `ABC` and `abstractmethod` from the `abc` module

```python
from abc import ABC, abstractmethod
```

- **[Defining an Abstract Class]** An abstract class serves as a blueprint for other classes and cannot be instantiated directly

```python

# Abstract class
class Vehicle(ABC):
    pass
```

[00:03:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

- To create an abstract class in Python, you must inherit from the `ABC` class provided by the `abc` module
- **[Setup]**

```python
from abc import ABC, abstractmethod
```

![Creating an abstract base class Vehicle inheriting from ABC](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2M3KK1RNG76ESS7HBAQMB.jpg)
[00:03:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

- **[Normal Methods in Abstract Classes]**
    - An abstract class can still contain normal, concrete methods that provide a default implementation for all subclasses
    - For example, a `drive` method can be defined within the `Vehicle` class to provide a standard message or behavior

```python

# Abstract base class
class Vehicle(ABC):
    def drive(self):
        print("The vehicle is used for driving")
```

![Implementation of a normal method within an abstract class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2M3KM3Q99CM4JN48T01K3.jpg)
[00:03:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

- **[Abstract Methods]**
    - Beyond normal methods, an abstract class can define abstract methods using the `@abstractmethod` decorator
    - These methods act as a blueprint, forcing any subclass to provide its own specific implementation of that method

[00:04:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

### Defining Abstract Methods

- **[The Purpose of Abstract Methods]** An abstract class can provide some concrete functionality while requiring child classes to implement specific behaviors
    - The base class defines the "necessary features"
    - The specific implementation details are hidden and left to the subclasses
- **[Defining an Abstract Method]** To create an abstract method, use the `@abstractmethod` decorator

```python

# Abstract class
class Vehicle(ABC):
    def drive(self):
        print("The vehicle is used for driving")

    @abstractmethod
    def start_engine(self):
        pass
```

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

### Implementing Abstract Methods in Child Classes

- **[Inheritance Requirement]** When a child class inherits from an abstract base class (like `Vehicle`), it must provide its own specific definition for any abstract methods it inherits
    - You can use the functionality of the parent's concrete methods (like `drive`)
    - However, the abstract methods act as a mandatory blueprint that the child must complete

```python

# Abstract base class
class Vehicle(ABC):
    def drive(self):
        print("The vehicle is used for driving")

    @abstractmethod
    def start_engine(self):
        pass

# Child class implementing the abstract method
class Car(Vehicle):
    def start_engine(self):
        print("Car engine started")
```

![Implementing start_engine in the Car subclass](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2PNNG1WSBXYKG69XRJS15.jpg)
[00:05:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

### Demonstrating Abstraction via Standalone Functions

- **[Concept]** Abstraction can be implemented by creating functions that are independent of specific class implementations
    - These functions interact with objects through their common abstract interfaces
    - This allows the function to process various types of objects (e.g., `Car`, `Motorcycle`) without needing to know their internal details

```python

# Abstract base class
class Vehicle(ABC):
    def drive(self):
        print("The vehicle is used for driving")

    @abstractmethod
    def start_engine(self):
        pass

# Child class providing specific implementation
class Car(Vehicle):
    def start_engine(self):
        print("Car engine started")

# Standalone function demonstrating abstraction
def operate_vehicle(vehicle):
    vehicle.start_engine()
```

![Implementation of abstract class and standalone function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2RV4TE461XNX4SFRWQ3QP.jpg)
[00:06:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

### The Contract of Abstract Methods

- **[The Role of Abstraction]** Abstract methods define a required functionality that is available to the user, but the specific implementation is left to the subclasses
    - The abstract method acts as a blueprint for what the child class *must* do
- **[Implementation Requirement]** When a child class inherits from an abstract base class, it is obligated to implement the abstract methods using its own specific logic
    - If a child class fails to provide an implementation for an `@abstractmethod`, it cannot be instantiated

```python
from abc import ABC, abstractmethod

# Abstract base class
class Vehicle(ABC):
    def drive(self):
        print("The vehicle is used for driving")

    @abstractmethod
    def start_engine(self):
        pass

class Car(Vehicle):
    def start_engine(self):
        print("Car engine started")

def operate_vehicle(vehicle):
    vehicle.start_engine()

car = Car()
operate_vehicle(car)
```

![Implementation of Vehicle abstract class and Car subclass](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2TAD11XRGK8RNVQZ93ZJZ.jpg)
[00:07:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

### Summary of Abstraction

- **[The Essence of Abstraction]** It is the concept of hiding complex implementation details and showing only the necessary features of an object
    - This approach helps in reducing programming complexity and effort
- **[Practical Application]** In Python, this is achieved by using abstract base classes where:
        - Certain functionalities (concrete methods) can be shared across all subclasses
        - Other functionalities (abstract methods) act as a blueprint, forcing subclasses to handle the complex implementation details

```python
from abc import ABC, abstractmethod

# Abstract base class
class Vehicle(ABC):
    def drive(self):
        print("The vehicle is used for driving")

    @abstractmethod
    def start_engine(self):
        pass

# Child class implementing the abstract method
class Car(Vehicle):
    def start_engine(self):
        print("Car engine started")

def operate_vehicle(vehicle):
    vehicle.start_engine()
    vehicle.drive()

car = Car()
operate_vehicle(car)
```

![Output of the operate_vehicle function showing abstraction in action](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2WJDQCEGV20B4S5RFWWT2.jpg)
[00:08:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

## Magic Methods

- **[Definition]** Magic methods are predefined methods in Python that can be overridden to change the behavior of objects
    - They are also known as **dunder methods** (short for "double underscore" methods)
    - They are characterized by starting and ending with double underscores (e.g., `__init__`)
- **[Purpose]** They enable you to define how objects behave during built-in operations
    - This includes arithmetic operations, comparisons, and more

![Definition and examples of magic methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2VXSJ1T9KWJF8HNVD64SM.jpg)
[00:00:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### Common Magic Methods

| Method | Description |
| --- | --- |
| `__init__` | Initializes a new instance of a class |
| `__str__` | Returns a string representation of an object |
| `__repr__` | Returns an official string representation of an object |
| `__len__` | Returns the length of an object |
| `__getitem__` | Gets an item from a container |
| `__setitem__` | Sets an item in a container |

[00:01:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

## Magic Methods

- Also known as **dunder methods** (double underscore methods)
    - These are special methods that both start and end with double underscores
    - They enable you to define how objects behave during built-in operations, such as arithmetic, comparisons, and more

![Common Python magic methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2WV45CH6D18C1VAB7X7MS.jpg)
[00:01:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### Common Examples of Magic Methods

- `__init__`: Initializes a new instance of a class (the constructor)
- `__str__`: Returns a string representation of an object
- `__repr__`: Returns an official string representation of an object
- `__len__`: Returns the length of an object
- `__getitem__`: Gets an item from a container
- `__setitem__`: Sets an item in a container

[00:02:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### Magic Methods

- **[Definition]** Magic methods are special methods used to define the default behavior of an object for built-in operations
    - These include operations like arithmetic, comparisons, and object representation
- **[The&#32;`__str__`&#32;Method]** This specific magic method is used to return a string representation of an object
    - By default, printing a class instance shows a generic object reference
    - You can override `__str__` to provide a custom, human-readable string when the object is printed

![List of magic methods in a notebook cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2WR0Y767VGEJ2JTWCH02X.jpg)
[00:02:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

```python

# Default behavior when printing an object without __str__ defined
print(person)

# Output: <__main__.Person object at 0x800029E5D9940>
```

![Default string representation of a Person object](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2WR0YV6PQBW68E8S5KVJY.jpg)
[00:03:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

[00:03:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### Implementing the `__init__` Magic Method

- **[Purpose]** The `__init__` method is a magic method used to initialize the attributes of an object when a new instance is created
- **[Implementation]** It takes `self` as the first parameter to refer to the specific instance being created, followed by any other arguments required for initialization

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
```

![Defining the Person class with __init__ method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2YRMG8AGVK8GB9QMPC70H.jpg)
[00:03:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

- **[Note on Indentation]** Proper indentation is critical when defining methods within a class to ensure the Python interpreter recognizes them as part of the class scope.

[00:04:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### Overriding the `__str__` Magic Method

- **[Default Behavior]** When you print an object without defining a `__str__` method, Python provides a default string representation that includes the object's class name and its memory address

```python

# Default output when __str__ is not overridden
<__main__.Person object at 0x8000029E5D31D4C0>
```

![Default object representation showing memory address](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R30JA6PR2YEDGVFNE55SCF.jpg)
[00:04:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

- **[Customizing Output]** You can override the default behavior by implementing the `__str__` magic method within your class
    - This method should return a string that represents the state of the object in a human-readable format

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"{self.name}, {self.age} years old"

person = Person("Krish", 34)
print(person)
```

![Implementation of the __str__ magic method for custom string representation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R30JA6K4ZK5FZ6Y6R6RQ0Q.jpg)
[00:05:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

- **[Result]** Instead of a memory address, `print(person)` now outputs the specific details defined in the `__str__` method, such as `Krish, 34 years old`.

[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### Customizing Object Representation with `__str__`

- **[Overriding&#32;`__str__`]** By providing a specific implementation of `__str__`, you change how the object is displayed when passed to `print()`
    - Instead of the default `<__main__.Person object at ...>`
    - It returns a custom string defined by your logic

![Implementing the __str__ magic method in a Person class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R2YX7PNMYZYW2ZBP2WS7TY.jpg)
[00:05:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"{self.name}, {self.age} years old"

person = Person("KRish", 34)
print(person)
```

- **[Result]** The output is now a readable string:
    - `KRish, 34 years old`

[00:06:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### The `__repr__` Magic Method

- **[Purpose]** Used to return an official string representation of an object
- **[Implementation]** Can be overridden within a class to provide a custom, structured string

![Implementing the `__repr__` magic method in a Person class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R34CV7MHR7R1YBNMC2YAZV.jpg)
[00:06:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"{self.name}, {self.age} years old"

    def __repr__(self):
        return f"Person(name={self.name}, age={self.age})"

person = Person("KRish", 34)
print(person)
print(repr(person))
```

- **[Usage]** While `print(person)` calls the `__str__` method, calling `repr(person)` explicitly triggers the `__repr__` implementation
    - In the example, `repr(person)` returns: `Person(name=KRish, age=34`

[00:07:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### Summary of Magic Methods

- **[Core Functionality]** Magic methods provide the default implementation for object behaviors
    - They allow you to customize how objects interact with Python's built-in operations
    - To change the default behavior, you simply override the specific magic method within your class
- **[Further Exploration]** There are many more magic methods available for different purposes
    - Beyond the common ones, you can explore methods like `__doc__` for documentation
    - Advanced topics include object overloading, which involves using these methods to implement custom operator behaviors

![Summary of common magic methods and their purposes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R35GXFQVTSKS5R1CPAREC6.jpg)
[00:07:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

[00:07:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062715#overview)

### Operator Overloading and Customization

- **[Concept]** Operator overloading allows you to define how built-in operators behave when applied to your own custom objects
    - This is achieved by implementing specific magic methods that correspond to those operators
    - It makes custom types (like mathematical vectors or complex numbers) feel like native Python types
- **[Example: Complex Numbers]** A custom class can handle both a real and an imaginary part to support mathematical operations
    - Implementing methods like `__add__` or `__eq__` allows for operations like `c1 + c2` or `c1 == c2` to work seamlessly

```python

# Example of equality comparison for a ComplexNumber class
def __eq__(self, other):
    return self.real == other.real and self.imag == other.imag

# Example of string representation for a ComplexNumber class
def __repr__(self):
    return f"{self.real}+{self.imag}i"
```

![Operator overloading implementation for ComplexNumber class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R34VA8J7KHW3ADMJ3GDAKT.jpg)
[00:08:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062715#overview)

- **[Summary]** Magic methods and operator overloading are powerful features that enable complete customization of operator functionality based on the specific requirements of an application.

[00:08:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062715#overview)

- **[Mechanism]** Abstract base classes allow for a mix of functionalities:
    - **Concrete methods**: Certain features (like `drive`) can be implemented in the base class and used directly by child classes.
    - **Abstract methods**: Complex implementation details are hidden and left to be overridden by specific child classes (like `Delight`).
- **[Core Definition]** Abstraction is the concept of hiding complex implementation details and showing only the necessary features of the object.

[00:00:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

### Custom Exceptions (Raise and Throw an exception)

![Introduction to custom exception handling](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3610ST5BZ7J86EQGR76GS.jpg)
[00:00:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

- **[Concept]** Developers often create custom exception handlers to manage specific, application-level errors that occur within a project
- **[Purpose]** Custom exceptions allow for more precise error handling compared to generic built-in exceptions

#### Example Scenario: Age Validation

- **[The Problem]** Imagine an exam registration form where an applicant's age must be between 20 and 30 years old
- **[The Goal]** If a user enters an age below 20 or above 30, the application should raise a custom exception to notify them that their age does not fall within the required bracket

[00:01:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

### Creating Custom Exception Classes

- **[Concept]** To manage application-specific errors, you can create your own exception classes by inheriting from the built-in `Exception` class
- **[Generic Base Class]** A common approach is to first create a generic custom error class that serves as a base for more specific exceptions

```python
class Error(Exception):
    pass
```

![Defining a generic Error class inheriting from Exception](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R372TPK4W75A2QBHXGKR9R.jpg)
[00:01:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

- **[Specific Exceptions]** You can then create specialized exception classes by inheriting from your generic custom error class
    - This allows you to categorize different types of errors within your application

```python
class dobException(Error):
    pass
```

![Defining a specific dobException inheriting from the custom Error class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R372TP327Y1Z0RZK2W7Y5J.jpg)
[00:01:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

- **[Customizing Messages]** While the `pass` keyword can be used for simple exceptions, you can also customize the exception to include specific error messages that will be displayed when the exception is raised and printed.

[00:02:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

### Using Custom Exceptions in Practice

- **[Hierarchy Strategy]** Instead of inheriting directly from the built-in `Exception` class for every error, it is better to create a base custom error class first
    - This base class acts as a generator for all subsequent application-specific exceptions
    - All specific custom exceptions then inherit from this base class

```python
class Error(Exception):
    pass

class dobException(Error):
    pass
```

![Custom exception class hierarchy](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R388EBR1YTM65CXSA0SP86.jpg)
[00:02:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

- **[Practical Implementation]** To trigger these exceptions, user input can be captured and validated
    - Using `input()` captures data as a string, so it must be cast to `int()` for numerical operations like age calculation

```python
year = int(input("Enter the dob"))

# age calculation logic follows...
```

![Prompting user for input to trigger exception](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R388EB5Y9SZ2KC9MM5H47W.jpg)
[00:03:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

[00:03:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

### Implementing Age Validation Logic

- **[Logic Flow]** The code calculates an age based on a year input and then checks if it falls within a specific valid range
    - A valid age is defined as being between 20 and 30 (inclusive)
    - If the age is valid, a confirmation message is printed
    - If the age falls outside this range, the code enters an `else` block to handle the exception

```python
year = int(input("Enter the dob"))
age = 2024 - year

if age <= 30 and age >= 20:
    print("The age is valid so you can apply for the exam")
else:

# Logic for handling invalid age would go here
```

![Implementation of age validation logic in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3947J89M58FW7GH92KCNA.jpg)
[00:03:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

[00:04:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

### Handling Raised Custom Exceptions

- **[The Problem]** Simply using the `raise` keyword to trigger a custom exception is insufficient on its own
    - If an exception is raised but not caught, the program will encounter an error and stop executing
- **[The Solution]** To manage custom errors properly, you must use a `try-except` block
    - The `try` block contains the code that might trigger the exception
    - The `except` block specifies which exception to catch and how to handle it (e.g., printing a message instead of crashing)

```python
try:
    year = int(input("Enter the dob"))
    age = 2024 - year
    if age <= 30 and age >= 20:
        print("The age is valid so you can apply for the exam")
    else:
        raise dobException
except dobException:

# Code to handle the custom exception goes here
    pass
```

![Implementing try-except block to handle dobException](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R38QZ4GM7J1R2MB9WXQNNM.jpg)
[00:05:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

[00:05:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

### Catching Custom Exceptions

- **[The Workflow]** Raising a custom exception is only half the process; it must be paired with error handling to prevent the program from crashing
    - **Raise**: Use the `raise` keyword to trigger the custom exception when validation fails
    - **Catch**: Use a `try-except` block to intercept the specific custom exception and provide a user-friendly message

```python
try:
    if age < 30 and age > 20:
        print("The age is valid so you can apply for the exam")
    else:
        raise dobException
except dobException:
    print("Sorry, your age should be greater than 20 or less than 30")
```

![Implementation of try-except block to catch dobException](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R38XB7074NF3F23APKHP6Y.jpg)
[00:06:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

[00:06:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

### Practical Application of Custom Exceptions

- **[User Experience]** Custom exceptions allow developers to provide specific, human-readable messages to the end-user
    - This helps users understand exactly why an error occurred (e.g., an age being outside a required range) rather than receiving a generic system error
- **[Error vs. Bug]** In many application scenarios, custom exceptions are triggered by client-side input mistakes rather than actual coding errors or bugs in the logic
- **[Logging]** Custom exceptions are essential for application logging, allowing developers to track and analyze specific types of exceptional behavior within the system

```python
try:
    if age < 30 and age > 20:
        print("The age is valid so you can apply for the exam")
    else:
        raise dobException
except dobException:
    print("Sorry, your age should be greater than 20 or less than 30")
```

![Executing age validation with custom exception handling](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3A5BBYYKA6YB9YVDRQ7JS.jpg)
[00:06:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

[00:00:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

## Iterators

- **[Definition]** Advanced Python concepts that enable efficient looping and memory management
    - They provide a way to access elements of a collection sequentially
    - This is achieved without exposing the underlying structure of the collection

![Definition of Iterators and their benefits](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3ATKHDSAJB5Q99T2CJBV9.jpg)
[00:00:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

- **[Basic Iteration Example]** A standard way to traverse a collection is using a `for` loop

```python
my_list = [1, 2, 3, 4, 5, 6]

for i in my_list:
    print(i)
```

![Iterating through a list using a for loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3ATKHV11DXXQSFW708J89.jpg)
[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

- **[Type Verification]** Checking the type of a list object confirms it is a standard Python list

```python
type(my_list)

# Output: list
```

[00:01:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

### Iterators

- **[Definition]** A mechanism that allows for efficient looping and memory management by accessing elements of a collection sequentially without exposing the underlying structure
- **Creating an Iterator**
    - Use the `iter()` keyword/function on a collection (like a list)
    - **[Example]**

```python
list = [1, 2, 3, 4, 5, 6]
iterator = iter(list)
print(type(iterator))
```

![Creating an iterator from a list and checking its type](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3AQG9D2WTX4YK9TN9B98W.jpg)
[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

- **[Result]** When `iter()` is called on a list, the resulting object is of the class `list_iterator`

[00:03:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

### Using the `next()` Function

- **[Concept]** Iterators support lazy loading, meaning they only retrieve and display one value at a time as requested
- **[Manual Iteration]** The `next()` function can be used to manually advance the iterator to the next element

```python

# Iterate through all the element
next(iterator)
```

![Using the next() function to retrieve an element from an iterator](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3CHGHJAJXSW5H2F49JGYK.jpg)
[00:03:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

- **[Process]** Each subsequent call to `next()` moves to the next item in the sequence:
    - First call returns `1`
    - Second call returns `2`
    - ...and so on until the end of the list is reached
- **[Exhausting the Iterator]** When `next()` is called and there are no more elements left in the collection, Python raises a `StopIteration` error

```python

# Attempting to call next() on an exhausted iterator
next(iterator)
```

```text
StopIteration
Traceback (most recent call last)
  File "<stdin>", line 3
    next(iterator)
StopIteration
```

![StopIteration error when next() is called on an empty iterator](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3CHGJQP3ND9YTGTRFDT21.jpg)
[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

### Handling StopIteration Exception

- **[Purpose]** To prevent the program from crashing when `next()` is called on an exhausted iterator
- **[Implementation]** Wrap the `next()` call within a `try-except` block to catch the `StopIteration` error

```python
iterator = iter(my_list)

try:
    next(iterator)
except StopIteration:
    print("The end")
```

![Implementing try-except to handle StopIteration](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3G6ARXXRJV492SMB3BQ5M.jpg)
[00:04:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

[00:04:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

### Execution Flow of Iterator Handling

- **[Process]** When executing a `try-except` block with an iterator, the program follows a specific lifecycle:
        - The `next()` function is called repeatedly
        - Each call retrieves the subsequent element (e.g., 2, 3, 4, 5, 6)
        - Once the last element is reached, the next call triggers the `StopIteration` exception
        - The `except` block catches the error and executes the fallback logic

![Output of handling StopIteration with a custom message](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3H4SGP5CJZPGTH3FP871A.jpg)
[00:05:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

```python
iterator = iter(my_list)

try:
    print(next(iterator))
except StopIteration:
    print("There are no elements in the iterator")
```

- **[Result]** Instead of a traceback error, the output provides a clear indication that the iteration is complete:
    - Output: `There are no elements in the iterator`

[00:05:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

### String Iterators

- **[Concept]** The `iter()` function and `next()` mechanism work on strings just as they do on lists
- **[Example]**

```python

# String iterator
my_string = "Hello"
string_iterator = iter(my_string)

print(next(string_iterator)) # Output: H
print(next(string_iterator)) # Output: e
```

![Iterating through a string using an iterator](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R3J41KGP6FTQ25YK0FFYER.jpg)
[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

- **[Benefit]** Using iterators on strings provides efficient looping and memory management by accessing characters one by one

---

[← Previous](./Python-Prerequisites-Part-08.md) · [Index](./Python-Prerequisites.md) · Next →
