# Python Prerequisites: Part 1 of 9

← Previous · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-02.md)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

## Python Series

- Introduction to the Python tutorial series

[00:00:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

## Development Environment Setup

### VS Code as the Primary IDE

- VS Code is used for writing and executing the code in this series
    - Supports standard `.py` files
    - Supports Jupyter notebook files
    - Facilitates easy creation and management of environments
    - Offers various features like extensions and code assistance

### Initial Environment Setup

- The first step involves creating a new environment to work within

[00:00:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Python Version and Features

- The series utilizes Python 3.12
    - The curriculum will highlight new features introduced between Python 3.10 and 3.12

### The Necessity of Environments

- Environments are essential whenever starting a new project
    - **[Why?]** Projects (especially in data science) rely on multiple packages and libraries
    - Libraries and open-source packages are frequently updated with new features, making version control important to prevent conflicts

[00:01:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Environment Conflict Prevention

- Maintaining a separate environment for each project is necessary to avoid conflicts
    - New features are frequently added to packages every couple of months
    - Creating a new environment ensures that updates to one project's dependencies do not break another project

### Creating a Conda Environment

- The environment will be created using the Conda command
- Instead of using PowerShell, the Command Prompt will be selected within the VS Code terminal

![Selecting Command Prompt in VS Code terminal menu](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTS6PJCG2HM9672937H8J2.jpg)
[00:02:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- The command used to create the environment is:

```bash
conda create -p venv python==3.12
```

![Typing conda create command in terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTS6PJN1DXMC3046YNXJE8.jpg)
[00:02:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:02:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Executing the Conda Command

- Breakdown of the command `conda create -p venv python==3.12`:
    - `conda create`: The base command to initialize a new environment
    - `-p venv`: Specifies the path and name of the environment (in this case, `venv`)
    - `python==3.12`: Instructs Conda to install specifically version 3.12 of Python
- **[Why use 3.12?]** While this series uses 3.12 to cover recent features, different projects may require different versions
    - For example, deep learning or machine learning projects might require specific older versions to ensure compatibility with available open-source packages

![Conda environment creation command in VS Code terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTT9W2XKEVDHN38KPA4DET.jpg)
[00:02:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- Once the command is executed, the installation process begins
    - The terminal will start collecting package metadata and installing necessary libraries

[00:03:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Completing the Conda Installation

- After running the creation command, Conda prompts for confirmation to proceed with the installation
    - User must press `y` to begin downloading and installing the necessary libraries
- The installation process involves downloading various package metadata and libraries, the duration of which depends on internet speed

### Inspecting the New Environment Structure

- Once the transaction is complete, the `venv` environment is fully initialized
- The environment contains several key directories required for Python projects:
    - `DLLs` folder
    - `include` folder
    - `Lib` folder
    - `Scripts` folder

![File explorer showing the directory structure of the venv environment](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTV2Y36QD8VWGFQ23Z5679.jpg)
[00:03:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:03:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Activating the Conda Environment

- To start using the created environment, it must be activated in the terminal
- **[How?]** Use the `conda activate` command followed by the path to the environment folder

```bash
conda activate E:\UDemy Final\python\venv
```

![Activating the venv environment in the terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTW34PXRWW670BZ7DS52ER.jpg)
[00:03:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- Once activated, the terminal environment is switched to use the specific Python interpreter and libraries located within the `venv` folder.
- To exit the environment, the command `conda deactivate` can be used.

### Verifying the Environment with a Python Script

- Once the environment is active, you can run `.py` files directly using the `python` command
- **[Example]** Creating a simple script to test the setup:
    1. Create a file named `app.py`
    2. Add a basic print statement:

```python
print(1 + 1)
```

![Creating a simple app.py script to test Python execution](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTW34QKK6MHZSFJRAF1MWJ.jpg)
[00:04:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:04:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Executing the Python Script

- To run a `.py` file, you must ensure two conditions are met:
    - You are in the same folder location as the file
    - The correct virtual environment is activated
- **[How?]** Use the `python` command followed by the filename

```bash
E:\UDemy Final\python>python app.py
```

![Executing app.py in the terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTX0QXGZX6YVJ3VT0XXW09.jpg)
[00:05:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- Upon execution, the terminal returns the result of the operation (e.g., `2` for `print(1 + 1)`)

### Project Organization

- As the series progresses, it is helpful to organize files into specific folders to keep the workspace clean
- **[Example]** Creating a folder named `1-Python Basics` to house subsequent Jupyter notebooks or `.py` files

![Creating a Python Basics folder in the explorer](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTX0QY5ZHW57GKEPNQ6J99.jpg)
[00:05:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:05:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Working with Jupyter Notebooks in VS Code

- VS Code allows for the internal execution of Jupyter notebook files (`.ipynb`)
    - These function similarly to the notebooks used in Anaconda
- **[How?]** To use a notebook with a specific environment:
    1. Create a new file with the `.ipynb` extension (e.g., `test.ipynb`)
    2. When prompted with "Detecting Kernels", click on the kernel selection option
    3. Select the desired Python environment from the list (e.g., the `venv` environment)

![Selecting the venv Python environment as a kernel](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTXZ3SXWG3MA0ZRX5R27DA.jpg)
[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- Selecting the correct kernel ensures the notebook uses the specific libraries and Python version installed in your virtual environment

[00:06:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Using Jupyter Notebooks in VS Code

- **Selecting the Kernel**
    - When prompted to detect kernels, choose the specific environment created for the project (e.g., `venv (Python 3.12.0)`) to ensure the notebook uses the correct interpreter and libraries.

![Kernel selection menu in VS Code](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTYVPXDW3K6Q03FWQT07VQ.jpg)
[00:06:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- **Notebook Cell Types**
    - Jupyter notebooks consist of different types of cells used for different purposes:
        - **Code Cells**: Used for writing and executing actual Python code.
        - **Markdown Cells**: Used for writing text, comments, and documentation to explain the code.
- **Executing Cells**
    - To run the content of a cell (whether it is code or markdown), use the keyboard shortcut:
        - `Shift + Enter`
    - This executes the current cell and moves the focus to the next one.

![Difference between Code and Markdown cells in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTYVPYBCGEJWSN2VXZG9TP.jpg)
[00:06:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:06:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Using Jupyter Notebook Features

- **Markdown Cells for Documentation**
    - Markdown cells are used to provide context, such as titles or descriptive information, within the notebook.
    - **[How?]** Write text in a Markdown cell and press `Shift + Enter` to render it.
- **Running All Cells**
    - Beyond executing cells one by one, there is an option to "Run All" to execute the entire notebook sequentially.

### Troubleshooting Kernel Execution Errors

- **The&#32;`ipykernel`&#32;Requirement**
    - When attempting to run code in a newly created environment, an error may occur stating that the environment requires the `ipykernel` package.
    - **[Error Example]** `Running cells with 'venv (Python 3.12.0)' requires the ipykernel package.`

![Error message regarding missing ipykernel package in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTZTD3R7JQ39156VPK194K.jpg)
[00:07:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- **[How to fix?]** Install the package into the specific environment using the command provided in the error message:

```bash
conda install -p E:\UDemy Final\python\venv ipykernel --update-deps --force-reinstall
```

![Terminal command to install ipykernel into the venv environment](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NTZTD3K1ENWGTYB5QK70ET.jpg)
[00:07:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:07:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Resolving the ipykernel Requirement

- To run code in a new environment, you must install the `ipykernel` package
- **[How?]** Use the `pip install` command in the terminal:

```bash
pip install ipykernel
```

- **[What is ipykernel?]** It is a package that provides a kernel to the Jupyter notebook
    - This kernel is responsible for executing the Python code within the notebook cells
    - While Anaconda includes this by default, it must be manually installed when setting up a custom Conda environment

![Installing ipykernel package in the terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV0R12FPDS22NG7FKF5E9R.jpg)
[00:07:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:08:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Managing Dependencies with `requirements.txt`

- A `requirements.txt` file can be used to maintain a list of all packages required for a project
    - This makes it easy to install multiple packages at once rather than one by one
    - **[Future use]** Packages like `pandas` and `numpy` can be added to this list as the project progresses

![Creating a requirements.txt file with ipykernel listed](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV1MCNXD86HP8RS7PBBNN4.jpg)
[00:08:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

```text
ipykernel
```

- **[Benefit]** By running the installation from this file, you ensure that the environment has every dependency needed to run the code.

### Successful Kernel Connection

- After installing the necessary packages, the Jupyter notebook can successfully connect to the kernel
- Once connected, code cells can be executed and will produce the expected output

![Executing code in Jupyter notebook after ipykernel installation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV1MCNWTXVE8XV07RQFJJ2.jpg)
[00:08:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:09:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Executing Code in Jupyter vs. Python Scripts

- **Executing Jupyter Notebook Cells**
    - To run the code within a selected cell, use the keyboard shortcut: `Shift + Enter`
    - The notebook relies on the connected kernel to process and display the output

![Executing a code cell in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV2GK26H6YBYRZS0QBYASX.jpg)
[00:09:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- **Executing Standard Python (.py) Files**
    - Unlike notebooks, `.py` files do not require a kernel to run
    - They are executed directly in the terminal using the `python` command
    - **[Example]** To run a file named `app.py`, use:

```bash
python app.py
```

    - This works because the terminal environment is already set up with the active Conda environment

![Terminal showing successful package installation and environment path](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV2GK2D6BAS293N4CBFQ4G.jpg)
[00:09:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:09:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Workspace Cleanup and Next Steps

- To ensure a clean start for the upcoming Python basics lessons, the current temporary setup folder is deleted
- **[Workflow]** In subsequent sessions, a new project structure will be established from scratch, including:
    - Dedicated folders for specific topics (e.g., `Python Basics`)
    - Jupyter notebook files (`.ipynb`)
    - Standard Python scripts (`.py`)
- The `requirements.txt` file will serve as a persistent tool for managing dependencies
    - It will be updated continuously as new packages are required for future lessons

![Contents of the requirements.txt file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV3F1Q86Z67ZQ1YGRMTSEN.jpg)
[00:10:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

## Syntax and Semantics in Python

![Video outline for Syntax and Semantics in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV4GZTAA0742PMRH7NVN2B.jpg)
[00:00:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Lesson Outline

- Single line and multiline comments
- Definition of syntax and semantics
- Basic syntax rules in Python
- Understanding semantics in Python
- Common syntax errors and how to avoid them
- Practical code examples

### Defining Syntax

- Syntax refers to the set of rules that defines the combinations of symbols that are considered to be correctly structured programs in a language
    - In simpler terms, syntax is about the correct arrangement of words and symbols in a code

[00:00:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Understanding Syntax Errors

- Syntax errors occur when the arrangement of words and symbols in code is incorrect
    - For example, attempting to use a variable that has not been assigned a value will trigger a syntax error

### Defining Semantics

- Semantics refers to the meaning or interpretation of the symbols, characters, and commands in a language
    - It is about what the code is actually supposed to do when it runs

![Definition of syntax and semantics in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV5ECA1XZSS4RVX03NYDH8.jpg)
[00:01:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:02:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Basic Syntax Rules in Python

#### Single-line Comments

- Use the double hash symbol (`##`) to create a single-line comment in a coding cell
    - Comments are used to write notes or explanations within the code that are not executed by the program

#### Case Sensitivity

- Python is a case-sensitive language

![Python code cell showing comments and case sensitivity heading](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV7AQA0MKGEKT95Q9K1TW1.jpg)
[00:02:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Multi-line Comments

- Use triple quotes (`'''` or `"""`) to create comments that span multiple lines
    - This allows for writing longer descriptions or notes across several lines of code

![Example of single-line and multi-line comments in a Python file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NV8GCP2RKPJSF3R97EVJBR.jpg)
[00:03:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

```python

# this is single line comment

"""
this is a example of multiline comments

welcome to the
python course
"""
```

[00:03:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Comment Behavior in Different File Types

- There is a distinction between how comments are handled in `.py` files versus Jupyter notebooks (`.ipynb`)
    - Single-line comments (`##`) work consistently in both file types
    - Triple-quoted multi-line comments typically work in `.py` files but may not work as expected in Jupyter notebooks

![Multi-line comments in a .py file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVAGR69QB322NABAG89W4W.jpg)
[00:03:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:04:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Case Sensitivity in Python

- Python is a case-sensitive language
    - This means that the capitalization of letters matters when naming variables or identifiers
- **[Example of Case Sensitivity]**
    - Defining a variable as `name` and then attempting to call it using `Name` will result in a `NameError` because Python views them as two distinct, unrelated names.

![Demonstration of NameError due to case sensitivity](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVA1J38PP5C52SPDYSMXGE.jpg)
[00:04:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

```python

# Basic Syntax Rules in Python

# Case sensitivity - Python is case sensitive

name = "Krish"
Name = "Krish"

print(name)

# This works

print(Name)

# This also works because 'Name' is a different variable

print(namee)

# This would trigger a NameError because 'namee' was never defined
```

![Python NameError triggered by incorrect variable casing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVA1J3PV15TM1S1NZ9CKMY.jpg)
[00:05:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:05:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Case Sensitivity in Python (Continued)

- Even if the semantic meaning of two variable names is intended to be the same, Python treats them as different identifiers if the casing differs
    - This means `name` and `Name` are two entirely distinct variables in memory

```python

# Basic Syntax Rules in Python

# Case sensitivity - Python is case sensitive

name = "Krish"
Name = "Naik"

print(name)

# Output: Krish

print(Name)

# Output: Naik
```

- **[Key Takeaway]** Because they are different identifiers, executing the code will print the unique value assigned to each specific casing.

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Indentation in Python

- Python uses indentation to define blocks of code
    - This is a fundamental structural rule in the language
    - Consistent use of spaces (commonly 4) or a tab is required to maintain proper structure

[00:06:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Defining Indentation

- Indentation is used to define the structure and hierarchy of the code
    - Unlike many other programming languages that use braces (`{}`) to delimit blocks of code, Python uses indentation to determine the grouping of statements
    - This means that all statements within a specific block must be indented at the same level
- **[Requirements]**
    - Consistent use of spaces is required
    - Commonly, four spaces are used, though a tab is also an option

![Definition of indentation in a Markdown cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVD3S3W0H7W2TPHS50TS2D.jpg)
[00:07:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:07:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Indentation in Clauses

- Indentation becomes strictly necessary when writing specific control flow clauses
    - Examples include `if` blocks and `for` loops
- **[Mechanism]** When a statement ends with a colon (`:`), the subsequent line must be indented to indicate it belongs to that block

```python

# Example of starting an if block
age = 32
if age > 30:

# Indentation is required here
```

![Starting an if condition in a code cell](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVDW8KYBGZ88755Z0VF3NA.jpg)
[00:08:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:08:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Indentation in Clauses (Continued)

- When using a clause like an `if` statement, the colon (`:`) signals the start of a new block
    - Python automatically indents the following line to indicate it belongs to that block
    - This indentation tells Python that the code is part of the conditional logic and should only execute if the condition is true

```python

# Example of code within an if block
age = 32
if age > 30:
    print(30)
    print(age)

# This code is outside the block and will execute regardless of the condition
print(age)
```

![Code block showing an if statement and indented print functions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVEN5QT8JFVWBMM74BADFN.jpg)
[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- **[Logic Flow]** Because of the indentation, the `print(30)` and `print(age)` statements are logically tied to the `if age > 30:` condition.

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Comparison with Other Languages

- Python differs from languages like C++ or C# in how it defines code blocks
    - Instead of using curly braces (`{}`) to encapsulate a block of code, Python relies entirely on indentation
    - This automatic alignment ensures that the structural hierarchy is clear and enforced by the language syntax

```python
age = 32
if age > 30:
    print(age)

print(age)
```

![Python code block showing indentation and output comparison](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVFH9QF3D8HVNZYCHJ2MSQ.jpg)
[00:09:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- **[Execution Result]** When the code above is run, the output shows the value `32` twice:
    - The first `32` comes from the `print(age)` statement *inside* the `if` block (because the condition is true)
    - The second `32` comes from the `print(age)` statement *outside* the block, which executes regardless of the condition

#### Single-line Comments

- Single-line comments are used to add notes or explanations to the code
    - They are created using the double hash symbol (`##`)

[00:09:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Purpose of Comments

- Comments serve as documentation within the code to provide context or information
    - They are completely ignored by the Python interpreter during execution
    - **[Use Case]** Ideal for describing the purpose of a function or explaining complex logic

```python

# This is a single line comment
print("Hello World")
```

![Executing a code cell with a single-line comment](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVGSMTXB1FHBSTCYKRSYG1.jpg)
[00:10:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- **[Execution Result]** When the code above is run, only `Hello World` is displayed in the output; the comment itself is not printed.

### Line Continuation

- A syntax feature used to break a single statement across multiple lines

[00:10:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Using the Backslash for Line Continuation

- A syntax feature used to break a single statement across multiple lines
    - This is particularly useful when a single line of code (such as a long mathematical operation) becomes too wide and difficult to read
    - Use the backslash (\`\`) character at the end of the line to tell Python that the statement continues on the next line

```python

# Line Continuation
total=1+2+3+4+5+6+7\
4+5+6

print(total)
```

![Implementing line continuation with a backslash](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVHPSR5KHSTJV3E8H0TCCY.jpg)
[00:11:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- **[Execution Result]** Despite being split across two lines, Python treats the operation as a single continuous statement, resulting in the correct sum being printed.

```mermaid
flowchart TD
    A["Long Statement (e.g., 1+2+3+4+5+6+7+4+5+6)"] --> B{"Is it too long?"}
    B -- Yes --> C["Add backslash (\\) at end of line"]
    C --> D["Press Enter to move to next line"]
    D --> E["Continue statement on new line"]
    B -- No --> F["Keep on one line"]
```

[00:11:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Multiple Statements on a Single Line

- The speaker introduces the concept of executing more than one statement on a single line as a way to manipulate syntax and semantics.

![Introduction to multiple statements on a single line](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVJ8TFDX1E9YFNYPRX3K9B.jpg)
[00:12:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Using Semicolons for Multiple Statements

- Python allows you to write more than one statement on a single line
    - This is achieved by using a semicolon (`;`) to separate the individual statements

```python

## Multiple Statements on a single line
x=5;y=10;z=x+y
print(z)
```

![Executing multiple statements on one line using semicolons](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVK74Y4F5J93ZZZ5KJ6NXJ.jpg)
[00:12:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- **[Execution Result]** In the example above, three distinct actions occur on one line: assigning `x`, assigning `y`, and calculating `z`. Running the code correctly outputs `15`.

---

### Semantics

[00:12:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Understanding Semantics in Python

- **[Variable Assignment]** The process of assigning a value to a name (variable)
    - Unlike many other programming languages, Python does not require you to define the data type beforehand (e.g., you don't need to specify `int age` or `float age`)
    - **[Dynamic Typing]** The Python kernel automatically understands the data type during runtime based on the value being assigned

![Demonstrating variable assignment and automatic type detection](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVM4YHPMP6H017CHFBCADX.jpg)
[00:13:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

```python

# variable assignment
age = 32 # age is an integer
```

- In the example above, because the value `32` is an integer, Python automatically treats the variable `age` as an integer type.

[00:13:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Checking Data Types with `type()`

- **[String Assignment]** Assigning text values to a variable automatically makes it a string
    - Example: `name = "Krish"` results in a string type
- **[Verifying Types]** Use the built-in `type()` function to inspect the data type of any variable at runtime

![Using type() to inspect variable types in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVN1YX7CZSBGBKBHQ5CSC0.jpg)
[00:13:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

```python

# variable assignment
age = 32 ## age is an integer
name = "Krish" ## name is a string

type(age)
type(name)
```

- **[Execution Results]**
    - `type(age)` returns `int` (integer)
    - `type(name)` returns `str` (string)

![Output showing int and str types for age and name](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVN1YX3JAEXXA3W7FFH6G1.jpg)
[00:14:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:14:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Type Inference and Dynamic Typing

- **[Type Inference]** The process where Python automatically detects and assigns a data type to a variable at runtime
    - This occurs because the kernel observes the value being assigned to a name
    - Example: assigning `10` to a variable causes Python to infer it as an `int` type

![Demonstrating type inference in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVNYQEDS4SYCAMSWJDGPFZ.jpg)
[00:14:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

```python

# Type Inference
variable = 10
print(type(variable))
```

- **[Dynamic Typing]** A direct result of type inference
    - Because types are determined at runtime, variables are not bound to a specific type permanently
    - This allows for greater flexibility in how variables are used throughout a program

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Reassigning Variables and Type Changes

- **[Changing Types]** Because of dynamic typing, you can reassign a variable to a completely different data type without error
    - Example: assigning an integer, then later assigning a string to the same variable name
- **[Runtime Type Updates]** The `type()` function will reflect the *current* type of the variable based on its most recent assignment

```python

## Type Inference
variable = 10
print(type(variable))

variable = "Krish"
print(type(variable))
```

- **[Execution Results]**
    - The first call to `type(variable)` returns `<class 'int'>`
    - After reassigning `variable` to the string "Krish", the second call returns `<class 'str'>`

[00:15:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Indentation Errors

- **[The Requirement]** Python relies on indentation to define the scope of code blocks (like those following an `if` statement)
- **[IndentationError]** If the code following a colon is not properly indented, the Python interpreter will throw an error

![Code causing an IndentationError in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVQSBEP2WATBMNJ97XQNH7.jpg)
[00:16:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

```python
age = 32
if age > 30:
print(age)
```

- **[Error Message]** `IndentationError: expected an indented block after 'if' statement on line 2`

![IndentationError output in VS Code](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVQSBEP1FJNTF6HMAJG721.jpg)
[00:16:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- Because the `print(age)` line was not indented relative to the `if` statement, the interpreter could not recognize it as part of the conditional block.

[00:16:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### The Necessity of Indentation

- **[Scope Definition]** Indentation is not just for readability; it is the mechanism used to define blocks of code
    - This applies to all structural elements, including:
        - `if` statements
        - `for` loops
        - `while` loops
        - Functions
        - Classes
- **[No Braces]** Unlike many other languages, Python does not require explicit curly braces `{}` to group statements; the indentation level itself determines the block membership.

#### NameError and Undefined Variables

- **[The Error]** A `NameError` occurs when the interpreter encounters a name (variable) that has not been previously defined or assigned a value.
- **[Example]** Attempting to assign a variable to an undefined name:

```python
a = b
```

![NameError caused by an undefined variable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVRPZQS495SFZF85SXJG4H.jpg)
[00:17:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- **[Execution Result]**
    - `NameError: name 'b' is not defined`

[00:17:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Practical Indentation Examples

- **[Boolean Logic]** Using boolean values like `True` can be used to create code blocks that always execute

```python

# Code examples of indentation
if True:
    print("This block is indented and will execute")
```

- **[Practice]** Understanding how indentation defines these blocks is essential for mastering control flow structures like loops and conditionals.

[00:18:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Nested Indentation Examples

- **[Nested Blocks]** Indentation can be layered to create nested logic. To include a statement within a nested condition, you must indent it relative to the previous block.
- **[Example: Always True vs. Always False]**

```python

# Code examples of indentation
if True:
    print("Correct Indentation")
    if False:
        print("This won't print")
```

![Nested if statements in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVTHM0F6ME3WCKPAE0VWPC.jpg)
[00:18:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- **[Execution Logic]**
    - The first `print` executes because the `if True:` condition is met.
    - The second `print` is skipped because it is inside an `if False:` block, which is itself indented correctly within the first block.
- **[The&#32;`print()`&#32;function]** Used to output text or variable values to the console/output area.

[00:18:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Execution Flow in Nested Blocks

- **[Code Logic]** By using `if True:` and `if False:` statements, you can control the flow of execution to demonstrate how indentation dictates what the interpreter processes.
- **[Example: Conditional vs. Non-conditional Execution]**

```python

# Code examples of indentation
if True:
    print("Correct Indentation")
    if False:
        print("This ont print")
    print("This will print")

print("Outside the if block")
```

![Code block demonstrating nested if statements and execution flow](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVVEVSRMV6EWH1RPEWE7XX.jpg)
[00:19:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- **[Execution Analysis]**
    - The first `print("Correct Indentation")` executes because the `if True:` condition is met.
    - The `print("This ont print")` is skipped because it is inside an `if False:` block.
    - The `print("This will print")` executes because it is indented under the `if True:` block but is *outside* the `if False:` block.
    - The `print("Outside the if block")` executes because it has no indentation, meaning it is not part of any conditional block.
- **[Total Outputs]** In this specific example, three statements are printed to the console:
    1. `Correct Indentation`
    2. `This will print`
    3. `Outside the if block`

[00:19:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Summary of Syntax and Semantics

- **[Review of Covered Concepts]** The foundational elements of Python covered include:
    - Single-line and multi-line comments
    - Definitions and differences between syntax and semantics
    - Basic syntax rules (e.g., indentation, case sensitivity)
    - Variable definition and assignment
- **[Syntax vs. Semantics]**
    - **Syntax** refers to the set of rules that defines the correct arrangement of symbols and words to create a valid program.
    - **Semantics** refers to the actual meaning or interpretation of those symbols and commands—what the code is intended to do when it runs.
- **[Upcoming Topics]** The next steps in the learning progression will focus on:
    - Variables
    - Data Types
    - Operators

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

## Variables

![Introduction to Variables and Video Outline](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVXJHKNHAQFN6Z8N3XTE8K.jpg)
[00:00:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Definition]** Variables are fundamental elements in programming used to store data that can be referenced and manipulated within a program.
- **[Creation in Python]** Variables are created at the moment a value is assigned to them.
    - **[Automatic Declaration]** Python does not require an explicit declaration to reserve memory space; the declaration happens automatically during assignment.

### Video Outline: Variables

- Introduction to Variables
- Declaring and Assigning Variables
- Naming Conventions
- Understanding Variable Types
- Type Checking and Conversion
- Dynamic Typing
- Practical Examples and Common Errors

[00:00:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Declaring and Assigning Variables

- **[Assignment]** Variables are created by assigning a value to a name
    - For example, `a = 100` creates the variable `a` and assigns it the integer value `100`

```python
a = 100
```

- **[Flexibility]** Variables can hold various types of data, including:
        - Strings
        - Numerical values (integers and floating-point numbers)
- **[Jupyter Notebook Setup]** When starting a new notebook file, it is essential to ensure the correct kernel is selected to allow for proper code execution.

![Assigning a value to variable a in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVYCCD4EF7D5PFP86E94BY.jpg)
[00:00:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

![Selecting the kernel in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVYCCE7WAW0G61CAW0XH2C.jpg)
[00:01:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

[00:01:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Variable Assignment Examples

- **[Data Type Examples]** Different types of data can be assigned to variables using the `=` operator:
    - **Integer**: `age = 32`
    - **Float**: `height = 6.1`
    - **String**: `name = "Krish"`
    - **Boolean**: `is_student = True`

```python

# Examples of assigning different data types
age = 32
height = 6.1
name = "Krish"
is_student = True
```

![Examples of various variable assignments in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NVZ8R5QPFJ26CV4F5T37R6.jpg)
[00:02:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Upcoming Discussion: Naming Conventions]** The best practices and rules for how to name these variables (e.g., using underscores) will be covered next.

[00:02:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Printing Variables

- **[Displaying Values]** The `print()` function is used to output the contents of variables to the console

```python

# Declaring And Assigning Variables
age=32
height=6.1
name="Krish"
is_student=True

## printing the variables
print('age :',age)
```

![Printing a variable with a descriptive label](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW06XQ9JRQZJBPGA67XFER.jpg)
[00:02:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Customizing Output]** The `print()` function allows for different ways to display information by using parameters to control how values appear in the console.

#### The `print()` Function Parameters

![Documentation for the print function in VS Code](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW06XQSZVX641JHWHY4D3T.jpg)
[00:02:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Parameters]**
    - `values`: The objects to be printed
    - `sep`: A string inserted between values (defaults to a single space)
    - `end`: A string appended after the last value (defaults to a newline `\n`)
    - `file`: A file-like object where the output is sent (defaults to `sys.stdout`)
    - `flush`: A boolean indicating whether to forcibly flush the stream

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Printing Multiple Variables

- **[Combining Labels and Variables]** You can print descriptive strings alongside variable values by separating them with a comma in the `print()` function
    - The comma automatically inserts a space between the label and the value

```python

# Declaring And Assigning Variables
age=32
height=6.1
name="Krish"
is_student=True

## printing the variables
print('age :',age)
print('Height:',height)
print('Name:',name)
```

![Printing age, height, and name with labels](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW17NRRD3QGPPZGHYC7NTX.jpg)
[00:03:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Console Output]** When executed, the console displays the combined text and variable contents:

```text
age : 32
Height: 6.1
Name: Krish
```

![Console output for multiple print statements](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW17NSASW1CJM94AVW2QQB.jpg)
[00:03:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

[00:03:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Naming Conventions

- **[Descriptive Names]** Variable names should be descriptive to clearly convey their purpose
- **[Starting Characters]** A variable name must always start with:
    - A letter
    - An underscore (`_`)

```python

## Naming Conventions

## Variable names should be descriptive

## They must start with a letter or an underscore
```

![Rules for variable naming conventions in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW1YT3RMA6J4CSBHT113EC.jpg)
[00:04:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

[00:04:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Variable Naming Rules and Case Sensitivity

- **Allowed Characters**: Variable names can contain letters, numbers, and underscores (`_`).
- **Starting Character**: A name must always start with either a letter or an underscore; it cannot start with a number.
- **Case Sensitivity**: Variable names are case-sensitive (e.g., `myVar` and `myvar` are treated as two different variables).

[00:05:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Valid Variable Name Examples

- Examples of names that follow all Python rules:
    - `first_name = "Krish"`
    - `last_name = "Naik"`
- **[Why these are valid]**
    - They start with a letter
    - They contain only allowed characters: letters and underscores
    - They are descriptive

![Examples of valid variable names in a Python file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW3WN53GX89J98YB94M75K.jpg)
[00:05:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Note on numbers**: Numbers can be used within a variable name (e.g., `user_1`), but they cannot be the starting character.

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Invalid Variable Name Examples

- **Starting with a number**:
    - Attempting to define a variable like `2age = 30` results in a `SyntaxError: invalid decimal literal` because variable names cannot begin with a digit.

![SyntaxError for variable starting with a number](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW4WP1F7K2ABSV0GKKEEVD.jpg)
[00:06:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Using hyphens**:
    - Using a hyphen in a name, such as `first-name = "Krish"`, is invalid.
    - **[Why it fails]** Python interprets the hyphen as a subtraction operator, leading to the error `SyntaxError: cannot assign to expression here`.

![SyntaxError when using a hyphen in a variable name](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW4WP2FRRDDTKB21GZ34JG.jpg)
[00:06:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Other invalid characters**:
    - Symbols like the `@` rate symbol are also not permitted in variable names.

[00:06:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Additional Invalid Variable Name Examples

- **Using special symbols**:
    - Starting a variable name with an `@` symbol (e.g., `@name = "Krish"`) is invalid.
    - **[Result]** This triggers a `SyntaxError: invalid syntax`.

![SyntaxError for using @ symbol in a variable name](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW5PWJWC287A5Q0603SW26.jpg)
[00:06:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Case Sensitivity in Comparisons

- **Variable identity vs. Value equality**:
    - Because Python is case-sensitive, `name` and `Name` are entirely different entities.
    - Even if both variables hold the exact same string value, comparing the variable names themselves will reflect their distinct identities.

```python
name = "Krish"
Name = "Naik"

# Note: In the demonstration, the speaker compares the variables
name == Name
```

![Comparing two variables with different casing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW5PWJNTPPVDFKQSEMCAB7.jpg)
[00:07:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Result]** Comparing `name == Name` returns `False` because the variables are treated as distinct, even if their content were to be evaluated. (Note: In the specific demo, the values were different, but the core principle is that the variable names themselves are unique due to casing.)

[00:07:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Understanding Variable Types

- **Python is dynamically typed**
    - This means the type of a variable is determined at runtime
    - You do not need to explicitly declare the data type when assigning a value to a variable
- **Common Data Types**
    - `int` (integers)
    - `float` (floating-point numbers)
    - `str` (strings)
    - `bool` (booleans)

[00:08:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Demonstrating Dynamic Typing

Because Python is dynamically typed, the interpreter identifies the data type during execution based on the assigned value.

![Assigning different variable types in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW8GV5RDHJTSRH9ZBBFWRQ.jpg)
[00:09:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Variable Assignments and Types**:
    - `age = 25` is identified as an `int` (integer).
    - `height = 6.1` is identified as a `float` (floating-point number).
    - `name = "KRish"` is identified as a `str` (string).
    - `is_student = True` is identified as a `bool` (boolean).
- **Inspecting Types**:
    - You can use the `type()` function to check the class of a variable.

```python

# Example of checking a variable's type
print(type(age))
```

![Using the type() function to inspect a variable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW8GV6H7RWNBBEC73YNDAA.jpg)
[00:09:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Result]**
    - Running `print(type(age))` will output `<class 'int'>`, confirming that Python has correctly identified the variable as an integer at runtime.

[00:09:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Type Checking and Conversion

- **Type Checking**
    - You can use the `type()` function to find out which class a variable belongs to (i.e., its data type).
    - **[Example]**
        - If `height = 6.1`, calling `type(height)` will return `<class 'float'>`.
        - If `name = "Krish"`, calling `type(name)` will return `<class 'str'>`.

![Type checking variable types in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW8FDZFR45G34V8Z04B0X6.jpg)
[00:10:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Type Conversion (Type Casting)**
    - This refers to the ability to convert one data type into another (e.g., converting a float to an integer or a string to an integer).
    - The speaker introduces this as a key concept to be explored further.

[00:10:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Type Conversion (Type Casting)

Type conversion is the process of converting a value from one data type to another.

- **Converting Integer to String**:
    - You can use the `str()` function to cast a numeric value into a string.
    - **[Example]**

```python
age = 25

# Converting the integer 'age' to a string
      age_str = str(age)

      print(age)
      print(age_str)
      print(type(age_str))
```

![Using the str() function for type conversion in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NW9CSZZZF47E0D9Y0GDAMG.jpg)
[00:11:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Result]**
    - While `age` remains an `<class 'int'>`, the new variable `age_str` is recognized as an `<class 'str'>`.
    - This allows you to treat the number as text when necessary.

[00:11:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Limitations of Type Conversion

While Python allows for various types of conversion, it is not possible to convert every data type into every other type.

- **Successful Conversion (String to Integer)**:
    - If a string contains only numeric characters, it can be successfully cast to an `int`.
    - **[Example]**

```python
age = '25'
print(type(int(age)))
```

![Successful conversion of a numeric string to an integer](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWADD92D29HCV5W0G1C0A1.jpg)
[00:12:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

    - **[Result]**
        - `print(type(int(age)))` returns `<class 'int'>`.
- **Unsuccessful Conversion (Non-numeric String to Integer)**:
    - Attempting to convert a string that contains non-numeric text (like a name) into an integer will result in an error.
    - **[Example]**

```python
name = "Krish"
int(name)
```

![ValueError when attempting to convert a non-numeric string to an integer](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWADDA11V2TEAT5WV3WK2B.jpg)
[00:12:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

    - **[Result]**
        - This triggers a `ValueError: invalid literal for int() with base 10: 'Krish'` because the string contains characters that cannot be interpreted as a number.

[00:12:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Converting Floats to Integers

In addition to strings, floating-point numbers can also be converted to integers.

- **[Example]**
    - If a variable `height` is assigned a value of `5.11`, its type is `<class 'float'>`.
    - Using `int(height)` will convert this value into an integer.

```python
height = 5.11
print(type(height))
print(int(height))
```

![Converting a float to an integer in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWB8AZBC2S8CQPR3S0FQ7Q.jpg)
[00:13:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Result]**
    - The output of `int(height)` is `5`.
    - **[Note]** Python performs this conversion by truncating the decimal part (dropping everything after the decimal point) rather than rounding to the nearest whole number.

[00:13:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Bidirectional Type Conversion

Type conversion is not a one-way street; you can often convert a value back to its original type or another type entirely.

- **Converting Integer to Float**:
    - If you have an integer, you can cast it back to a float using the `float()` function.
    - **[Example]**

```python
height = 5
print(float(height))
```

![Converting an integer back to a float](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWC7JGSS69A8F5086AJM2E.jpg)
[00:13:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Result]**
    - Converting the integer `5` results in the float `5.0`.
- **Summary of the conversion cycle demonstrated**:
    - `float` $\rightarrow$ `int` (truncates decimal)
    - `int` $\rightarrow$ `float` (adds `.0`)

### Dynamic Typing in Python

Dynamic typing is a fundamental feature of Python where the type of a variable is determined by the value assigned to it, rather than being fixed at the time of declaration.

- **Variable Reassignment and Type Changes**:
    - Because Python is dynamically typed, a single variable name can be reassigned to a value of a completely different data type during the execution of a program.

```python
var = 10
print(var, type(var))
```

![Demonstrating dynamic typing by reassigning a variable](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWC7JGZZZG1BYVXMJPFSKD.jpg)
[00:14:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

[00:14:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Continuous Type Reassignment in Dynamic Typing

Because of dynamic typing, the type of a variable is not fixed. You can change the value and the type of a variable at any point during execution.

- **[Process]**
    - A variable can start as an `int`.
    - It can then be reassigned to a `str`.
    - It can finally be reassigned to a `float`.

```python

# Dynamic Typing Example
var = 10
print(var, type(var))

var = "Hello"
print(var, type(var))

var = 3.14
print(var, type(var))
```

![Demonstrating variable type changes through reassignment](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWD63RH9294G6T4CVWT64J.jpg)
[00:15:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Key Takeaway]**
    - Python allows the type of a variable to change as the program executes, which provides significant flexibility during development.

[00:15:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Summary of Dynamic Typing Demonstration

As demonstrated, the variable `var` successfully transitioned through multiple types during a single execution block.

![Output of dynamic type reassignment in Jupyter](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWE2CAYQAQ6DQXMWX2XSYY.jpg)
[00:15:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Execution Results**:
    - `10 <class 'int'>`
    - `Hello <class 'str'>`
    - `3.14 <class 'float'>`

---

### The `input()` Function

The `input()` function is used to capture data provided by a user during the program's execution, making the application interactive.

- **Purpose**:
    - It allows the program to pause and wait for the user to type a value.
- **[Example]**

```python
age = input("What is the age?")
print(age)
```

![Using the input function to capture user data](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWE2CA339WT8EMEJVY4Q9E.jpg)
[00:16:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

[00:16:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Default Behavior]**
    - When a user provides input via the `input()` function, the data is captured as a `str` (string) type, regardless of whether they type numbers.

```python

# Input returns a string
age = input("What is the age?")
print(age, type(age))
```

![Input function returns age as a string](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWEYHJDECMRVBM16VME34X.jpg)
[00:16:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Type Conversion with Input]**
    - Because the input is a string, you must convert it if you need to use it as a different type (like an integer or a float).
    - This can be done by nesting the `input()` function inside a conversion function.

```python

# Converting input to an integer immediately
age = int(input("What is the age?"))
print(age, type(age))
```

![Converting input to an integer using int()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWEYHKV91PGRRWBH5X7PFT.jpg)
[00:17:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Summary of conversion patterns**:
    - `int(input(...))` $\rightarrow$ Converts user input to an integer.
    - `float(input(...))` $\rightarrow$ Converts user input to a float.

[00:17:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Simple Calculator Example

A practical implementation of user input and arithmetic operations to perform basic math.

![Simple calculator code in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWFXPRP1MPK5SFN5N7E621.jpg)
[00:17:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

```python

### Simple calculator
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

sum = num1 + num2
difference = num1 - num2
product = num1 * num2
quotient = num1 / num2

print("Sum:", sum)
print("Difference:", difference)
print("Product:", product)
print("Quotient:", quotient)
```

- **Functionality**:
    - Captures two numbers from the user using `float(input(...))` to ensure decimal values can be processed.
    - Performs the following operations:
        - **Addition**: `num1 + num2`
        - **Subtraction**: `num1 - num2`
        - **Multiplication**: `num1 * num2`
        - **Division**: `num1 / num2`
    - Displays the results using `print()` statements.

![Calculator execution output showing math results](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWFXPR85X3TBBC20GA0DAF.jpg)
[00:18:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Execution Example**:
    - Input 1: `56`
    - Input 2: `10` (approximate based on output)
    - **Results**:
        - Sum: `66.0`
        - Difference: `46.0`
        - Product: `560.0`
        - Quotient: `5.6`

[00:18:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Upcoming Topics

- **Data Types**
    - A more in-depth discussion on the various types of data Python handles.
- **Operators**
    - Exploring the different operators used to perform operations on data.

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

## Data Types

![Definition and importance of data types](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWH86RM54P568DD4B9AY09.jpg)
[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

- **Definition**:
    - Data types are a classification of data
    - They tell the compiler or interpreter how the programmer intends to use the data
    - They determine the type of operations that can be performed on the data, the values the data can take, and the amount of memory needed to store the data
- **Video Outline**:
    - Introduction to data types and their importance in programming
    - **Basic Data Types**:
        - Integer
        - Floating point number
        - Strings
        - Booleans
    - **Advanced Data Types**:
        - Lists
        - Tuples
        - Sets
        - Dictionaries
    - Data type operations
    - Type conversion and practical examples

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

### Importance of Data Types in Programming

![Importance of data types and their role in programming](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWJ7AJXYHKT6932RREGJHY.jpg)
[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

- **Memory Management**:
    - Different data types require different amounts of memory to store information
    - For example, an integer might use 8 bits while a float might use 16 bits
- **Efficiency and Reliability**:
    - Ensures data is stored in an efficient way
    - Helps in performing correct operations on the data
    - Proper use can prevent errors and bugs in the program

### Basic Data Types

- **Integers**

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

### Integers

- **Example Implementation**
    - Creating an integer variable and checking its type using `type()`

![Integer example in a Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWK11B9RP1AAKYXR2YNEZQ.jpg)
[00:02:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

```python

# Integer Example
  age = 35
  type(age)
```

    - The output of `type(age)` is `int`
- **[Note]** While variables and integers were introduced previously, they are revisited here within the context of exploring specific data types and their behaviors.

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

### Floating Point Numbers

![Floating point data type example in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWM1Y3WPHAXYFXXE92A344.jpg)
[00:03:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

- **Definition**:
    - Represents numbers with decimal points (floating point numbers)
- **Example Implementation**
    - Assigning a decimal value to a variable and checking its type

```python

# Floating point datatype
height = 5.11
print(height)
print(type(height))
```

- The output of `print(height)` is `5.11`
- The output of `print(type(height))` is `<class 'float'>`

### Strings

- The speaker introduces strings as the next data type to be discussed.

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

- **Definition**:
    - A data type used to represent text
- **Example Implementation**
    - Assigning a text value to a variable and checking its type

![String datatype example in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWMZRT4WP1PTTWW3D8AXVT.jpg)
[00:04:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

```python

# string datatype example
name = "Krish"
print(name)
print(type(name))
```

- The output of `print(name)` is `Krish`
- The output of `print(type(name))` is `<class 'str'>`

### Booleans

- **Definition**:
    - A data type that represents one of two values: `True` or `False`
- **Example Implementation**
    - Directly assigning a boolean value to a variable

![Boolean datatype example in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWMZRT5HZNQ6ER4W6YWDM1.jpg)
[00:04:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

```python

# boolean datatype
True
type(True)
```

- The output of `type(True)` is `<class 'bool'>`
- **[Note]** Detailed operations for booleans (and other data types) will be covered in the upcoming tutorial on operators.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

### Boolean Assignment Methods

- **Direct Assignment**
    - Assigning a Boolean value directly to a variable name.
    - **Example Implementation**

![Direct Boolean assignment in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWNTS37GHTXH9XA4G1J3AQ.jpg)
[00:05:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

```python

# boolean datatype
is_true = True
type(is_true)
```

- The output of `type(is_true)` is `<class 'bool'>`
- **Using the&#32;`bool()`&#32;Constructor**
    - Using the built-in `bool()` function to define a Boolean value.
    - **Example Implementation**

![Using the bool() constructor in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWNTS3XCBD9PZAQA4KXDV7.jpg)
[00:05:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

```python

# boolean datatype
is_true = bool()
print(is_true)
```

- Calling `bool()` without arguments results in `False` by default.
- The output of `print(is_true)` is `False`.
- **[Note]** The `bool()` function can be used to convert other data types into Booleans, which will be explored in more detail later.

[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

### Boolean Comparison Results

- **Comparison Operations**:
    - Comparing two values using the equality operator (`==`) results in a Boolean value.
    - **Example Implementation**

![Boolean comparison in Jupyter notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWQ3FC130ZJ7E1HV9XYF2P.jpg)
[00:06:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

```python
a=10
b=10
type(a==b)
```

- The output of `type(a==b)` is `<class 'bool'>` because the expression `a==b` evaluates to `True`.

### Common Errors

- The speaker begins to introduce the topic of common errors encountered in Python programming.

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

### Type Mismatch Errors

- **TypeError**: Occurs when an operation is performed on incompatible data types.
    - **Example Implementation**

![Attempting to add an integer to a string](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWQQYY9MGFZX3X8YJ8EPR6.jpg)
[00:07:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

```python

# common errors
result="Hello" + 5
```

- **Error Details**:
        - Attempting to add an integer (`5`) to a string (`"Hello"`) results in a `TypeError`.
        - The error message indicates: `TypeError: can only concatenate str (not "int") to str`.
- **Resolving with Typecasting**:
        - To fix this, the integer must be converted to a string using the `str()` function so that the concatenation is valid.

```python

# Fixing the error with typecasting
result = "Hello" + str(5)
print(result)
```

[00:07:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

### Resolving Type Mismatch Errors

- **The Power of Typecasting**:
    - Typecasting allows you to convert one data type into another to make operations compatible.
    - In the case of concatenating a string and an integer, converting the integer to a string using `str()` fixes the error.
    - **Example Implementation**

![Successful concatenation using str() typecasting](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8NWRM13W2690WQ6TSBDSXQK.jpg)
[00:08:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

```python

# common errors
result = "Hello" + str(5)
print(result)
```

- The output of `print(result)` is `Hello5`.

### String Operations

- The speaker begins to introduce string-related functionality and methods.
- **[Upcoming]** Exploration of string properties and built-in methods (e.g., `.add`, `.append`, `.capitalize`).

[00:08:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047785#overview)

### Future Topics: Advanced Data and Methods

- **[Upcoming]** Exploration of various built-in methods for different data types:
    - **String Methods**: `casefold`, `center`, etc.
    - **Advanced Data Operations**: `clear`, `copy`, `count`, `difference`, `update` (to be covered when studying advanced data structures)
- **Learning Approach**: The focus remains on building a strong foundation with definitions and examples before progressing to more complex concepts.

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

---

← Previous · [Index](./Python-Prerequisites.md) · [Next →](./Python-Prerequisites-Part-02.md)
