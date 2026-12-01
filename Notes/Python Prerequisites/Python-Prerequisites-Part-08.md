# Python Prerequisites: Part 8 of 9

[← Previous](./Python-Prerequisites-Part-07.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-09.md)

## Classes and Objects

### Object-Oriented Programming (OOP)

- A programming paradigm that uses "objects" to design applications and computer programs
    - It allows for modeling real-world scenarios using classes and objects
    - Using classes and objects increases code usability and efficiency when developing end-to-end, real-world projects

### Defining a Class

- A class is a blueprint for creating objects
    - It contains separate attributes and separate methods

```python

## A class is a blue print for creating objects. Attributes,methods
```

![Introduction to Classes and Objects in OOP](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8HVYSD0JW0V3CCWT45BWG.jpg)
[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:00:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Defining and Instantiating Classes

- **[Defining a Class]** A class is a blueprint used for creating objects. Use the `class` keyword followed by the class name to define it.

```python

# A class is a blueprint for creating objects. Attributes, methods
class Car:
    pass
```

![Defining a Car class in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8K4SD63GZXJP4FV1D5Q8Q.jpg)
[00:01:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Instantiating Objects]** Objects are specific instances created from the class blueprint. This process is often referred to as instantiating an object from the class.
    - Even if they come from the same class, they can represent different entities (e.g., different brands or colors).

```python
car = Car()

# Creating different objects from the same Car class
audi = Car()
bew = Car()

print(type(audi))
```

![Instantiating multiple objects from the Car class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8K4SDBTP2GXGJH58JMASS.jpg)
[00:01:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Verifying Object Type]** You can use the `type()` function to confirm that an object is indeed an instance of its parent class.

[00:01:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Distinguishing Classes from Objects

- A class serves as a real-world entity or blueprint
    - It defines the structure and features that its objects will have
- An object is a specific instance instantiated from a class
    - For example, if `Car` is the class, `audi` is an object created from it

![Defining a Car class and instantiating objects](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8MCXN97MDR8SJMNJ9S9V7.jpg)
[00:02:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- Printing an object displays its class type and its unique memory location
    - Example output: `<class '__main__.Car'>` at `0x000001A007FF20`

![Output showing the Car object and its memory address](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8MCXP7HQGDK5ZHGTFMR15.jpg)
[00:02:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:02:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Instance Variables and Methods

- **[Instance Variables]** These are variables that belong to a specific instance of a class, allowing each object to maintain its own unique data.
    - For example, in a `Dog` class, different dog objects can have different values for an attribute like `windows` (though logically applied to a `Car` class in the demo).

```python

### Instance Variable and Methods
class Dog:

# Instance variables would be defined here
    pass
```

![Introduction to instance variables and methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8NMXNV98312A49TDRDZW3.jpg)
[00:03:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Accessing Instance Variables]** You can access an instance variable using the dot notation (`object.variable_name`).

```python

# Example of accessing an instance variable
audi.windows = 4
print(audi.windows)
```

![Accessing the windows attribute of an audi object](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8NMXNPTGMHZ8BS28WYGY4.jpg)
[00:03:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:03:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Manipulating Object Attributes

- Attributes represent specific properties or characteristics of an object
    - For example, a `Car` object might have a `windows` attribute
- **[Manual Attribute Assignment]** You can add or change an attribute on a specific object instance after it has been created

```python

# Adding an attribute to an existing object
audi.windows = 4
print(audi.windows)
```

![Manually assigning the windows attribute to the audi object](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8R2DSMTVG5QTBNRKDBCSV.jpg)
[00:04:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Why Manual Assignment is Improper]** Initializing attributes this way is not a proper practice
    - It leads to inconsistency between objects of the same class
    - If you create a new object (e.g., `tata = Car()`) and attempt to access an attribute that was only manually added to a previous object, it will not exist for the new instance

```python
tata = Car()

# This would cause an error because 'windows' was never defined in the class blueprint
print(tata.windows)
```

[00:04:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Improper Attribute Assignment

- Assigning an attribute to a specific object instance does not make it a part of the class definition.
- Attempting to access an attribute that hasn't been properly defined results in an `AttributeError`.

```python

# Improperly adding an attribute to an instance
tata.windows = 4

# This will raise an AttributeError because 'windows' was not defined in the Car class
print(tata.windows)
```

![AttributeError when accessing undefined attribute](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8QK8780X6AKTNC5K7MTPD.jpg)
[00:05:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Inspecting Objects with `dir()`

- The `dir()` function can be used to list all the attributes and methods available for a given object.
- This list includes both user-defined attributes and Python's built-in magic methods (e.g., `__class__`, `__init__`, `__str__`).

```python
dir(tata)
```

![Output of dir(tata) showing built-in methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8QK87TMTSK83836M5JBSM.jpg)
[00:05:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

```python

# Example of the types of attributes returned by dir()
['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getstate__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', 'doors']
```

![Detailed list of attributes and methods for the tata object](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8QK87XZBVG6RRP5W01A09.jpg)
[00:06:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:05:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### The `__init__` Method (Constructor)

- **[What it is]** A special method used as a constructor to initialize an object's attributes when it is first created.
- **[Purpose]** It allows you to define and set the initial state (attributes) of an object at the very beginning of its lifecycle.

```python
class Dog:

# __init__ is the constructor
    def __init__(self, name, age):
        self.name = name
        self.age = age
```

![The __init__ method being defined in a Dog class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8QZNPGMHJDFHY2MFP4RRK.jpg)
[00:06:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:06:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### The `self` Parameter in Constructors

- **[Parameters vs. Instance Variables]** Parameters are values passed into the constructor during runtime, which are then assigned to instance variables (properties of the class).
    - In the example, the `name` and `age` parameters are assigned to `self.name` and `self.age` to ensure they are stored within the object.

```python

## Instance Variable and Methods
class Dog:

## constructor
    def __init__(self, name, age):
        self.name = name
        self.age = age
```

![Assigning parameters to instance variables in the __init__ method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8SJF6JK0SS3NC0JPSXSH4.jpg)
[00:07:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[The&#32;`self`&#32;Keyword]**
    - `self` is used as the first parameter in a constructor to refer to the specific instance being created.
    - **[Best Practice]** While you could technically use any name (like `chris`), using `self` is the universal standard and good practice in the Python community.
    - It allows the method to access and modify the attributes belonging to that specific object.

[00:07:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Initializing Instance Variables via `self`

- **[The Role of&#32;`self`]** Within a class method, `self` refers to the specific instance of the object being created or manipulated.
- **[Mapping Parameters]** To store data provided during instantiation, you assign the parameter value to an attribute using `self`.
    - `self.name = name`: This takes the value from the `name` parameter and stores it in the object's `name` attribute.
    - `self.age = age`: This takes the value from the `age` parameter and stores it in the object's `age` attribute.

![Assigning parameters to instance variables using self](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8SND9EDC4R9KY1Y41EBYY.jpg)
[00:08:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

```python
class Dog:

# constructor
    def __init__(self, name, age):
        self.name = name
        self.age = age
```

### Object Instantiation

- When creating an object, you pass the required values as arguments to the class name.
- These arguments are then processed by the `__init__` method to set up the object's initial state.

```python

# Creating an object with specific values for name and age
dog1 = Dog("Buddy", 3)
```

![Instantiating a Dog object with name and age](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8SNDAMB8ZSK3CQE7NAGTZ.jpg)
[00:08:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:08:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Instantiating Classes with Required Arguments

- When a class constructor (`__init__`) defines specific parameters, they must be provided during object instantiation.
- **[Error Case]** Failing to provide these required arguments results in a `TypeError` indicating missing positional arguments.

```python
class Dog:

# constructor
    def __init__(self, name, age):
        self.name = name
        self.age = age

# This would raise a TypeError because name and age are missing
dog1 = Dog()
```

![TypeError when missing required arguments](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8V21454GRDP9Q2PGWJTW0.jpg)
[00:09:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Correct Case]** Passing the required values (e.g., "Buddy" and 3) triggers the constructor, which assigns these values to the instance variables.

```python

# Correct instantiation with required arguments
dog1 = Dog("Buddy", 3)

print(dog1)
```

![Correctly instantiating a Dog object](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8V214J15M11Y98BJ49NR4.jpg)
[00:09:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Accessing Instance Variables

- Once an object is instantiated, its unique data (instance variables) can be retrieved using dot notation.

```python

# Accessing specific attributes of the dog1 object
print(dog1.name)
print(dog1.age)
```

- **Output Example:**
    - `dog1.name` $\rightarrow$ `Buddy`
    - `dog1.age` $\rightarrow$ `3`

![Accessing instance variables name and age](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8V215XT3YRFZF85A7SZ0K.jpg)
[00:09:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:09:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Creating Multiple Objects

- You can create any number of unique objects from a single class definition.
- Each object maintains its own independent state via its instance variables.

```python

# Creating a second dog object
dog2 = Dog("Lucy", 4)

# Accessing instance variables for the new object
print(dog2.name)
print(dog2.age)
```

![Accessing instance variables of a second Dog object](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8VJ2JF0QB6KDQMZD092JQ.jpg)
[00:10:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Instance Variable Scope and Dynamic Assignment

- **[Constructor Definition]** By default, the instance variables available to an object are those defined within the `__init__` method.
- **[Dynamic Addition]** If a specific model or instance requires additional data not covered by the constructor, you can add new instance variables directly to that instance using the `self` keyword.

```python

# Example of adding a new attribute to a specific instance
self.new_variable = value
```

[00:10:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Instance Variables vs. Instance Methods

- **[Instance Variables]** These represent the properties or state of an object.
    - Example: A dog's `name` and `age` are instance variables because they describe the dog.
- **[Instance Methods]** These represent the behaviors or functionalities of an object.
    - Example: A dog `barking` or `running` at a specific speed are instance methods because they are actions the object can perform.

### Defining a Class with Instance Methods

- To add behavior to a class, you define functions within the class block that take `self` as their first parameter.

```python
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age

# Instance method representing a behavior
    def bark(self):
        print(f"{self.name} is barking!")

# Instance method with parameters
    def run(self, speed):
        print(f"{self.name} is running at {speed} km/h.")

# Creating an object and calling its methods
dog1 = Dog("Buddy", 3)
dog1.bark()
dog1.run(15)
```

![Code defining a Dog class with instance variables](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8XD17KZEMTAG4JE6AJJ2G.jpg)
[00:11:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:11:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Defining Instance Methods

- **[Purpose]** Instance methods are functions defined within a class that represent actions or behaviors an object can perform.
- **[The Role of&#32;`self`]** Just like in the constructor, `self` must be the first parameter of an instance method.
    - This allows the method to access the specific instance's variables (like `name` or `age`) using dot notation.

```python
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def bark(self):
        print("Some barking sound")
```

![Defining a bark instance method within the Dog class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8X9FEHYWTXMM71C18GH8A.jpg)
[00:12:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Accessing Properties]** Because `self` is passed to the method, you can use it to reference the object's attributes inside the function body.
        - For example, if a method needed to print the dog's name, it would use `print(self.name)`.

[00:12:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Defining and Calling Instance Methods

- **[The Purpose of Methods]** Methods are functions defined inside a class that represent the actions or behaviors an object can perform.
- **[Accessing Data via&#32;`self`]** To make a method's behavior dependent on the specific object's data, use `self` to reference instance variables.

```python

# Define a class with instance methods
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def bark(self):
        print(f"{self.name} says woof")
```

![Defining a Dog class with a bark method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8YETQRR19R17M9H18BQ3K.jpg)
[00:13:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Executing a Method]** Once an object is instantiated, you call its methods using dot notation followed by parentheses.

```python

# Creating an object
dog1 = Dog("Buddy", 3)

# Calling the bark method
dog1.bark()
```

![Calling the bark method on an instance](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8YETRAD3BZEMH6JA0YVWB.jpg)
[00:13:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Output]**
    - `Buddy says woof`

[00:13:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### The Concept of a Class as a Blueprint

- **[Core Definition]** A class acts as a blueprint for creating objects.
    - It defines the structure that all objects created from it will follow.
- **[Shared Structure, Unique Data]** Different objects created from the same class use the same properties and methods, but the data within those properties is specific to each object.
    - For example, two different dogs can both `bark()`, but one will say "Buddy says woof" and the other will say "Lucy says woof" because the method accesses the unique instance variable via `self`.

```python

# Define a class with instance methods
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def bark(self):
        print(f"{self.name} says woof")

dog1 = Dog("Buddy", 3)
dog2 = Dog("Lucy", 4)

dog1.bark()
dog2.bark()
```

[00:15:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Modeling a Bank Account

- **[The Goal]** To design an application that manages banking operations like withdrawing money, depositing money, and checking balances using classes.
- **[Naming Convention]** It is good practice to use capital letters when defining a class name (e.g., `BankAccount`).

```python

### Modeling a Bank Account

## Define a class for bank account
class BankAccount:
```

![Modeling a Bank Account in code](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P901F92EJBCJM8J4TTJQHP.jpg)
[00:15:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

#### The `__init__` Constructor for Bank Accounts

- The constructor is used to initialize the account with specific details.
- **[Parameters]** The account requires:
    - `owner`: Information about the account holder.
    - `balance`: The starting amount of money.
- **[Default Values]** Since a new account typically starts with no money, the `balance` parameter is set to a default value of `0`.

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance
```

![Defining BankAccount constructor with default balance](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P901F9RDNN0HX9KFR56G0Z.jpg)
[00:16:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:16:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Modeling a Bank Account

- **[Class Definition]** A `BankAccount` class is created to represent a bank account entity.
- **[The Constructor]** The `__init__` method is used to set up the initial state of the account.
    - **[Naming Conventions]** While parameter names don't *have* to match attribute names, it is a common best practice among developers to use the same names for clarity.
    - `self.owner = owner`: Assigns the provided owner name to the instance.
    - `self.balance = balance`: Assigns the initial balance to the instance.

![Bank Account class definition with __init__ method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P92591CTTG4TA796E8WS7M.jpg)
[00:16:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

```python

## Modeling a Bank Account

## Define a class for bank account
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance
```

- **[Instance Variables]** `owner` and `balance` are the attributes (state) of the `BankAccount` object.

### Defining the `deposit` Method

- **[Purpose]** An instance method named `deposit` is defined to allow adding money to the account balance.
- **[Parameters]** The method takes `self` (to access the instance's balance) and `amount` (the quantity to be added).

```python
def deposit(self, amount):

# Logic to increase balance will go here
        pass
```

[00:17:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Implementing Bank Account Methods

#### The `deposit` Method

- This method increases the account balance by a specified amount
- **[Using&#32;`self`]** Inside the method, `self.balance` must be used to access the specific instance's balance, rather than just `balance` which refers to the local parameter

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount
        print(f"{amount} is deposited. New balance is {self.balance}")
```

![Implementation of the deposit method in BankAccount class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P93QR84T5P61RMFMPKVSKM.jpg)
[00:17:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

#### The `withdraw` Method

- This method is intended to decrease the account balance
- **[Validation Logic]** Before performing the withdrawal, the code checks if the requested `amount` is greater than the current `self.balance` to prevent overdrafts

```python
def withdraw(self, amount):
        if amount > self.balance:

# Logic for handling insufficient funds would go here
            pass
```

![Starting the implementation of the withdraw method with balance validation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P93QR9XGEGHZPV4K5TDW7E.jpg)
[00:17:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:18:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Implementing the `withdraw` Method

- The method checks if the requested amount is greater than the current balance
    - If the amount is too high, it prints "Insufficient funds!"
    - If the amount is valid, it subtracts the amount from the current balance using the `-=` operator

```python
def withdraw(self, amount):
    if amount > self.balance:
        print("Insufficient funds!")
    else:
        self.balance -= amount
```

![Implementing the withdraw method logic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P9309GZPDE3D8P36Y2HFB8.jpg)
[00:18:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:19:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Implementing the `get_balance` Method

- **[Purpose]** A new method `get_balance` is added to allow users to check the current amount of money in the account.
- **[Implementation]** The method uses the `self` keyword to access and return the current `balance` attribute.

```python
def get_balance(self):
    return self.balance
```

![Implementation of get_balance method in BankAccount class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P94EGE3FMDV0ZW499VVHRE.jpg)
[00:19:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Instantiating a Bank Account

- **[Object Creation]** After defining all necessary methods (`deposit`, `withdraw`, and `get_balance`), a new instance of the `BankAccount` class is created.
- **[Example]** An account is initialized for an owner named "Krish".

```python

# create an account
account = BankAccount("Krish")
```

![Instantiating a BankAccount object for Krish](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P94EGEKHGE292YSWJRX9HR.jpg)
[00:20:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:20:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Instantiating and Testing the `BankAccount` Class

- **[Instantiation]** A new `BankAccount` object is created by passing an owner name and an initial balance to the constructor.

```python
account = BankAccount("Krish", 5000)
print(account.balance)
```

![Instantiating BankAccount and checking balance](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P95KEMP07VK2FBJMPQBZME.jpg)
[00:20:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Method Execution]** Calling the `deposit` method updates the instance's `balance` attribute.

```python
account.deposit(100)
```

- **[Verification]** The output confirms the state change:
    - Initial balance: 5000
    - After depositing 100: 5100

```text
100 is deposited. New balance is 5100
```

[00:21:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Finalizing the Bank Account Implementation

#### The `get_balance` Method

- **[Purpose]** A method to retrieve and display the current account balance.

```python
def get_balance(self):
        return self.balance
```

#### Testing the `BankAccount` Class

- The speaker demonstrates a sequence of operations on a `BankAccount` instance to verify the logic works as expected:
    1. **Deposit**: Adding money to the balance.
    2. **Withdraw**: Subtracting money from the balance.
    3. **Check Balance**: Using `get_balance()` to see the final state.

```python

# Example execution flow
account.deposit(100)
account.withdraw(300)
print(account.get_balance())
```

![Testing BankAccount methods and checking final balance](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P96750T5377E8VF7SDCH7W.jpg)
[00:21:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Execution Result]** After depositing 100 and withdrawing 300, the final balance is correctly displayed (e.g., 4800 in the demonstration).
- **[OOP Summary]** The complete system utilizes three core components:
    - **Class**: The blueprint (`BankAccount`).
    - **Instance Variables**: The state (`self.owner`, `self.balance`).
    - **Instance Methods**: The behaviors (`deposit`, `withdraw`, `get_balance`).

![Full BankAccount class implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P96750JX5SFXG5GNPVK9DA.jpg)
[00:21:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:22:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Summary of Object-Oriented Programming

- **[The Role of&#32;`self`]** The `self` keyword is essential for accessing and modifying instance variables from within instance methods.
    - **[Constraint]** The `self` keyword cannot be used outside of the class context.
- **[Core Benefits of OOP]**
    - Allows for modeling real-world scenarios using classes and objects.
    - Enables the creation of structured code through instance variables (state) and instance methods (behavior).

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount
        print(f"{amount} is deposited. New balance is {self.balance}")

    def withdraw(self, amount):
        if amount > self.balance:
            print("Insufficient funds!")
        else:
            self.balance -= amount
            print(f"{amount} is withdrawn. New Balance is {self.balance}")

    def get_balance(self):
        return self.balance
```

![Complete BankAccount class implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P96H137TASYY7635G5TKAH.jpg)
[00:22:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

---

### Conclusion

![OOP lesson summary notes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P96H13WGX30E3KFZ095FSH.jpg)
[00:22:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[OOP Purpose]** Object-Oriented Programming allows you to model real-world scenarios using classes and objects.
- **[Lesson Recap]**
    - Creating classes and objects
    - Defining instance variables
    - Defining instance methods
    - Performing operations using these components

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

## Inheritance In Python

![Introduction to inheritance in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QYTVAEHR04F8RS20NZZ0DC.jpg)

- **[Definition]** A fundamental concept in Object-Oriented Programming (OOP) that allows a class to inherit attributes and methods from another class.
- **[Scope of Discussion]** The lesson will cover:
    - Single inheritance
    - Multiple inheritance

### Real-World Analogy

- Inheritance is modeled after real-world scenarios, such as inheriting property (like a house or land) from parents.
- **[Directionality]** The relationship is one-way: children inherit from parents, but parents do not inherit from their children.

[00:00:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

## Inheritance in Python

- A fundamental OOP concept where a class can inherit attributes and methods from another class
- **[Real-world Analogy]** Similar to how children inherit property (like a house or land) from their parents

### Defining a Parent Class: `Car`

- To demonstrate inheritance, a parent class named `Car` is created
- The class includes a constructor (`__init__`) to initialize specific attributes provided during object instantiation

```python

## Inheritance

## Parent class
class Car:
    def __init__(self, windows, doors, enginetype):
        self.windows = windows
        self.doors = doors
        self.enginetype = enginetype
```

![Defining the Car parent class with constructor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QYTAVE2GGG824MK1YTA31T.jpg)
[00:01:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

[00:01:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Car Class Implementation Details

- Completing the `__init__` method to map parameters to instance variables:

```python
class Car:
        def __init__(self, windows, doors, enginetype):
            self.windows = windows
            self.doors = doors
            self.enginetype = enginetype
```

![Assigning parameters to instance variables in the Car class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QYV73PK1F5S7FXS78YYBYA.jpg)
[00:02:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Why use self?]** It allows the class to store the passed values as attributes belonging specifically to the instance being created
- Defining an instance method `drive` to represent a behavior of the `Car` class:

```python
def drive(self):
        print("The car is driving")
```

![Defining the drive instance method within the Car class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QYV73PH63Z1MYW1EY4JDW1.jpg)
[00:02:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

[00:02:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Car Class Method Implementation

- Completing the `drive` method using an f-string to incorporate the `enginetype` attribute:

```python
class Car:
    def __init__(self, windows, doors, enginetype):
        self.windows = windows
        self.doors = doors
        self.enginetype = enginetype

    def drive(self):
        print(f"The person will drive the {self.enginetype} car")
```

![Implementation of the drive method using self.enginetype](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QYW9JN14G7EVPK0FZZPQSN.jpg)
[00:03:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Why use&#32;`self.enginetype`?]** You cannot access `enginetype` directly inside the method; you must use `self.enginetype` because it is an attribute belonging to the instance.

### Summary of the Parent Class

- The `Car` class serves as a **parent class** with the following structure:
    - **Attributes**: `windows`, `doors`, and `enginetype`
    - **Instance Method**: `drive` (which prints a message based on the engine type)

![Full Car parent class definition](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QYW9JP11E3PJ5G852AGSN4.jpg)
[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

[00:03:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Instantiating the Parent Class

- Creating an instance of `Car` with specific attributes:

```python
car1 = Car(4, 5, "petrol")
```

- **[Instance Details]**:
    - `windows`: 4
    - `doors`: 5
    - `enginetype`: "petrol"
- Calling the `drive` method on the instance:

```python
print(car1.drive())
```

![Calling the drive method on a Car instance](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QYY209JZSZTC3JRBEKX44T.jpg)
[00:04:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Observation]**:
    - The output displays: `The person will drive the petrol car` followed by `None`.
    - **[Why&#32;`None`&#32;appears?]** Because the `drive` method uses `print()` to display a message but does not have a `return` statement. In Python, functions/methods that do not explicitly return a value return `None` by default.
- If the `print()` wrapper is removed and only the method is called (`car1.drive()`), only the message is displayed without the `None` value:

```python
car1.drive()

# Output: The person will drive the petrol car
```

[00:04:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Introduction to Child Classes

- To represent different types of cars, a new class can be created that builds upon the existing `Car` blueprint
- **[Example]** A `Tesla` class can be defined to inherit from the `Car` class
    - This means `Tesla` automatically acquires the `windows`, `doors`, and `enginetype` attributes
    - It also inherits the `drive` method
    - **[Why use inheritance?]** It avoids the need to redefine the entire structure, allowing the developer to focus only on adding additional, specific features unique to the `Tesla` model

[00:05:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Implementing a Child Class with Inheritance

- A child class can inherit all attributes and methods from a parent class blueprint without needing to recreate them from scratch
- To create a child class that inherits from `Car`, pass the parent class name in parentheses during the class definition:

```python
class Tesla(Car):

# Tesla inherits from Car
```

![Defining the Tesla child class inheriting from Car](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QYZPPS7CM0Q924BY7389G5.jpg)
[00:06:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Why define a new&#32;`__init__`?]** Even though the child class inherits from the parent, you often need to define a new constructor to handle specific attributes for the child class or to initialize the inherited ones during runtime.
- The `Tesla` class requires the same base attributes as `Car` (`windows`, `doors`, `enginetype`) but can also include additional unique attributes (e.g., `yes` or other Tesla-specific features):

```python
class Tesla(Car):
    def __init__(self, windows, doors, enginetype, additional_attribute):
        self.windows = windows
        self.doors = doors
        self.enginetype = enginetype
        self.additional_attribute = additional_attribute
```

![Tesla class constructor handling inherited and new attributes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QYZPPSV9PHDGS9CPVXZ338.jpg)
[00:06:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

[00:06:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Tesla Class Implementation with `super()`

- Defining the `Tesla` class with an additional attribute `is_selfdriving`:

```python
class Tesla(Car):
    def __init__(self, windows, doors, enginetype, is_selfdriving):
        super().__init__(windows, doors, enginetype)
        self.is_selfdriving = is_selfdriving
```

![Defining Tesla class and using super().__init__()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZ1C1Q6NZJH5EXWB78AA2S.jpg)
[00:07:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Why use&#32;`super().__init__()`?]**
    - Instead of manually writing `self.windows = windows`, `self.doors = doors`, etc., `super()` calls the parent class's `__init__` method.
    - This reuses the existing initialization logic from the `Car` class, reducing redundancy and potential errors.
- The `Tesla` class now possesses:
    - **Inherited Attributes**: `windows`, `doors`, and `enginetype` (via the parent class)
    - **New Attribute**: `is_selfdriving` (specific to `Tesla`)

[00:07:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Completing the Tesla Child Class

- The `Tesla` constructor uses `super().__init__()` to handle attributes inherited from the `Car` class:

```python
class Tesla(Car):
    def __init__(self, windows, doors, enginetype, is_selfdriving):
        super().__init__(windows, doors, enginetype)
        self.is_selfdriving = is_selfdriving
```

![Tesla class implementation using super().__init__()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZ220C752HKW2SPGCWSTGA.jpg)
[00:08:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[How it works]**:
    - `super().__init__(windows, doors, enginetype)`: Calls the `Car` class's `__init__` method to initialize the common attributes.
    - `self.is_selfdriving = is_selfdriving`: Defines and assigns a new attribute that exists only within the `Tesla` class.
- **[Why use&#32;`super()`?]** It avoids the need to manually re-assign `self.windows = windows`, `self.doors = doors`, etc., inside the child class, as the parent class already knows how to handle them.

[00:08:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Adding Unique Methods to the Child Class

- Beyond inheriting attributes and methods, a child class can define its own unique instance methods to provide specialized functionality
- **[Example]** Adding a `selfdriving` method to the `Tesla` class:

```python
class Tesla(Car):
    def __init__(self, windows, doors, enginetype, is_selfdriving):
        super().__init__(windows, doors, enginetype)
        self.is_selfdriving = is_selfdriving

    def selfdriving(self):
        print(f"Tesla supports {self.is_selfdriving}")
```

![Tesla class with inherited attributes and new selfdriving method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZ3B6HWPKT9YM9DX2XVANR.jpg)
[00:09:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Mechanism]** The `selfdriving` method uses an f-string to access the `is_selfdriving` attribute, allowing the output to reflect the specific state of that `Tesla` instance.

[00:09:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Instantiating the Tesla Child Class

- Creating an instance of the `Tesla` class by providing values for both inherited and unique attributes:

```python
tesla1 = Tesla(4, 5, "electric", True)
```

- **[Instance Details]**:
    - `windows`: 4
    - `doors`: 5
    - `enginetype`: "electric"
    - `is_selfdriving`: `True`

![Full Tesla child class definition](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZ48NETB09V5YRXHWQT16H.jpg)
[00:09:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- Accessing the unique `selfdriving` method of the `Tesla` instance:

```python
print(tesla1.selfdriving())
```

- **[Output]**:
    - `Tesla supports self driving : True`
    - `None` (appears because the method uses `print()` but lacks a `return` statement)

![Executing Tesla instantiation and method call](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZ48NE2HCDT3CVDX0AK1H2.jpg)
[00:10:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

[00:10:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Testing the Tesla Child Class

- **[Execution Flow]** When a `Tesla` instance is created with `Tesla(4, 5, "electric", True)`:
    - The `super().__init__()` call passes the first three arguments to the `Car` class constructor.
    - The `Car` class initializes `windows`, `doors`, and `enginetype`.
    - The `Tesla` constructor then finishes by initializing its own unique attribute, `is_selfdriving`.
- **[Accessing Unique Methods]** The child class can define and call methods that exist only for it:

```python

# Calling the Tesla-specific method
tesla1.selfdriving()

# Output: Tesla supports self driving : True
```

![Tesla class with selfdriving method and instantiation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZ4YQM6KD8YBYCSYKSY54P.jpg)
[00:11:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Accessing Inherited Methods]** The child class instance can also call methods defined in the parent class:

```python

# Calling the inherited method from the Car class
tesla1.drive()

# Output: The person will drive the electric car
```

- **[Summary of Single Inheritance]** A child class instance combines the capabilities of both the parent and the child:
    - It uses the parent's logic for base attributes and methods.
    - It uses the child's logic for specialized attributes and methods.

```mermaid
classDiagram
    class Car {
        +windows
        +doors
        +enginetype
        +drive()
    }
    class Tesla {
        +is_selfdriving
        +selfdriving()
    }
    Car <|-- Tesla
```

[00:11:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Single Inheritance Summary

- The `Tesla` example demonstrates single inheritance because only one child class (`Tesla`) inherits from one parent class (`Car`)
- **[Key Capabilities]** Through inheritance, a child class can:
    - Define new attributes to be initialized during runtime
    - Create additional unique methods
    - Access inherited attributes and methods from the parent

### Multiple Inheritance

- **Definition**: Occurs when a single class inherits from more than one base class

```python

## Multiple Inheritance
```

![Demonstration of single inheritance output](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZ65T8JT8TNJD6KWF606VV.jpg)
[00:12:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

[00:12:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

## Multiple Inheritance

- **[Definition]** Multiple inheritance occurs when a class inherits from more than one base class

### Setting up the first base class: Animal

- Creating an `Animal` class to serve as one of the parent classes
- Defining an `__init__` method to initialize the `name` attribute:

```python
class Animal:
    def __init__(self, name):
        self.name = name
```

- Defining a `speak` method intended to be overridden by subclasses:

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        print("Subclass must implement this method")
```

- **[Note]** The `speak` method is implemented with a print statement as a placeholder, signaling that any subclass inheriting from `Animal` should provide its own specific implementation of this behavior.

[00:13:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Multiple Inheritance

- Occurs when a class inherits from more than one base class
- To implement this, list the parent classes inside the parentheses, separated by commas

#### Implementation Example

![Multiple inheritance setup with Animal, Pet, and Dog classes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZ7X2RQ49NZWAVNWC2X6X6.jpg)
[00:14:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

```python

## Multiple Inheritance

## When a class inherits from more than one base class.

## Base class 1
class Animal:
    def __init__(self, name):
        self.name = name
    def speak(self):
        print("Subclass must implement this method")

## Base class 2
class Pet:
    def __init__(self, owner):
        self.owner = owner

## Derived class
class Dog(Animal, Pet):
    pass
```

- **[Inheritance Structure]** In the example above, the `Dog` class is the child class that derives functionality from both `Animal` and `Pet`:
    - From `Animal`, it can access attributes like `name` and methods like `speak()`
    - From `Pet`, it can access attributes like `owner`

[00:14:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Initializing Multiple Parent Classes in a Child Class

- To access attributes from multiple base classes, the child class's `__init__` method must initialize each parent class
- **[Alternative to&#32;`super()`]** You can call a parent class's constructor directly using the class name
    - Syntax: `ClassName.__init__(self, arguments)`
    - This is useful when you want to be explicit about which parent class is being initialized

```python

# Example of initializing multiple parents explicitly
class Dog(Animal, Pet):
    def __init__(self, name, owner):
        Animal.__init__(self, name)
        Pet.__init__(self, owner)
```

![Multiple inheritance setup with Animal and Pet classes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZAGXEFDFJKPE63DCXAJGF.jpg)
[00:15:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- When using this explicit method, `self` must be passed as the first argument to the parent's `__init__` method
- This ensures that the instance being created is correctly updated with the attributes from all inherited base classes

[00:15:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Initializing Multiple Parent Classes

- When dealing with multiple inheritance, you can initialize attributes from different base classes by calling their `__init__` methods explicitly
    - Instead of `super()`, use the syntax `BaseClassName.__init__(self, ...)`
    - This allows you to precisely pass the required parameters to each specific parent class

![Explicitly calling multiple parent constructors in a child class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZB0YM2P0VBFFNHKF16EGY.jpg)
[00:16:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

```python
class Dog(Animal, Pet):
    def __init__(self, name, owner):
        Animal.__init__(self, name)
        Pet.__init__(self, owner)
```

- **[Why do this?]** While `super()` works for single inheritance, explicitly calling the class name ensures that each parent's unique initialization logic is executed with the correct arguments when multiple parents are involved.

### Implementing Methods in the Child Class

- The child class can define its own methods that leverage attributes gathered from all parent classes
- Example of a `speak` method using an inherited `name` attribute:

```python
def speak(self):
        return f"{self.name} says woof"
```

[00:16:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Completing the Dog Class Implementation

- Finalizing the `speak` method in the `Dog` class to provide a specific implementation using an f-string:

```python
class Dog(Animal, Pet):
    def __init__(self, name, owner):
        Animal.__init__(self, name)
        Pet.__init__(self, owner)

    def speak(self):
        return f"{self.name} say woof"
```

### Testing Multiple Inheritance with Dog

- **[Method Overriding]** When a method is defined in the child class, it takes priority over the same method in the parent classes.
- Instantiating the `Dog` class and calling its `speak` method:

```python
dog = Dog("Buddy", "Krish")
print(dog.speak())
```

![Testing the Dog class implementation and output](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZAP4HQHE86H2XBPVYWZQ2.jpg)
[00:17:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Output]** The execution results in `Buddy say woof`, demonstrating that the `Dog` class's `speak` method was used instead of the placeholder in the `Animal` class.

[00:17:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Testing Multiple Inheritance Output

- **[Method Priority]** When a method like `speak()` is defined in the child class (`Dog`), it takes precedence over the `speak()` method defined in the parent class (`Animal`)
    - This allows the child class to provide a specialized implementation of a shared behavior

![Dog class implementation with multiple inheritance and speak method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZCY83HRJEZ87W8G4NX53N.jpg)
[00:18:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

```python

## Derived class
class Dog(Animal, Pet):
    def __init__(self, name, owner):
        Animal.__init__(self, name)
        Pet.__init__(self, owner)

    def speak(self):
        return f"{self.name} says woof"

# Create an object
dog = Dog("Buddy", "Krish")
print(dog.speak())
print(f"Owner: {dog.owner}")
```

- **[Execution Results]**
    - Calling `dog.speak()` returns: `Buddy says woof`
    - Accessing `dog.owner` (inherited from `Pet`) works correctly

---

### Upcoming: Library System Modeling

- Future application of single and multiple inheritance principles
- Use case: Modeling a complete library system

[00:00:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

## Polymorphism

![Definition of polymorphism in OOP](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZD09YSBVVZWN84D1AXS71.jpg)
[00:00:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[Definition]** A core concept in Object-Oriented Programming (OOP) that allows objects of different classes to be treated as objects of a common superclass
- **[Etymology]** The term literally means "multiple forms"
- **[Core Function]** It provides a way to perform a single action in different forms
- **[Implementation]** Typically achieved through:
    - Method overriding
    - Interfaces

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Method Overriding

- **[Definition]** Method overriding allows a child class to provide a specific implementation of a method that is already defined in its parent class.

![Definition of method overriding in markdown](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZDWXDA3PHJ7NHXJAZM8WH.jpg)
[00:01:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

    - For example, if a parent class has a `speak()` method, a child class can override it to change the sound produced (e.g., making a sound louder or different).

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Method Overriding Example

To demonstrate method overriding, a base class is created with a default method implementation.

```python

## Base Class
class Animal:
    def speak(self):
        return "Sound of the animal"
```

![Base class Animal with speak method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZFK9T8VTP5FWRQ7HKX1QN.jpg)
[00:02:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- The `Animal` class serves as the parent class
- The `speak` method is defined to return a generic placeholder string
- No constructor (`__init__`) is needed here as no specific attributes are being initialized

### Defining a Derived Class

- A child class, `Dog`, is created to inherit from the `Animal` base class
- This sets the stage for overriding the `speak` method with a dog-specific sound

```python

## Derived Class 1
class Dog(Animal):

# Implementation will follow
```

![Starting definition of the Dog derived class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZFK9VHR46XGYDT6NWEP10.jpg)
[00:02:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

[00:03:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Method Overriding

- **[Definition]** Allows a child class to provide a specific implementation of a method that is already defined in its parent class
- **[Mechanism]** The method name remains the same, but the behavior (the implementation) changes depending on which class is calling it

```python

## Base Class
class Animal:
    def speak(self):
        return "Sound of the animal"

## Derived Class 1
class Dog(Animal):
    def speak(self):
        return "Woof!"
```

![Implementation of method overriding with Animal and Dog classes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZFV278XRP0WTJX5F29Q4M.jpg)
[00:03:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[Example Analysis]**
    - The `Animal` class defines a generic `speak` method
    - The `Dog` class inherits from `Animal` but overrides `speak` to return a specific sound (`"Woof!"`)
    - This results in the same method name having different implementations across classes

[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Method Overriding Example Execution

- **[Implementation]** Creating a second derived class to demonstrate different behaviors for the same method name:

```python

## Derived class 1
  class Dog(Animal):
      def speak(self):
          return "Woof!"

## Derived class 2
  class Cat(Animal):
      def speak(self):
          return "Meow!"
```

![Implementation of Dog and Cat classes overriding speak method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZFYVYA4ZQSAMKJ9HPNZVY.jpg)
[00:04:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[Execution]** When objects are instantiated, the specific implementation of the overridden method is called based on the object's class:

```python
dog = Dog()
  cat = Cat()

  print(dog.speak())
  print(cat.speak())
```

- **[Output Results]**
    - `dog.speak()` returns: `Woof!`
    - `cat.speak()` returns: `Meow!`

![Execution output showing specific sounds for Dog and Cat](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZFYVY8QW58GHJG7JVCDRS.jpg)
[00:05:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

> Because both `Dog` and `Cat` have their own `speak` method, the program knows exactly which one to run depending on whether the object is a dog or a cat.

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Demonstrating Polymorphism via a Public Function

- **[Concept]** Polymorphism can be demonstrated using a standalone function that is not part of any class
    - This function can accept an object as an attribute/parameter
    - The function calls a specific method on that object, regardless of its actual class

![Function demonstrating polymorphism in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZKAF1W8H89PKY2E37F73B.jpg)
[00:05:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

```python

# Function that demonstrates polymorphism
def animal_speak(animal):
    print(animal.speak())

dog = Dog()
cat = Cat()

print(dog.speak())
print(cat.speak())

# Using the polymorphic function
animal_speak(dog)
animal_speak(cat)
```

- **[How it works]** Because both `Dog` and `Cat` implement the `speak()` method, the `animal_speak` function can process both types of objects seamlessly
        - The function doesn't need to know if it's receiving a dog or a cat; it only needs to know that the object has a `speak()` method

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Demonstrating Polymorphism with a Standalone Function

- A public function can be created outside of any class to demonstrate polymorphism
    - This function accepts an object (an instance of a class) as a parameter
    - It then calls a method on that object

```python

# Function that demonstrates polymorphism
def animal_speak(animal):
    print(animal.speak())

dog = Dog()
cat = Cat()

animal_speak(dog)
animal_speak(cat)
```

![Standalone function demonstrating polymorphism with Dog and Cat objects](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZK7M50FPR9XB4WSYN7HBQ.jpg)
[00:06:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[Execution]** Even though the function `animal_speak` is generic, it produces specific results based on the object passed to it:
    - `animal_speak(dog)` outputs: `Woof!`
    - `animal_speak(cat)` outputs: `Meow!`

> This works because the function doesn't need to know the specific class of the `animal` parameter; it only needs to know that the object has a `.speak()` method.

### Polymorphism with Functions and Methods

- Polymorphism can be implemented by using functions and methods to process objects of different types in the same way.

[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Shape Base Class Example

- A new base class `Shape` is created to demonstrate polymorphism through geometric calculations
    - The class includes an `area` method intended to be overridden by specific shapes

```python

## base class
class Shape:
    def area(self):
        return "The area of the figure"
```

![Defining the Shape base class with a generic area method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZJDTRE4MNRWXKZP9D8QDR.jpg)
[00:07:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Rectangle Implementation

- A `Rectangle` class is defined, inheriting from `Shape`
    - This class will provide its own specific logic for the `area` method

```python

## Derived class 1
class Rectangle(Shape):

# Implementation for calculating rectangle area will follow
```

[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Rectangle Implementation

- The `Rectangle` class inherits from the `Shape` base class
- **[Initialization]** The `__init__` method accepts `width` and `height` at runtime to set the object's attributes:

```python
class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height
```

- **[Method Overriding]** The `area` method is overridden to provide the specific logic for calculating a rectangle's area:

```python
def area(self):
        return self.width * self.height
```

![Rectangle class implementation with __init__ and area methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZMST8297E9P3NC284EYBN.jpg)
[00:08:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Rectangle Implementation Completion

- The `area` method is fully redefined within `Rectangle` to return the specific calculation for its dimensions
    - This redefinition is what allows the class to exhibit its own "form" of the `area` functionality

```python
class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height
```

![Rectangle class with area method implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZNR5EAKZYXESP0D8Y2N8Z.jpg)
[00:09:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Circle Implementation

- A new derived class `Circle` is created, inheriting from the `Shape` base class
- The `Circle` class requires a `radius` parameter in its constructor to perform area calculations

```python

# Derived class 2
class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
```

![Starting definition of the Circle class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZNR5F33NJZ8B55AYVN0FN.jpg)
[00:09:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

[00:10:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Circle Implementation

- A `Circle` class is defined, inheriting from `Shape`
    - This class requires a `radius` to perform its calculations

```python
class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14 * self.radius * self.radius
```

![Circle class implementation with radius and area method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZNV78WBSEPXE3JFJ0E2DR.jpg)
[00:10:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- The `area` method is overwritten to use the circle area formula
    - Calculation: $$3.14 \times \text{radius}^2$$
- The speaker prepares to write a function that demonstrates polymorphism using these different shape implementations.

[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Executing Polymorphism with Different Objects

- A standalone function `print_area` is created to accept any object that follows the expected interface
    - The function uses an f-string to print the result of calling `.area()` on the passed object

```python

# Function that demonstrates polymorphism
def print_area(shape):
    print(f"the area is {shape.area()}")
```

![Standalone function demonstrating polymorphism via shape.area()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZQ33PQHZHRQ386WDFBNPK.jpg)
[00:11:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[How it works]** By passing different derived class instances to `print_area`, the same function executes different logic based on the object's specific class implementation.

```python

# Creating objects and passing them to the polymorphic function
rectangle = Rectangle(4, 5)
circle = Circle(3)

print_area(rectangle)
print_area(circle)
```

![Instantiating Rectangle and Circle objects to test polymorphism](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZQ33PK7PT8QWFCD3GE54E.jpg)
[00:11:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

[00:12:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Polymorphism in Action: The `print_area` Function

- A standalone function `print_area` is created to demonstrate how polymorphism works in practice
    - The function accepts a single parameter, `shape`, which is expected to be an object of a class that implements an `area` method
    - It uses an f-string to print the result of calling `shape.area()`

```python

## Function that demonstrates polymorphism
def print_area(shape):
    print(f"the area is {shape.area()}")
```

- **[Execution]** By passing different object types to the same function, the function automatically uses the correct overridden method for each type:

```python
rectangle = Rectangle(4, 5)
circle = Circle(3)

print_area(rectangle)
print_area(circle)
```

![Executing the polymorphic print_area function with different shapes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZRTYSKEGCCRKD7PJWJJ9Y.jpg)
[00:12:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[Results]** The output shows that the same function call produces different results based on the object's class:
    - For the `Rectangle` (4x5), the area is 20
    - For the `Circle` (radius 3), the area is approximately 28.25 (calculated as $\pi \times 3^2$)

| Object Type | Input Parameters | Calculated Area |
| --- | --- | --- |
| `Rectangle` | width=4, height=5 | 20 |
| `Circle` | radius=3 | 28.25... |

[00:13:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

## Polymorphism with Abstract Base Classes

- In Python, the concept of interfaces is implemented through **Abstract Base Classes (ABCs)**
- **[Purpose]** ABCs are used to define common methods for a group of related objects
    - They can enforce that derived classes implement a particular method
    - This promotes consistency across different implementations

![Definition of Abstract Base Classes (ABCs)](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZQEWQTNJXZMF0QHQKKKN8.jpg)
[00:13:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Polymorphism with Abstract Base Classes

- **[Definition]** Abstract Base Classes (ABCs) are used to define common methods for a group of related objects
    - They can enforce that derived classes implement particular methods
    - This promotes consistency across different implementations

![Polymorphism with Abstract Base Classes definition](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZT62V3AVDGE2CNR8Q12Z9.jpg)
[00:14:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Implementing Abstract Base Classes

- To implement ABCs in Python, the `abc` module must be used
    - `ABC` is the base class used for inheritance
    - `abstractmethod` is a decorator used to mark methods that must be overridden in child classes

```python
from abc import ABC, abstractmethod
```

- **[Defining the Abstract Class]** An abstract class is created by inheriting from the `ABC` class. This class often acts as a template rather than a fully functional object itself.

```python

# Define an abstract class
class Vehicle(ABC):
    pass
```

![Defining an abstract Vehicle class using ABC](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZT62VKD3YBFD1V6W20T33.jpg)
[00:14:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

[00:15:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Implementing Abstract Methods

- An abstract class is not necessarily a completely empty class
    - It typically contains methods that are left empty to serve as a template
- **[Defining an Abstract Method]** To create an abstract method, use the `@abstractmethod` decorator and use the `pass` keyword for the body, as the actual logic will be provided by subclasses

```python
from abc import ABC, abstractmethod

# Define an abstract class
class Vehicle(ABC):
    @abstractmethod
    def start_engine(self):
        pass
```

![Implementing an abstract method with @abstractmethod and pass](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZW1KSPDM7P20YR6SP0VF9.jpg)
[00:16:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

[00:16:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Implementing Abstract Base Classes

- **[Implementation]** To create an abstract class, inherit from `ABC` and use the `@abstractmethod` decorator for methods that must be implemented by child classes.

```python
from abc import ABC, abstractmethod

# Define an abstract class
class Vehicle(ABC):
    @abstractmethod
    def start_engine(self):
        pass
```

![Defining the Vehicle abstract base class with start_engine method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZWS7CHTREDBYNK6CE0YJG.jpg)
[00:16:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Implementing Derived Classes from an ABC

- **[Method Overriding]** Derived classes inherit from the ABC and provide their own specific logic for the abstract methods.
- **[Customization]** Derived classes can also define their own unique methods and parameters.

```python

# Derived class 1
class Car(Vehicle):
    def start_engine(self):
        return "Car engine started"

    def drive(self):
        return "Car is driving"
```

![Implementing the Car class by overriding start_engine](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZWS7CEE7PKZEFWP3KMCN5.jpg)
[00:16:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[Next Steps]** Similar implementations can be created for other types of vehicles, such as a `Motorcycle` class.

[00:17:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Implementing Concrete Derived Classes

- Once an abstract base class is defined, derived classes must implement the decorated `@abstractmethod` to be instantiated
- **[Implementation]** Each child class provides its own unique logic for the shared method name:

```python

# Derived class 1
class Car(Vehicle):
    def start_engine(self):
        return "Car enginer started"

# Derived class 2
class Motorcycle(Vehicle):
    def start_engine(self):
        return "Motorcycle enginer started"
```

![Implementing Car and Motorcycle classes inheriting from Vehicle](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZWHBDKR072ZBPESW4DCJS.jpg)
[00:17:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[Execution]** By creating instances of these classes, we can call the same method name and receive different, class-specific outputs:

```python
car = Car()
motorcycle = Motorcycle()

print(car.start_engine())
print(motorcycle.start_engine())
```

- **[Results]** The output confirms that polymorphism is working through the abstract base class structure:
    - `car.start_engine()` returns "Car enginer started"
    - `motorcycle.start_engine()` returns "Motorcycle enginer started"

[00:18:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Executing Polymorphism with Abstract Classes

- **[Demonstration]** A single function can be used to trigger the overridden methods of different classes that share an abstract base class.

```python

# Function that demonstrates polymorphism
def start_vehicle(vehicle):
    print(vehicle.start_engine())

car = Car()
motorcycle = Motorcycle()

start_vehicle(car)
```

![Executing the start_vehicle function with Car and Motorcycle objects](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZWW8AK20AZKN6RB7YXRMC.jpg)
[00:18:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[Results]** The function automatically calls the correct implementation based on the object passed to it:
    - For `car`, it outputs: `Car enginer started`
    - For `motorcycle`, it outputs: `Motorcycle enginer started`

---

### Conclusion: The Importance of Polymorphism

- **[Flexibility and Integration]** It is a powerful OOP feature that allows for better flexibility and integration in code design.
- **[Single Interface]** It enables a single function to handle objects of different classes, where each class provides its own specific implementation of a method.
- **[Maintainability]** Understanding and applying polymorphism allows for the creation of more extensible and maintainable object-oriented programs.

[00:00:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

## Encapsulation And Abstraction

![Comparison of Encapsulation and Abstraction](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8QZY52ND0T86YJ0MFWW6Q2H.jpg)
[00:00:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- Encapsulation and abstraction are fundamental principles of Object-Oriented Programming (OOP)
    - They are essential for designing robust, maintainable, and reusable code

### Encapsulation and Abstraction Definitions

- **Encapsulation** involves bundling data and methods that operate on the data within a single unit
- **Abstraction** involves hiding complex implementation details and exposing only the necessary features

### Encapsulation

- Encapsulation is the concept of wrapping data (variables) and methods (functions) together as a single unit
- **[Purpose]** It restricts direct access to some of the object's components
    - This serves as a means of preventing accidental interference and misuse of the data

[00:01:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

---

[← Previous](./Python-Prerequisites-Part-07.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-09.md)
