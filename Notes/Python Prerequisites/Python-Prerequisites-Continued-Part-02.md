# Python Prerequisites Continued: Part 2 of 5

[← Previous](./Python-Prerequisites-Continued-Part-01.md) · [Index](./Python-Prerequisites-Continued.md) · [Next →](./Python-Prerequisites-Continued-Part-03.md)

### Series Structure and Dictionary Creation

- A Series consists of data values and an associated index
    - When created from a list, Pandas assigns default integer indexes (starting from 0)
    - You can visualize a Series as a single column in a table

![Output of a Pandas Series showing values and default index](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8VE5NAW6JE3EWSD859546.jpg)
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

![Output of a Series created from a dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8WCXXGW4K1E0M90PFVRHK.jpg)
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

![Creating a Pandas Series with custom indexes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8XDC85650BMHR87Q4ZNGC.jpg)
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

![Creating a Series with data and index arguments](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8YABWDCKXZ9NMYZKVV3EQ.jpg)
[00:07:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Definition]** A Series is a one-dimensional, array-like object that can hold any data type, behaving similarly to a single column in a table
- **[Definition]** A DataFrame is a two-dimensional, mutable, and potentially heterogeneous tabular data structure that uses labeled axes (rows and columns) for access

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Pandas DataFrames

- **[Definition]** A DataFrame is a two-dimensional data structure that can contain multiple rows and columns
    - This distinguishes it from a Series, which is strictly one-dimensional (a single column)
- **[Analogy]** A DataFrame behaves like a table in a database or an Excel spreadsheet, containing various columns and rows of data

![Example of tabular data in a CSV file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8Z75FCV4G51XJS8C1WS9K.jpg)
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

![Code snippet for creating a DataFrame from a dictionary of lists](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R8Z75GFS3QM5NRJAS7SD3A.jpg)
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

![Code implementation of a DataFrame from a dictionary with Name and Age columns](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R905H24TB9DSN71K9SNN8H.jpg)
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

![Code structure for a multi-column DataFrame dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R90Z0BF0WFTR65KQ555EJY.jpg)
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

![Visual representation of the constructed DataFrame data](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R90Z0DDFZM9BAFWQF61MQQ.jpg)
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

![Output of printing a DataFrame and its type](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R91Y6TGWVTMRF09ZYXVYT6.jpg)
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

![Converting a DataFrame to a NumPy array](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R91Y6VFA2Q41ES043MA043.jpg)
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

![Constructing a single row dictionary for a DataFrame](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R93TJ01MM0YPRK77D1NV11.jpg)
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

![List containing multiple row dictionaries](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R93TJ0KS9YC84XR04K6ZDT.jpg)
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

![Output of the modified DataFrame showing updated Name and Age values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R94RS36MS967WE5QNYHFT6.jpg)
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

![Using pd.read_csv to load a file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R95NGVHHJFSNBWDFRRD37H.jpg)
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

![Using df.head() to view the top of the DataFrame](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R96KD7W668YPYK0QPZ5DAX.jpg)
[00:16:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

![Using df.tail() to view the bottom of the DataFrame](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R96KD7DXN35NE6N2J2SK2F.jpg)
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

![Accessing the 'Name' column from a DataFrame](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R97FKPD08KF1V1PPY1EGHE.jpg)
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

![Result of selecting a single column as a Series](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R97FKPG55Y5BD9QT90QPV2.jpg)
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

![Using df.loc0, 'Name' to access a specific cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R98DA9SHZHJV92F141QFWR.jpg)
[00:18:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Comparison Table]**

| Feature | `.loc` | `.iloc` |
| --- | --- | --- |
| **Primary Reference** | Labels/Names (e.g., 'Name', 'Age') | Integer Positions (e.g., 0, 1, 2) |
| **Use Case** | When you know the specific name of the column or row index label | When you want to select data based on its physical location in the table |

![Result of using df.iloc0, 0 to get the first element](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R98DAAXR95JWJT00Y7FWN7.jpg)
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

![Accessing element at row 0, column 1 with .iloc](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R99CHN63HGZ256C7BWWQ25.jpg)
[00:19:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Handling Missing Indices]**
    - Attempting to access an index that does not exist in the DataFrame will result in a `KeyError`.

```python

# This results in a KeyError if index 0 is not found
df.iloc[0]
```

![KeyError when accessing a non-existent index](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R99CHN58M3RCV5Q0C1E8BX.jpg)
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

![Retrieving value at row 0, column 2 using .iloc](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R99CHNPD6ZXR5MKGR3E44R.jpg)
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

![Retrieving the first row using .iloc0](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9A9C3K9X2R5TYD4FQK77J.jpg)
[00:21:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[High-Performance Scalar Access with&#32;`.at`]**
    - **[Purpose]** The `.at` accessor is used when you want to access a single, specific value at a particular row/column intersection.
    - **[Usage]** It is optimized for speed when you only need one scalar value rather than a whole slice or row.
    - **[Example]** Accessing the 'Age' value for the row at index 1:

```python

# Accessing a specific cell using label-based scalar access
df.at[1, 'Age']
```

![Using .at to access a specific cell value](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9A9C381DQGVVMWDNVGNWY.jpg)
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

![Using .at to access 'Jack' by label](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9B6BCVAHYW22PW4SAP96A.jpg)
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

![KeyError resulting from incorrect .iat indexing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9B6BCZNX395105XVFA09F.jpg)
[00:22:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

[00:22:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Integer-based Scalar Access with `.iat`

- **[Usage]** The `.iat` accessor allows for retrieving a single scalar value using integer-based indexing for both the row and the column.
- **[Example]** Accessing the value at the second row and second column (index 2, 2):

```python

# Accessing a specific cell using integer-based scalar access
df.iat[2, 2]
```

![DataFrame showing integer-based access context](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9C2W5PTDTJY8ERM6NX77Z.jpg)
[00:22:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

- **[Result]** In the provided example, accessing index `[2, 2]` returns `'Florida'`.

---

### Data Manipulation with DataFrames

- **[Concept]** Data manipulation involves changing, adding, or transforming data within a DataFrame to prepare it for analysis.
- **[Next Steps]** A common task is adding a new column to an existing dataset.

```python

## Data Manipulation with DataFrame
```

![Heading for Data Manipulation with DataFrame](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9C2W5FFH6WP1B3XF0A8GY.jpg)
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

![Adding a 'Salary' column to the DataFrame](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9D16XAXBVMDDHQE9CTB2G.jpg)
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

![KeyError when dropping a column without specifying axis](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9DW12CMGF2Z0W4MAR6S4D.jpg)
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

![Permanent column removal using inplace=True](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9ERKYRMTGYJHJWYD0KA7K.jpg)
[00:25:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065743#overview)

### Performing Arithmetic on Columns

- You can perform arithmetic operations on an entire column at once
    - This applies the operation to every element in that column (vectorized operation)

```python

# Increasing every value in the 'Age' column by 1
df['Age'] = df['Age'] + 1
```

![Incrementing all values in the Age column](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9ERKZTGMPPJ79AQC06TDW.jpg)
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

![Updating the Age column in a DataFrame](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9FRQ5D75N9HCGVRQ4MJX0.jpg)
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

![Permanently dropping a row using index and inplace=True](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9FRQ5RETWGV0CTW2RG1Y6.jpg)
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

![Using df.head(5) to view the first five rows](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9GQXSJPVANS2VZHKBMCG1.jpg)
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

![Statistical summary generated by df.describe()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9GQXVDQPTX2ZEH4ZFPFW6.jpg)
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

![Output of df.describe() showing statistical metrics](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9HKK0TS8K9P97JE608G3Z.jpg)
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

![Loading a CSV file into a DataFrame](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9JN5NWC4MS8H9HX5MT55E.jpg)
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

![Statistical summary output from df.describe()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9KP41GKFJ1VXAW4DH7GVQ.jpg)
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

![Output of df.dtypes showing column data types](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9MFBY0Z59YHYT5J5RER3P.jpg)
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

![Boolean mask from df.isnull() showing missing values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9NGYVW7CEYC4V9NXV0WXZ.jpg)
[00:03:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Identifying Missing Values with `.any()`

While `df.isnull()` provides a boolean mask for the entire DataFrame, you can use the `.any()` method to aggregate these results and find if any missing values exist in specific dimensions.

#### Checking Columns (Default Behavior)

By default, `.any()` operates on `axis=0`, checking each column to see if it contains any `True` (missing) values.

```python
df.isnull().any()
```

![Output of df.isnull().any() showing column-wise missing values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9PD6XPVVWMEGNBR20B4SF.jpg)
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

![Summing missing values per column](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9QB0PQ1NBYZ5SJMVT5A1B.jpg)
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

![Filling missing values with zero](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9QB0PGZ1HV5A9JWMAZCYD.jpg)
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

![Starting to implement filling missing values with the mean](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9R6Q1H4K25YBKHFP20H62.jpg)
[00:07:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Implementing Mean Imputation

To apply the strategy of filling missing values with the mean, you can use the `.fillna()` method combined with the `.mean()` method of a specific column.

```python
df['Sales_fillNA'] = df['Sales'].fillna(df['Sales'].mean())
```

![Implementation of mean imputation in a DataFrame](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9S46E943VKRQ9Y3MEK9FH.jpg)
[00:07:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[How it works]**
    - `df['Sales'].mean()` calculates the average value of the `Sales` column.
    - `.fillna(...)` takes that calculated mean and applies it specifically to every `NaN` entry found in the `Sales` column.
    - The result is assigned to a new column named `Sales_fillNA` to preserve the original data.
- **[Understanding NaN]**
    - `NaN` stands for "Not a Number," which is how Pandas represents missing or null values in a dataset.

![DataFrame showing replaced NaN values with the mean](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9S46FWPW7ATK34GT8N202.jpg)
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

![Using df.rename to change column names with a dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9TZ83AC6SYYAGSRSPANBT.jpg)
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

![Correctly renaming 'Sale Date' to 'Sales Date' using a dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9VT8NVVJTSV5DZBCHH3MG.jpg)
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

![Combining fillna and astype in a single line](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9WRGZ98XCPBRP6PP8ERJ5.jpg)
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

![Applying a lambda function using .apply() to double values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9XQH6YZ05P0MBBRXXKT1Q.jpg)
[00:12:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[Workflow]**
    1. Define the operation (e.g., `x * 2`)
    2. Use `.apply()` on the target column
    3. Assign the result to a new column name to preserve the original data

![DataFrame output showing the new 'New Value' column](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9XQH7K2Q9HQW47GHAT2ZY.jpg)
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

![Grouping by Product and calculating mean of Value](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8R9ZGWVKQGVE8G0NZ9BADJ1.jpg)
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

![Grouping by multiple columns: Product and Region](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA0F9XCYG914WSJKH655BV.jpg)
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

![Summing values grouped by Product and Region](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA1D9DQZAFKT07WVCSPA8V.jpg)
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

![Calculating mean values grouped by Product and Region](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA1D9DX471EZ70W426GP2W.jpg)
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

![DataFrame output showing multiple aggregated statistics by Region](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA29FDKH3PVWS61XNDZ4S8.jpg)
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

![Creating sample DataFrames df1 and df2 for merging](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA3DRPC4ZFKK0GSDGB6J1D.jpg)
[00:19:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:19:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Merging DataFrames on a Specific Key

- **[Concept]** You can combine two different DataFrames into one by matching values in a specific column, known as a key.
- **[Method]** Use the `pd.merge()` function, specifying the two DataFrames you want to join and the column name to merge on.

```python

# Merge df1 and df2 on the 'Key' column
merged_df = pd.merge(df1, df2, on='Key')
```

![Starting to merge DataFrames on the 'Key' column](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA45GNZ2D0MX6D2Y1MGQ54.jpg)
[00:19:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

- **[Parameters of&#32;`pd.merge()`]**
    - `left`: The first (left) DataFrame.
    - `right`: The second (right) DataFrame.
    - `how`: The type of merge to perform (e.g., inner, outer, left, right).
    - `on`: The column name(s) to join on.
    - `left_on` / `right_on`: Used if the key columns have different names in each DataFrame.
    - `suffixes`: A tuple of strings to append to overlapping column names.

![Parameters available for the pd.merge function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA45GP5RGMS46CY6K13N8B.jpg)
[00:19:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

[00:20:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065755#overview)

### Performing Specific Joins with `pd.merge()`

- **[Concept]** Beyond basic merging, you can control exactly how the DataFrames are joined by specifying the key column and the join type.
- **[Method]** Use the `on` parameter to define the column to match on, and the `how` parameter to specify the join logic (such as an inner join).

```python

# Merge df1 and df2 on the 'Key' column using an inner join
pd.merge(df1, df2, on='Key', how='inner')
```

![Executing an inner merge on the 'Key' column](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA51CX17YJP75K3WE9V5W3.jpg)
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

![Inner join output showing only matching keys A and B](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA60BQ5EP7G4GXBYSG9MN4.jpg)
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

![Outer join output showing all keys with NaN for missing values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA60BQ213BHRA7692RZ230.jpg)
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

![Executing a left outer join on the 'Key' column](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA6XVQXZFPWN81G06RNJ85.jpg)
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

![Reading JSON data from a string using StringIO](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA9D8CSBGABEVNH3Z9VG9F.jpg)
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

![DataFrame output from reading JSON string](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RA9D8CP1C9R8ZSTCQ0Z1AH.jpg)
[00:00:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Converting DataFrames to JSON

- **[Using&#32;`to_json()`]** You can convert an existing DataFrame back into a JSON string using the `to_json()` method.
    - This is useful when you need to export your processed data for use in other applications or web services.

```python

# Convert the DataFrame back into a JSON format
df.to_json()
```

![Converting a DataFrame back to JSON format](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAAD6EM7KX6SHJZRC4283D.jpg)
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

![Default index-based JSON output from to_json()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RABJ87WRG1KH2S4YWSTKN8.jpg)
[00:02:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

```python

# Default behavior results in an index-oriented JSON string
df.to_json()
```

- **[The&#32;`orient`&#32;Parameter Options]** The `orient` parameter allows you to change how the JSON is structured.
    - By inspecting the method's parameters, various options are available to customize the output format.

![Available parameters for the to_json method](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RABJ87WBN5Z1HDME6CRW0B.jpg)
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

![Code for reading a CSV from a URL without a header](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RADCZ4KWE3J43ETG2VYT3S.jpg)
[00:04:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

```python

# Reading a CSV file from a URL with no header
df = pd.read_csv("https://archive.ics.uci.edu/ml/machine-learning-databases/wine/wine.data", header=None)

# Inspecting the first few rows
df.head()
```

![DataFrame output showing default integer column and row indexes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RADCZ4JG2E72ESB5WFXG9W.jpg)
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

![Code for converting a DataFrame to a CSV file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAE5SBMXXR2X9E6PS5X2VB.jpg)
[00:05:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Reading Data from HTML

- **[Extracting Tables from Web Pages]** Pandas can read data directly from HTML files or URLs, which is particularly useful for scraping tables from websites.

![An HTML table from the FDIC website](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAE5SBS3752RVWASNNX0QA.jpg)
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

![ImportError for missing lxml dependency](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAF2D8YQ9WDYK4DK51J4HS.jpg)
[00:06:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

![Attempting to read HTML with pd.read_html](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAF2D9MDBAV5W9VTR01J0R.jpg)
[00:06:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

![Installing the lxml library via pip](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAF2D999Q0HTM3DYYS2J75.jpg)
[00:07:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Additional Web Scraping Dependencies

- **[Resolving Parsing Errors]** Even after installing `lxml`, `pd.read_html()` may still fail if other HTML parsing libraries are missing.
    - **[Error Example]** `ModuleNotFoundError: No module named 'html5lib'`
    - **[Resolution]** Install `html5lib` via the terminal:

```bash
pip install html5lib
```

![Terminal showing installation of html5lib](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAFXETMWGFT6TAT2R55G4N.jpg)
[00:07:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Further Dependencies]** Some websites may require `beautifulsoup4` for successful parsing.
    - **[Resolution]** Install `beautifulsoup4` via the terminal:

```bash
pip install beautifulsoup4
```

![Terminal showing installation of beautifulsoup4](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAFXEVD52JE4N0FZ6G7DBW.jpg)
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

![DataFrame output from first table in FDIC list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAGVX3EW9DA6V8E3AGHPV5.jpg)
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

![Using the match parameter in pd.read_html to target a specific table](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAHNS6RGSX4DE2FTM0HHG6.jpg)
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

![Using header=0 in pd.read_html to set column names](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAJNJBPS2RRG0R80MBC5W4.jpg)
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

![Manually creating a dataset in Excel](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAKG92G4PEGTAHDKCD015C.jpg)
[00:11:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Saving the File]** Once the data is entered, the file must be saved with a recognizable extension (e.g., `.xlsx`) within a specific project directory to ensure it can be easily loaded into a Python environment.
    - **[Example Filename]** `data.xlsx`

![Excel spreadsheet with Name and Age columns](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAKG92KXEA0ZPSTZ1S21W7.jpg)
[00:11:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:12:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Reading Excel Files

- **[Loading Data]** Pandas can read Excel spreadsheets using the `pd.read_excel()` function.
    - **[Parameters]** The function accepts the filename (e.g., `data.xlsx`) as the first argument.
    - **[Sheet Selection]** A second parameter, `sheet_name`, can be used to specify which sheet to read. If not provided, it defaults to the first sheet.

```python
pd.read_excel('data.xlsx', sheet_name='Sheet1')
```

![Parameters for pd.read_excel function](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAMGVAD62S399CFV90HFPF.jpg)
[00:12:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Handling Dependencies]** Attempting to read an Excel file may result in a `ModuleNotFoundError` if the necessary engine is not installed.
    - **[Common Error]** A frequent error is the absence of the `openpyxl` library.
    - **[Resolution]** Install the missing dependency via the terminal using `pip install openpyxl`.

```text
ModuleNotFoundError: No module named 'openpyxl'
```

![ModuleNotFoundError for missing openpyxl dependency](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAMGVA2CVPJ5N0WS2R2H7T.jpg)
[00:12:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Successful Execution]** Once the dependency is installed, the file can be loaded into a DataFrame, displaying the expected columns and rows.

```python

# After installing openpyxl
pd.read_excel('data.xlsx')
```

![DataFrame output after reading Excel file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAMGVAA1PZA268RJPHGEP8.jpg)
[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

[00:13:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

---

[← Previous](./Python-Prerequisites-Continued-Part-01.md) · [Index](./Python-Prerequisites-Continued.md) · [Next →](./Python-Prerequisites-Continued-Part-03.md)
