# Python Prerequisites: Part 4 of 9

[← Previous](./Python-Prerequisites-Part-03.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-05.md)

## Dictionaries

![Introduction to Dictionaries definition](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0QQNNEDJCE5M8Q16932WD.jpg)
[00:01:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- Unordered collections of items
    - Data is stored in key-value pairs
- **[Key Properties]**
    - Keys must be unique
    - Keys must be immutable (e.g., strings, numbers, or tuples)
    - Values can be of any type

### Creating Dictionaries

- To create an empty dictionary, use curly braces `{}`
    - **[Comparison of empty structures]**
        - `[]` $\rightarrow$ Empty list
        - `()` $\rightarrow$ Empty tuple
        - `{}` $\rightarrow$ Empty dictionary

[00:02:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Creating Empty Dictionaries

- There are two primary ways to initialize an empty dictionary in Python
    - Using curly braces: `empty_dict = {}`
    - Using the `dict()` class constructor: `empty_dict = dict()`

![Creating an empty dictionary using curly braces](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0QSR8RW6CW4F9N433FVM8.jpg)
[00:02:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Verification]**
    - Using `type(empty_dict)` will return `<class 'dict'>`

### Dictionary Fundamentals

- Dictionaries are unordered collections of items
- They store data in **key-value pairs**
    - Keys must be unique and immutable (e.g., strings, numbers, or tuples)
    - Values can be of any type

[00:03:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Populating Dictionaries

- To add data to a dictionary, use curly braces `{}` and define entries using the `key: value` syntax
    - Each pair is separated by a comma
- **[Example: Student Information]**
    - Keys represent the attribute (e.g., `name`, `age`, `grade`)
    - Values represent the specific data for that attribute

```python
student = {"name": "Krish", "age": 32, "grade": 24}
print(student)
```

![Initializing a dictionary with multiple key-value pairs](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0RQZMQQNEGJBGSDP4RZR5.jpg)
[00:03:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Output]**
    - Printing the dictionary displays the complete collection of pairs:
        - `{'name': 'Krish', 'age': 32, 'grade': 24}`

[00:04:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Modifying Dictionaries

- You can add more key-value pairs to an existing dictionary by assigning values to new keys
- **[Example: Adding Data]**

```python
student = {"name": "Krish", "age": 32, "grade": 24}

# Adding an additional key-value pair
student = {"name": "Krish", "age": 32, "grade": 24, "city": "New York"}
print(student)
```

### Handling Duplicate Keys

- **[Key Behavior]** If you attempt to define a key that already exists in the dictionary, Python will not throw an error
    - Instead, the new value will overwrite the previous value for that specific key

![Demonstrating duplicate key assignment and its effect on dictionary values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0SPXKTJM3KMT41QW5JYX8.jpg)
[00:04:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Example: Overwriting a Value]**

```python

# The key 'name' is being redefined with a new value
student = {"name": "Krish", "age": 32, "name": 24}
print(student)
```

    - **[Result]** The output will reflect the updated value for the duplicate key:
    - `{'name': 24, 'age': 32}`
    - Note that the original value for 'name' ("Krish") is lost

[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Importance of Unique Keys

- Re-defining a key does not create a new entry
    - Instead, the existing key is reused and its value is updated
    - **[Example: Key Overwriting]**

```python

# Redefining 'name' results in a single key being used
student = {"name": "Krish", "age": 32, "name": 24}
print(student)
```

![Demonstrating that a single key is used when a duplicate is defined](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0TH2R7WAMK9VEHCM800DJ.jpg)
[00:05:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Real-world Connection]**
    - This key-value structure is central to NoSQL databases like MongoDB

### Accessing Dictionary Elements

[00:06:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- To retrieve a specific value from a dictionary, use the key within square brackets `[]` following the dictionary name
- **[Example: Accessing Student Grade]**

```python

# Initializing the dictionary with a new key-value pair
student = {"name": "Krish", "age": 32, "grade": "A"}

# Accessing the value associated with the 'grade' key
print(student['grade'])
```

![Accessing dictionary elements using square bracket notation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0VJ5R9MZMEZ49B8Y75HGB.jpg)
[00:06:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Output]**
    - The command `print(student['grade'])` returns the value: `A`

[00:07:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Alternative Access Methods

- **[Method 1] Square Bracket Notation**
    - The simplest and most common way to retrieve a value by its key
    - **[Example]**

```python
print(student['grade'])
```

- **[Method 2] The&#32;`.get()`&#32;Method**
    - A built-in method specifically designed for accessing dictionary values
    - **[Syntax]** `dictionary.get(key)`
    - **[Example]**

```python

# Using the get method to retrieve the 'grade'
print(student.get('grade'))
```

[00:08:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Using the `.get()` Method

- The `.get()` method provides a way to access dictionary values without risking a `KeyError` if the key is missing
- **[Behavior with missing keys]** If the specified key does not exist in the dictionary, `.get()` returns `None` instead of crashing the program

![Demonstrating .get() returning None for a missing key](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0XPYR4BRTVQVR0W2MKBEA.jpg)
[00:08:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

```python

# Accessing using get() method
print(student.get('grade'))
print(student.get('last_name'))
```

- **[Output]**
    - `A` (for the existing key `'grade'`)
    - `None` (for the non-existent key `'last_name'`)
- **[Providing a Default Value]**
    - You can pass a second argument to `.get()` to define a custom value to return if the key is not found

```python

# Providing a default value if the key is missing
print(student.get('last_name', "Not Found"))
```

[00:09:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Providing Default Values with `.get()`

- When using the `.get()` method, you can provide a second argument to serve as a default value if the requested key is not found in the dictionary
    - This prevents the program from crashing with a `KeyError`
    - Without a default value, the method returns `None` by default

![Using the .get() method with a default value](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0YCVH2XMHZNSTZ5WBACVT.jpg)
[00:09:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

```python

# Accessing using get() method
print(student.get('grade'))
print(student.get('last_name'))
print(student.get('last_name', "Not Available"))
```

- **[Comparison of behavior]**
        - `student.get('last_name')` $\rightarrow$ `None` (key is missing)
        - `student.get('last_name', "Not Available")` $\rightarrow$ `"Not Available"` (uses the provided default)

### Modifying Dictionary Elements

- Dictionaries are **mutable**
    - This means you can add, remove, or change elements after the dictionary has been created

[00:10:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- Dictionaries are **mutable**
    - This allows you to add, update, or delete elements after the dictionary is created
    - **[Key Constraint]** Even when modifying, keys must remain unique

#### Updating an Existing Value

- You can change the value associated with an existing key by assigning a new value to it
- **[Example: Updating Age]**

```python

# Initial dictionary
student = {'name': 'Krish', 'age': 32, 'grade': 'A'}

# Updating the value for the 'age' key
student['age'] = 33
print(student)
```

![Updating an existing dictionary value via key assignment](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0Z7KSA68PNWWR29TN1XDG.jpg)
[00:11:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:11:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Adding and Deleting Dictionary Elements

- **[Adding New Keys]** Since dictionaries are mutable, you can add a brand new key-value pair by assigning a value to a key that doesn't yet exist
    - **[Example: Adding Address]**

```python
student = {'name': 'Krish', 'age': 33, 'grade': 'A'}

# Adding a new key 'address'
student['address'] = 'India'
print(student)
```

![Adding a new key-value pair to a dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P101NV32J6A7A49116N19X.jpg)
[00:11:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Output]**
    - `{'name': 'Krish', 'age': 33, 'grade': 'A', 'address': 'India'}`
- **[Deleting Keys]** You can also remove existing entries from a dictionary to clean up data or update the structure
    - The speaker begins to demonstrate deleting the `grade` key (the specific deletion command follows in the next section).

[00:12:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

#### Deleting Dictionary Elements

- You can remove an entry from a dictionary by using the `del` keyword
    - When you delete a key, its associated value is also removed from the dictionary
    - **[Example: Deleting Grade]**

```python

# Initial dictionary after adding address

# {'name': 'Krish', 'age': 33, 'grade': 'A', 'address': 'India'}

del student['grade']  # delete key and value pair
print(student)
```

![Using the del keyword to remove a key from a dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P110HNSVVKYGA06132SBG7.jpg)
[00:12:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Output]**
        - `{'name': 'Krish', 'age': 33, 'address': 'India'}`

[00:13:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Common Dictionary Methods

- **[Accessing Keys]** You can retrieve a view object containing all the keys present in a dictionary using the `.keys()` method
    - **[Example: Getting Keys]**

```python

# Assuming student = {'name': 'Krish', 'age': 33, 'address': 'India'}

keys = student.keys()
print(keys)
```

![Using the .keys() method to retrieve dictionary keys](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P11Z1B7DX3NKVM1AQ7P9EA.jpg)
[00:14:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Accessing Values]** Similarly, you can retrieve a view object containing all the values associated with the keys using the `.values()` method
    - **[Example: Getting Values]**

```python

# Continuing from the previous example

values = student.values()
print(values)
```

![Using the .values() method to retrieve dictionary values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P11Z1BX003NNQ45FM3K0CE.jpg)
[00:14:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:14:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

#### Retrieving Key-Value Pairs

- **[Using&#32;`.items()`]** To access all the key-value pairs in a dictionary simultaneously, you can use the `.items()` method
    - **[Example: Getting Items]**

```python

# Assuming student = {'name': 'Krish', 'age': 33, 'address': 'India'}

items = student.items()  # get all key value pairs
print(items)
```

[00:15:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Dictionary Methods Output

- **[Summary of Views]** Using the previously discussed methods provides different views of the dictionary data
    - `student.keys()` returns the keys: `['name', 'age', 'address']`
    - `student.values()` returns the values: `['Krish', 33, 'India']`

#### The `.items()` Method

- **[Structure of Items]** The `.items()` method returns the key-value pairs in the form of a list of tuples
    - Each tuple contains one key and its corresponding value
    - **[Example: Items Output]**

```python

# Output of student.items()
[('name', 'Krish'), ('age', 33), ('address', 'India')]
```

![Output of .keys(), .values(), and .items() methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P13PQ2ST8CZJ1HF7D4JJM6.jpg)
[00:15:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Shallow Copy

- The concept of creating a shallow copy of a dictionary is introduced to allow for a new dictionary object that contains the same elements as the original.

[00:16:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Variable Assignment and Reference

- **[Creating a Reference]** When you assign an existing dictionary to a new variable, both variables point to the same underlying data
    - **[Example: Copying via Assignment]**

```python

## shallow copy
student = {'name': 'Krish1', 'age': 33, 'address': 'India'}
student_copy = student

print(student)
print(student_copy)
```

![Assigning an existing dictionary to a new variable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P14QCZ5ASPQC65KYME1H00.jpg)
[00:17:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Result]** Printing both `student` and `student_copy` yields the same output, confirming they are referencing the same key-value pairs.

[00:17:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### The Problem with Variable Assignment as a Copy

- Assigning an existing dictionary to a new variable creates a reference, not a separate object
    - Both variables point to the exact same location in memory
    - Changes made to one variable will automatically reflect in the other

![Demonstrating how modifying the original dictionary affects the assigned copy](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P15YRXQHVDPVZN27EQ9N9M.jpg)
[00:17:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:18:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

![Implementation of shallow copy using .copy()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P16Q695TW63WM704FTZ1MV.jpg)
[00:18:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- To ensure that updates to an original dictionary do not affect a copy, use the `.copy()` method
    - This creates a **shallow copy** by allocating a different memory location for the new variable
    - The new variable receives a reference to the values, but it is a distinct object from the original

```python

# shallow copy
student_copy1 = student.copy()

print(student)
print(student_copy1)
```

- **[Example]** If `student["name"] = "Krish2"` is executed, only the original `student` dictionary is updated, while `student_copy1` remains unchanged.

[00:19:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Verifying the Effect of Shallow Copy

- Updating a value in the original dictionary does not change the value in the shallow copy
    - This is because the `.copy()` method allocates a different memory location for the new object

```python
student = {'name': 'Krish2', 'age': 33, 'address': 'India'}
student_copy1 = student.copy()  ## shallow copy

student["name"] = "Krish3"

print(student_copy1)
print(student)
```

![Verifying that updating the original does not affect the shallow copy](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P17KBZ3YFHKC43CE5HRXY0.jpg)
[00:20:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:20:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

## Iterating Over Dictionaries

- Loops can be used to iterate over various components of a dictionary
    - Keys
    - Values
    - Items (the combination of both key and value)

### Iterating Over Keys

- The `.keys()` method can be used within a `for` loop to access each key in the dictionary

```python

## Iterating Over Dictionaries

## You can use loops to iterate over dictionaries, keys, values, or items

## Iterating over keys
for key in student.keys():
    print(key)
```

![Code demonstrating iteration over dictionary keys](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P18FK4JNJFAG4CAKHY31W5.jpg)
[00:20:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Error Note]** Attempting to use a variable that hasn't been defined within the loop (e.g., `print(key)` when the loop variable was named differently or not assigned) will result in a `NameError`.

[00:21:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Iterating Over Dictionary Values

- Use the `.values()` method to access only the data stored in the dictionary, bypassing the keys

```python

# Iterate over values
  for value in student.values():
      print(value)
```

![Iterating over dictionary values with .values()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P199WZC9CE5SCVTRVWTV2A.jpg)
[00:21:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

    - This allows you to process the actual data (e.g., "Krish3", "33", "India") directly without needing to reference the keys

### Iterating Over Key-Value Pairs

- To access both the key and its corresponding value at the same time, you can use two variables within the `for` loop structure
    - This is typically done using the `.items()` method (as introduced in the transition)

[00:22:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

```python

# Iterate over key-value pairs
for key, value in student.items():
    print(f"{key}: {value}")
```

![Iterating over key-value pairs using .items() and f-strings](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1AE5VC871X34GDTNQ778Z.jpg)
[00:22:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Key Detail]** The `.items()` method returns the dictionary data as a list of tuples (e.g., `[('name', 'Krish3'), ('age', 33), ('address', 'India')]`)
- **[Formatting Tip]** Using f-strings (e.g., `f"{key}: {value}"`) makes the output much more informative and readable, allowing you to clearly label which value belongs to which key (e.g., "name: Krish3", "age: 33").

[00:23:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Nested Dictionaries

- A dictionary can contain other dictionaries as its values
    - This structure allows you to group multiple related attributes under a single identifier

```python

# Creating a nested dictionary structure
students = {
    "student1": {"name": "Krish", "age": 32}
}
```

![Implementation of a nested dictionary for student data](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1B73J925CFFG6G3HWRW40.jpg)
[00:23:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:24:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Expanding Nested Dictionaries

- Adding a new record to a nested dictionary involves defining a new key with its own set of key-value pairs as the value

```python

# Creating a nested dictionary structure
students = {
    "student1": {"name": "Krish", "age": 32},
    "student2": {"name": "Peter", "age": 35}
}
```

![Adding a second record to the nested dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1BXZKBMRZWGMTNHXBZV27.jpg)
[00:24:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[NoSQL Connection]** This hierarchical structure of nested key-value pairs is conceptually similar to how records are organized in NoSQL databases, such as MongoDB.

[00:25:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Accessing Nested Dictionary Elements

- To retrieve a specific piece of information from a nested dictionary, you must chain square brackets `[]` to drill down through the layers
    - The first set of brackets selects the primary key (the outer dictionary)
    - The second set of brackets selects the attribute key (the inner dictionary)

```python

# Access nested dictionaries elements
print(students["student2"]["name"])
print(students["student2"]["age"])
```

![Accessing nested dictionary elements using chained brackets](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1CZ0CAKVW6H5WKJVMX1X5.jpg)
[00:25:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Example Walkthrough]** Given the dictionary `students = {"student1": {"name": "Krish", "age": 32}, "student2": {"name": "Peter", "age": 35}}`:
        - `students["student2"]["name"]` evaluates to `"Peter"`
        - `students["student2"]["age"]` evaluates to `35`

[00:26:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Iterating Over Nested Dictionaries

- You can create any level of nesting within a dictionary
    - For example, a value inside a dictionary can itself be another dictionary
- To iterate through a nested structure, use the `.items()` method to capture both the identifier and the associated data

```python

# Iterating over nested dictionaries
for student_id, student_info in students.items():
    print(student_id, student_info)
```

![Iterating over nested dictionaries using .items()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1DZ6SDP3TC2CHNW8KQWE3.jpg)
[00:27:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:27:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Unpacking Nested Dictionary Data

- When iterating over a nested dictionary using `.items()`, the second variable (the value) contains the entire inner dictionary
    - In the example below, `student_id` represents the outer key (e.g., `"student1"`), while `student_info` represents the entire dictionary associated with that key (e.g., `{"name": "Krish", "age": 32}`)

```python

# Iterating over nested dictionaries
for student_id, student_info in students.items():
    print(f"{student_id}: {student_info}")
```

- **[Key Detail]** Using f-strings allows you to clearly separate the unique identifier from the data payload, making the output more readable during debugging or data processing.

[00:28:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Deep Iteration of Nested Dictionaries

- To access the specific attributes within a nested dictionary, a second loop is required to iterate over the inner dictionary's items

```python

# Iterating over nested dictionaries
for student_id, student_info in students.items():
    print(f"{student_id}:{student_info}")
    for key, value in student_info.items():
        print(f"{key}:{value}")
```

![Nested loop iterating through student ID and inner dictionary items](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1FWEZFRB4G0T4NB9F5J9Y.jpg)
[00:29:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Common Error]** Forgetting to call `.items()` on the inner dictionary
    - If you attempt to loop over the inner dictionary directly without `.items()`, Python will try to unpack the dictionary's keys instead of key-value pairs
    - This results in a `ValueError: too many values to unpack (expected 2)` because the loop expects two variables (`key`, `value`) but only receives one (the key)

```python

# This will cause a ValueError
for key, value in student_info:
    print(f"{key}:{value}")
```

![ValueError when forgetting .items() in nested loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1FWEZNQ45HFSQK6YZ7H7F.jpg)
[00:28:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Correct Implementation]** Using `.items()` on the inner dictionary allows for complete traversal of all data layers
    - The outer loop provides the `student_id` (e.g., `student1`)
    - The inner loop provides the specific attributes (e.g., `name: Krish`, `age: 32`)

```python

# Corrected version
for student_id, student_info in students.items():
    print(f"{student_id}:{student_info}")
    for key, value in student_info.items():
        print(f"{key}:{value}")
```

![Successful deep iteration of nested dictionary attributes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1FWF0MFZCVYRFKAHQ233K.jpg)
[00:29:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:29:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Dictionary Comprehension

- Similar to list comprehension, dictionary comprehension offers a concise way to create dictionaries in a single line
- Instead of using square brackets `[]` (as in list comprehension), dictionary comprehension uses curly braces `{}`

```python

# Initializing an empty dictionary for comprehension
squares = {}
```

![Starting a dictionary comprehension with curly braces](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1GT24S32MAZZPRMGT5EH6.jpg)
[00:30:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Syntax Note]** While the full structure is being built, the core mechanism relies on defining the key-value relationship within the braces.

[00:30:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- A concise way to create dictionaries in a single line using curly braces `{}`
- The syntax allows you to define the relationship between a key and a value while iterating through a range or list

#### Standard Loop Approach

- Before using comprehension, you can achieve the same result with a traditional `for` loop by iterating through a range and assigning values to keys

```python

# Creating a dictionary of squares using a for loop
squares = {}
for x in range(5):
    squares[x] = x**2

print(squares)
```

![Implementing dictionary creation with a for loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1HQG1SRSTRS0H075ESJED.jpg)
[00:30:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Output]** The resulting dictionary maps each number to its square:
    - `{0: 0, 1: 1, 2: 4, 3: 9, 4: 16}`

#### Concise Comprehension Approach

- You can replace the multi-line loop and initialization with a single line of code

```python

# Using dictionary comprehension
squares = {x: x**2 for x in range(5)}
print(squares)
```

![Dictionary comprehension mapping x to x squared](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1HQG1WE41J2EHQEM153T6.jpg)
[00:30:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Syntax Breakdown]**:
        - `{}`: The curly braces denote a dictionary structure
        - `x: x**2`: Defines the `key: value` relationship
        - `for x in range(5)`: The iteration logic that drives the creation

[00:31:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Dictionary Comprehension with Conditionals

- You can add an `if` condition to a dictionary comprehension to filter which items are added to the new dictionary
- This allows you to perform calculations only on elements that meet specific criteria

```python

# Conditional dictionary comprehension
evens = {x: x**2 for x in range(10) if x % 2 == 0}
print(evens)
```

![Conditional dictionary comprehension syntax](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1JMH5FBQPJG403819XRJT.jpg)
[00:31:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Example Walkthrough]** To find the squares of only even numbers in a range of 10:
    - The expression `x: x**2` defines the key-value pair.
    - The condition `if x % 2 == 0` ensures only even numbers are processed.
    - The resulting dictionary is `{0: 0, 2: 4, 4: 16, 6: 36, 8: 64}`

![Output of conditional dictionary comprehension showing squares of even numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1JMH5XJ0B9ADAHY4A7YR6.jpg)
[00:32:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:32:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Summary of Conditional Dictionary Comprehension

- The comprehension used an `if` condition to filter the range, resulting in a dictionary containing only the squares of even numbers
- **[Output]**:
    - `{0: 0, 2: 4, 4: 16, 6: 36, 8: 64}`
- **[Advanced Note]**: Comprehension can be further extended using ternary operators, provided the output maintains the required `key: value` format

### Practical Examples and Tasks

- The next stage of learning involves exploring more practical, real-world use cases for these concise syntax structures
- **[Task]**: Use dictionary comprehension to solve upcoming practical problems

[00:33:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Practical Example: Element Frequency Counting

- **[Problem Statement]**: Given a list of numbers, determine how many times each unique element appears in that list.
- **[Setup]**:
    - Input: A list containing repeated integers.
    - Goal: Create a dictionary where each key is a number from the list and the value is its frequency (count).

```python

# Practical Examples

# Use a dictionary to count the frequency of elements in list
numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4]
frequency = {}
```

![Setting up the numbers list and empty frequency dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1MCT3N06ME7KKPPTBRJA2.jpg)
[00:33:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Challenge]**: Attempt to write the logic to iterate through the `numbers` list and update the `frequency` dictionary before proceeding to the solution.

[00:34:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Solution: Element Frequency Counting

- **[Logic]** Iterate through every number in the list and check its presence in the `frequency` dictionary:
    - **If the number exists as a key**: Increment its current value by 1 (`frequency[number] += 1`)
    - **If the number does not exist**: Assign it a starting value of 1 (`frequency[number] = 1`)

```python

# Practical Examples

# Use a dictionary to count the frequency of elements in list
numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4, 4]
frequency = {}

for number in numbers:
    if number in frequency:
        frequency[number] += 1
    else:
        frequency[number] = 1

print(frequency)
```

![Implementation of frequency counting using a for loop and if-else](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1N782VJC6W90A6XM0BBHX.jpg)
[00:35:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Key Insight]** The dictionary keys represent the unique elements from the list, while the values track how many times each element has been encountered during the iteration.
- **[Output]**:
    - `{1: 1, 2: 2, 3: 3, 4: 14}`

[00:35:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Execution Trace: Element Frequency Counting

- **[Step-by-Step Logic]** How the loop processes the `numbers` list:
    - **First occurrence (e.g., number&#32;`1`)**: The number is not yet in the `frequency` dictionary. The `else` block executes, assigning `frequency[1] = 1`.
    - **Subsequent occurrence (e.g., number&#32;`2`)**:
        - The first time `2` is encountered, it is added via the `else` block: `frequency[2] = 1`.
        - The next time `2` is encountered, the `if number in frequency` condition is true. The code executes `frequency[2] += 1`, incrementing the value from `1` to `2`.
    - **Final result**: The dictionary stores the exact count for every unique integer found in the list.

![Execution output of frequency counting loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1P7TME3JYJ0FEJJBX24GX.jpg)
[00:35:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

---

### Merging Dictionaries

- **[New Concept]** Combining two separate dictionaries into a single dictionary structure.
- **[Scenario]** A common requirement where data from two different sources needs to be unified into one object.

[00:36:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[New Technique]** Using the asterisk (`*`) operator to unpack and merge dictionaries.
- **[Preparation]** This concept is a precursor to understanding positional and keyword arguments in Python functions.

```python

# Merge 2 dictionaries into one
dict1 = {"a": 1, "b": 2}
dict2 = {"b": 3, "c": 4}

# The speaker begins to introduce the merge using the asterisk operator
merged_dict = {**dict1, **dict2}
```

![Setting up two dictionaries for merging](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1Q3YQH0EWBE1BTW4HN166.jpg)
[00:36:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:37:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Dictionary Unpacking and Keyword Arguments

- **[Technique]** Using the double asterisk (`**`) operator to merge dictionaries
    - The `**` operator unpacks all key-value pairs from a dictionary into a new dictionary structure.
    - This allows you to efficiently combine any number of key-value pairs from multiple sources into one.
    - **[Key Concept]** This mechanism is the basis for **keyword arguments** in Python functions.

```python

# Merge 2 dictionaries into one
dict1 = {"a": 1, "b": 2}
dict2 = {"b": 3, "c": 4}

merged_dict = {**dict1, **dict2}
print(merged_dict)
```

![Merging two dictionaries using the double asterisk operator](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1RH4KCQWG07BFX10C0S6A.jpg)
[00:37:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Result]**:
        - `{'a': 1, 'b': 3, 'c': 4}`
        - **[Note]** When keys overlap (like `"b"` in this example), the value from the last dictionary unpacked (`dict2`) overwrites the previous value.

---

[00:00:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

## Tuples

- **[Definition]** Tuples are ordered collections of items that are immutable.
    - **[Comparison]** They are similar to lists, but their immutability makes them different.
- **Upcoming Topics**:
    - Creating tuples
    - Accessing tuple elements
    - Tuple operations
    - The immutable nature of tuples
    - Common tuple methods
    - Packing and unpacking tuples
    - Nested tuples
    - Practical examples and common errors

[00:01:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Tuple Creation

- **Creating an empty tuple**
    - Use two parentheses `()` to define an empty tuple.
    - **[Comparison]** Unlike lists (which use `[]`) or dictionaries (which use `{}`).

![Creating and verifying an empty tuple in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1TB20AV45TA76NKD5V53A.jpg)
[00:01:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

```python

# creating a tuple
empty_tuple = ()
print(empty_tuple)
print(type(empty_tuple))
```

- **[Output]**
    - `()`
    - `<class 'tuple'>`

[00:02:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Alternative Creation Methods for Lists and Tuples

- **[Using Class Constructors]** Just like dictionaries, lists and tuples can be initialized using their class constructors.
    - This provides a consistent way to create empty collections using the `type()` name as a function.

```python

# Creating an empty list using the list class
lst = list()
print(type(lst))

# Creating an empty tuple using the tuple class
tpl = tuple()
print(type(tpl))
```

- **[Output]**
    - `<class 'list'>`
    - `<class 'tuple'>`

![Creating empty list and tuple using constructors](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1V771QF3H3HBDZPPMZZD0.jpg)
[00:03:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

[00:03:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Converting Between Lists and Tuples

- **[Typecasting]** You can convert between these two collection types using their respective class constructors.

#### Converting a List to a Tuple

- By passing a list into the `tuple()` constructor, you create a new tuple containing the same elements.

```python
numbers = tuple([1, 2, 3, 4, 5, 6])
print(numbers)
```

![Converting a list to a tuple using the tuple() constructor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1W4RT5RXPDDVG7YDDRH3P.jpg)
[00:03:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
    - `(1, 2, 3, 4, 5, 6)`
    - `<class 'tuple'>`

#### Converting a Tuple to a List

- Conversely, passing a tuple into the `list()` constructor creates a new list from those elements.

```python
numbers = (1, 2, 3, 4, 5, 6)
print(list(numbers))
```

![Converting a tuple to a list using the list() constructor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1W4RVBYXA470ZRMMGTWXP.jpg)
[00:03:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
    - `[1, 2, 3, 4, 5, 6]`
    - `<class 'list'>`

[00:04:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Mixed Data Types in Tuples

- Tuples are not restricted to a single data type; they can store a combination of different types within a single structure.
    - You can include integers, strings, floating-point numbers, and booleans.

```python
mixed_tuple = ("Hello World", 3.14, True)
print(mixed_tuple)
```

![Creating a mixed tuple with string, float, and boolean types](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1X23Z57H3H5E2V5P9ZT2T.jpg)
[00:04:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
        - `('Hello World', 3.14, True)`

### Accessing Tuple Elements

- Elements within a tuple can be accessed individually using their index.
    - Python uses **zero-based indexing**, meaning the first element is at index `0`.

```python
numbers = tuple([1, 2, 3, 4, 5, 6])
print(numbers[0])
```

![Accessing the first element of a tuple using index 0](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1X23Z06RFHEJ7YYBB891S.jpg)
[00:05:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
        - `1`

[00:05:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Tuple Indexing and Slicing

- Tuples follow the same indexing and slicing rules as lists.

#### Negative Indexing

- You can use negative indices to access elements starting from the end of the tuple.
    - `-1` refers to the last element.

```python
numbers = (1, 2, 3, 4, 5, 6)
print(numbers[2])
print(numbers[-1])
```

![Accessing specific tuple elements using positive and negative indexing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1Y0JD13K9WW6QMD4XHTAC.jpg)
[00:05:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
        - `3`
        - `6`

#### Slicing Operations

- Slicing allows you to extract a portion of the tuple.
    - `[start:stop]` extracts elements from the `start` index up to (but not including) the `stop` index.
    - `[::step]` allows for skipping elements or reversing the sequence.

```python
numbers = (1, 2, 3, 4, 5, 6)

# Slicing from index 0 to 4 (gets indices 0, 1, 2, 3)
print(numbers[0:4])

# Reversing the entire tuple using a step of -1
print(numbers[::-1])
```

![Demonstrating tuple slicing and reversing with 0:4 and ::-1](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1Y0JDKQWASKB5GHN268NV.jpg)
[00:06:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
        - `(1, 2, 3, 4)`
        - `(6, 5, 4, 3, 2, 1)`
- **Note on Return Type**: Even when slicing or reversing, the resulting object remains a `tuple`.

[00:06:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Tuple Operations

Tuples support several operations, including:

- Concatenation
- Repetition
- Slicing

#### Concatenation

- Concatenation is the process of combining two tuples into a single new tuple.
- This is achieved using the `+` operator.

```python
numbers = (1, 2, 3, 4, 5, 6)
mixed_tuple = ("Hello World", 3.14, True)

concatenation_tuple = numbers + mixed_tuple
print(concatenation_tuple)
```

![Demonstrating tuple concatenation using the + operator](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P1YZGS50VDFTSM9P7FRWF1.jpg)
[00:07:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

[00:07:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Tuple Repetition

- You can use the multiplication operator (`*`) to repeat the contents of a tuple.
- Multiplying a tuple by an integer `n` creates a new tuple where the original sequence is appended to itself `n` times.

```python
numbers = (1, 2, 3, 4, 5, 6)
mixed_tuple = ("Hello World", 3.14, True)

# Concatenation example from previous context
concatenation_tuple = numbers + mixed_tuple

# Repetition example
mixed_tuple * 3
```

- **[Output]**
    - `(1, 'Hello World', 3.14, True, 1, 'Hello World', 3.14, True, 1, 'Hello World', 3.14, True)`

[00:08:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Tuple Repetition with Numbers

- Multiplying a tuple by an integer does not perform element-wise multiplication.
- Instead, it repeats the entire sequence of elements `n` times.
- **[Note]** To perform numerical operations on each element (e.g., multiplying every number in a tuple by 3), you would need to iterate through the tuple and perform the operation on each element individually.

```python
numbers = (1, 2, 3, 4, 5, 6)

# This repeats the sequence, it does NOT multiply each number by 3
print(numbers * 3)
```

![Demonstrating tuple repetition with the * operator](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P20QGN4Z6PQQWMPW2GM1FA.jpg)
[00:08:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

[00:09:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Mutability vs. Immutability

- **Tuples are immutable**
    - Once elements are assigned to a tuple, they cannot be changed.
    - Attempting to modify a tuple will result in an error.
- **Lists are mutable**
    - Elements within a list can be modified or replaced after the list has been created.

#### Demonstrating Immutability (Tuples)

```python

## Immutable Nature Of Tuples

## Tuples are immutable, meaning their elements cannot be changed once assigned.

lst=[1,2,3,4,5]
print(lst)
```

![Demonstrating the immutable nature of tuples with a NameError](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P21MCC0XD722NXVN333DZG.jpg)
[00:09:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Error]** Attempting to modify an index in a tuple (if it were a tuple) would fail, though the speaker uses a list variable name `lst` to show the concept of what happens when you *can* change things vs what you *cannot*.

#### Demonstrating Mutability (Lists)

```python

## Immutable Nature Of Tuples

## Tuples are immutable, meaning their elements cannot be changed once assigned.

lst=[1,2,3,4,5]
print(lst)

# Modifying an element
lst[1]="Krish"
print(lst)
```

![Successfully modifying a list element by index](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P21MCDMNEX25WD0VNYVH3B.jpg)
[00:09:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
        - `[1, 2, 3, 4, 5]`
        - `[1, 'Krish', 3, 4, 5]`
- Because lists are mutable, we can target a specific index (like `lst[1]`) and assign it a new value directly.

[00:10:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### The Immutability of Tuples

- Attempting to modify a tuple element directly results in a `TypeError`
    - This happens because the tuple object does not support item assignment

```python
numbers = (1, 2, 3, 4, 5)
numbers[1] = "Krish"
```

![TypeError when attempting to assign a value to a tuple index](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P22JJG4ZWT625SNB8DRYAE.jpg)
[00:10:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Error Message]**
        - `TypeError: 'tuple' object does not support item assignment`
- **[Workaround for Immutability]**
    - Since you cannot change a tuple once assigned, you can follow these steps to modify its contents:
        1. Convert the tuple into a `list`
        2. Change the desired element within the list
        3. Convert the list back into a `tuple`

### Tuple Methods

- The next step in exploring tuples is learning their built-in methods

[00:11:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

There are two primary methods commonly used with tuples:

#### `.count()` Method

- Used to count the number of times a specific element appears in the tuple

```python
numbers = (1, 2, 3, 4, 5, 6)
print(numbers.count(1))
```

![Demonstrating the .count() method in a tuple](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P23JEX4XV0Z7S8DQGVSP32.jpg)
[00:11:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
    - `1` (because the number `1` appears once in the tuple)

#### `.index()` Method

- Used to find the index (position) of a specific element within the tuple

```python
numbers = (1, 2, 3, 4, 5, 6)
print(numbers.index(3))
```

![Demonstrating the .index() method in a tuple](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P23JEXQNEXTP1ZKZJ9SNFF.jpg)
[00:12:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
    - `2` (because the element `3` is located at index 2)

[00:12:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

#### `.index()` Method Details

- Returns the **first** index (position) of the specified value

```python
numbers = (1, 2, 3, 4, 5, 6)
print(numbers.index(3))
```

![Documentation for the .index() method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P24DQVTV1C72TPBM0E8F5P.jpg)
[00:12:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
    - `2` (because the value `3` is found at index 2)

### Packing and Unpacking Tuples

- A highly useful feature for project development
- This concept involves how values are grouped into a tuple (**packing**) or extracted from a tuple (**unpacking**)

[00:13:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

#### Packing a Tuple

- Packing occurs when multiple values are assigned to a single variable separated by commas
- Python automatically detects these comma-separated values and groups them into a tuple structure

```python

# Packing elements into a tuple
packed_tuple = 1, "Hello", 3.14
print(packed_tuple)
```

![Demonstrating tuple packing with multiple data types](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P259VBJ0QC4SSHQAQJFQ28.jpg)
[00:13:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
    - `(1, 'Hello', 3.14)`

#### Unpacking a Tuple

- Unpacking is the process of extracting the individual elements from a tuple back into separate variables
- To unpack successfully, the number of variables on the left side must match the number of elements within the tuple

```python

# Example setup for unpacking
packed_tuple = 1, "Hello", 3.14

# Unpacking requires matching the number of elements (3 elements in this case)
```

![Introduction to unpacking a tuple](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P259VC1X4033X3MJRDQ8DM.jpg)
[00:14:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

[00:14:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

#### Unpacking a Tuple (Continued)

- Unpacking allows you to extract individual elements from a tuple and assign them to separate variables
- The number of variables must match the number of elements in the tuple

```python
a, b, c = 1, "Hello", 3.14
print(a)
print(b)
print(c)
```

![Demonstrating tuple unpacking with multiple variables](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2678ZB4WD8AG6GPEVB0BJ.jpg)
[00:14:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
    - `1`
    - `Hello`
    - `3.14`

### Unpacking with Star (\*)

- A feature used for more advanced unpacking scenarios
- This allows for handling a variable number of elements during the unpacking process

```python
numbers = [1, 2, 3, 4, 5, 6]
```

![Introduction to unpacking with the star operator](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2678ZECVVQ2TZD62Y57AA.jpg)
[00:15:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

[00:15:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Advanced Unpacking with the Star Operator (\*)

- A way to handle a variable number of elements during unpacking
- By using `*variable_name`, you can capture all intermediate elements into a single list

```python
numbers = (1, 2, 3, 4, 5, 6)
first, *middle, last = numbers

print(first)
print(middle)
print(last)
```

- **[Output]**
    - `1` (the first element)
    - `[2, 3, 4, 5]` (all elements captured by the star operator)
    - `6` (the last element)
- **[How it works]**
    - Even if the original collection has 6 elements, using only 3 variables with one star allows the `*middle` variable to act as a "catch-all" for the elements in between the first and the last.
    - The star variable always results in a `list` containing the captured elements.

[00:16:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Summary of Tuple Operations

- The speaker reviews the three main ways to handle tuple elements:
    - **Packing**: Grouping multiple values into a single tuple
    - **Unpacking**: Extracting elements from a tuple into separate variables
    - **Unpacking with star (\*)**: Using a catch-all variable to capture multiple intermediate elements into a list

### Nested Data Structures

- Data structures can be placed inside one another to create more complex organizations
- **Nested Tuples**: A tuple that contains other tuples as its elements
- **Nested Lists**: A list that contains other lists as its elements

```python

# Example of nested structures

# A list containing multiple elements, including a string and another list
lst = [1, 2, 3, 4, [1, "Hello"]]
```

![Example of creating a nested list structure](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P281Y609FV1QXN31DG6X14.jpg)
[00:17:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

[00:17:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Accessing Nested Elements

- Elements within a nested structure are accessed using multiple indices
- The first index targets the outer list, and subsequent indices target the elements within the inner lists

```python

# Example of a nested list
lst = [1, 2, 3, 4, [6, 7, 8, 9], [1, "Hello", 3.14, "c care"]]
```

![Nested list structure containing integers and sub-lists](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P29CSHECFMB1N1WR73N285.jpg)
[00:17:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Relationship to Tuples]** The operations performed on lists are largely similar to those on tuples, with the fundamental difference being **mutability** (lists can be changed, tuples cannot)

```python

# Accessing the first element of the outer list
print(lst[0])
```

- **[Output]**
    - `[1, 2, 3, 4]`
- Because `lst[0]` refers to the first element of the main list, it returns the entire sub-list `[1, 2, 3, 4]`.

[00:18:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Accessing Nested Elements

- When dealing with nested structures like a list within a list, you can access specific elements by using multiple indices in sequence
    - The first index targets the outer list
    - The second index targets the specific element within the inner list

```python

# Example of a nested list structure
lst = [1, 2, 3, 4, [6, 7, 8, 9], [1, "Hello", 3.14, "c"]]

# Accessing the second element of the first nested list

# The first index [0] targets the first nested list, and [1] targets its second element
print(lst[0][1])
```

![Accessing nested list elements using multiple indices](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2A2VA9GH0QBRK208S0DZ2.jpg)
[00:18:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
        - `2` (because the element at index 1 of the first nested list is 2)

#### Slicing Nested Lists

- Slicing operations can also be applied to the inner lists of a nested structure

```python

# Slicing the first nested list from index 0 up to (but not including) index 3
print(lst[0][0:3])
```

![Applying slicing to a nested list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2A2VAR2YC41S19P46M8BN.jpg)
[00:18:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
        - `[1, 2, 3]`
- This demonstrates that slicing works just like it does on a standard list, even when that list is nested inside another structure.

[00:19:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Accessing Nested Tuples

- Similar to nested lists, tuples can be nested inside other tuples to create complex data structures
- Elements are accessed using sequential indices to drill down through the layers

```python

# Example of a nested tuple structure
nested_tuple = (1, 2, 3, ("a", "b", "c"), (True, False))
```

![Accessing elements inside a nested tuple](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2AY3FG95VDZ8Q07K6BFT3.jpg)
[00:19:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Accessing a sub-tuple]**
    - Using `print(nested_tuple[0])` targets the first element of the parent tuple
    - **[Output]**
        - `(1, 2, 3)`
- **[Why this works]**
    - Each index points to a specific object within the collection; in this case, the first index points to a complete tuple `(1, 2, 3)`.

[00:20:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Iterating Over Nested Tuples

- Nested tuples can be traversed by using nested `for` loops to access each level of the structure
    - The outer loop iterates through the sub-tuples
    - The inner loop iterates through the individual items within each sub-tuple

```python

# Example of a nested tuple structure
nested_tuple = ((1, 2, 3), ("a", "b", "c"), (True, False))

# Iterating over nested tuples
for sub_tuple in nested_tuple:
    for item in sub_tuple:
        print(item, end=" ")
```

![Iterating over nested tuples with nested for loops](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2BSJ768SB1TNRF04PQJE5.jpg)
[00:20:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
    - \`1 2 3 a b c True False \`
- **[Why this works]**
    - The first loop `for sub_tuple in nested_tuple` assigns each inner tuple (like `(1, 2, 3)`) to the variable `sub_tuple` one by one. The second loop then goes through every element inside that specific `sub_tuple`.

[00:21:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Conclusion on Tuples

- Tuples are versatile and useful in many real-world scenarios due to their immutable and ordered nature
- **[Common Use Cases]**
    - Serving as components in complex data structures
    - Being used as function arguments
    - Acting as dictionary keys (because they are immutable and hashable)
    - Facilitating data analysis tasks

![Conclusion on the utility of tuples](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P2CKNSCADXVM16CK05CK4Q.jpg)
[00:22:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

[00:22:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Summary of Tuple Utility

- Tuples are versatile and useful in many real-world scenarios
    - They provide an immutable and ordered collection of items
- **[Common Use Cases]**
    - Data structures
    - Function arguments
    - Return values
    - Dictionary keys
- Leveraging tuples effectively can improve both the efficiency and readability of Python code.

[00:02:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

---

[← Previous](./Python-Prerequisites-Part-03.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-05.md)
