# Python Prerequisites: Part 7 of 9

[← Previous](./Python-Prerequisites-Part-06.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-08.md)

## File Handling

- Python allows for the manipulation of both text and binary files
- Key operations include creating files, writing content, and reading existing content

### Reading an Entire File

- To read a whole file, the `with open()` method is used
- **[Parameters]** The `open()` function requires at least two arguments:
    - The file name (e.g., `'example.txt'`)
    - The mode, which defines the type of access

```python

### Read a Whole File
with open('example.txt', 'r') as file:

# logic to read the file goes here
```

![Syntax for opening a file in read mode](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P66346SWXEN60RBW7GAX01.jpg)
[00:00:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[File Modes]** The second parameter in `open()` specifies the access mode:
    - `'r'`: Read mode (the default; used for reading existing files)
    - `'w'`: Write mode (used for creating new files or overwriting existing ones)
    - `'a'`: Append mode (used to add content to the end of an existing file)
    - `'w+'`: Read and Write mode (allows both reading and writing to a file)

[00:01:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Reading Entire File Content

- **[Method]** Instead of iterating through a file line by line using a loop, the `.read()` method can be used to capture the entire content of the file into a single variable.
- **[Implementation]**

```python

### Read a Whole File
with open('example.txt', 'r') as file:
    content = file.read()
    print(content)
```

![Using .read() to capture entire file content](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6828RPT4PHEB6XH6PT9P2.jpg)
[00:01:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Potential Error]** If the target file (e.g., `example.txt`) does not exist in the directory, Python will raise a `FileNotFoundError`.

```text
FileNotFoundError: [Errno 2] No such file or directory: 'example.txt'
```

![FileNotFoundError traceback when file is missing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6828SNNM3KBTC8HJWWHTX.jpg)
[00:01:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:02:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Reading an Entire File

- **[The Concept]** To read all the text within a file at once, you open the file in read mode (`'r'`) and use the `.read()` method on the file object.
- **[Why use&#32;`with`]** Using the `with` statement ensures that the file is automatically and properly closed after the block of code is executed, even if an error occurs.

```python

# Reading the entire content of a file
with open('example.txt', 'r') as file:
    content = file.read()
    print(content)
```

![Reading entire file content with file.read()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P67X1N5NKK9F6X3G717WKJ.jpg)
[00:02:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- In the example above, opening `'example.txt'` with the `'r'` mode allows for reading, but prevents any writing operations from being performed on that file.

### Reading a File Line by Line

- There are scenarios where reading the entire file at once is inefficient or not desired, such as when working with very large files.
- Instead of loading everything into memory, you can iterate through the file object to process it line by line.

```python

# Concept for reading line by line
with open('example.txt', 'r') as file:
    for line in file:
        print(line)
```

[00:03:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Iterating Through a File Line by Line

- A file object can be used directly as an iterable in a `for` loop to process content one line at a time
- **[The Newline Issue]** When iterating line by line, Python includes the newline character (`\n`) at the end of each string
    - This causes extra blank lines to appear in the output because `print()` adds its own newline by default

```python

# Reading a file line by line
with open('example.txt', 'r') as file:
    for line in file:
        print(line)
```

![Iterating through a file object with a for loop](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P685H2JTFWH4CSFCK50P0C.jpg)
[00:03:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Fixing Output Formatting]** To remove the trailing newline character from each line, use the `.strip()` method

```python

# Reading a file and stripping newline characters
with open('example.txt', 'r') as file:
    for line in file:
        print(line.strip())
```

![Using line.strip() to clean up file output](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P685H32KV6ATXE4HRB3BQ0.jpg)
[00:04:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:04:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Cleaning File Content with `.strip()`

- When iterating through a file line by line, the newline character (`\n`) is often preserved at the end of each string
- **[The Solution]** The `.strip()` method can be used to remove these unwanted newline characters

```python
with open('example.txt', 'r') as file:
    for line in file:
        print(line.strip())  # .strip() removes the newline character
```

![Using .strip() to remove newline characters during file iteration](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P69E89SJ4NGB4JQPDB45MC.jpg)
[00:04:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Writing to a File

- To create a new file or overwrite an existing one, use the `'w'` mode in the `open()` function
- **[Process]** Once the file is opened in write mode, the `.write()` method is used to insert content

```python

# Writing a file (Overwriting)
with open('example.txt', 'w') as file:
    file.write("new content")
```

![Syntax for opening a file in write mode to overwrite content](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P69E89M6YGVXYK0Z4Y61MV.jpg)
[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:05:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Writing to a File (Overwriting)

- **[The Concept]** To add text to a file, the `file.write()` method is used within an `open()` block.
- **[The 'w' Mode]** Using the `'w'` mode (which is the same as the `'write'` mode) allows you to write content to a file.
- **[Critical Warning]** Opening a file in `'w'` mode will overwrite the entire file. If the file already contains data, that data is deleted and replaced by the new content.

```python

# Writing a file (Overwriting)
with open('example.txt', 'w') as file:
    file.write('Hello World!\n')
    file.write('this is a new line\n')
```

![Code demonstrating file.write() in write mode](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6ANSQY81A47G8KZRB5DK6.jpg)
[00:05:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Example Behavior]** If a file previously contained multiple lines of text and is then opened with `open('example.txt', 'w')`, the original content is lost, and only the newly written strings remain.

```text
Hello World!
this is a new line
```

![File content after being overwritten in write mode](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6ANSQ4785WQS321YJ5X4H.jpg)
[00:06:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:06:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Appending to a File Without Overwriting

- **[The Problem with Write Mode]** Using the `'w'` mode in `open()` will completely overwrite any existing content in the file once the new data is written.
- **[The Solution: Append Mode]** To add new content to the end of a file without losing the existing data, use the `'a'` (append) mode.

```python

### Write a file(without Overwriting)
with open('example.txt', 'a') as file:
    file.write("Append operation taking place!")
```

![Code demonstrating append mode to prevent overwriting](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6C8SXP5M1WHCSGXXFTDF4.jpg)
[00:06:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Result of Append Mode]** When using `'a'`, the new string is simply added to the end of the current file content rather than replacing it.

```text
Hello World!
this is a new line.
Append operation taking place!
```

![File content showing appended text at the end](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6C8SYEGWERAG6XM9NYDPA.jpg)
[00:07:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:07:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Managing Newlines and Appending Content

- **[Using Newlines]** To ensure text appears on a new line within a file, include the newline character `\n` at the end of the string being written
    - Without `\n`, subsequent `.write()` calls will append text directly to the end of the previous line

```python

# Writing a file (Overwriting)
with open('example.txt', 'w') as file:
    file.write('Hello World!\n')
    file.write('this is a new line.')
```

![Writing multiple lines with newline characters](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6C5SB50TMA9AQ2DYYR248.jpg)
[00:07:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Appending vs. Overwriting]** While `'w'` mode overwrites the entire file, the `'a'` (append) mode allows you to add new content to the end of the existing file without deleting what is already there

```python

# Write a file (without Overwriting)
with open('example.txt', 'a') as file:
    file.write('Append operation taking place!\n')
```

![Using append mode to add content without overwriting](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6C5SFYY8Y2NPH4KPGB2V5.jpg)
[00:07:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Writing Multiple Lines]** For scenarios where you have a collection of strings, you can iterate through a list to write multiple lines to a file

```python
lines = [
    'this is my first line\n',
    'this is the second line\n'
]

with open('example.txt', 'w') as file:
    for line in lines:
        file.write(line)
```

[00:08:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Writing Multiple Lines Using `.writelines()`

- **[The Concept]** When you have a collection of strings (like a list) that you want to add to a file, you can use the `.writelines()` method instead of calling `.write()` multiple times.
- **[Implementation]** To add these lines without losing existing data, the file must be opened in append mode (`'a'`).

```python

### Writing a list of lines to a file
lines = ['First line \n', 'Second line \n', 'Third line \n']
with open('example.txt', 'a') as file:
    file.writelines(lines)
```

![Using .writelines() to append a list of strings to a file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6DH8XJBYVCD783QWDN4EQ.jpg)
[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Formatting Tip]** When using `.writelines()`, ensure each string in your list ends with a newline character (`\n`) if you want them to appear on separate lines in the text file.
- **[Result]** After execution, the new lines are appended to the end of the existing content in `example.txt`:

```text
Hello World!
this is a new line
Append operation taking place!
First line
Second line
Third line
```

![Content of example.txt after appending multiple lines](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6DH8XS464Y0ZFA05KBPMK.jpg)
[00:09:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:09:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

## Binary Files

- Unlike text files, binary files are used to store data in a non-text format
- **[File Extensions]** They often use the `.bin` extension (e.g., `example.bin`)
- **[Data Type]** When working with binary files, the operations focus on updating and manipulating **bytes** rather than characters or strings

![Binary files section in code editor](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6EYDZC6H22J3GGHZH58ZM.jpg)
[00:09:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:10:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Working with Binary Files

- **[Binary File Modes]** When working with binary data (like images or encoded bytes) instead of plain text, you must use specific modes:
    - `'wb'`: Write binary mode
    - `'rb'`: Read binary mode
- **[Writing Bytes]** To write binary data, you define a bytes object (e.g., using `b'...'` syntax) and use the `'wb'` mode

```python

# Writing to a binary file
data = b'\x00\x01\x02\x03\x04'
with open('example.bin', 'wb') as file:
    file.write(data)
```

![Writing a bytes object to a binary file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6F4EQXADYTT1S1ZR3G5AH.jpg)
[00:10:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Reading Bytes]** To retrieve the data, open the file in `'rb'` mode and use `.read()`

```python

# Reading a binary file
with open('example.bin', 'rb') as file:
    content = file.read()
    print(content)
```

![Reading content from a binary file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6F4EQYZC2RJMHRACYV5CY.jpg)
[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Result]** The output of reading a binary file will display the data in its byte representation (e.g., `b'\x00\x01\x02\x03\x04'`)

[00:11:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Copying Content Between Files

- **[The Process]** To copy data from one file to another, you can read the entire content from a source file and then write that content into a destination file.
- **[Automatic Creation]** If the destination file does not already exist, opening it in write mode (`'w'`) will automatically create it.

```python

### Read the content from a source text file and write to a destination text file
with open('example.txt', 'r') as source_file:
    content = source_file.read()

with open('destination.txt', 'w') as destination_file:
    destination_file.write(content)
```

![Code for reading from a source file and writing to a destination file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6FV2DEHH3AWC1DEQ007V0.jpg)
[00:11:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Result]** After running this operation, the `destination.txt` file will contain the exact same content as `example.txt`:

```text
Hello World!
this is a new line.
Append operation taking place!
First line
Second line
Third line
```

![Content of the newly created destination.txt file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6FV2EJ56YFWKNXMJC52TF.jpg)
[00:12:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:12:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Assignment: Analyzing Text File Metadata

- **[The Task]** Read a text file and calculate three specific metrics:
    - Total number of lines
    - Total number of words
    - Total number of characters
- **[Implementation Strategy]** Use `.readlines()` to pull the file content into a list of strings, then iterate or use generator expressions to aggregate the counts.

![Function to count lines, words, and characters in a file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6KP9NPYE2VGMQ8S3R7A9A.jpg)
[00:12:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

```python

# Counting lines, words, and characters in a text file
def count_text_file(file_path):
    with open(file_path, 'r') as file:
        lines = file.readlines()
        line_count = len(lines)
        word_count = sum(len(line.split()) for line in lines)
        char_count = sum(len(line) for line in lines)
        return line_count, word_count, char_count

file_path = 'example.txt'
lines, words, characters = count_text_file(file_path)
print(f'Lines: {lines}, Words: {words}, Characters: {characters}')
```

- **[Logic Breakdown]**
        - `line_count`: Determined by the length of the list returned by `readlines()`.
        - `word_count`: Calculated by splitting each line into words (using `.split()`) and summing the lengths of those resulting lists.
        - `char_count`: Calculated by summing the length of every individual line string.

[00:13:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### The `w+` File Mode

- **[Purpose]** Used to open a file for both reading and writing
- **[Behavior]**
    - If the file does not exist, it will be created
    - If the file already exists, its content is truncated (the file is overwritten)

![Explanation of the w+ mode in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6JK1FW262KXWGZD4MZC67.jpg)
[00:13:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

```python

# Writing and then reading a file
with open('example.txt', 'w+') as file:
    file.write("Hello world\n")
    file.write("This is a test\n")
```

![Code demonstrating writing to a file in w+ mode](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6JK1GZGWWN3EE2TGA2MW8.jpg)
[00:14:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:14:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Managing the File Cursor with `seek()`

- **[The Cursor Problem]** When opening a file in a mode like `'w+'` (which allows both reading and writing), the file cursor moves forward as you write data.
    - After writing lines of text, the cursor remains at the end of the last line written.
    - Attempting to read immediately after writing will result in an empty output because there is no content left after the cursor's current position.

![Moving the file cursor to the beginning using seek(0)](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6KEBD5XR7AZX0G9EQ2SPM.jpg)
[00:14:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[The&#32;`seek()`&#32;Method]** To read the content from the start, the file cursor must be manually moved back to the beginning of the file.
    - `file.seek(0)` moves the cursor to the very first character (index 0) of the file.

```python

# Writing and then reading a file
with open('example.txt', 'w+') as file:
    file.write("Hello world\n")
    file.write("This is a new line \n")

# Move the file cursor to the beginning
    file.seek(0)

# Now we can read the content from the start
    content = file.read()
    print(content)
```

[00:15:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Common Pitfalls with `w+` Mode

- **[The Missing Read]** Simply printing a variable that was assigned before a write operation will not show the updated file content.
    - To see the current content of a file after writing to it in `w+` mode, you must explicitly read the file using `.read()` after moving the cursor back to the start with `.seek(0)`.

```python

# Writing and then reading a file
with open('example.txt', 'w+') as file:
    file.write("Hello world\n")
    file.write("This is a new line \n")

# Move the file cursor to the beginning
    file.seek(0)

# Read the content of the file
    content = file.read()
    print(content)
```

![Code demonstrating writing and then reading a file using w+ mode](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6PK5DPRM9SV5NC4D6FH2T.jpg)
[00:16:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Observation]** If the `.read()` step is omitted or commented out, the `print(content)` statement will either fail or display outdated information because the file object hasn't been instructed to pull the new data into the variable.

[00:16:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Resetting the File Cursor for Multiple Reads

- **[The Cursor Problem]** When a file is written to, the cursor automatically moves to the end of the file.
    - If you attempt to call `.read()` immediately after writing without moving the cursor, you will receive an empty result because there is no data left after the current position.
- **[The Solution]** Use `file.seek(0)` to move the cursor back to the very beginning of the file.

```python

# Move the file cursor to the beginning
with open('example.txt', 'w+') as file:
    file.write("Hello world\n")
    file.write("This is a new line\n")

# Without this, content = file.read() would return nothing
    file.seek(0)

# Read the content of the file
    content = file.read()
    print(content)
```

![Resetting file cursor with seek(0) before reading](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6QE37W86T1J0D2F14RW16.jpg)
[00:16:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Result]** By resetting the cursor, the entire content written to the file is successfully retrieved:

```text
Hello world
This is a new line
```

[00:00:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Creating Directories with the `os` Module

- **[The&#32;`os.mkdir()`&#32;Method]** This function is used to create a new directory at a specified path.
- **[Implementation]** By passing a string representing the desired folder name to `os.mkdir()`, a new directory is instantiated in the current working environment.

```python

# create a new directory
new_directory="package"
os.mkdir(new_directory)
print(f"Directory '{new_directory}' create")
```

### Listing Files and Directories

- **[Goal]** To retrieve a list of all files and folders contained within a specific directory.
- **[The&#32;`os.listdir()`&#32;Method]** This method can be used to list the contents of a directory.

```python

# Listing files and directories
items=os.listdir()
```

![Using os.listdir() to list directory contents](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6PZ018NCQJJBTM08S1CVD.jpg)
[00:01:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

[00:01:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Listing Files and Directories

- **[Usage]** The `os.listdir()` method is used to retrieve a list containing the names of the entries in the directory given by the path.
    - Passing `'.'` as the argument tells Python to look in the current working directory.
    - This is highly useful in projects where you need to perform batch operations on all files or folders within a specific location.

```python

## Listing Files And Directories
items = os.listdir('.')
print(items)
```

![Listing files and directories using os.listdir('.')](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6RSA44Q7PW2F5KJWHYF0D.jpg)
[00:02:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

- **[Output Example]** The resulting list contains all files and subdirectories, such as:
    - `.ipynb` files
    - `.txt` files
    - `.bin` files
    - Folders/packages

### Joining Paths

- **[Importance]** Joining paths is a critical concept for managing file system navigation within a project.
    - It ensures that file paths are constructed correctly across different operating systems.

[00:02:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Using `os.path.join()` for Cross-Platform Compatibility

- **[The Problem with Hard-coding]** Paths vary depending on the operating system:
    - Windows uses different separators than Linux or Mac
    - Hard-coding a path makes code less portable
- **[The Solution]** The `os.path` module provides tools to handle these differences automatically
- **[Constructing Paths]** `os.path.join()` allows you to combine directory names and filenames into a valid path string

![Using os.path.join to construct a file path](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6T6C0E1DA1280DR8GR0YW.jpg)
[00:03:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

```python

# Joining Paths
dir_name = "folder"
file_name = "file.txt"

full_path = os.path.join(dir_name, file_name)
print(full_path)
```

- **[Example Result]**
    - On Windows, this might output: `folder\file.txt`
    - On Linux/Mac, this might output: `folder/file.txt`

[00:03:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Constructing File Paths with `os.path`

- **[Building Full Paths]** Instead of manually typing out long directory strings, you can combine the current working directory with specific folder and file names to create a complete path.
    - This is done using `os.path.join()` to ensure the path is constructed correctly for the operating system.

![Constructing a full path using os.path.join and os.getcwd](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6T9WYFCYEXNX8BM9PTA0B.jpg)
[00:03:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

```python
import os

dir_name = "folder"
file_name = "file.txt"

# Combine current working directory with directory and file names
full_path = os.path.join(os.getcwd(), dir_name, file_name)

print(full_path)
```

- **Absolute vs. Relative Paths**
        - **Absolute Path**: The complete path from the root of the file system (e.g., `e:\Desy\Final python\6-File Handling\folder\file.txt`).
        - **Relative Path**: A path that is relative to the current working directory (e.g., `folder\file.txt`).

![The os.path.join function signature and usage](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6T9WY1NF28BCQE7EGY7G9.jpg)
[00:04:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

- **[Why use&#32;`os.path.join()`?]** It handles the different directory separators used by different operating systems (like `\` on Windows vs `/` on Linux/macOS) automatically, making the code more robust.

[00:04:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Checking Path Existence with `os.path.exists()`

- **[The Goal]** To verify whether a specific file or directory exists at a given path before performing operations on it.
- **[The&#32;`os.path.exists()`&#32;Method]** This function returns `True` if the specified path exists and `False` otherwise.
- **[Implementation]** By using an `if-else` block, the program can provide feedback on the availability of the file or folder.

```python
path = 'example1.txt'
if os.path.exists(path):
    print(f'The path {path} exists')
else:
    print(f'The path {path} does not exist')
```

![Checking file existence using os.path.exists()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6T22YMNGQTJ0T0YD5S1BW.jpg)
[00:05:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

[00:05:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Distinguishing Files from Directories

- **[The Need for Verification]** When working with paths, it is important to verify if a path exists and what type of object it is (file or directory) to avoid runtime errors during operations.
- **[The&#32;`os.path.isfile()`&#32;Method]** This method returns `True` if the specified path is an existing regular file.
- **[The&#32;`os.path.isdir()`&#32;Method]** This method returns `True` if the specified path is an existing directory.

```python

# Checking if a Path is a File or Directory
import os

path = 'example.txt'

if os.path.isfile(path):
    print(f"The path '{path}' is a file.")
elif os.path.isdir(path):
    print(f"The path '{path}' is a directory.")
else:
    print(f"The path '{path}' is neither a file nor a directory.")
```

![Checking if a path is a file or directory](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6ZQNTNWW81KA425CCX550.jpg)
[00:06:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

[00:06:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Relative vs. Absolute Paths

- **Relative Path**
    - Refers to a file or directory location relative to the current working directory
    - Example: `example.txt` refers to a file within the current folder
- **Absolute Path**
    - Provides the complete, full path from the root of the file system to the specific file or directory
    - Used when an unambiguous location is required regardless of where the script is executed

![Code demonstrating absolute and relative path concepts](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6ZVVKTWA55Y4G80HZBWR3.jpg)
[00:07:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

[00:07:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Obtaining Absolute Paths with `os.path.abspath()`

- **[The Goal]** To retrieve the full, complete path from the root of the file system for a given relative path.
- **[The&#32;`os.path.abspath()`&#32;Method]** This method takes a relative path as an argument and returns its absolute counterpart.
- **[Comparison with&#32;`os.path.join()`]**
    - While you can build an absolute path by joining the current working directory with a relative path using `os.path.join(os.getcwd(), relative_path)`, using `os.path.abspath()` is more direct and cleaner.

![Using os.path.abspath to get the full path](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6XFZRQH71KJN3JK3NRP4W.jpg)
[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

```python
import os

relative_path = 'example1.txt'
absolute_path = os.path.abspath(relative_path)

print(absolute_path)
```

- **[Practical Importance]** The `os` library is one of the most essential tools in Python for end-to-end projects, as it provides the necessary functions for managing files and directories across different operating systems.

[00:00:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

## Exception Handling

- **[The Goal]** To handle errors in a way that prevents the entire execution of the program from stopping.
- **[Graceful Handling]** Instead of allowing a program to crash when an error occurs, you can catch the error and respond to it.
    - **[Example]** If a user enters incorrect information into a form, rather than the application crashing, you can raise an exception to inform the user to provide proper information, allowing the process to continue.

### What Are Exceptions?

- **[Definition]** Exceptions are events that disrupt the normal flow of a program. They occur when an error is encountered during program execution.

![Common Python exceptions and their descriptions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P6XPSAFVGBJ3Z9FHFECP3K.jpg)
[00:01:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **Common Exceptions**
    - `ZeroDivisionError`: Occurs when attempting to divide by zero.
    - `FileNotFoundError`: Occurs when a file is not found.
    - `ValueError`: Occurs when an operation receives an argument of the correct type but an inappropriate value.
    - `TypeError`: Occurs when an operation is applied to an object of an inappropriate type.

[00:01:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Understanding Exceptions

- **[Definition]** Exceptions are events that disrupt the normal flow of a program. They occur specifically when an error is encountered during program execution.
- **Common Exception Types**
    - `ZeroDivisionError`: Occurs when trying to divide by zero.
    - `FileNotFoundError`: Occurs when a specified file cannot be found.
    - `ValueError`: Occurs when a function receives an argument of the correct type but an inappropriate value.
    - `TypeError`: Occurs when an operation or function is applied to an object of inappropriate type.

![Common exception types in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P717RJNNAF64J31R87C2XT.jpg)
[00:01:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Demonstrating NameError

- **[The Scenario]** An error occurs when attempting to use a variable that has not been previously defined.
- **[Example]**

```python
a = 10
    a = b  # Error occurs here because 'b' is not defined
```

- **[Result]** Python raises a `NameError` stating that the specific name is not defined.

![NameError traceback in a Jupyter Notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P717RKZQ4JZPNKZW1CCRTY.jpg)
[00:01:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:02:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### The `NameError` Exception

- **[Definition]** A specific type of exception that occurs when a program tries to access a variable name that has not been defined.
- **[Example]** Attempting to assign `a = b` when `b` has no assigned value will trigger this error.

![NameError traceback in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P779NN8SZBV3Y3BRA4GXAV.jpg)
[00:02:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

```python
a = b
```

- **[Coder vs. User Perspective]**
    - **Coders**: Technical tracebacks (like the one shown above) are useful for debugging and identifying the exact line where the error occurred.
    - **Users**: Seeing a raw traceback in a production application is confusing and unprofessional.
- **[Goal: Graceful Handling]** Instead of letting the program crash with a technical error, developers should use exception handling to provide clear, readable messages that guide the user.

### Introduction to Exception Handling Syntax

- To manage exceptions gracefully, Python uses the `try...except` structure to catch errors and execute alternative code paths.

[00:03:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Using `try` and `except` Blocks

- **[Concept]** Python uses `try` and `except` blocks to handle exceptions, similar to `try-catch` blocks in other programming languages.
- **[The&#32;`try`&#32;Block]** This block contains the code that might potentially raise an exception.
- **[The&#32;`except`&#32;Block]** This block is executed only if an exception occurs within the `try` block.
    - It allows you to catch the error and handle it gracefully (e.g., by printing a custom message) rather than allowing the program to crash.

```python
try:
    a = b
except:
    print("The variable has not been assigned")
```

![Implementing a try-except block to catch a NameError](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P73FV6DM4CFK7YJP3FEJJ3.jpg)
[00:03:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:04:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Capturing Exception Details with `as`

- **[Custom Messages vs. System Messages]** While you can print a generic user-friendly message, sometimes it is useful to see the actual error details generated by Python.
- **[The&#32;`as`&#32;Keyword]** You can use the `as` keyword in an `except` statement to assign the exception instance to a variable.
    - This variable (often named `ex` or `e`) contains the specific error message.

```python
try:
    a = b
except NameError as ex:
    print(ex)
```

![Using the 'as' keyword to capture a NameError exception](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P74JZT1W24WZWKEXSWC78G.jpg)
[00:05:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Example Output]**
    - If the variable `b` has not been assigned, the output will be: `name 'b' is not defined`

[00:05:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Handling Specific Exception Classes

- **[The Role of Exception Classes]** Each type of error in Python belongs to a specific class. To catch a particular error, you must use its corresponding class in the `except` block.
- **[Handling&#32;`NameError`]** This exception is raised when a local or global name (variable) is not found.

```python
try:
    a = b
except NameError as ex:
    print(ex)
```

![Handling NameError in a try-except block](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P75T5Q36FN1002QD5H1FXY.jpg)
[00:05:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Example Output]** `name 'b' is not defined`
- **[Handling&#32;`ZeroDivisionError`]** This exception is raised when the second argument of a division or modulo operation is zero.

```python
result = 1 / 0
```

![Demonstrating a ZeroDivisionError in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P75T5QJFXBRGZDT1NZ30XV.jpg)
[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:06:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Graceful Exception Handling with `as`

- **[The Goal]** To handle errors gracefully by providing informative, user-friendly messages instead of allowing the program to crash with a messy traceback.
- **[Capturing the Exception Object]** By using the `as` keyword in an `except` block, you can assign the exception to a variable (commonly `ex`) to access its details.

```python
try:
    result = 1/0
except ZeroDivisionError as ex:
    print(ex)
    print("Please enter the denominator greater than 0")
```

![Capturing ZeroDivisionError using the as keyword](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P78GQHYP55BQ7MNZWW26F8.jpg)
[00:06:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Benefits of this Approach]**
    - **Access to Error Details**: You can print the actual error message (e.g., `division by zero`) directly from the exception object.
    - **Custom User Feedback**: You can append your own instructions, such as asking the user to provide a non-zero denominator.
    - **Prevents Crashes**: The program continues to run instead of stopping at the red error traceback, allowing for a much smoother user experience.

[00:07:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### The Exception Hierarchy

- **[Relationship]** All specific exception classes in Python are derived from a main, base `Exception` class.
    - This hierarchy allows for catching specific errors or catching a broad category of errors using the base class.

```python
try:
    result = 1/0
except ZeroDivisionError as ex:
    print(ex)
    print("Please enter the denominator greater than 0")
```

![Handling ZeroDivisionError with a specific exception class](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P78RKC0NW3XVNTM02NQWPD.jpg)
[00:07:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Catching General Exceptions]** If a specific error type is unknown, catching the base `Exception` class can act as a catch-all for most runtime errors.

### Handling Undefined Variables

- **[The Scenario]** Attempting to use a variable that has not been defined triggers a `NameError`.

```python
try:
    a = b
except NameError as ex:
    print(ex)
```

![NameError raised when using an undefined variable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P78RKCE37JJR7DHZSW35D9.jpg)
[00:08:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Result]** The output identifies that the name `'b' is not defined`.

[00:08:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Unhandled Exceptions within Try Blocks

- **[The Problem]** Catching a specific exception does not prevent other, different exceptions from crashing the program.
    - If a `try` block contains code that triggers a `NameError`, but the `except` block is only looking for a `ZeroDivisionError`, the `NameError` will remain unhandled.

```python
try:
    result = 1/2
    a = b  # This triggers a NameError because 'b' is undefined
except ZeroDivisionError as ex:
    print(ex)
    print("Please enter the denominator greater than 0")
```

![NameError occurring when the specific exception is not caught](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7A2J3WT238JWRJKEF7M83.jpg)
[00:08:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### The `Exception` Base Class

- **[Hierarchy]** All standard Python exceptions (like `ZeroDivisionError`, `NameError`, and `ValueError`) are derived from a single parent class: `Exception`.
- **[Universal Handling]** Because `Exception` is the base class, you can use it to catch almost any type of error that occurs during execution.

### Capturing Exception Details with `as`

- **[Accessing Error Info]** By using the `as` keyword, you can assign the exception object to a variable name (e.g., `ex` or `e`).
- **[Utility]** This variable allows you to print or inspect the specific error message generated by Python.

```python
try:
    result = 1/2
    a = b
except Exception as ex:
    print(ex)
```

![Capturing the exception object using 'as ex](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7A2J3E88FE8KZBR367BWS.jpg)
[00:09:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:09:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Catching All Exceptions with the Base Class

- **[Concept]** The `Exception` class is the primary parent class from which most standard exceptions are derived.
    - This means that a block designed to catch `Exception` will also catch more specific errors like `ZeroDivisionError` or `NameError`.
- **[Implementation]** To ensure specific errors are handled by their own logic first, the generic `Exception` block must be placed at the end of the exception chain.

```python
try:
    result = 1/2
    a = b
except ZeroDivisionError as ex:
    print(ex)
    print("Please enter the denominator greater than 0")
except Exception as ex1:
    print(ex1)
    print('Main exception got caught here')
```

![Catching specific and general exceptions in sequence](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7BEKS33GB8NAV1YYNWP9W.jpg)
[00:09:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[The Importance of Order]** If the generic `Exception` block were placed before `ZeroDivisionError`, the specific handler would never execute because the parent class would intercept the error first.

[00:10:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### The Hierarchy of Exceptions

- **[The Parent Class]** The `Exception` class is the base/parent class from which all other specific exceptions (like `ZeroDivisionError` or `ValueError`) are derived.
- **[Catch-all Behavior]** Because of this inheritance, catching `Exception` will capture any error that occurs within the `try` block if a more specific exception handler doesn't catch it first.

### Handling User Input Exceptions

- **[The Scenario]** When performing operations based on user input (such as division), the program must be prepared for invalid inputs that could cause runtime errors.
- **[Implementation Example]**

```python
num = int(input("Enter a number: "))
result = 10 / num
```

- **[Goal]** The objective is to wrap this logic in a `try` block to intercept errors like `ZeroDivisionError` (if the user enters `0`) or `ValueError` (if the user enters non-numeric text).

[00:11:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Handling Multiple Specific Exceptions

- **[Granular Error Handling]** Instead of using a single catch-all block, you can chain multiple `except` blocks to catch different types of errors uniquely.
- **[Handling&#32;`ValueError`]** This exception is raised when a function receives an argument of the correct type but an inappropriate value (e.g., trying to convert a non-numeric string to an integer).
- **[Handling&#32;`ZeroDivisionError`]** This exception is caught specifically to provide guidance when a user attempts to divide by zero.

```python
try:
    num = int(input("Enter a number"))
    result = 10 / num
except ValueError:
    print("This is not a valid number")
except ZeroDivisionError:
    print("enter denominator greater than 0")
```

![Multiple except blocks for ValueError and ZeroDivisionError](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7DA22T57WEV1R2DFBMJ10.jpg)
[00:12:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Logic Flow]** When an error occurs in the `try` block, Python checks the `except` blocks in order from top to bottom. The first block that matches the exception type is executed, and the subsequent `except` blocks are skipped.

[00:12:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Verifying Exception Handling with Multiple Blocks

- **[Testing Specific Exceptions]** By providing different types of invalid input, we can verify that our specific `except` blocks are working correctly.
    - Providing a string (e.g., "a") triggers a `ValueError`.
    - Providing zero triggers a `ZeroDivisionError`.

```python
try:
    num = int(input("Enter a number"))
    result = 10 / num
except ValueError:
    print("This is not a valid number")
except ZeroDivisionError:
    print("enter denominator greater than 0")
```

![Handling ValueError and ZeroDivisionError in a try-except block](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7DRZB898A479PGWNKY9QQ.jpg)
[00:12:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[The Catch-All Exception]** To ensure the program doesn't crash from an error we didn't anticipate, we can add a final `except` block that catches the base `Exception` class.
    - By using `as ex`, we can print the actual error message provided by Python for any other error type.

```python
try:
    num = int(input("Enter a number"))
    result = 10 / num
except ValueError:
    print("This is not a valid number")
except ZeroDivisionError:
    print("enter denominator greater than 0")
except Exception as ex:
    print(ex)
```

![Using a generic Exception handler to catch unforeseen errors](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7DRZCQH2ZZ0EQT5BNH5Z4.jpg)
[00:13:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Successful Execution]** If the input is a valid number (e.g., 34), the code executes the `try` block successfully without entering any `except` blocks.

[00:13:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Managing Multiple Exception Types

- **[The&#32;`try`&#32;Block]** This block contains the code that might potentially raise an exception.
- **[The&#32;`except`&#32;Block]** This block is executed only if an exception occurs within the `try` block.
    - It allows you to catch the error and handle it gracefully (e.g., by printing a custom message) rather than allowing the program to crash.

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("You can't divide by zero!")
except Exception as ex:
    print(ex)
```

![Implementing multiple except blocks for ValueError and ZeroDivisionError](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7EV23DX3SZTF5XQ4QACNE.jpg)
[00:13:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Handling&#32;`ValueError`]** This exception is raised when the input cannot be converted to the required type (e.g., entering text when an integer is expected).
- **[Handling&#32;`ZeroDivisionError`]** This exception is raised when the denominator in a division operation is zero.
- **[The Catch-all&#32;`Exception`&#32;Block]** By using `except Exception as ex`, you can capture any other unexpected errors that were not specifically handled by the previous blocks.
    - This ensures the program can still report the error instead of crashing abruptly.

### Using the `else` Block

- **[Purpose of&#32;`else`]** The `else` block is executed only if the code within the `try` block runs successfully without raising any exceptions.
- **[Logic Flow]**
    - If an error occurs $\rightarrow$ `except` blocks run.
    - If no error occurs $\rightarrow$ `else` block runs.

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("You can't divide by zero!")
else:
    print(result)
```

![Structure of a try-except-else block in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7EV23GYSVSYF9KFRPNHXY.jpg)
[00:14:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:14:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### The `else` Block in Exception Handling

- **[Purpose]** To execute code only when the `try` block completes successfully without raising any exceptions.
- **[Logic Flow]**
    - If an exception occurs, the `except` block runs, and the `else` block is skipped.
    - If no exception occurs, the `try` block finishes, and then the `else` block executes.

```python
try:
    num = int(input("Enter a number:"))
    result = 10 / num
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("You can't divide by zero!")
except Exception as ex:
    print(ex)
else:
    print(f"The result is {result}")
```

![Implementation of try-except-else block](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7F449278JBW5HVZYK6JAD.jpg)
[00:14:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Why use it?]** It helps in separating the logic that might cause an error (the `try` block) from the logic that should only run if the previous operations were successful (the `else` block).

[00:15:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### The Role of the `else` Block in Exception Handling

- **[Execution Flow]** The `else` block is used to define code that should run only if the `try` block completes successfully without raising any exceptions.
- **[Scenario 1: Successful Execution]** If the input is valid (e.g., entering `23`) and no exception is raised:
    - The `try` block runs.
    - The `except` blocks are skipped.
    - The `else` block executes.
- **[Scenario 2: Exception Raised]** If an exception occurs (e.g., entering `0` which triggers a `ZeroDivisionError`):
    - The `try` block is interrupted.
    - The relevant `except` block executes to handle the error.
    - The `else` block is **skipped**.

```python
try:
    num = int(input("Enter a number:"))
    result = 10/num
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("You can't divide by zero!")
except Exception as ex:
    print(ex)
else:
    print(f"the result is {result}")
```

![try-except-else block implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7FH1XE0F36EY218RXN7P3.jpg)
[00:15:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:16:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### The `finally` Block

- **[Definition]** The `finally` block is a part of the exception handling structure that executes code regardless of whether an exception was raised or caught in the `try-except` blocks.
- **[Execution Flow]**
    - If the `try` block succeeds, the `else` block runs, followed by the `finally` block.
    - If an exception occurs and is caught, the `except` block runs, followed by the `finally` block.
    - If an exception occurs and is NOT caught, the `finally` block still executes before the program crashes.

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("You can't divide by zero!")
except Exception as ex:
    print(ex)
else:
    print(f"The result is {result}")
finally:
    print("Execution complete.")
```

![Python code demonstrating try, except, else, and finally blocks](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7GFBSDEQHCWF5GGD44X4V.jpg)
[00:17:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:17:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### The `finally` Block

- **[Purpose]** The `finally` block is designed to execute code regardless of whether an exception was raised or caught in the `try-except` structure.
- **[Comparison with&#32;`else`]**
    - The `else` block runs **only** if no exceptions were raised during the `try` block.
    - The `finally` block runs **anyway**, making it suitable for cleanup tasks (like closing files or database connections) that must happen no matter the outcome.

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("You can't divide by zero!")
except Exception as ex:
    print(ex)
else:
    print(f"The result is {result}")
finally:
    print("Execution complete.")
```

![Code demonstrating try, except, else, and finally blocks](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7GQNGZS27ARNW7AWF5451.jpg)
[00:18:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:18:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Execution Flow of `try-except-else-finally`

- **[Scenario 1: Successful Execution]** When the input is valid (e.g., `12`):
    - The `try` block completes successfully.
    - The `else` block executes because no exception was raised.
    - The `finally` block executes last.
- **[Scenario 2: Error Occurs]** When the input triggers an error (e.g., `0` causing `ZeroDivisionError`):
    - The `try` block fails.
    - The `except` block catches and handles the error.
    - The `else` block is **skipped** because an error occurred.
    - The `finally` block executes regardless of the error.

![Demonstration of try-except-else-finally execution flow](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7GP3M92BQACYJB7EMDY1N.jpg)
[00:19:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("You can't divide by zero!")
except Exception as ex:
    print(ex)
else:
    print(f"The result is {result}")
finally:
    print("Execution complete.")
```

| Condition | `try` | `except` | `else` | `finally` |
| --- | --- | --- | --- | --- |
| **No Error** | Runs | Skipped | Runs | Runs |
| **Error Occurs** | Stops at error | Runs | Skipped | Runs |

[00:20:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Combining File Handling and Exception Handling

- **[The Importance of Practice]** Mastering indentation and the diverse ways to handle errors (using multiple `except` blocks, `else`, and `finally`) is essential for writing robust code.
- **[Practical Application]** A common real-world use case is combining file operations with exception handling to manage errors that occur during file access.
- **[Common File Errors]** Attempting to open a file that does not exist (e.g., `example.txt`) will trigger an exception.

```python
try:
    file = open("example.txt")
```

![Combining file handling and exception handling in a try block](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7H971H2ZBQR2985VX1VEG.jpg)
[00:21:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:22:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Safe File Closing in the `finally` Block

- **[Goal]** To ensure that a file is closed at the end of the execution, regardless of whether an exception was raised or not.
- **[Mechanism]** Before attempting to close, the code checks two conditions:
    - Whether the `file` variable is present in the current local scope (`locals()`).
    - Whether the file is currently open (`not file.closed`).
- **[Why perform this check?]**
    - If the `open()` call itself fails (e.g., `FileNotFoundError`), the `file` variable might never be defined. Attempting to call `.close()` on a non-existent variable would raise a `NameError` inside the `finally` block, masking the original error.
    - Checking `file.closed` prevents errors from attempting to close a file that is already shut.

```python

# File handling and Exception Handling
try:
    file = open('example1.txt', 'r')
    content = file.read()
    print(content)
except FileNotFoundError:
    print("The file does not exist")
finally:
    if 'file' in locals() and not file.closed:
        file.close()
        print("File closed")
```

![Safe file closing logic using locals() and file.closed](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P7HFMWYBDDNSFNT70NY4J6.jpg)
[00:23:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:23:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Handling Non-Existent Files

- **[Error Scenario]** When executing code that attempts to open or interact with a file that is not present in the specified directory, Python will raise an error indicating the file does not exist.
- **[Importance of Error Handling]** This highlights why wrapping file operations within `try-except` blocks is necessary to prevent the program from crashing when a file is missing.

[00:23:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Catching General Exceptions

- **[Broad Error Handling]** If you want to catch more than just a specific error (like `FileNotFoundError`), you can use the parent `Exception` class.
- This ensures that even if an unexpected error occurs during the file reading process, the program can still proceed to the `finally` block to attempt cleanup.

```python
try:
    file = open('example1.txt', 'r')
    content = file.read()
    a = b
    print(content)
except FileNotFoundError:
    print("The file does not exist")
except Exception as ex:
    print(ex)
finally:
    if 'file' in locals() and not file.closed:
        file.close()
        print('file close')
```

![Implementation of broad exception handling with Exception as ex](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8CHTYWEMQ01MGRKQV6KVR.jpg)
[00:24:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Common Pitfalls in the `finally` Block

- **[The&#32;`or`&#32;vs&#32;`and`&#32;mistake]** Using `or` instead of `and` in the conditional check within the `finally` block can cause the program to crash.
- **[Why it fails]** If the `file` variable was never successfully created (e.g., because `open()` failed), the condition `'file' in locals() or not file.closed` will evaluate the second part of the `or` statement. Since `file` does not exist, attempting to access `file.closed` will raise a `NameError` or `TypeError`.

#### Error Example: Incorrect Logic

```python

# Incorrect use of 'or' causing a TypeError
finally:
    if 'file' in locals() or not file.closed:
        file.close()
```

![TypeError caused by using 'or' in the finally block condition](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8P8CHTYPDVQ93GJDET8ME18.jpg)
[00:24:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Correct Logic]** The `and` operator is essential because it uses short-circuit evaluation. If `'file' in locals()` is `False`, Python stops evaluating the rest of the line and never attempts to access the non-existent `file.closed` attribute.

[00:10:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### [00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

---

[← Previous](./Python-Prerequisites-Part-06.md) · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-08.md)
