# Python Prerequisites: Part 3 of 9

[← Previous](./Python-Prerequisites-Part-02.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-04.md)

## Data Structures: Lists

Python utilizes several common data structures to manage data, including:

- Lists
- Tuples
- Sets
- Dictionaries

### Introduction to Lists

![Introduction to Lists and Video Outline](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYQ0NXEYQYJS0173AD1YZT.jpg)
[00:00:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Definition]** Lists are collections of items with the following properties:
    - **Ordered**: The items have a defined order that will not change unless explicitly modified.
    - **Mutable**: The contents of a list can be changed after it has been created.
    - **Heterogeneous**: They can contain items of different data types within the same list.

### Video Outline: Lists

- 1. Introduction to Lists
- 2. Creating Lists
- 3. Accessing List Elements
- 4. Modifying List Elements
- 5. List Methods
- 6. Slicing Lists
- 7. Iterating Over Lists
- 8. List Comprehensions
- 9. Nested Lists
- 10. Practical Examples and Common Errors

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Creating Lists

![Introduction to Lists properties](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYQY21T0T9QMFDYT18B6D4.jpg)
[00:01:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Key Properties]**
    - **Mutable**: The items within a list can be changed after the list is created.
    - **Heterogeneous**: A single list can contain items of various different data types.
- **Defining an Empty List**
    - An empty list can be created using empty square brackets `[]`.

```python
lst = []
print(type(lst))
```

- **[Output]**
    - Running `print(type(lst))` on an empty list returns `<class 'list'>`.

![Initializing and checking the type of an empty list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYQY21J10CSK8Y2NYX2HRW.jpg)
[00:01:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Populating Lists

Lists can be populated with multiple elements of various types by placing them inside square brackets, separated by commas.

#### Example: List of Names and Numbers

```python
names = ["Krish", "Jack", "Jacob", 1, 2, 3, 4, 5]
print(names)
```

![Creating a list with strings and integers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYRTX5JG3AEF7PETW5QZKJ.jpg)
[00:02:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['Krish', 'Jack', 'Jacob', 1, 2, 3, 4, 5]`

#### Handling Name Errors

If you attempt to print a variable that has not been assigned a value, Python will raise a `NameError`.

```python

# Attempting to print 'names' before defining it
print(names)
```

![Demonstrating a NameError in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYRTX6TJ6FFBKEH28PR6CR.jpg)
[00:02:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Error Details]**
    - `NameError: name 'names' is not defined`
    - This occurs because the interpreter cannot find a reference to the identifier `names` in the current scope.

#### Creating Mixed-Type Lists

Because lists are heterogeneous, they can store a combination of different data types (e.g., strings and integers) within a single collection.

```python
mixed_list = [1, "Hello"]
```

![Initializing a list with mixed data types](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYRTX68DHP4C55YJ4BKX2N.jpg)
[00:03:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Accessing List Elements

![Transition to accessing list elements](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYSR99W7EW7HPP5YGMS7SJ.jpg)
[00:03:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Review] Creating Mixed-Type Lists**
    - Lists can store any combination of data types, such as strings, floats, and booleans.

```python
mixed_list = [1, "Hello", 3.14, True]
print(mixed_list)
```

![Output of a mixed-type list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYSR9AZQ2KZT4P3TYK4CNS.jpg)
[00:03:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `[1, 'Hello', 3.14, True]`
- **Accessing Elements**
    - The next step in working with lists is learning how to retrieve specific items from the collection.
    - **[Example Setup]** Creating a list of fruits to demonstrate access:

```python
fruits = ["apple", "banana", "cherry", "kiwi"]
```

![Defining a list of fruits for access demonstration](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYSR9AKCGH5QH5Q108ZG0Y.jpg)
[00:04:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Accessing List Elements (Continued)

- **[Method]** Individual elements can be retrieved from a list using **indexing**.
- **[Indexing Rule]** Python uses zero-based indexing, meaning the first element is at index `0`.

#### Example: Accessing Fruits by Index

```python

### Accessing List Elements
fruits = ["apple", "banana", "cherry", "kiwi", "guava"]

# To display 'apple'
fruits[0]
```

![Indexing concept for list elements](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYTNZXPXAQ1HW97EEZSX09.jpg)
[00:04:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **Index Mapping**
    - The positions in the `fruits` list are assigned as follows:
    - `fruits[0]` $\rightarrow$ "apple"
    - `fruits[1]` $\rightarrow$ "banana"
    - `fruits[2]` $\rightarrow$ "cherry"
    - `fruits[3]` $\rightarrow$ "kiwi"
    - `fruits[4]` $\rightarrow$ "guava"

```mermaid
mindmap
      root((fruits list))
        0["apple"]
        1["banana"]
        2["cherry"]
        3["kiwi"]
        4["guava"]
```

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Python Indexing Fundamentals

- **[Indexing Rule]** Unlike some programming languages that start counting at 1, Python uses **zero-based indexing**.
    - The first element in a list is always at index `0`.

#### Example: Accessing Elements by Index

Using the previously defined `fruits` list:

```python
fruits = ["apple", "banana", "cherry", "kiwi", "guava"]
```

![Accessing fruits by index in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYVJTCRFP3NBWBWNTBHT5P.jpg)
[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **Retrieving Specific Items**:
        - `print(fruits[0])` $\rightarrow$ `apple`
        - `print(fruits[2])` $\rightarrow$ `cherry`
- **[Advanced Technique] Negative Indexing**
        - Python allows for an "amazing technique" to access elements from the end of the list.
        - To retrieve the last element (`guava`) without knowing the exact length, you can use a negative index.

```python

# Accessing the last element
print(fruits[-1])
```

![Using negative indexing to access the last element](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYVJTDHVZCTY1PD7H9767Q.jpg)
[00:06:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
        - `guava`

[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Indexing Summary and Practical Application

- **[Advanced Technique] Negative Indexing**
    - Negative indices allow for accessing elements from the end of the list.
    - Using `fruits[-1]` retrieves the very last element in the list.

#### Example: Accessing Elements with Negative and Positive Indices

```python
fruits = ["apple", "banana", "cherry", "kiwi", "guava"]

# Accessing the last element using negative indexing
print(fruits[-1])

# Accessing the second element (index 1) using positive indexing
print(fruits[1])
```

![Accessing list elements using negative and positive indexing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYWVSS4RWVJ0A0KHFW9VYK.jpg)
[00:07:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `guava` (from `fruits[-1]`)
    - `banana` (from `fruits[1]`)
- **[Summary of Indexing]**
    - **Positive Indexing**: Starts from `0` and moves left-to-right.
    - **Negative Indexing**: Starts from `-1` and moves right-to-left (accessing elements from the end).

[00:07:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### List Slicing

- **[Concept]** Slicing allows you to extract a portion (a "slice") of a list using the colon (`:`) operator within the square brackets.
- **[Syntax]** `list[start:stop]`
    - `start`: The index where the slice begins (inclusive).
    - `stop`: The index where the slice ends (exclusive — the element at this index is *not* included).

#### Slicing from an Index to the End

If you omit the index after the colon, Python will include everything from the starting index to the very end of the list.

```python
fruits = ["apple", "banana", "cherry", "kiwi", "guava"]

# Get all elements from index 1 to the end
print(fruits[1:])
```

![Slicing from index 1 to the end of the list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYXF5Y96XG47C7VDJ59RP4.jpg)
[00:07:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['banana', 'cherry', 'kiwi', 'guava']`

#### Slicing with a Specific Range

You can specify both a start and a stop index to capture a subset of the list.

```python

# Get elements from index 1 up to (but not including) index 3
print(fruits[1:3])
```

![Slicing a specific range from index 1 to 3](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYXF5YQ987AJVF2AKFR2MW.jpg)
[00:07:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Crucial Detail]** The element at the `stop` index is excluded. In the example `fruits[1:3]`, index 3 (`kiwi`) is not included in the output.
- **[Output]**
    - `['banana', 'cherry']`

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Advanced Negative Slicing

- **[Slicing from the last element]** Using `[-1:]` starts at the very last element and includes everything through to the end of the list.

```python

# Slicing from the last element to the end
print(fruits[-1:])
```

![Slicing from the last element to the end](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYYQ7GA76GGVA0YXQ62BXZ.jpg)
[00:09:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['guava']` (The slice contains only the last element)
- **[The Confusion of Negative Ranges]** When using negative indices for both `start` and `stop`, the direction of the slice matters. If the `start` index is "after" the `stop` index in the sequence, Python returns an empty list.

```python

# Attempting to slice from index -1 to -3
print(fruits[-1:-3])
```

![Attempting to slice from index -1 to -3](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYYQ7G0BSE41GN0FXKS3C0.jpg)
[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `[]` (An empty list)
- **[Why?]** Because slicing moves from left to right by default. In the list, index `-1` comes *after* index `-3`, so there are no elements to collect in that direction without specifying a negative step.

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Modifying List Elements

List elements are mutable, meaning you can change the value of an existing element by targeting its index.

- **[How it works]** To change an item, access it using its index and assign a new value to that specific position.

```python

# Initial list
fruits = ['apple', 'banana', 'cherry', 'kiwi', 'guava']

# Replace 'banana' (at index 1) with 'watermelon'
fruits[1] = 'watermelon'

print(fruits)
```

![Replacing an element at a specific index](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NYZAWHRRRBTQCSFVG1VBR9.jpg)
[00:10:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['apple', 'watermelon', 'cherry', 'kiwi', 'guava']`

[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Replacing Multiple Elements via Slicing

You can use a slice to replace a range of elements with a new value.

```python

# Initial list
fruits = ['apple', 'banana', 'cherry', 'kiwi', 'guava']

# Attempting to replace everything from index 1 onwards with 'watermelon'
fruits[1:] = 'watermelon'

print(fruits)
```

![Attempting to replace a slice with a string](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ069FERMMNGKKGGGTF21Z.jpg)
[00:10:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[The Resulting Error in Logic]** Instead of replacing the entire slice with the single word "watermelon", Python treats the string as an iterable and spreads its characters across the specified indices.
- **[Output]**
    - `['apple', 'w', 'a', 't', 'e', 'r', 'm', 'e', 'l', 'o', 'n']`
- **[Why?]** Because a string is a sequence of characters, assigning it to a slice causes Python to unpack the characters into the list elements one by one.

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Recap: Slicing Behavior with Strings

- **[The Unintended Result]** When replacing a slice with a string, Python does not treat the string as a single unit.
    - Instead, it treats the string as an iterable and unpacks every individual character into the list indices.

```python

# Attempting to replace a slice with a string
fruits[1:] = 'watermelon'
print(fruits)
```

![Unintended character unpacking in list slice](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ139MHVRYNBS1PCHYYS98.jpg)
[00:11:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
        - `['apple', 'w', 'a', 't', 'e', 'r', 'm', 'e', 'l', 'o', 'n']`

---

### Introduction to List Methods

Python provides built-in methods to manipulate lists more effectively and predictably.

- **[The&#32;`append`&#32;Method]** Used to add a single element to the very end of an existing list.
    - This avoids the character-unpacking issue seen with slicing because it treats the input as one discrete item.

```python

# Example setup
fruits = ['apple', 'banana', 'cherry', 'kiwi', 'guava']

# To add an element at the end...
```

![Transitioning to list methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ139NNNXG3P7Y0NPDQNEC.jpg)
[00:11:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### The `append` Method

- Adds a single item to the end of an existing list.
- Unlike slicing, it treats the input as one discrete item rather than unpacking it.

```python

# Initial list
fruits = ['apple', 'banana', 'cherry', 'kiwi', 'guava']

# Adding 'orange' to the end
fruits.append("orange")
print(fruits)
```

![Using the append method to add an element](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ216JQPCGYY7J5S2GSSC4.jpg)
[00:12:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['apple', 'banana', 'cherry', 'kiwi', 'guava', 'orange']`

### The `insert` Method

- Allows you to add an element at a specific index within the list.
- **[Syntax]** `list.insert(index, object)`
    - `index`: The position before which the object is inserted.
    - `object`: The element to be added.

```python

# Example: Inserting 'watermelon' at the first index (index 1)
fruits.insert(1, "watermelon")
print(fruits)
```

![Using the insert method to add an element at a specific index](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ216KYT91KAVBWEJG1BAG.jpg)
[00:13:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### The `remove` Method

- The `remove` method is used to delete a specific item from a list by providing its value.
- **[Important Detail]** It only removes the first occurrence of the specified value.

```python

# Initial list with multiple 'banana' elements
fruits = ['apple', 'watermelon', 'banana', 'banana', 'cherry', 'kiwi', 'guava', 'orange']

# Removing the first occurrence of 'banana'
fruits.remove("banana")
print(fruits)
```

![Using the remove method to delete an element by value](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ2Z0TMZ6JGRPC75MX3AE2.jpg)
[00:13:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['apple', 'watermelon', 'banana', 'cherry', 'kiwi', 'guava', 'orange']`
    - Note that one 'banana' was removed, but the second 'banana' remains in the list.

[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### The `pop` Method

- Used to remove and return the last element from a list.
- **[Why use it?]** Unlike `remove()`, which only deletes a value, `pop()` gives you the removed item back so you can store it in a variable.

```python

# Initial list
fruits = ['apple', 'watermelon', 'banana', 'banana', 'cherry', 'kiwi', 'guava', 'orange']

# Remove and return the last item
popped_fruits = fruits.pop()
print(popped_fruits)
print(fruits)
```

![Using the pop method to remove and return the last element](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ3VHXP2BNY929CJTWKS6P.jpg)
[00:14:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `orange` (the returned value)
    - `['apple', 'watermelon', 'banana', 'banana', 'cherry', 'kiwi', 'guava']` (the updated list)

[00:15:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### The `index` Method

- Used to find the index (position) of a specific element within a list based on its value.
- **[Example]** Finding the index of 'cherry' in a list of fruits.

```python

# Initial list
fruits = ['apple', 'watermelon', 'banana', 'cherry', 'kiwi', 'guava', 'orange']

# Get the index of 'cherry'
index = fruits.index("cherry")
print(index)
```

![Using the index method to find the position of an element](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ4RPFC8GEGEQNSKNPXF6P.jpg)
[00:15:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `3` (because 'cherry' is at the 4th position, and indexing starts at 0)

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### The `count` Method

- Used to count the number of times a specific element appears in a list.
- **[Example]** Checking how many times 'banana' appears in the `fruits` list after adding another one.

```python

# Initial list after previous operations
fruits = ['apple', 'watermelon', 'banana', 'cherry', 'kiwi', 'guava', 'orange']

# Inserting another 'banana' at index 2
fruits.insert(2, "banana")

# Counting occurrences of 'banana'
banana_count = fruits.count("banana")
print(banana_count)
print(fruits)
```

![Using the count method to find element frequency](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ5SFKG19FKYT1T2KNSRYW.jpg)
[00:16:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `2` (the number of 'banana' elements found)
    - `['apple', 'watermelon', 'banana', 'banana', 'cherry', 'kiwi', 'guava', 'orange']` (the updated list containing two bananas)

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### The `sort` Method

- Sorts the elements of a list in ascending order.
- **[Example]** Sorting a list of fruits alphabetically.

```python

# Initial list
fruits = ['apple', 'watermelon', 'banana', 'banana', 'cherry', 'kiwi', 'guava', 'orange']

# Sort the list in ascending order
fruits.sort()
print(fruits)
```

![Sorting the fruits list in ascending order](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ6TNQ7241JG1J02FQVQEH.jpg)
[00:17:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['apple', 'banana', 'banana', 'cherry', 'guava', 'kiwi', 'watermelon']`

### The `reverse` Method

- Reverses the order of all elements currently in the list.
- **[Example]** Reversing the order of the sorted fruit list.

```python

# Reversing the current list
fruits.reverse()
print(fruits)
```

![Reversing the order of elements in the list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ6TNRRDKF08J1S1X5FXQF.jpg)
[00:17:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['watermelon', 'kiwi', 'guava', 'cherry', 'banana', 'banana', 'apple']`

[00:18:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### The `clear` Method

- Removes all items from the list, resulting in an empty list.
- **[Example]** Clearing the `fruits` list.

```python

# Remove all items from the list
fruits.clear()
print(fruits)
```

![Using the clear method to empty a list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ7NRMMJHW64PTD123JD78.jpg)
[00:18:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `[]` (an empty list)

### Video Outline Recap

Before moving on to slicing, the following topics have been covered:

| # | Topic |
| --- | --- |
| 1 | Introduction to Lists |
| 2 | Creating Lists |
| 3 | Accessing List Elements |
| 4 | Modifying List Elements |
| 5 | List Methods |

![Video outline showing covered topics](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ7NRM2SSM6MAVR0VP0SM1.jpg)
[00:18:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:19:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Slicing Lists

- Using slice notation to extract specific portions of a list.
- **[Example]** Using a list of numbers from 1 to 10 to demonstrate different slicing patterns.

```python

# Slicing List
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Slice from index 2 to 5
print(numbers[2:5])

# Slice from index 5 to the end
print(numbers[5:])

# Slice with double colon (step/stride)
print(numbers[::2])
```

![Slicing syntax examples in code editor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZ8GV2APKV227X79G932ZV.jpg)
[00:19:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **Single Colon (`:`)**: Used to define a range between a start and stop index.
    - `numbers[2:5]` extracts elements from index 2 up to (but not including) index 5.
    - `numbers[5:]` extracts everything from index 5 to the end of the list.
- **Double Colon (`::`)**: Used to specify a step or stride.
    - `numbers[::2]` selects every second element from the entire list.

[00:20:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Advanced Slicing Patterns

- Deepening the understanding of how indices and steps affect the extracted portion of a list.
- **[Example]** Using a list of numbers from 1 to 10 to demonstrate various slicing combinations.

```python

# Slicing List
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Slice from index 2 to 5
print(numbers[2:5])

# Slice from index 5 to the end
print(numbers[5:])

# Slice with double colon (step/stride)
print(numbers[::2])

# Slice with negative step
print(numbers[::-1])
```

- **Range Slicing (`start:stop`)**:
    - `numbers[2:5]`
        - Starts at index 2 and goes up to (but does not include) index 5.
        - **[Output]**: `[3, 4, 5]`
    - `numbers[5:]`
        - Starts at index 5 and continues to the very end of the list.
        - **[Output]**: `[6, 7, 8, 9, 10]`
- **Step/Stride Slicing (`::step`)**:
    - The double colon syntax `[::step]` allows you to specify the interval between elements.
    - `numbers[::2]`
        - Uses a step of 2, meaning it selects every second element starting from the beginning.
        - **[Output]**: `[1, 3, 5, 7, 9]`
    - `numbers[::-1]`
        - Uses a negative step of -1, which effectively reverses the list by traversing it backwards.
        - **[Output]**: `[10, 9, 8, 7, 6, 5, 4, 3, 2, 1]`

[00:21:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Understanding the Step (Stride) Parameter

- The third value in a slice `[start:stop:step]` determines the interval at which elements are selected.
- **[Example]** Using a list of numbers from 1 to 10 to demonstrate different step values.

```python

# Slicing List
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Slice with step of 2 (skips every second element)
print(numbers[::2]) # [1, 3, 5, 7, 9]

# Slice with step of 3
print(numbers[::3]) # [1, 4, 7, 10]
```

![Slicing with different step values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZAC8505F9SP6Q360GTCXJ.jpg)
[00:21:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **Default Step**: A step of 1 (or simply using `[::1]`) is the default behavior, meaning it selects all elements one by one.
- **Custom Steps**:
    - A step of 2 causes the slice to "jump" over one element for every one it picks.
    - A step of 3 picks every third element (e.g., indices 0, 3, 6, 9).
- **Negative Steps**:
    - Using a negative number for the step allows for traversing the list in reverse.
    - `numbers[::-2]` starts from the end and moves backwards, picking every second element.

```python

# Slice with negative step
print(numbers[::-2])
```

![Slicing with negative steps](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZAC86HB0VX0PVYHE8B8Y9.jpg)
[00:22:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**: `[10, 8, 6, 4, 2]`

[00:22:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Iterating Over a List

- Just like strings, lists can be iterated over using a `for` loop
- This allows you to access and perform operations on each individual element one by one

```python

## Iterating Over List
for fruit in fruits:
    print(fruit)
```

![Iterating over a list using a for loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZB5ZV8891K3B0QV8Q9C2F.jpg)
[00:22:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:23:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Iterating with Index

- Use the `enumerate()` function to get both the index and the value during iteration
    - This avoids having to manually manage a counter or use `range(len(list))`

```python

# Iterating with index
for index, number in enumerate(numbers):
    print(index, number)
```

![Using enumerate to iterate with index](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZC7SPBCD3JGB54VMSET4J.jpg)
[00:23:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[How it works]** `enumerate()` yields pairs containing a count (starting from 0 by default) and the value from the iterable

| Index | Value |
| --- | --- |
| 0 | 1 |
| 1 | 2 |
| 2 | 3 |
| 3 | 4 |
| ... | ... |

[00:24:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### List Comprehension

- A concise way to create new lists in a single line
- **[Example]** Creating a list of numbers using a `for` loop within the list brackets

```python

# List comprehension (starting example)
[x for x in range(10)]
```

![Starting a list comprehension with range(10)](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZD00AA10MGEQ1N4M1FJV4.jpg)
[00:25:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:25:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- A concise, single-line way to create a new list by performing an operation on each element of an existing iterable
- **[Comparison]** Instead of the multi-step process of initializing an empty list, running a `for` loop, and using `.append()`, the entire operation can be condensed into one line

#### Standard Loop Approach (Manual)

```python

# Traditional way to square numbers in a range
lst = []
for x in range(10):
    lst.append(x**2)
print(lst)
```

![Traditional loop approach to squaring numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZE0Q1BV6T30CVJATG2TD0.jpg)
[00:25:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Why use it?]** It is more compact and avoids the overhead of multiple lines of code for simple transformations
- **[Memory Note]** While concise, creating many new lists through these operations will still require additional memory in Python

[00:26:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Refining List Comprehension

- A list comprehension can consolidate an entire loop and operation into a single line within the list brackets
- **[Structure]** A valid list comprehension consists of two essential parts:
    - The output/operation: What you want to happen to each element
    - The iteration: The loop that provides the elements

```python

# Incorrect attempt (syntax error)
[for x in range(10)]
```

![Syntax error when attempting a partial list comprehension](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZF1NV4GXF8SAEQCY20Y4J.jpg)
[00:26:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Correct Syntax]** To square numbers, you place the operation *before* the loop expression

```python

# Correct list comprehension to square numbers
[x**2 for x in range(10)]
```

![Correct syntax for squaring numbers via list comprehension](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZF1NWP8YE72QBJCYTN28H.jpg)
[00:26:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Execution Result]** Running the correct comprehension produces the transformed list immediately:
    - `[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]`

[00:27:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### List Comprehension Syntax

- **[Summary]** A list comprehension allows you to execute an operation and iterate through a range within a single line of code, eliminating the need to manually create and append to a list.

```python

# List comprehension replacing a manual loop
[x**2 for x in range(10)]
```

![List comprehension output in code editor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZFYZ7RMESQJA4FTM2GRGW.jpg)
[00:27:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- The speaker introduces the need for a formal understanding of the syntax to avoid confusion.
- **[Basic Syntax]** The structure is built around the relationship between the desired output and the iteration process.

```markdown

# Basic Syntax
[expression for item in iterable]
```

![Markdown representation of basic list comprehension syntax](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZFYZ7EKXBTV5Z2S44KCDG.jpg)
[00:28:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:28:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### List Comprehension with Conditionals

- **[With Conditional Logic]** You can add filtering logic to a list comprehension. To do this, the conditional statement must be placed at the end of the expression.

```markdown

# With Conditional Logic
[expression for item in iterable if condition]
```

![Basic and conditional list comprehension syntax](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZH68AVE79E27TDVCVCZMC.jpg)
[00:28:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Structural Rules]**
    - **The Expression:** Placed at the very start; this is the operation performed on each item.
    - **The Iteration:** Placed in the center; this traverses the elements of the iterable.
    - **The Condition:** Placed at the end; any conditional logic used to filter items must follow the iteration.

[00:29:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Basic List Comprehension Example

- **[Example]** Creating a list of squared numbers from 0 to 9

```python

## Basic List Comprehension
sqaure = [num**2 for num in range(10)]
print(sqaure)
```

![Basic list comprehension code implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZHS0YXZ56K7EXFFNX9R7B.jpg)
[00:29:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Execution Result]** The code produces the following list:
    - `[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]`

### List Comprehension with Conditional Logic

- **[Concept]** You can apply logic to filter which items are included in the resulting list by adding an `if` statement.
- **[Syntax Structure]** When using conditional logic, the order of components is:
    1. **Expression**: The operation to perform on the item (at the start)
    2. **Iteration**: The loop providing the elements (in the center)
    3. **Condition**: The `if` statement used for filtering (at the end)

```markdown

# Syntax with conditional logic
[expression for item in iterable if condition]
```

[00:30:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Filtering with Conditional Logic

- **[Manual Approach]** To extract specific elements from a range, you can initialize an empty list and use a `for` loop combined with an `if` statement to check a condition.
- **[Example]** Finding all even numbers between 0 and 9

```python

# Traditional way to filter even numbers
lst = []
for i in range(10):
    if i % 2 == 0:
        lst.append(i)
print(lst)
```

![Traditional loop approach to filtering even numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZJJJ4ZES2PYE3XXC2VA9E.jpg)
[00:30:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Execution Result]** The code filters the range and produces:
    - `[0, 2, 4, 6, 8]`
- **[The Transition]** This multi-line process of creating a list, looping, checking a condition, and appending can be condensed into a single line using list comprehension syntax.

[00:31:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Converting Loops to List Comprehensions

- **[The Transition]** A multi-line loop used for filtering can be condensed into a single expression using list comprehension syntax.
- **[Example]** Extracting even numbers from a range of 10

```python

# Traditional way to filter even numbers
lst = []
for i in range(10):
    if i % 2 == 0:
        lst.append(i)
print(lst)
```

- **[List Comprehension Equivalent]** This entire process can be written in one line, removing the need to manually create and manage an empty list.

```python

# Using list comprehension for filtering
even_numbers = [num for num in range(10) if num % 2 == 0]
print(even_numbers)
```

![List comprehension implementation for even numbers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZKHP9ZNPWEBSZ7CFM6489.jpg)
[00:31:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Why use it?]**
    - **Conciseness:** Reduces multiple lines of code into a single, readable expression.
    - **Efficiency:** It can be faster because it avoids the repeated overhead of the `.append()` method calls during each iteration.

[00:32:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Nested List Comprehension

- **[Concept]** A more advanced form of list comprehension that involves iterating through multiple iterables within the same expression.
- **[Use Case]** This is useful when you have complex structures, such as a list containing other lists, and you want to process every element across all levels.

```markdown

# Nested List Comprehension Syntax
[expression for item1 in iterable1 for item2 in iterable2]
```

![Syntax for nested list comprehension](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZMERBHWQH12X94K4WGKPP.jpg)
[00:32:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:33:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Nested List Comprehension Example

- **[Goal]** To create a list of pairs (tuples) by combining elements from two separate lists.
- **[Setup]** Two lists are initialized to provide the elements for iteration:
    - `lst1 = [1, 2, 3, 4]`
    - `lst2 = ['a', 'b', 'c', 'd']`

![Initializing two lists for nested iteration](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZNBD3K46XBX4KZM5C190T.jpg)
[00:33:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Logic]** The process involves two nested loops:
    - The outer loop iterates through `lst1`
    - The inner loop iterates through `lst2`
    - For every single item in the outer loop, the inner loop completes a full cycle, allowing each element of `lst1` to be paired with every element of `lst2`.

[00:34:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

#### Nested List Comprehension Example Implementation

- **[Goal]** Use nested list comprehension to create a list of pairs (tuples) combining elements from `lst1` and `lst2`.
- **[Setup]**
    - `lst1 = [1, 2, 3, 4]`
    - `lst2 = ['a', 'b', 'c', 'd']`

```python

# Nested list comprehension to create pairs
lst1 = [1, 2, 3, 4]
lst2 = ['a', 'b', 'c', 'd']

pair = [[i, j] for i in lst1 for j in lst2]
print(pair)
```

![Nested list comprehension implementation in code editor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZP8NWKE7EAMAV4RT06K5T.jpg)
[00:34:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Execution Flow]** The nesting determines the order of iteration:
    - The outer loop (`for i in lst1`) picks the first element (e.g., `1`).
    - The inner loop (`for j in lst2`) then iterates through *every* element in `lst2` before the outer loop moves to the next item.
    - This results in the following pairings:
        - `[1, 'a'], [1, 'b'], [1, 'c'], [1, 'd']`
        - `[2, 'a'], [2, 'b'], [2, 'c'], [2, 'd']`
        - ...and so on.
- **[Why use it?]** It is a powerful way to perform complex operations that would otherwise require multiple lines of nested `for` loops and `.append()` calls, making the code much more compact.

[00:35:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### List Comprehension with Function Calls

- **[Concept]** List comprehension can be used to apply functions to each element in an iterable, allowing for efficient data transformation.
- **[Example]** Creating a list of word lengths from a list of strings.

![List comprehension using len() function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZQF4BNJ936YSVQQG84PA0.jpg)
[00:35:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

```python

# List Comprehension with function calls
words = ["hello", "world", "python", "list", "comprehension"]
lengths = [len(word) for word in words]
print(lengths) # Output: [5, 5, 6, 13]
```

- **[Logic]**
    - The `for word in words` part iterates through each string in the `words` list.
    - The `len(word)` expression calls the built-in `len()` function on each string.
    - The resulting lengths are collected into the new `lengths` list.
- **[Note]** While this example uses a built-in function, list comprehensions can also be used with custom user-defined functions.

[00:36:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Conclusion: List Comprehensions

- **[Key Takeaways]**
    - List comprehensions are a powerful and concise way to create lists in Python.
    - They are syntactically compact and can replace more verbose-looking looping constructs.
    - Mastering the syntax of list comprehensions helps in writing cleaner and more efficient Python code.

![Conclusion summary in markdown cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZR9AZZE49WH9HNJ98Z5HP.jpg)
[00:36:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Advice for Mastery]**
    - Theoretical understanding is not enough; continuous practice with many different examples is essential to achieve perfection in Python programming.

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

## Real-World Examples Using Lists in Python

![Real-world examples using lists in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZS9ATT4WVXN85GR1JJMB3.jpg)
[00:00:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

- Lists are highly versatile and widely used in various applications and smaller modules.

### Example 1: Manage A To-Do List

- **[Purpose]** To create a list that keeps track of all planned tasks.
- **[Implementation]**
    - Create a list named `to_do_list`.
    - Populate it with tasks such as "Buy groceries" and "Clean the house".

```python
to_do_list = ["Buy groceries", "Clean the house"]
```

![Implementation of a to-do list in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZS9AT59VX41AXY2K6F6D3.jpg)
[00:01:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

[00:01:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Adding Tasks to the To-Do List

- **[Goal]** To add new tasks to the existing `to_do_list` as they arise.
- **[Method]** Use the `.append()` method to add an item to the end of the list.

```python

# Existing list
to_do_list = ["Buy groceries", "Clean the house", "Pay bills"]

# Adding more tasks
to_do_list.append("Schedule meeting")
to_do_list.append("Go for a run")
```

![Using append to add a meeting task](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZT5XPB8MC45W1Z4C7AHWP.jpg)
[00:01:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

![Appending multiple tasks to the list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZT5XQCYH267VZ3RADEETQ.jpg)
[00:02:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

- **[Execution]** After these operations, the list will contain the original tasks plus the two newly appended ones: `['Buy groceries', 'Clean the house', 'Pay bills', 'Schedule meeting', 'Go for a run']`.

[00:02:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Removing Completed Tasks

- **[Goal]** To remove a specific task from the `to_do_list` once it has been completed.
- **[Method]** Use the `.remove()` method, passing the exact value of the item you wish to delete.

```python

# Existing list
to_do_list = ["Buy Groceries", "Clean the house", "Pay bills", "Schedule meeting", "Go for a Run"]

# Removing a completed task
to_do_list.remove("Clean the house")

# Checking if the task was removed
print(to_do_list)
```

![Removing a completed task from the to-do list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZV4BF0PHBD3DX6E8T4PMP.jpg)
[00:02:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

- **[Logic]**
    - The `.remove("Clean the house")` command searches the list for the string "Clean the house".
    - Once found, that specific element is deleted from the list.
    - The remaining elements shift to fill the gap, maintaining the list structure.

[00:03:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Checking for Membership and Iterating Through Lists

- **[Membership Testing]** Use the `in` operator to check if a specific element exists within a list.
    - This can be used within an `if` statement to trigger a specific action if the item is present.

```python

# Checking if a specific task is in the list
if "Pay bills" in to_do_list:
    print("Don't forget to pay the utility bills")
```

![Checking if 'Pay bills' is in the to_do_list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZW0H14HKKWNJWXGNFP6M7.jpg)
[00:03:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

- **[Iterating Through a List]** To display all items currently in a list, use a `for` loop.
    - The loop iterates over each element in the list, allowing you to perform an action (like printing) for every item.

```python

# Printing all remaining tasks in the list
print("To Do List remaining:")
for task in to_do_list:
    print(task)
```

![Iterating through the to_do_list with a for loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZW0H2FD04RSTC6Y5ZZYPR.jpg)
[00:03:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

[00:04:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Real-World Application: To-Do List

- **[Implementation]** A practical example of using a list to manage tasks, leveraging `.append()` to add items, `.remove()` to delete them, and `in` to check for membership.
- **[String Formatting]** Using f-strings (`f"..."`) within a loop to print list elements clearly.

```python

# Checking if a task is in the list
if "Pay bills" in to_do_list:
    print("Don't forget to pay the utility bills")

print("To Do List remaining")
for task in to_do_list:
    print(f"{task}")
```

![To-Do list code implementation with f-strings](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZX0JFP7A0PN10FKDW01CA.jpg)
[00:04:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

- **[Output]** After removing "Clean the house" and appending new tasks, the console displays:
    - A reminder if "Pay bills" is present.
    - The updated list of remaining tasks.

```text
Don't forget to pay the utility bills
To Do List remaining
-Buy Groceries
-Pay bills
-Schedule meeting
-Go for a Run
```

![Console output of the To-Do list application](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZX0JF32V3MCDXME912AHZ.jpg)
[00:04:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

- **[Key Takeaway]** Lists are a common and essential data structure in almost all programming languages because they allow for dynamic management of collections (adding, removing, and tracking data).

[00:05:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Example: Organizing Student Grades

- **[Implementation]** A practical scenario demonstrating how to manage and analyze a collection of numeric data (grades) using built-in Python functions.
- **[Data Management]**
    - Adding a new value to the existing list via `.append()`.
    - Calculating the average by dividing the total sum of grades by the number of items.

```python

# Organizing student grades
grades = [85, 92, 78, 90, 88]

# Adding a new grade
grades.append(95)

# Calculating the average grade
average_grade = sum(grades) / len(grades)
print(f"Average Grade: {average_grade:.2f}")
```

![Code implementation for organizing student grades](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZXVAV3GB6D8WNWX8D264M.jpg)
[00:05:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

- **[Statistical Analysis]** Using Python's built-in functions to quickly extract key metrics from a list:
    - `max(grades)`: Retrieves the highest value in the list.
    - `min(grades)`: Retrieves the lowest value in the list.

```python

# Finding the highest and lowest grades
highest_grade = max(grades)
lowest_grade = min(grades)
print(f"Highest Grade: {highest_grade}")
print(f"Lowest Grade: {lowest_grade}")
```

- **[Key Functions Used]**
    - `sum(list)`: Returns the total of all elements in the list.
    - `len(list)`: Returns the number of elements in the list.
    - `max(list)`: Returns the largest item.
    - `min(list)`: Returns the smallest item.

[00:06:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Example: Managing An Inventory

- **[Scenario]** Using a list to represent and manage stock items in an e-commerce store.
- **[Implementation]**
    - Adding a new product to the inventory using `.append()`.
    - Removing a product that has been sold or is out of stock using `.remove()`.

```python

# Managing an inventory
inventory = ["apples", "bananas", "oranges", "grapes"]

# Adding a new item
inventory.append("strawberries")

# Removing item that is out of stock
inventory.remove("bananas")

# Checking if an item is in stock
item = "oranges"
if item in inventory:
    print(f"{item} in stock.")
else:
    print(f"{item} out of stock.")
```

![Inventory management code implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZYKJNXMYBVBD8DB94XB3B.jpg)
[00:07:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

[00:07:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Membership Testing with `in`

- **[Purpose]** To check if a specific element is present within a list.
- **[Logic]** The `if item in inventory:` statement returns `True` if the item exists, allowing for conditional logic based on membership.

```python

# Checking if an item is in stock
item = "oranges"
if item in inventory:
    print(f"{item} are in stock.")
else:
    print(f"{item} are out of stock.")
```

![Checking item membership in inventory list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZZQ7V9CN3XECRCB01P8YQ.jpg)
[00:07:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Example: Collecting User Feedback

- **[Scenario]** Using a list to store and analyze qualitative feedback from users.
- **[Implementation]**
    - Storing feedback strings in a list.
    - Using `.append()` to add new feedback.
    - Counting specific feedback types (e.g., "great" or "excellent") using a list comprehension with a conditional.

```python

# Collecting user feedback
feedback = ["Great service!", "Very satisfied", "Could be better", "Excellent experience"]

# Adding new feedback
feedback.append("Not happy with the service")

# Counting specific feedback
positive_feedback_count = sum(1 for comment in feedback if "great" in comment.lower() or "excellent" in comment.lower())
print(f"Positive Feedback Count: {positive_feedback_count}")

# Printing all feedback
print("User Feedback:")
for comment in feedback:
    print(f"- {comment}")
```

![Collecting and analyzing user feedback with a list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NZZQ7VCY7VKZD7GNGGCK53.jpg)
[00:08:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

[00:09:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Summary: Real-World Utility of Lists

- **[Significance]** Lists are one of the most common and essential data structures in Python.
- **[Application]** They are used extensively in large-scale applications due to their versatility and ease of use for managing collections of information.

[00:00:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

## Sets

![Definition and properties of Python Sets](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P02HF11G0ZQ3B3WFYVRKSA.jpg)
[00:00:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- A built-in data type used to store a collection of unique items
- **Key Characteristics**
    - Unordered: Elements do not follow a specific order
    - No duplicates: They do not allow duplicate elements
- **[Why use them?]** Sets are highly efficient for specific tasks:
    - Performing membership tests
    - Eliminating duplicate entries from a collection
    - Executing mathematical set operations:
        - Union
        - Intersection
        - Difference
        - Symmetric difference

[00:01:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Creating Sets

- Sets are created using curly braces `{}`
    - **[Difference from Dictionaries]** Unlike dictionaries, sets do not use key-value pairs; they only contain individual elements
- **Example of creating a set with elements:**

```python
#create a set
  my_set={1,2,3,4,5}
  print(my_set)
  print(type(my_set))
```

![Creating a set with elements and checking its type](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P03A5CNRCF7YB7HXVEC0K6.jpg)
[00:01:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

    - The `type()` function confirms the object is of the `<class 'set'>` type

### Creating an Empty Set

- The speaker begins to demonstrate how to initialize a set that contains no elements.

[00:02:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- To create a set that contains no elements, use the `set()` constructor
    - **[Note]** Using empty curly braces `{}` would result in an empty dictionary, not an empty set
- **Example of creating and verifying an empty set:**

```python
my_empty_set = set()
print(type(my_empty_set))
```

### Converting Lists to Sets

- You can easily convert an existing list into a set using typecasting with the `set()` function
    - This is a quick way to take a collection of items and ensure they are unique
- **Example of converting a list to a set:**

```python
people = ["Alice", "Bob", "Charlie"]

# Typecasting a list to a set
my_set = set(people)
print(my_set)
```

![Converting a list to a set via typecasting](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P05NY4P3FK7YDVBJVQ9A5Y.jpg)
[00:03:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

[00:03:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Handling Duplicates in Sets

- When elements are added to a set, Python automatically ignores any duplicate values
    - Only one instance of a similar type is kept in the collection
- **[Example of duplicate handling]**

```python

# Creating a set with duplicate elements
my_set = {6, 5, 4, 5, 2, 6}
print(my_set)
```

![Set automatically removing duplicate elements 5 and 6](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P05760TFQTHH6EGJM5Z8SX.jpg)
[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- The resulting output will only contain unique elements: `{1, 2, 3, 4, 5, 6}`
- This reinforces that sets are:
        - Unordered: Elements do not follow a specific sequence
        - Unique: They do not allow duplicate entries

### Basic Set Operations

- The next topic will cover common operations performed on sets.

[00:04:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Adding and Removing Elements

- **Adding Elements**
    - Use the `.add()` method to insert a new item into a set
    - **[Handling Duplicates]** If you attempt to `.add()` an element that is already in the set, Python will simply ignore the command because sets only store unique values

```python

# Adding elements to a set
my_set.add(7)
print(my_set)

# Attempting to add a duplicate
my_set.add(7)
print(my_set)
```

![Adding an element to a set and observing duplicate handling](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P06A8E0V26C3AKJ3A04393.jpg)
[00:04:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

[00:05:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Removing Elements from a Set

- **Using&#32;`.remove()`**
    - The `.remove()` method deletes a specific element from the set
    - **[The Risk]** If you attempt to remove an element that is not present in the set, Python will raise a `KeyError` and stop execution

```python

# Removing an existing element
my_set.remove(3)
print(my_set)

# Attempting to remove a non-existent element
my_set.remove(10)
```

![Attempting to remove an element that is not in the set](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P073HWZ2M0R4JE8HF38JFE.jpg)
[00:05:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

![KeyError raised when element is missing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P073HXDBCEP61M47N6HBWF.jpg)
[00:05:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **Using&#32;`.discard()`**
    - To avoid the `KeyError` when an element might not be in the set, use the `.discard()` method instead
    - Unlike `.remove()`, `.discard()` will not raise an error if the specified element is missing; it simply does nothing

```python

# A safer way to remove elements
my_set.discard(10)
```

![Using discard to avoid KeyError](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P073HX50YGAB74GDCFNDMW.jpg)
[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

[00:06:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Using `.discard()` for Safe Removal

- The `.discard()` method is used to remove a specific element from a set
- **[Key Advantage]** Unlike `.remove()`, `.discard()` does not raise an error if the element is not found in the set; it simply does nothing

```python

# Attempting to remove an element that is not in the set
my_set.discard(11)
print(my_set)
```

![Comparing .remove() and .discard() behavior in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P07YZ58VHM32PTMFGT8M6V.jpg)
[00:06:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- This allows the program to continue executing without a `KeyError` even if the target element was already absent.

### The `.pop()` Method

- The speaker introduces the `.pop()` method as another way to remove elements from a set
- **[Note]** While `.remove()` and `.discard()` target specific values, `.pop()` is used to remove a random element from the set

```python

# Preparing to use the pop method
removed_element = my_set.pop()
print(removed_element)
```

![Introduction of the .pop() method for sets](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P07YZ5GTE6ECN8MFBPJENJ.jpg)
[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

[00:07:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- The `.pop()` method removes and returns an element from the set
- **[Behavior]** Because sets are unordered, the element removed is effectively the one that was first inserted (or behaves like a first-in-first-out removal in this demonstration)

```python

# pop method
removed_element = my_set.pop()
print(removed_element)
print(my_set)
```

### Clearing a Set

- **Using&#32;`.clear()`**
    - The `.clear()` method removes all elements from the set
    - After calling `.clear()`, the set becomes an empty set (`set()`)

```python

# clear all the elements
my_set.clear()
print(my_set)
```

![Using clear to empty the entire set](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P08WRT7KRJA1938FMNX7FN.jpg)
[00:07:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

[00:08:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Set Membership Test

- A membership test checks whether a specific element is present in a set
- **Using the&#32;`in`&#32;operator**
    - The `in` operator returns `True` if the element is found in the set
    - It returns `False` if the element is not present

```python

# Set Membership test
my_set = (1, 2, 3, 4, 5)

print(3 in my_set)  # Returns True
print(10 in my_set) # Returns False
```

![Set membership testing with the 'in' operator in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P09W3SPJVC5YE67DSPX08N.jpg)
[00:08:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example Results]**
    - `3 in my_set` $\rightarrow$ `True` (because 3 is an element of the set)
    - `10 in my_set` $\rightarrow$ `False` (because 10 is not in the set)

[00:09:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Mathematical Operations on Sets

- **Union Operation**
    - A union combines all elements from different sets into one single union set
    - It effectively merges the contents while maintaining the property of unique elements

```python

# Defining two sets for mathematical operations
set1 = {1, 2, 3, 4, 5, 6}
set2 = {4, 5, 6, 7, 8, 9}

# The concept of union is to combine all elements

# union_set = set1.union(set2)
```

![Mathematical operations setup with set1 and set2](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0ASB66RY7WT3ZQPW49J21.jpg)
[00:09:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **Built-in Set Methods**
    - Sets come with several built-in methods to perform various operations
    - Common methods include:
        - `.union()`
        - `.difference()`
        - `.update()`
        - `.intersection()`
        - `.symmetric_difference()`

![List of available built-in methods for sets in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0ASB6QF92ZFRCM9XZ3C17.jpg)
[00:09:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

[00:10:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Set Operations: Union and Intersection

- **Union Operation**
    - The `.union()` method combines all elements from multiple sets into one single union set
    - It effectively merges the contents while maintaining the property of unique elements

```python

# Defining two sets for mathematical operations
set1 = {1, 2, 3, 4, 5, 6}
set2 = {4, 5, 6, 7, 8, 9}

# The concept of union is to combine all elements
union_set = set1.union(set2)
print(union_set)
```

![Union operation implementation in code editor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0BZ72Q2FN3C1GHWKB1EM6.jpg)
[00:10:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example Output]**
    - `union_set` $\rightarrow$ `{1, 2, 3, 4, 5, 6, 7, 8, 9}`
- **Intersection Operation**
    - The `.intersection()` method returns a new set containing only the elements that are present in both sets
    - It identifies the common elements between the sets

```python

# Finding common elements between two sets
intersection_set = set1.intersection(set2)
print(intersection_set)
```

![Intersection operation setup in code editor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0BZ72J8TCYNFQDAD278PG.jpg)
[00:10:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example Output]**
    - `intersection_set` $\rightarrow$ `{4, 5, 6}`

[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### The `intersection_update()` Method

- **In-place Modification**
    - While `.intersection()` returns a new set containing common elements, `.intersection_update()` modifies the original set directly
    - It removes all elements from the original set that are not present in the specified set

```python

# Defining two sets for mathematical operations
set1 = {1, 2, 3, 4, 5, 6}
set2 = {4, 5, 6, 7, 8, 9}

# Using intersection_update to modify set1 in-place
set1.intersection_update(set2)
print(set1)
```

![Implementation of intersection_update in code editor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0CHDCANHTMQ78TVHDJBSQ.jpg)
[00:11:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example Output]**
    - `set1` $\rightarrow$ `{4, 5, 6}` (Note that `set1` has been changed from its original state)

[00:12:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Understanding In-place Set Updates

- **[The Difference in Scope]**
    - Standard methods like `.intersection()` or `.difference()` create and return a new set without changing the original
    - Methods ending in `_update` (e.g., `.intersection_update()`) perform the operation and then modify the original set directly

```python

# Defining two sets for mathematical operations
set1={1,2,3,4,5,6}
set2={4,5,6,7,8,9}

## Union
union_set=set1.union(set2)
print(union_set)

## Intersection
intersection_set=set1.intersection(set2)
print(intersection_set)

set1.intersection_update(set2)
print(set1)
```

![Comparison of union, intersection, and intersection_update outputs](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0DGDYGK3148ZRNX1VHT1D.jpg)
[00:12:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example Execution Results]**
    - `union_set` $\rightarrow$ `{1, 2, 3, 4, 5, 6, 7, 8, 9}`
    - `intersection_set` $\rightarrow$ `{4, 5, 6}`
    - `set1` (after `intersection_update`) $\rightarrow$ `{4, 5, 6}`

> **Key Takeaway:** When you use `intersection_update()`, the common elements found are used to update the original set (`set1`), effectively removing any elements that were not part of the intersection.

[00:13:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### The `difference()` Method

- Returns a new set containing elements that are in the first set but not in the second
- **[Example]**

```python
set1 = {1, 2, 3, 4, 5, 6}
  set2 = {4, 5, 6, 7, 8, 9}

# Returns elements in set1 that are NOT in set2
  print(set1.difference(set2))

# Output: {1, 2, 3}
```

![Implementation of the difference method in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0FWG87NM5116GJGGB3RVR.jpg)
[00:13:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### The `difference_update()` Method

- Performs the difference operation and updates the original set in-place
- Unlike `.difference()`, it does not return a new set; it modifies the set it is called on
- **[Example]**

```python
set1 = {1, 2, 3, 4, 5, 6}
  set2 = {4, 5, 6, 7, 8, 9}

  set1.difference_update(set2)
  print(set1)

# Output: {1, 2, 3}
```

[00:14:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Set Difference Operations

- **`difference()`&#32;method**
    - Returns a new set containing elements that are in the first set but not in the specified others
    - Does not modify the original sets
    - `set1.difference(set2)`
- **`difference_update()`&#32;method**
    - Modifies the original set in-place by removing all elements found in the specified other set
    - `set1.difference_update(set2)`

![Documentation for the difference method in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0GPTYTRQY3RWDDAZ1WE7X.jpg)
[00:14:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example: Finding unique elements in&#32;`set2`]**
    - By calling `set2.difference(set1)`, Python returns the elements that exist in `set2` but are not present in `set1` (removing common elements like 2, 5, and 6)

```python

# Example setup
set1 = {1, 2, 3, 4, 5, 6}
set2 = {4, 5, 6, 7, 8, 9}

# Using difference to find elements in set2 not in set1
result = set2.difference(set1)
print(result) # Output: {7, 8, 9}
```

![Executing set2.difference(set1) in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0GPTZB554JT4BB5622PYE.jpg)
[00:14:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Symmetric Difference

- An operation that finds elements present in either of the sets, but not in both
- Introduced as the next topic for discussion

[00:15:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### The `symmetric_difference()` Method

- Returns a new set containing elements that are in either of the sets, but not in both
- Effectively combines unique elements from both sets and removes the common ones

![Implementation of symmetric_difference between two sets](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0G8M390RNW38G9WHTQ2DM.jpg)
[00:15:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

```python

# Symmetric Difference
set1.symmetric_difference(set2)
print(set1.symmetric_difference(set2))
```

- **[Example Execution Results]**
    - Output $\rightarrow$ `{1, 2, 3, 7, 8, 9}` (assuming `set1={1, 2, 3, 4, 5, 6}` and `set2={4, 5, 6, 7, 8, 9}`)

> **Key Takeaway:** `symmetric_difference()` is the inverse of an intersection in terms of what it keeps; while intersection keeps only the common elements, symmetric difference keeps only the non-common elements.

[00:16:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### The `issubset()` Method

- Checks if every element of one set is present in another set
- Returns `True` if the set is a subset of the other, otherwise `False`
- **[Example]**

```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}

# Checking if set1 is a subset of set2
print(set1.issubset(set2))
```

![List of available set methods including issubset](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0H3XD0QF969A5ZBVTN1SD.jpg)
[00:16:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example Execution Results]**
    - Output $\rightarrow$ `False` (because elements 1 and 2 are not in `set2`)

> **Note:** For a set to be a subset, it must be entirely contained within the parent set.

[00:17:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### The `issuperset()` Method

- Checks whether a set contains all the elements of another set
- Returns `True` if it is a super set, otherwise `False`
- **[Example]**

```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}

# Checking if set1 is a super set of set2
print(set1.issuperset(set2))
```

![Implementation of issubset and issuperset methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0J19J77M2R93TZTNSBBNQ.jpg)
[00:17:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example Execution Results]**
    - `set1.issuperset(set2)` $\rightarrow$ `False` (because `set1` is missing elements 4 and 5 from `set2`)
- **[Demonstrating a True Result]**
    - If `set1` contains all elements of `set2`, the method returns `True`

```python
set1 = {1, 2, 3, 4, 5}
set2 = {3, 4, 5}

print(set1.issuperset(set2))

# Output: True
```

[00:18:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Removing Duplicates from a List

- A quick way to strip duplicate elements from a list is to typecast it into a set
- Because sets cannot contain duplicate values, the conversion automatically filters them out
- **[Example]**

```python

# Original list with duplicates
lst = [1, 2, 2, 3, 4, 4, 5]

# Convert list to set to remove duplicates
print(set(lst))

# Output: {1, 2, 3, 4, 5}
```

![Removing duplicates by converting a list to a set](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0JY912659Y44F73GKMJG2.jpg)
[00:19:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

[00:19:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Counting Unique Words in Text

By combining string manipulation with set operations, you can easily extract the unique elements from a block of text.

- **Process Overview**
    - Use `.split()` to break a string into a list of individual words
    - Convert that list into a `set` to remove all duplicates

![Counting unique words using split and set conversion](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0MCXVB9ZB2PDM93T58PWT.jpg)
[00:19:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

```python

# Counting Unique words in text
text = "In this tutorial we are discussing about sets"
words = text.split()

# Convert list of words to set to get unique words
unique_words = set(words)
print(unique_words)
```

- **[Step-by-Step Breakdown]**
    - `text.split()`: Breaks the string at every whitespace, returning a list of words
    - `set(words)`: Takes the list and creates a set, which by definition only stores unique items

[00:20:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Counting Unique Words in Text

- To find unique words in a sentence, split the text into a list and then convert that list into a set
- Use `len()` to determine the total count of these unique words
- **[Example]**

```python

## Counting Unique words in text
text="In this tutorial we are discussing about sets"
words=text.split()

## convert list of words to set to get unique words
unique_words=set(words)
print(unique_words)
print(len(unique_words))
```

![Counting unique words using split and set methods](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0N8JFS514EAGZGJMH60QN.jpg)
[00:20:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example Execution Results]**
    - `unique_words` $\rightarrow$ `{'tutorial', 'we', 'discussing', 'this', 'In', 'about', 'sets', 'are'}`
    - `len(unique_words)` $\rightarrow$ `8`

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

## Dictionaries

![Video outline for Python Dictionaries](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P0QFADSGM7RWMCRPE711FH.jpg)
[00:00:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **Video Outline**
        - Introduction to Dictionaries
        - Creating Dictionaries
        - Accessing Dictionary Elements
        - Modifying Dictionary Elements
        - Dictionary Methods
        - Iterating Over Dictionaries
        - Nested Dictionaries
        - Dictionary Comprehensions
        - Practical Examples and Common Errors

### Introduction to Dictionaries

- Dictionaries are unordered collections of items
    - They store data in key-value pairs
    - **[Key Constraints]**
        - Keys must be unique
        - Keys must be immutable (e.g., strings, numbers, or tuples)
        - Values can be of any type

[00:01:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

---

[← Previous](./Python-Prerequisites-Part-02.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-04.md)
