---
title: "Course: Complete Agentic AI Bootcamp With LangGraph and Langchain | Udemy"
description: Learn to build real-world AI agents, multi-agent workflows, and autonomous apps with LangGraph and LangChain
author: Udemy
source: https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview
created: "2026-11-30"
tags:
  - hover-notes
  - udemy
transcript: "[[hover-notes-transcripts/Python-Prerequisites (transcript)|Transcript]]"
hovernotes-id: doc_2f5432be-52ac-4028-a0c7-a1db9172bb27
---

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

![Selecting Command Prompt in VS Code terminal menu](hover-notes-images/screenshot-01M8NTS6PJCG2HM9672937H8J2.jpg)
[00:02:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- The command used to create the environment is:

```bash
conda create -p venv python==3.12
```

![Typing conda create command in terminal](hover-notes-images/screenshot-01M8NTS6PJN1DXMC3046YNXJE8.jpg)
[00:02:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:02:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Executing the Conda Command

- Breakdown of the command `conda create -p venv python==3.12`:
    - `conda create`: The base command to initialize a new environment
    - `-p venv`: Specifies the path and name of the environment (in this case, `venv`)
    - `python==3.12`: Instructs Conda to install specifically version 3.12 of Python
- **[Why use 3.12?]** While this series uses 3.12 to cover recent features, different projects may require different versions
    - For example, deep learning or machine learning projects might require specific older versions to ensure compatibility with available open-source packages

![Conda environment creation command in VS Code terminal](hover-notes-images/screenshot-01M8NTT9W2XKEVDHN38KPA4DET.jpg)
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

![File explorer showing the directory structure of the venv environment](hover-notes-images/screenshot-01M8NTV2Y36QD8VWGFQ23Z5679.jpg)
[00:03:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:03:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Activating the Conda Environment

- To start using the created environment, it must be activated in the terminal
- **[How?]** Use the `conda activate` command followed by the path to the environment folder

```bash
conda activate E:\UDemy Final\python\venv
```

![Activating the venv environment in the terminal](hover-notes-images/screenshot-01M8NTW34PXRWW670BZ7DS52ER.jpg)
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

![Creating a simple app.py script to test Python execution](hover-notes-images/screenshot-01M8NTW34QKK6MHZSFJRAF1MWJ.jpg)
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

![Executing app.py in the terminal](hover-notes-images/screenshot-01M8NTX0QXGZX6YVJ3VT0XXW09.jpg)
[00:05:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- Upon execution, the terminal returns the result of the operation (e.g., `2` for `print(1 + 1)`)

### Project Organization

- As the series progresses, it is helpful to organize files into specific folders to keep the workspace clean
- **[Example]** Creating a folder named `1-Python Basics` to house subsequent Jupyter notebooks or `.py` files

![Creating a Python Basics folder in the explorer](hover-notes-images/screenshot-01M8NTX0QY5ZHW57GKEPNQ6J99.jpg)
[00:05:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:05:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Working with Jupyter Notebooks in VS Code

- VS Code allows for the internal execution of Jupyter notebook files (`.ipynb`)
    - These function similarly to the notebooks used in Anaconda
- **[How?]** To use a notebook with a specific environment:
    1. Create a new file with the `.ipynb` extension (e.g., `test.ipynb`)
    2. When prompted with "Detecting Kernels", click on the kernel selection option
    3. Select the desired Python environment from the list (e.g., the `venv` environment)

![Selecting the venv Python environment as a kernel](hover-notes-images/screenshot-01M8NTXZ3SXWG3MA0ZRX5R27DA.jpg)
[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- Selecting the correct kernel ensures the notebook uses the specific libraries and Python version installed in your virtual environment

[00:06:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Using Jupyter Notebooks in VS Code

- **Selecting the Kernel**
    - When prompted to detect kernels, choose the specific environment created for the project (e.g., `venv (Python 3.12.0)`) to ensure the notebook uses the correct interpreter and libraries.

![Kernel selection menu in VS Code](hover-notes-images/screenshot-01M8NTYVPXDW3K6Q03FWQT07VQ.jpg)
[00:06:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- **Notebook Cell Types**
    - Jupyter notebooks consist of different types of cells used for different purposes:
        - **Code Cells**: Used for writing and executing actual Python code.
        - **Markdown Cells**: Used for writing text, comments, and documentation to explain the code.
- **Executing Cells**
    - To run the content of a cell (whether it is code or markdown), use the keyboard shortcut:
        - `Shift + Enter`
    - This executes the current cell and moves the focus to the next one.

![Difference between Code and Markdown cells in a notebook](hover-notes-images/screenshot-01M8NTYVPYBCGEJWSN2VXZG9TP.jpg)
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

![Error message regarding missing ipykernel package in Jupyter notebook](hover-notes-images/screenshot-01M8NTZTD3R7JQ39156VPK194K.jpg)
[00:07:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- **[How to fix?]** Install the package into the specific environment using the command provided in the error message:

```bash
conda install -p E:\UDemy Final\python\venv ipykernel --update-deps --force-reinstall
```

![Terminal command to install ipykernel into the venv environment](hover-notes-images/screenshot-01M8NTZTD3K1ENWGTYB5QK70ET.jpg)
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

![Installing ipykernel package in the terminal](hover-notes-images/screenshot-01M8NV0R12FPDS22NG7FKF5E9R.jpg)
[00:07:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:08:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Managing Dependencies with `requirements.txt`

- A `requirements.txt` file can be used to maintain a list of all packages required for a project
    - This makes it easy to install multiple packages at once rather than one by one
    - **[Future use]** Packages like `pandas` and `numpy` can be added to this list as the project progresses

![Creating a requirements.txt file with ipykernel listed](hover-notes-images/screenshot-01M8NV1MCNXD86HP8RS7PBBNN4.jpg)
[00:08:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

```text
ipykernel
```

- **[Benefit]** By running the installation from this file, you ensure that the environment has every dependency needed to run the code.

### Successful Kernel Connection

- After installing the necessary packages, the Jupyter notebook can successfully connect to the kernel
- Once connected, code cells can be executed and will produce the expected output

![Executing code in Jupyter notebook after ipykernel installation](hover-notes-images/screenshot-01M8NV1MCNWTXVE8XV07RQFJJ2.jpg)
[00:08:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:09:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

### Executing Code in Jupyter vs. Python Scripts

- **Executing Jupyter Notebook Cells**
    - To run the code within a selected cell, use the keyboard shortcut: `Shift + Enter`
    - The notebook relies on the connected kernel to process and display the output

![Executing a code cell in a Jupyter notebook](hover-notes-images/screenshot-01M8NV2GK26H6YBYRZS0QBYASX.jpg)
[00:09:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

- **Executing Standard Python (.py) Files**
    - Unlike notebooks, `.py` files do not require a kernel to run
    - They are executed directly in the terminal using the `python` command
    - **[Example]** To run a file named `app.py`, use:

```bash
python app.py
```

    - This works because the terminal environment is already set up with the active Conda environment

![Terminal showing successful package installation and environment path](hover-notes-images/screenshot-01M8NV2GK2D6BAS293N4CBFQ4G.jpg)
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

![Contents of the requirements.txt file](hover-notes-images/screenshot-01M8NV3F1Q86Z67ZQ1YGRMTSEN.jpg)
[00:10:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047743#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

## Syntax and Semantics in Python

![Video outline for Syntax and Semantics in Python](hover-notes-images/screenshot-01M8NV4GZTAA0742PMRH7NVN2B.jpg)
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

![Definition of syntax and semantics in a notebook](hover-notes-images/screenshot-01M8NV5ECA1XZSS4RVX03NYDH8.jpg)
[00:01:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:02:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Basic Syntax Rules in Python

#### Single-line Comments

- Use the double hash symbol (`##`) to create a single-line comment in a coding cell
    - Comments are used to write notes or explanations within the code that are not executed by the program

#### Case Sensitivity

- Python is a case-sensitive language

![Python code cell showing comments and case sensitivity heading](hover-notes-images/screenshot-01M8NV7AQA0MKGEKT95Q9K1TW1.jpg)
[00:02:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

#### Multi-line Comments

- Use triple quotes (`'''` or `"""`) to create comments that span multiple lines
    - This allows for writing longer descriptions or notes across several lines of code

![Example of single-line and multi-line comments in a Python file](hover-notes-images/screenshot-01M8NV8GCP2RKPJSF3R97EVJBR.jpg)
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

![Multi-line comments in a .py file](hover-notes-images/screenshot-01M8NVAGR69QB322NABAG89W4W.jpg)
[00:03:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:04:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Case Sensitivity in Python

- Python is a case-sensitive language
    - This means that the capitalization of letters matters when naming variables or identifiers
- **[Example of Case Sensitivity]**
    - Defining a variable as `name` and then attempting to call it using `Name` will result in a `NameError` because Python views them as two distinct, unrelated names.

![Demonstration of NameError due to case sensitivity](hover-notes-images/screenshot-01M8NVA1J38PP5C52SPDYSMXGE.jpg)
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

![Python NameError triggered by incorrect variable casing](hover-notes-images/screenshot-01M8NVA1J3PV15TM1S1NZ9CKMY.jpg)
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

![Definition of indentation in a Markdown cell](hover-notes-images/screenshot-01M8NVD3S3W0H7W2TPHS50TS2D.jpg)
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

![Starting an if condition in a code cell](hover-notes-images/screenshot-01M8NVDW8KYBGZ88755Z0VF3NA.jpg)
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

![Code block showing an if statement and indented print functions](hover-notes-images/screenshot-01M8NVEN5QT8JFVWBMM74BADFN.jpg)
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

![Python code block showing indentation and output comparison](hover-notes-images/screenshot-01M8NVFH9QF3D8HVNZYCHJ2MSQ.jpg)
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

![Executing a code cell with a single-line comment](hover-notes-images/screenshot-01M8NVGSMTXB1FHBSTCYKRSYG1.jpg)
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

![Implementing line continuation with a backslash](hover-notes-images/screenshot-01M8NVHPSR5KHSTJV3E8H0TCCY.jpg)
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

![Introduction to multiple statements on a single line](hover-notes-images/screenshot-01M8NVJ8TFDX1E9YFNYPRX3K9B.jpg)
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

![Executing multiple statements on one line using semicolons](hover-notes-images/screenshot-01M8NVK74Y4F5J93ZZZ5KJ6NXJ.jpg)
[00:12:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

- **[Execution Result]** In the example above, three distinct actions occur on one line: assigning `x`, assigning `y`, and calculating `z`. Running the code correctly outputs `15`.

---

### Semantics

[00:12:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Understanding Semantics in Python

- **[Variable Assignment]** The process of assigning a value to a name (variable)
    - Unlike many other programming languages, Python does not require you to define the data type beforehand (e.g., you don't need to specify `int age` or `float age`)
    - **[Dynamic Typing]** The Python kernel automatically understands the data type during runtime based on the value being assigned

![Demonstrating variable assignment and automatic type detection](hover-notes-images/screenshot-01M8NVM4YHPMP6H017CHFBCADX.jpg)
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

![Using type() to inspect variable types in a Jupyter notebook](hover-notes-images/screenshot-01M8NVN1YX7CZSBGBKBHQ5CSC0.jpg)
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

![Output showing int and str types for age and name](hover-notes-images/screenshot-01M8NVN1YX3JAEXXA3W7FFH6G1.jpg)
[00:14:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

[00:14:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

### Type Inference and Dynamic Typing

- **[Type Inference]** The process where Python automatically detects and assigns a data type to a variable at runtime
    - This occurs because the kernel observes the value being assigned to a name
    - Example: assigning `10` to a variable causes Python to infer it as an `int` type

![Demonstrating type inference in a Jupyter notebook](hover-notes-images/screenshot-01M8NVNYQEDS4SYCAMSWJDGPFZ.jpg)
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

![Code causing an IndentationError in a Jupyter notebook](hover-notes-images/screenshot-01M8NVQSBEP2WATBMNJ97XQNH7.jpg)
[00:16:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047769#overview)

```python
age = 32
if age > 30:
print(age)
```

- **[Error Message]** `IndentationError: expected an indented block after 'if' statement on line 2`

![IndentationError output in VS Code](hover-notes-images/screenshot-01M8NVQSBEP1FJNTF6HMAJG721.jpg)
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

![NameError caused by an undefined variable](hover-notes-images/screenshot-01M8NVRPZQS495SFZF85SXJG4H.jpg)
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

![Nested if statements in a Jupyter notebook](hover-notes-images/screenshot-01M8NVTHM0F6ME3WCKPAE0VWPC.jpg)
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

![Code block demonstrating nested if statements and execution flow](hover-notes-images/screenshot-01M8NVVEVSRMV6EWH1RPEWE7XX.jpg)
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

![Introduction to Variables and Video Outline](hover-notes-images/screenshot-01M8NVXJHKNHAQFN6Z8N3XTE8K.jpg)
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

![Assigning a value to variable a in a Jupyter notebook](hover-notes-images/screenshot-01M8NVYCCD4EF7D5PFP86E94BY.jpg)
[00:00:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

![Selecting the kernel in a Jupyter notebook](hover-notes-images/screenshot-01M8NVYCCE7WAW0G61CAW0XH2C.jpg)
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

![Examples of various variable assignments in a Jupyter notebook](hover-notes-images/screenshot-01M8NVZ8R5QPFJ26CV4F5T37R6.jpg)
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

![Printing a variable with a descriptive label](hover-notes-images/screenshot-01M8NW06XQ9JRQZJBPGA67XFER.jpg)
[00:02:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Customizing Output]** The `print()` function allows for different ways to display information by using parameters to control how values appear in the console.

#### The `print()` Function Parameters

![Documentation for the print function in VS Code](hover-notes-images/screenshot-01M8NW06XQSZVX641JHWHY4D3T.jpg)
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

![Printing age, height, and name with labels](hover-notes-images/screenshot-01M8NW17NRRD3QGPPZGHYC7NTX.jpg)
[00:03:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Console Output]** When executed, the console displays the combined text and variable contents:

```text
age : 32
Height: 6.1
Name: Krish
```

![Console output for multiple print statements](hover-notes-images/screenshot-01M8NW17NSASW1CJM94AVW2QQB.jpg)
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

![Rules for variable naming conventions in Python](hover-notes-images/screenshot-01M8NW1YT3RMA6J4CSBHT113EC.jpg)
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

![Examples of valid variable names in a Python file](hover-notes-images/screenshot-01M8NW3WN53GX89J98YB94M75K.jpg)
[00:05:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Note on numbers**: Numbers can be used within a variable name (e.g., `user_1`), but they cannot be the starting character.

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Invalid Variable Name Examples

- **Starting with a number**:
    - Attempting to define a variable like `2age = 30` results in a `SyntaxError: invalid decimal literal` because variable names cannot begin with a digit.

![SyntaxError for variable starting with a number](hover-notes-images/screenshot-01M8NW4WP1F7K2ABSV0GKKEEVD.jpg)
[00:06:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Using hyphens**:
    - Using a hyphen in a name, such as `first-name = "Krish"`, is invalid.
    - **[Why it fails]** Python interprets the hyphen as a subtraction operator, leading to the error `SyntaxError: cannot assign to expression here`.

![SyntaxError when using a hyphen in a variable name](hover-notes-images/screenshot-01M8NW4WP2FRRDDTKB21GZ34JG.jpg)
[00:06:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Other invalid characters**:
    - Symbols like the `@` rate symbol are also not permitted in variable names.

[00:06:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Additional Invalid Variable Name Examples

- **Using special symbols**:
    - Starting a variable name with an `@` symbol (e.g., `@name = "Krish"`) is invalid.
    - **[Result]** This triggers a `SyntaxError: invalid syntax`.

![SyntaxError for using @ symbol in a variable name](hover-notes-images/screenshot-01M8NW5PWJWC287A5Q0603SW26.jpg)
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

![Comparing two variables with different casing](hover-notes-images/screenshot-01M8NW5PWJNTPPVDFKQSEMCAB7.jpg)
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

![Assigning different variable types in a Jupyter notebook](hover-notes-images/screenshot-01M8NW8GV5RDHJTSRH9ZBBFWRQ.jpg)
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

![Using the type() function to inspect a variable](hover-notes-images/screenshot-01M8NW8GV6H7RWNBBEC73YNDAA.jpg)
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

![Type checking variable types in a Jupyter notebook](hover-notes-images/screenshot-01M8NW8FDZFR45G34V8Z04B0X6.jpg)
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

![Using the str() function for type conversion in a Jupyter notebook](hover-notes-images/screenshot-01M8NW9CSZZZF47E0D9Y0GDAMG.jpg)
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

![Successful conversion of a numeric string to an integer](hover-notes-images/screenshot-01M8NWADD92D29HCV5W0G1C0A1.jpg)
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

![ValueError when attempting to convert a non-numeric string to an integer](hover-notes-images/screenshot-01M8NWADDA11V2TEAT5WV3WK2B.jpg)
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

![Converting a float to an integer in a Jupyter notebook](hover-notes-images/screenshot-01M8NWB8AZBC2S8CQPR3S0FQ7Q.jpg)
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

![Converting an integer back to a float](hover-notes-images/screenshot-01M8NWC7JGSS69A8F5086AJM2E.jpg)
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

![Demonstrating dynamic typing by reassigning a variable](hover-notes-images/screenshot-01M8NWC7JGZZZG1BYVXMJPFSKD.jpg)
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

![Demonstrating variable type changes through reassignment](hover-notes-images/screenshot-01M8NWD63RH9294G6T4CVWT64J.jpg)
[00:15:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Key Takeaway]**
    - Python allows the type of a variable to change as the program executes, which provides significant flexibility during development.

[00:15:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Summary of Dynamic Typing Demonstration

As demonstrated, the variable `var` successfully transitioned through multiple types during a single execution block.

![Output of dynamic type reassignment in Jupyter](hover-notes-images/screenshot-01M8NWE2CAYQAQ6DQXMWX2XSYY.jpg)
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

![Using the input function to capture user data](hover-notes-images/screenshot-01M8NWE2CA339WT8EMEJVY4Q9E.jpg)
[00:16:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

[00:16:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Default Behavior]**
    - When a user provides input via the `input()` function, the data is captured as a `str` (string) type, regardless of whether they type numbers.

```python

# Input returns a string
age = input("What is the age?")
print(age, type(age))
```

![Input function returns age as a string](hover-notes-images/screenshot-01M8NWEYHJDECMRVBM16VME34X.jpg)
[00:16:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **[Type Conversion with Input]**
    - Because the input is a string, you must convert it if you need to use it as a different type (like an integer or a float).
    - This can be done by nesting the `input()` function inside a conversion function.

```python

# Converting input to an integer immediately
age = int(input("What is the age?"))
print(age, type(age))
```

![Converting input to an integer using int()](hover-notes-images/screenshot-01M8NWEYHKV91PGRRWBH5X7PFT.jpg)
[00:17:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

- **Summary of conversion patterns**:
    - `int(input(...))` $\rightarrow$ Converts user input to an integer.
    - `float(input(...))` $\rightarrow$ Converts user input to a float.

[00:17:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047777#overview)

### Simple Calculator Example

A practical implementation of user input and arithmetic operations to perform basic math.

![Simple calculator code in Python](hover-notes-images/screenshot-01M8NWFXPRP1MPK5SFN5N7E621.jpg)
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

![Calculator execution output showing math results](hover-notes-images/screenshot-01M8NWFXPR85X3TBBC20GA0DAF.jpg)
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

![Definition and importance of data types](hover-notes-images/screenshot-01M8NWH86RM54P568DD4B9AY09.jpg)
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

![Importance of data types and their role in programming](hover-notes-images/screenshot-01M8NWJ7AJXYHKT6932RREGJHY.jpg)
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

![Integer example in a Jupyter notebook](hover-notes-images/screenshot-01M8NWK11B9RP1AAKYXR2YNEZQ.jpg)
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

![Floating point data type example in Jupyter notebook](hover-notes-images/screenshot-01M8NWM1Y3WPHAXYFXXE92A344.jpg)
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

![String datatype example in Jupyter notebook](hover-notes-images/screenshot-01M8NWMZRT4WP1PTTWW3D8AXVT.jpg)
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

![Boolean datatype example in Jupyter notebook](hover-notes-images/screenshot-01M8NWMZRT5HZNQ6ER4W6YWDM1.jpg)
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

![Direct Boolean assignment in Jupyter notebook](hover-notes-images/screenshot-01M8NWNTS37GHTXH9XA4G1J3AQ.jpg)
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

![Using the bool() constructor in Jupyter notebook](hover-notes-images/screenshot-01M8NWNTS3XCBD9PZAQA4KXDV7.jpg)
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

![Boolean comparison in Jupyter notebook](hover-notes-images/screenshot-01M8NWQ3FC130ZJ7E1HV9XYF2P.jpg)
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

![Attempting to add an integer to a string](hover-notes-images/screenshot-01M8NWQQYY9MGFZX3X8YJ8EPR6.jpg)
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

![Successful concatenation using str() typecasting](hover-notes-images/screenshot-01M8NWRM13W2690WQ6TSBDSXQK.jpg)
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

## Introduction to Operators

- Operators are used to perform various types of operations in Python
    - This includes mathematical operations
    - This includes logical operations
- **[Why use them?]** Because writing any functional Python code requires the ability to manipulate data and evaluate conditions through these operations.

### Video Roadmap: Operators

![Video outline for Python operators](hover-notes-images/screenshot-01M8NWTN5SHXHARW51RK89NV7M.jpg)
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

![Arithmetic operation code in Jupyter notebook](hover-notes-images/screenshot-01M8NWVJEKCC054WAR6YECA8EJ.jpg)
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

![Implementing various arithmetic operations in a Jupyter notebook](hover-notes-images/screenshot-01M8NWWF1W5GRXWZ2T34X7A7NC.jpg)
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

![Implementing modulus and exponentiation in a Jupyter notebook](hover-notes-images/screenshot-01M8NWXANCJ0BRM28SVQTB29GJ.jpg)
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

![Printing multiple arithmetic results in a Jupyter notebook](hover-notes-images/screenshot-01M8NWYAVB2AWX09BXT2SZY5MP.jpg)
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

![Comparison of standard division and floor division outputs](hover-notes-images/screenshot-01M8NWZB4PGHECYFF0PHV3R8PT.jpg)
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

![Setting up equality comparison in Jupyter notebook](hover-notes-images/screenshot-01M8NX08TH9KG7SM504NCQ06CN.jpg)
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

![String equality comparison showing case sensitivity](hover-notes-images/screenshot-01M8NX11TEH01NZ9K64Q87SBKW.jpg)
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

![Not equal to comparison with different casing](hover-notes-images/screenshot-01M8NX1YCXGJFM1Q3EC0HJ4A7T.jpg)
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

![Greater than comparison returning False](hover-notes-images/screenshot-01M8NX2WAVX9HV8VMF6YT9BXN6.jpg)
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

![Greater than or equal to comparison returning True](hover-notes-images/screenshot-01M8NX3XTG6BS77BF621Y3RA5A.jpg)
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

![Less than or equal to comparison with 44 and 45 returning True](hover-notes-images/screenshot-01M8NX4T8EV0ZGP4AC1PEH9P7S.jpg)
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

![Executing 'and' operation with two True values](hover-notes-images/screenshot-01M8NX6N3Z1HK0XK9SFA8CS3YG.jpg)
[00:13:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

```python

# And, Not, OR
X=True
Y=False

result = X and Y
print(result)
```

![Executing 'and' operation where one value is False](hover-notes-images/screenshot-01M8NX6N40MZ5NS05C96N2NW5H.jpg)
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

![Executing 'and' operation where both values are False](hover-notes-images/screenshot-01M8NX7JY0XAGHH4XCDFK34XHD.jpg)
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

![Final output of arithmetic operations in Jupyter notebook](hover-notes-images/screenshot-01M8NX8KKBDBMABERMPH70X60F.jpg)
[00:16:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047795#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

## Control Flow

Control flow is a new major topic in Python that follows the study of variables, data types, and operators.

- It encompasses two main concepts:
    - Conditional statements
    - Loops

### Conditional Statements Roadmap

![Video outline for conditional statements](hover-notes-images/screenshot-01M8NX9VN618DCJ917GT2C87D6.jpg)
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

![Implementing an if statement with indentation](hover-notes-images/screenshot-01M8NXBK169V6A8BMN4D3EBW3T.jpg)
[00:02:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Execution Flow Example**:
    - The condition `age >= 18` is evaluated
    - Since `age` is 20, the condition is `True`
    - The indented `print` statement executes, resulting in the output: `You are allowed to vote in the elections`

```text
You are allowed to vote in the elections
```

![Output of the if statement execution](hover-notes-images/screenshot-01M8NXBK16XYBQWMXK81NRJB64.jpg)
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

![Explanation of the else statement functionality](hover-notes-images/screenshot-01M8NXDE8EB8ZFXZHW6NN56ZEH.jpg)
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

![Implementing an else statement to handle false conditions](hover-notes-images/screenshot-01M8NXEA2TXFD5QMFM7MTBWK6N.jpg)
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

![Introduction to the elif statement in Python](hover-notes-images/screenshot-01M8NXF8T53BFM9QDXDHHXYSQ9.jpg)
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

![Implementing multiple conditions with elif and else](hover-notes-images/screenshot-01M8NXG52S9DX89Z5BDCB45SN4.jpg)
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

![elif statement code block in Jupyter notebook](hover-notes-images/screenshot-01M8NXH5ETQCRMSPZ1ZGED3FFZ.jpg)
[00:08:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Example Walkthrough (Age 17)**:
    - **Initial State**: `age = 17`
    - **Step 1**: Check `if age < 13`. Since $$17 < 13$$ is `False`, the program skips the first print statement.
    - **Step 2**: Check `elif age < 18`. Since $$17 < 18$$ is `True`, the program executes the code block inside this `elif` statement.
    - **Result**: The output is `You are a teenager`

```text
You are a teenager
```

![Output of elif execution for age 17](hover-notes-images/screenshot-01M8NXH5ET2AWGC2TMMN240EF7.jpg)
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

![Markdown cell explaining nested conditional statements](hover-notes-images/screenshot-01M8NXJ2AF2WG67THPAVT3B9E9.jpg)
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

![Code implementing input and positive number check](hover-notes-images/screenshot-01M8NXJX0XCGPR8R1MZ1YM57DP.jpg)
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

![Nested conditional logic for positive even/odd numbers](hover-notes-images/screenshot-01M8NXKXT8A3DY0KSPYYBKTX24.jpg)
[00:11:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

- **Logic Flow**:
    - The outer `if num>=0:` block determines if the number is positive.
    - If the outer condition is `True`, the program enters the nested block to evaluate `if num%2==0:`.
    - The inner `else:` handles the case where the number is positive but not even (i.e., odd).
    - The outer `else:` handles the case where the initial condition (`num>=0`) was `False` (i.e., the number is negative).

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047807#overview)

### Refining Conditional Logic for Zero and Negative Numbers

![Refined conditional logic to include zero or negative check](hover-notes-images/screenshot-01M8NXMSYSHMYG6C02NGC6TSYP.jpg)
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

![Execution results for positive and negative inputs](hover-notes-images/screenshot-01M8NXNQA0G3A5V17AM9ABMYGC.jpg)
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

![Leap year determination using nested conditional statements](hover-notes-images/screenshot-01M8NXPK86SK5ZHCCQ3TND6MFP.jpg)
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

![Leap year nested conditional logic implementation](hover-notes-images/screenshot-01M8NXQK58CHEJ152RFHFND3R0.jpg)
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

![Completed leap year detection logic with else blocks](hover-notes-images/screenshot-01M8NXRCPD7013FP3MKSDHRM8V.jpg)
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

![Complete leap year detection code implementation](hover-notes-images/screenshot-01M8NXSE20J9VBY8E82HHN9BRY.jpg)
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

![Simple calculator code structure with user input and conditional logic](hover-notes-images/screenshot-01M8NXV636JXX9RVE4R7NES7TD.jpg)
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

![Ticket pricing logic based on age and student status](hover-notes-images/screenshot-01M8NXW49ZBG0QRXVDZBEF9B0S.jpg)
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

![Video outline for loops](hover-notes-images/screenshot-01M8NXX6KFWMXYH787W8XPN6KZ.jpg)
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

![for loop using range(5) to print numbers](hover-notes-images/screenshot-01M8NXY5ZGJQW9F3D36BH5FQ48.jpg)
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

![Documentation for range function and custom range execution](hover-notes-images/screenshot-01M8NXZ0RCK36GQ210VH3BPZZN.jpg)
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

![Range function syntax and parameters](hover-notes-images/screenshot-01M8NXZX8RJYPRZ6QVRSDF5J82.jpg)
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

![Output of for loop with step size 2](hover-notes-images/screenshot-01M8NY0VYKR0SRER7S5B5KG8BZ.jpg)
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

![Descending range sequence with step -1](hover-notes-images/screenshot-01M8NY1RVA7N5FZT11V5Q8FBEH.jpg)
[00:05:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **[Example:&#32;`range(10, 1, -2)`]**
    - Starts at `10` and decrements by `2` at each step
    - Produces the sequence: `10, 8, 6, 4, 2`

```python
for i in range(10, 1, -2):
    print(i)
```

![Descending range sequence with step -2](hover-notes-images/screenshot-01M8NY1RVB24Z56P79CRHFE8BZ.jpg)
[00:05:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Traversing Strings

- Strings are iterable data structures in Python
- This means you can use a `for` loop to traverse through a string and access each individual character one by one

```python

# strings
str="Krish Naik"
```

![Defining a string variable](hover-notes-images/screenshot-01M8NY1RVB4F81R9J6XPN19R2X.jpg)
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

![Traversing a string using a for loop](hover-notes-images/screenshot-01M8NY3G82ESV7Z5J6NMSHX3WH.jpg)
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

![Definition of a while loop in a code cell](hover-notes-images/screenshot-01M8NY3NN41FWKD8B2H43JEQQM.jpg)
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

![Implementing a while loop with an increment statement](hover-notes-images/screenshot-01M8NY4G12ERSJRAJ4MGNZ1S2G.jpg)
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

![Output of the while loop execution](hover-notes-images/screenshot-01M8NY4G1228Z1H5VYXNDHJCNT.jpg)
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

![While loop execution with count incrementing](hover-notes-images/screenshot-01M8NY5DV3R7Z0Z3TWE2VDQQ5B.jpg)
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

![Using modulo operator in a while loop condition](hover-notes-images/screenshot-01M8NY5DV32HYVXNAY23BM7Z6Q.jpg)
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

![While loop with modulo condition and increment](hover-notes-images/screenshot-01M8NY6CC1QJ6PFNATN41142FF.jpg)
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

![Definition of the break statement in code comments](hover-notes-images/screenshot-01M8NY7A095NDP3C5SGPZ41ETP.jpg)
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

![Using break statement in a for loop](hover-notes-images/screenshot-01M8NY85H7H86Q1Q9TH8WJ3F5W.jpg)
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

![Output of for loop with break at i=5](hover-notes-images/screenshot-01M8NY85H8HKN6PSHXS4GV5RWV.jpg)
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

![Implementation of the continue statement in a for loop](hover-notes-images/screenshot-01M8NY92MYKRANZAG0BFKS2BK0.jpg)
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

![Code implementing continue to print odd numbers](hover-notes-images/screenshot-01M8NYA3B1JWST5NPSG6812C6E.jpg)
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

![Code demonstrating the pass statement in a loop](hover-notes-images/screenshot-01M8NYBWBPEZRYWWW7QS0R375A.jpg)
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

![F-string implementation in a nested loop](hover-notes-images/screenshot-01M8NYDRHNGJE29KWBP101CYDX.jpg)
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

![Nested loop code implementation](hover-notes-images/screenshot-01M8NYEMR6583MPF3Y642M0GST.jpg)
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

![Output trace of the nested loop execution](hover-notes-images/screenshot-01M8NYEMR7QWXK7DF7789M1CR1.jpg)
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

![Exercise setup for calculating the sum of N natural numbers](hover-notes-images/screenshot-01M8NYFCGPRAPD2AFZAE7KNY3D.jpg)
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

![While loop implementation for sum of N natural numbers](hover-notes-images/screenshot-01M8NYGG1099K66Z1FDP4FZB67.jpg)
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

![Code structure for identifying prime numbers between 1 and 100](hover-notes-images/screenshot-01M8NYK81S96MX8Z2H18EWJEQQ.jpg)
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

![Logic for detecting prime numbers using break and else](hover-notes-images/screenshot-01M8NYMECNWAMVC28NCRCQYP3C.jpg)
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

![Prime number detection code implementation](hover-notes-images/screenshot-01M8NYN5X7AH29RQM2JEB0MK5Y.jpg)
[00:27:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

- **Program Output**
    - The code successfully identifies prime numbers in the range:
    - `2, 3, 5, 7, 11, 13, 17, 19, 23, 29, ...`

![Output of prime number detection program](hover-notes-images/screenshot-01M8NYN5X7TRF8W7J4XATFX15E.jpg)
[00:26:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

[00:27:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047817#overview)

### Conclusion: The Power of Loops

- Loops are highly powerful constructs in Python
    - They allow for the execution of a code block multiple times
    - By combining `for` and `while` loops with control statements like `break`, `continue`, and `pass`, you can efficiently handle a wide range of programming tasks.

![Summary of the power of Python loops](hover-notes-images/screenshot-01M8NYNSTZNDSVT2RPBSP92GHJ.jpg)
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

## Data Structures: Lists

Python utilizes several common data structures to manage data, including:

- Lists
- Tuples
- Sets
- Dictionaries

### Introduction to Lists

![Introduction to Lists and Video Outline](hover-notes-images/screenshot-01M8NYQ0NXEYQYJS0173AD1YZT.jpg)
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

![Introduction to Lists properties](hover-notes-images/screenshot-01M8NYQY21T0T9QMFDYT18B6D4.jpg)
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

![Initializing and checking the type of an empty list](hover-notes-images/screenshot-01M8NYQY21J10CSK8Y2NYX2HRW.jpg)
[00:01:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Populating Lists

Lists can be populated with multiple elements of various types by placing them inside square brackets, separated by commas.

#### Example: List of Names and Numbers

```python
names = ["Krish", "Jack", "Jacob", 1, 2, 3, 4, 5]
print(names)
```

![Creating a list with strings and integers](hover-notes-images/screenshot-01M8NYRTX5JG3AEF7PETW5QZKJ.jpg)
[00:02:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['Krish', 'Jack', 'Jacob', 1, 2, 3, 4, 5]`

#### Handling Name Errors

If you attempt to print a variable that has not been assigned a value, Python will raise a `NameError`.

```python

# Attempting to print 'names' before defining it
print(names)
```

![Demonstrating a NameError in Python](hover-notes-images/screenshot-01M8NYRTX6TJ6FFBKEH28PR6CR.jpg)
[00:02:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Error Details]**
    - `NameError: name 'names' is not defined`
    - This occurs because the interpreter cannot find a reference to the identifier `names` in the current scope.

#### Creating Mixed-Type Lists

Because lists are heterogeneous, they can store a combination of different data types (e.g., strings and integers) within a single collection.

```python
mixed_list = [1, "Hello"]
```

![Initializing a list with mixed data types](hover-notes-images/screenshot-01M8NYRTX68DHP4C55YJ4BKX2N.jpg)
[00:03:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Accessing List Elements

![Transition to accessing list elements](hover-notes-images/screenshot-01M8NYSR99W7EW7HPP5YGMS7SJ.jpg)
[00:03:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Review] Creating Mixed-Type Lists**
    - Lists can store any combination of data types, such as strings, floats, and booleans.

```python
mixed_list = [1, "Hello", 3.14, True]
print(mixed_list)
```

![Output of a mixed-type list](hover-notes-images/screenshot-01M8NYSR9AZQ2KZT4P3TYK4CNS.jpg)
[00:03:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `[1, 'Hello', 3.14, True]`
- **Accessing Elements**
    - The next step in working with lists is learning how to retrieve specific items from the collection.
    - **[Example Setup]** Creating a list of fruits to demonstrate access:

```python
fruits = ["apple", "banana", "cherry", "kiwi"]
```

![Defining a list of fruits for access demonstration](hover-notes-images/screenshot-01M8NYSR9AKCGH5QH5Q108ZG0Y.jpg)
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

![Indexing concept for list elements](hover-notes-images/screenshot-01M8NYTNZXPXAQ1HW97EEZSX09.jpg)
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

![Accessing fruits by index in Python](hover-notes-images/screenshot-01M8NYVJTCRFP3NBWBWNTBHT5P.jpg)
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

![Using negative indexing to access the last element](hover-notes-images/screenshot-01M8NYVJTDHVZCTY1PD7H9767Q.jpg)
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

![Accessing list elements using negative and positive indexing](hover-notes-images/screenshot-01M8NYWVSS4RWVJ0A0KHFW9VYK.jpg)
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

![Slicing from index 1 to the end of the list](hover-notes-images/screenshot-01M8NYXF5Y96XG47C7VDJ59RP4.jpg)
[00:07:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['banana', 'cherry', 'kiwi', 'guava']`

#### Slicing with a Specific Range

You can specify both a start and a stop index to capture a subset of the list.

```python

# Get elements from index 1 up to (but not including) index 3
print(fruits[1:3])
```

![Slicing a specific range from index 1 to 3](hover-notes-images/screenshot-01M8NYXF5YQ987AJVF2AKFR2MW.jpg)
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

![Slicing from the last element to the end](hover-notes-images/screenshot-01M8NYYQ7GA76GGVA0YXQ62BXZ.jpg)
[00:09:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Output]**
    - `['guava']` (The slice contains only the last element)
- **[The Confusion of Negative Ranges]** When using negative indices for both `start` and `stop`, the direction of the slice matters. If the `start` index is "after" the `stop` index in the sequence, Python returns an empty list.

```python

# Attempting to slice from index -1 to -3
print(fruits[-1:-3])
```

![Attempting to slice from index -1 to -3](hover-notes-images/screenshot-01M8NYYQ7G0BSE41GN0FXKS3C0.jpg)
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

![Replacing an element at a specific index](hover-notes-images/screenshot-01M8NYZAWHRRRBTQCSFVG1VBR9.jpg)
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

![Attempting to replace a slice with a string](hover-notes-images/screenshot-01M8NZ069FERMMNGKKGGGTF21Z.jpg)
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

![Unintended character unpacking in list slice](hover-notes-images/screenshot-01M8NZ139MHVRYNBS1PCHYYS98.jpg)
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

![Transitioning to list methods](hover-notes-images/screenshot-01M8NZ139NNNXG3P7Y0NPDQNEC.jpg)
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

![Using the append method to add an element](hover-notes-images/screenshot-01M8NZ216JQPCGYY7J5S2GSSC4.jpg)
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

![Using the insert method to add an element at a specific index](hover-notes-images/screenshot-01M8NZ216KYT91KAVBWEJG1BAG.jpg)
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

![Using the remove method to delete an element by value](hover-notes-images/screenshot-01M8NZ2Z0TMZ6JGRPC75MX3AE2.jpg)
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

![Using the pop method to remove and return the last element](hover-notes-images/screenshot-01M8NZ3VHXP2BNY929CJTWKS6P.jpg)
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

![Using the index method to find the position of an element](hover-notes-images/screenshot-01M8NZ4RPFC8GEGEQNSKNPXF6P.jpg)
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

![Using the count method to find element frequency](hover-notes-images/screenshot-01M8NZ5SFKG19FKYT1T2KNSRYW.jpg)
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

![Sorting the fruits list in ascending order](hover-notes-images/screenshot-01M8NZ6TNQ7241JG1J02FQVQEH.jpg)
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

![Reversing the order of elements in the list](hover-notes-images/screenshot-01M8NZ6TNRRDKF08J1S1X5FXQF.jpg)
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

![Using the clear method to empty a list](hover-notes-images/screenshot-01M8NZ7NRMMJHW64PTD123JD78.jpg)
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

![Video outline showing covered topics](hover-notes-images/screenshot-01M8NZ7NRM2SSM6MAVR0VP0SM1.jpg)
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

![Slicing syntax examples in code editor](hover-notes-images/screenshot-01M8NZ8GV2APKV227X79G932ZV.jpg)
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

![Slicing with different step values](hover-notes-images/screenshot-01M8NZAC8505F9SP6Q360GTCXJ.jpg)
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

![Slicing with negative steps](hover-notes-images/screenshot-01M8NZAC86HB0VX0PVYHE8B8Y9.jpg)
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

![Iterating over a list using a for loop](hover-notes-images/screenshot-01M8NZB5ZV8891K3B0QV8Q9C2F.jpg)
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

![Using enumerate to iterate with index](hover-notes-images/screenshot-01M8NZC7SPBCD3JGB54VMSET4J.jpg)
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

![Starting a list comprehension with range(10)](hover-notes-images/screenshot-01M8NZD00AA10MGEQ1N4M1FJV4.jpg)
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

![Traditional loop approach to squaring numbers](hover-notes-images/screenshot-01M8NZE0Q1BV6T30CVJATG2TD0.jpg)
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

![Syntax error when attempting a partial list comprehension](hover-notes-images/screenshot-01M8NZF1NV4GXF8SAEQCY20Y4J.jpg)
[00:26:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Correct Syntax]** To square numbers, you place the operation *before* the loop expression

```python

# Correct list comprehension to square numbers
[x**2 for x in range(10)]
```

![Correct syntax for squaring numbers via list comprehension](hover-notes-images/screenshot-01M8NZF1NWP8YE72QBJCYTN28H.jpg)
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

![List comprehension output in code editor](hover-notes-images/screenshot-01M8NZFYZ7RMESQJA4FTM2GRGW.jpg)
[00:27:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- The speaker introduces the need for a formal understanding of the syntax to avoid confusion.
- **[Basic Syntax]** The structure is built around the relationship between the desired output and the iteration process.

```markdown

# Basic Syntax
[expression for item in iterable]
```

![Markdown representation of basic list comprehension syntax](hover-notes-images/screenshot-01M8NZFYZ7EKXBTV5Z2S44KCDG.jpg)
[00:28:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:28:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### List Comprehension with Conditionals

- **[With Conditional Logic]** You can add filtering logic to a list comprehension. To do this, the conditional statement must be placed at the end of the expression.

```markdown

# With Conditional Logic
[expression for item in iterable if condition]
```

![Basic and conditional list comprehension syntax](hover-notes-images/screenshot-01M8NZH68AVE79E27TDVCVCZMC.jpg)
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

![Basic list comprehension code implementation](hover-notes-images/screenshot-01M8NZHS0YXZ56K7EXFFNX9R7B.jpg)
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

![Traditional loop approach to filtering even numbers](hover-notes-images/screenshot-01M8NZJJJ4ZES2PYE3XXC2VA9E.jpg)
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

![List comprehension implementation for even numbers](hover-notes-images/screenshot-01M8NZKHP9ZNPWEBSZ7CFM6489.jpg)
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

![Syntax for nested list comprehension](hover-notes-images/screenshot-01M8NZMERBHWQH12X94K4WGKPP.jpg)
[00:32:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

[00:33:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

### Nested List Comprehension Example

- **[Goal]** To create a list of pairs (tuples) by combining elements from two separate lists.
- **[Setup]** Two lists are initialized to provide the elements for iteration:
    - `lst1 = [1, 2, 3, 4]`
    - `lst2 = ['a', 'b', 'c', 'd']`

![Initializing two lists for nested iteration](hover-notes-images/screenshot-01M8NZNBD3K46XBX4KZM5C190T.jpg)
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

![Nested list comprehension implementation in code editor](hover-notes-images/screenshot-01M8NZP8NWKE7EAMAV4RT06K5T.jpg)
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

![List comprehension using len() function](hover-notes-images/screenshot-01M8NZQF4BNJ936YSVQQG84PA0.jpg)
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

![Conclusion summary in markdown cell](hover-notes-images/screenshot-01M8NZR9AZZE49WH9HNJ98Z5HP.jpg)
[00:36:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047827#overview)

- **[Advice for Mastery]**
    - Theoretical understanding is not enough; continuous practice with many different examples is essential to achieve perfection in Python programming.

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

## Real-World Examples Using Lists in Python

![Real-world examples using lists in Python](hover-notes-images/screenshot-01M8NZS9ATT4WVXN85GR1JJMB3.jpg)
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

![Implementation of a to-do list in Python](hover-notes-images/screenshot-01M8NZS9AT59VX41AXY2K6F6D3.jpg)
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

![Using append to add a meeting task](hover-notes-images/screenshot-01M8NZT5XPB8MC45W1Z4C7AHWP.jpg)
[00:01:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

![Appending multiple tasks to the list](hover-notes-images/screenshot-01M8NZT5XQCYH267VZ3RADEETQ.jpg)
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

![Removing a completed task from the to-do list](hover-notes-images/screenshot-01M8NZV4BF0PHBD3DX6E8T4PMP.jpg)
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

![Checking if 'Pay bills' is in the to_do_list](hover-notes-images/screenshot-01M8NZW0H14HKKWNJWXGNFP6M7.jpg)
[00:03:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

- **[Iterating Through a List]** To display all items currently in a list, use a `for` loop.
    - The loop iterates over each element in the list, allowing you to perform an action (like printing) for every item.

```python

# Printing all remaining tasks in the list
print("To Do List remaining:")
for task in to_do_list:
    print(task)
```

![Iterating through the to_do_list with a for loop](hover-notes-images/screenshot-01M8NZW0H2FD04RSTC6Y5ZZYPR.jpg)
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

![To-Do list code implementation with f-strings](hover-notes-images/screenshot-01M8NZX0JFP7A0PN10FKDW01CA.jpg)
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

![Console output of the To-Do list application](hover-notes-images/screenshot-01M8NZX0JF32V3MCDXME912AHZ.jpg)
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

![Code implementation for organizing student grades](hover-notes-images/screenshot-01M8NZXVAV3GB6D8WNWX8D264M.jpg)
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

![Inventory management code implementation](hover-notes-images/screenshot-01M8NZYKJNXMYBVBD8DB94XB3B.jpg)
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

![Checking item membership in inventory list](hover-notes-images/screenshot-01M8NZZQ7V9CN3XECRCB01P8YQ.jpg)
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

![Collecting and analyzing user feedback with a list](hover-notes-images/screenshot-01M8NZZQ7VCY7VKZD7GNGGCK53.jpg)
[00:08:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

[00:09:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047837#overview)

### Summary: Real-World Utility of Lists

- **[Significance]** Lists are one of the most common and essential data structures in Python.
- **[Application]** They are used extensively in large-scale applications due to their versatility and ease of use for managing collections of information.

[00:00:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

## Sets

![Definition and properties of Python Sets](hover-notes-images/screenshot-01M8P02HF11G0ZQ3B3WFYVRKSA.jpg)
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

![Creating a set with elements and checking its type](hover-notes-images/screenshot-01M8P03A5CNRCF7YB7HXVEC0K6.jpg)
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

![Converting a list to a set via typecasting](hover-notes-images/screenshot-01M8P05NY4P3FK7YDVBJVQ9A5Y.jpg)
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

![Set automatically removing duplicate elements 5 and 6](hover-notes-images/screenshot-01M8P05760TFQTHH6EGJM5Z8SX.jpg)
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

![Adding an element to a set and observing duplicate handling](hover-notes-images/screenshot-01M8P06A8E0V26C3AKJ3A04393.jpg)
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

![Attempting to remove an element that is not in the set](hover-notes-images/screenshot-01M8P073HWZ2M0R4JE8HF38JFE.jpg)
[00:05:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

![KeyError raised when element is missing](hover-notes-images/screenshot-01M8P073HXDBCEP61M47N6HBWF.jpg)
[00:05:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **Using&#32;`.discard()`**
    - To avoid the `KeyError` when an element might not be in the set, use the `.discard()` method instead
    - Unlike `.remove()`, `.discard()` will not raise an error if the specified element is missing; it simply does nothing

```python

# A safer way to remove elements
my_set.discard(10)
```

![Using discard to avoid KeyError](hover-notes-images/screenshot-01M8P073HX50YGAB74GDCFNDMW.jpg)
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

![Comparing .remove() and .discard() behavior in a Jupyter notebook](hover-notes-images/screenshot-01M8P07YZ58VHM32PTMFGT8M6V.jpg)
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

![Introduction of the .pop() method for sets](hover-notes-images/screenshot-01M8P07YZ5GTE6ECN8MFBPJENJ.jpg)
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

![Using clear to empty the entire set](hover-notes-images/screenshot-01M8P08WRT7KRJA1938FMNX7FN.jpg)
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

![Set membership testing with the 'in' operator in a Jupyter notebook](hover-notes-images/screenshot-01M8P09W3SPJVC5YE67DSPX08N.jpg)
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

![Mathematical operations setup with set1 and set2](hover-notes-images/screenshot-01M8P0ASB66RY7WT3ZQPW49J21.jpg)
[00:09:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **Built-in Set Methods**
    - Sets come with several built-in methods to perform various operations
    - Common methods include:
        - `.union()`
        - `.difference()`
        - `.update()`
        - `.intersection()`
        - `.symmetric_difference()`

![List of available built-in methods for sets in Python](hover-notes-images/screenshot-01M8P0ASB6QF92ZFRCM9XZ3C17.jpg)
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

![Union operation implementation in code editor](hover-notes-images/screenshot-01M8P0BZ72Q2FN3C1GHWKB1EM6.jpg)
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

![Intersection operation setup in code editor](hover-notes-images/screenshot-01M8P0BZ72J8TCYNFQDAD278PG.jpg)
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

![Implementation of intersection_update in code editor](hover-notes-images/screenshot-01M8P0CHDCANHTMQ78TVHDJBSQ.jpg)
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

![Comparison of union, intersection, and intersection_update outputs](hover-notes-images/screenshot-01M8P0DGDYGK3148ZRNX1VHT1D.jpg)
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

![Implementation of the difference method in a Jupyter notebook](hover-notes-images/screenshot-01M8P0FWG87NM5116GJGGB3RVR.jpg)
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

![Documentation for the difference method in Python](hover-notes-images/screenshot-01M8P0GPTYTRQY3RWDDAZ1WE7X.jpg)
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

![Executing set2.difference(set1) in a notebook](hover-notes-images/screenshot-01M8P0GPTZB554JT4BB5622PYE.jpg)
[00:14:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Symmetric Difference

- An operation that finds elements present in either of the sets, but not in both
- Introduced as the next topic for discussion

[00:15:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### The `symmetric_difference()` Method

- Returns a new set containing elements that are in either of the sets, but not in both
- Effectively combines unique elements from both sets and removes the common ones

![Implementation of symmetric_difference between two sets](hover-notes-images/screenshot-01M8P0G8M390RNW38G9WHTQ2DM.jpg)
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

![List of available set methods including issubset](hover-notes-images/screenshot-01M8P0H3XD0QF969A5ZBVTN1SD.jpg)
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

![Implementation of issubset and issuperset methods](hover-notes-images/screenshot-01M8P0J19J77M2R93TZTNSBBNQ.jpg)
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

![Removing duplicates by converting a list to a set](hover-notes-images/screenshot-01M8P0JY912659Y44F73GKMJG2.jpg)
[00:19:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

[00:19:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

### Counting Unique Words in Text

By combining string manipulation with set operations, you can easily extract the unique elements from a block of text.

- **Process Overview**
    - Use `.split()` to break a string into a list of individual words
    - Convert that list into a `set` to remove all duplicates

![Counting unique words using split and set conversion](hover-notes-images/screenshot-01M8P0MCXVB9ZB2PDM93T58PWT.jpg)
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

![Counting unique words using split and set methods](hover-notes-images/screenshot-01M8P0N8JFS514EAGZGJMH60QN.jpg)
[00:20:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047841#overview)

- **[Example Execution Results]**
    - `unique_words` $\rightarrow$ `{'tutorial', 'we', 'discussing', 'this', 'In', 'about', 'sets', 'are'}`
    - `len(unique_words)` $\rightarrow$ `8`

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

## Dictionaries

![Video outline for Python Dictionaries](hover-notes-images/screenshot-01M8P0QFADSGM7RWMCRPE711FH.jpg)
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

## Dictionaries

![Introduction to Dictionaries definition](hover-notes-images/screenshot-01M8P0QQNNEDJCE5M8Q16932WD.jpg)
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

![Creating an empty dictionary using curly braces](hover-notes-images/screenshot-01M8P0QSR8RW6CW4F9N433FVM8.jpg)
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

![Initializing a dictionary with multiple key-value pairs](hover-notes-images/screenshot-01M8P0RQZMQQNEGJBGSDP4RZR5.jpg)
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

![Demonstrating duplicate key assignment and its effect on dictionary values](hover-notes-images/screenshot-01M8P0SPXKTJM3KMT41QW5JYX8.jpg)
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

![Demonstrating that a single key is used when a duplicate is defined](hover-notes-images/screenshot-01M8P0TH2R7WAMK9VEHCM800DJ.jpg)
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

![Accessing dictionary elements using square bracket notation](hover-notes-images/screenshot-01M8P0VJ5R9MZMEZ49B8Y75HGB.jpg)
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

![Demonstrating .get() returning None for a missing key](hover-notes-images/screenshot-01M8P0XPYR4BRTVQVR0W2MKBEA.jpg)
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

![Using the .get() method with a default value](hover-notes-images/screenshot-01M8P0YCVH2XMHZNSTZ5WBACVT.jpg)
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

![Updating an existing dictionary value via key assignment](hover-notes-images/screenshot-01M8P0Z7KSA68PNWWR29TN1XDG.jpg)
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

![Adding a new key-value pair to a dictionary](hover-notes-images/screenshot-01M8P101NV32J6A7A49116N19X.jpg)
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

![Using the del keyword to remove a key from a dictionary](hover-notes-images/screenshot-01M8P110HNSVVKYGA06132SBG7.jpg)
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

![Using the .keys() method to retrieve dictionary keys](hover-notes-images/screenshot-01M8P11Z1B7DX3NKVM1AQ7P9EA.jpg)
[00:14:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Accessing Values]** Similarly, you can retrieve a view object containing all the values associated with the keys using the `.values()` method
    - **[Example: Getting Values]**

```python

# Continuing from the previous example

values = student.values()
print(values)
```

![Using the .values() method to retrieve dictionary values](hover-notes-images/screenshot-01M8P11Z1BX003NNQ45FM3K0CE.jpg)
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

![Output of .keys(), .values(), and .items() methods](hover-notes-images/screenshot-01M8P13PQ2ST8CZJ1HF7D4JJM6.jpg)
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

![Assigning an existing dictionary to a new variable](hover-notes-images/screenshot-01M8P14QCZ5ASPQC65KYME1H00.jpg)
[00:17:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Result]** Printing both `student` and `student_copy` yields the same output, confirming they are referencing the same key-value pairs.

[00:17:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### The Problem with Variable Assignment as a Copy

- Assigning an existing dictionary to a new variable creates a reference, not a separate object
    - Both variables point to the exact same location in memory
    - Changes made to one variable will automatically reflect in the other

![Demonstrating how modifying the original dictionary affects the assigned copy](hover-notes-images/screenshot-01M8P15YRXQHVDPVZN27EQ9N9M.jpg)
[00:17:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:18:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

![Implementation of shallow copy using .copy()](hover-notes-images/screenshot-01M8P16Q695TW63WM704FTZ1MV.jpg)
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

![Verifying that updating the original does not affect the shallow copy](hover-notes-images/screenshot-01M8P17KBZ3YFHKC43CE5HRXY0.jpg)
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

![Code demonstrating iteration over dictionary keys](hover-notes-images/screenshot-01M8P18FK4JNJFAG4CAKHY31W5.jpg)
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

![Iterating over dictionary values with .values()](hover-notes-images/screenshot-01M8P199WZC9CE5SCVTRVWTV2A.jpg)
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

![Iterating over key-value pairs using .items() and f-strings](hover-notes-images/screenshot-01M8P1AE5VC871X34GDTNQ778Z.jpg)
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

![Implementation of a nested dictionary for student data](hover-notes-images/screenshot-01M8P1B73J925CFFG6G3HWRW40.jpg)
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

![Adding a second record to the nested dictionary](hover-notes-images/screenshot-01M8P1BXZKBMRZWGMTNHXBZV27.jpg)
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

![Accessing nested dictionary elements using chained brackets](hover-notes-images/screenshot-01M8P1CZ0CAKVW6H5WKJVMX1X5.jpg)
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

![Iterating over nested dictionaries using .items()](hover-notes-images/screenshot-01M8P1DZ6SDP3TC2CHNW8KQWE3.jpg)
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

![Nested loop iterating through student ID and inner dictionary items](hover-notes-images/screenshot-01M8P1FWEZFRB4G0T4NB9F5J9Y.jpg)
[00:29:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Common Error]** Forgetting to call `.items()` on the inner dictionary
    - If you attempt to loop over the inner dictionary directly without `.items()`, Python will try to unpack the dictionary's keys instead of key-value pairs
    - This results in a `ValueError: too many values to unpack (expected 2)` because the loop expects two variables (`key`, `value`) but only receives one (the key)

```python

# This will cause a ValueError
for key, value in student_info:
    print(f"{key}:{value}")
```

![ValueError when forgetting .items() in nested loop](hover-notes-images/screenshot-01M8P1FWEZNQ45HFSQK6YZ7H7F.jpg)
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

![Successful deep iteration of nested dictionary attributes](hover-notes-images/screenshot-01M8P1FWF0MFZCVYRFKAHQ233K.jpg)
[00:29:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

[00:29:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

### Dictionary Comprehension

- Similar to list comprehension, dictionary comprehension offers a concise way to create dictionaries in a single line
- Instead of using square brackets `[]` (as in list comprehension), dictionary comprehension uses curly braces `{}`

```python

# Initializing an empty dictionary for comprehension
squares = {}
```

![Starting a dictionary comprehension with curly braces](hover-notes-images/screenshot-01M8P1GT24S32MAZZPRMGT5EH6.jpg)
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

![Implementing dictionary creation with a for loop](hover-notes-images/screenshot-01M8P1HQG1SRSTRS0H075ESJED.jpg)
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

![Dictionary comprehension mapping x to x squared](hover-notes-images/screenshot-01M8P1HQG1WE41J2EHQEM153T6.jpg)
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

![Conditional dictionary comprehension syntax](hover-notes-images/screenshot-01M8P1JMH5FBQPJG403819XRJT.jpg)
[00:31:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047845#overview)

- **[Example Walkthrough]** To find the squares of only even numbers in a range of 10:
    - The expression `x: x**2` defines the key-value pair.
    - The condition `if x % 2 == 0` ensures only even numbers are processed.
    - The resulting dictionary is `{0: 0, 2: 4, 4: 16, 6: 36, 8: 64}`

![Output of conditional dictionary comprehension showing squares of even numbers](hover-notes-images/screenshot-01M8P1JMH5XJ0B9ADAHY4A7YR6.jpg)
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

![Setting up the numbers list and empty frequency dictionary](hover-notes-images/screenshot-01M8P1MCT3N06ME7KKPPTBRJA2.jpg)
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

![Implementation of frequency counting using a for loop and if-else](hover-notes-images/screenshot-01M8P1N782VJC6W90A6XM0BBHX.jpg)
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

![Execution output of frequency counting loop](hover-notes-images/screenshot-01M8P1P7TME3JYJ0FEJJBX24GX.jpg)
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

![Setting up two dictionaries for merging](hover-notes-images/screenshot-01M8P1Q3YQH0EWBE1BTW4HN166.jpg)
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

![Merging two dictionaries using the double asterisk operator](hover-notes-images/screenshot-01M8P1RH4KCQWG07BFX10C0S6A.jpg)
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

![Creating and verifying an empty tuple in Python](hover-notes-images/screenshot-01M8P1TB20AV45TA76NKD5V53A.jpg)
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

![Creating empty list and tuple using constructors](hover-notes-images/screenshot-01M8P1V771QF3H3HBDZPPMZZD0.jpg)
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

![Converting a list to a tuple using the tuple() constructor](hover-notes-images/screenshot-01M8P1W4RT5RXPDDVG7YDDRH3P.jpg)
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

![Converting a tuple to a list using the list() constructor](hover-notes-images/screenshot-01M8P1W4RVBYXA470ZRMMGTWXP.jpg)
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

![Creating a mixed tuple with string, float, and boolean types](hover-notes-images/screenshot-01M8P1X23Z57H3H5E2V5P9ZT2T.jpg)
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

![Accessing the first element of a tuple using index 0](hover-notes-images/screenshot-01M8P1X23Z06RFHEJ7YYBB891S.jpg)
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

![Accessing specific tuple elements using positive and negative indexing](hover-notes-images/screenshot-01M8P1Y0JD13K9WW6QMD4XHTAC.jpg)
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

![Demonstrating tuple slicing and reversing with 0:4 and ::-1](hover-notes-images/screenshot-01M8P1Y0JDKQWASKB5GHN268NV.jpg)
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

![Demonstrating tuple concatenation using the + operator](hover-notes-images/screenshot-01M8P1YZGS50VDFTSM9P7FRWF1.jpg)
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

![Demonstrating tuple repetition with the * operator](hover-notes-images/screenshot-01M8P20QGN4Z6PQQWMPW2GM1FA.jpg)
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

![Demonstrating the immutable nature of tuples with a NameError](hover-notes-images/screenshot-01M8P21MCC0XD722NXVN333DZG.jpg)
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

![Successfully modifying a list element by index](hover-notes-images/screenshot-01M8P21MCDMNEX25WD0VNYVH3B.jpg)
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

![TypeError when attempting to assign a value to a tuple index](hover-notes-images/screenshot-01M8P22JJG4ZWT625SNB8DRYAE.jpg)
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

![Demonstrating the .count() method in a tuple](hover-notes-images/screenshot-01M8P23JEX4XV0Z7S8DQGVSP32.jpg)
[00:11:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
    - `1` (because the number `1` appears once in the tuple)

#### `.index()` Method

- Used to find the index (position) of a specific element within the tuple

```python
numbers = (1, 2, 3, 4, 5, 6)
print(numbers.index(3))
```

![Demonstrating the .index() method in a tuple](hover-notes-images/screenshot-01M8P23JEXQNEXTP1ZKZJ9SNFF.jpg)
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

![Documentation for the .index() method](hover-notes-images/screenshot-01M8P24DQVTV1C72TPBM0E8F5P.jpg)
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

![Demonstrating tuple packing with multiple data types](hover-notes-images/screenshot-01M8P259VBJ0QC4SSHQAQJFQ28.jpg)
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

![Introduction to unpacking a tuple](hover-notes-images/screenshot-01M8P259VC1X4033X3MJRDQ8DM.jpg)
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

![Demonstrating tuple unpacking with multiple variables](hover-notes-images/screenshot-01M8P2678ZB4WD8AG6GPEVB0BJ.jpg)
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

![Introduction to unpacking with the star operator](hover-notes-images/screenshot-01M8P2678ZECVVQ2TZD62Y57AA.jpg)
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

![Example of creating a nested list structure](hover-notes-images/screenshot-01M8P281Y609FV1QXN31DG6X14.jpg)
[00:17:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

[00:17:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

### Accessing Nested Elements

- Elements within a nested structure are accessed using multiple indices
- The first index targets the outer list, and subsequent indices target the elements within the inner lists

```python

# Example of a nested list
lst = [1, 2, 3, 4, [6, 7, 8, 9], [1, "Hello", 3.14, "c care"]]
```

![Nested list structure containing integers and sub-lists](hover-notes-images/screenshot-01M8P29CSHECFMB1N1WR73N285.jpg)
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

![Accessing nested list elements using multiple indices](hover-notes-images/screenshot-01M8P2A2VA9GH0QBRK208S0DZ2.jpg)
[00:18:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047853#overview)

- **[Output]**
        - `2` (because the element at index 1 of the first nested list is 2)

#### Slicing Nested Lists

- Slicing operations can also be applied to the inner lists of a nested structure

```python

# Slicing the first nested list from index 0 up to (but not including) index 3
print(lst[0][0:3])
```

![Applying slicing to a nested list](hover-notes-images/screenshot-01M8P2A2VAR2YC41S19P46M8BN.jpg)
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

![Accessing elements inside a nested tuple](hover-notes-images/screenshot-01M8P2AY3FG95VDZ8Q07K6BFT3.jpg)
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

![Iterating over nested tuples with nested for loops](hover-notes-images/screenshot-01M8P2BSJ768SB1TNRF04PQJE5.jpg)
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

![Conclusion on the utility of tuples](hover-notes-images/screenshot-01M8P2CKNSCADXVM16CK05CK4Q.jpg)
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

## Functions in Python

### Introduction to Functions

- A function is a block of code that performs a specific task
- **[Why use them?]** They help in organizing code, reusing code, and improving readability
- **[Video Roadmap]**
    - Introduction to Functions
    - Defining Functions
    - Calling Functions
    - Function Parameters
    - Default Parameters
    - Variable-Length Arguments
    - Return Statement

[00:00:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

#### [Video Roadmap]

- Traditional arguments and keyword arguments
- Return statement
- **[Importance]** Functions are essential components when writing any Python projects, particularly in data science.

#### Introduction to Functions

- A function is a block of code that performs a specific task
- **[Why use them?]**
    - Helps in organizing code
    - Facilitates code reuse
    - Improves readability

```python
def function_name(parameters):
    """Docstring"""

# Function body
    return expression
```

![Basic Python function syntax](hover-notes-images/screenshot-01M8P2R43WQAP0T641SSPD775M.jpg)
[00:01:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:01:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Function Syntax

- **`def`&#32;keyword**: Used to start the function definition
- **Function name**: The identifier used to call the function
- **Parameters**: Defined within parentheses to receive input values
- **Docstring**: A string used to provide comments explaining what the function does, helping other developers understand the code
- **Function body**: The block of code containing the logic to be executed
- **`return`&#32;statement**:
    - Used to send a value back from the function
    - **[Note]** A return statement is not strictly required; some functions may not return a value, while others definitely will.

[00:02:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Why Functions are Required

- **[The Problem]** Without functions, if you need to perform a specific logic (like checking if a number is even or odd) multiple times in a project, you would have to rewrite the same code repeatedly.
- **[The Solution]** Functions allow you to write the logic once and then reuse it throughout your project, preventing redundancy.

#### Example: Even or Odd Check

![Code demonstrating an even or odd check logic](hover-notes-images/screenshot-01M8P2SZ8W6KZMVPWFKW94TCR4.jpg)
[00:03:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

```python
num = 24
if num % 2 == 0:
    print("the number is even")
else:
    print("the number is odd")
```

- In this example, the code checks if the remainder of `num` divided by 2 is zero.
- If `True`, it prints that the number is even; otherwise, it prints that the number is odd.
- **[Reusability]** If this logic were needed in several different parts of a program, it would be much more efficient to wrap it in a function rather than copying and pasting this `if/else` block.

```python

# Output of the check:
the number is even
```

[00:03:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Refactoring Logic into a Function

- **[The Transition]** Instead of copying and pasting the same `if/else` logic across multiple files, the entire block of code can be encapsulated within a function for better reuse.
- **Implementation Steps**:
    - Use the `def` keyword to begin the definition.
    - Provide a descriptive function name (e.g., `even_or_odd`).
    - Define parameters within the parentheses to accept input (e.g., `num`).
    - Write the logic inside an indented block.

```python
def even_or_odd(num):
    """This function performs..."""
    if num % 2 == 0:
        print("the number is even")
    else:
        print("the number is odd")
```

![Refactoring even/odd logic into a function](hover-notes-images/screenshot-01M8P2TW15EANA0RN43CRXPXJ8.jpg)
[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **Indentation**: In Python, once the `def` line is entered, the code block must be indented to indicate it belongs to the function.
- **Docstrings**: A docstring (a string enclosed in triple quotes) can be added immediately after the function definition to explain the function's purpose to other developers.

[00:04:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Completing the `even_or_odd` Function

- **[Docstrings]** A docstring is a string enclosed in triple quotes used to explain the function's purpose.
    - While not strictly compulsory (the function will run without it), it is considered a best practice for writing clean, maintainable code.

```python
def even_or_odd(num):
    """This function finds even or odd"""
    if num % 2 == 0:
        print("the number is even")
    else:
        print("the number is odd")
```

![Implementation of the even_or_odd function with a docstring](hover-notes-images/screenshot-01M8P2VS45PB7EC7NNFSDAC5N1.jpg)
[00:04:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Function Logic]** The logic inside the function uses the parameter `num` passed during the function call:
    - The `if` statement checks the condition `num % 2 == 0`.
    - If the condition is met, it prints that the number is even.
    - Otherwise, the `else` block executes, printing that the number is odd.

[00:05:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Function Execution and Indentation

- **[The Importance of Indentation]** Python relies on indentation to define the scope of code blocks.
    - If the code inside a function is not properly indented, Python will raise an `IndentationError`.

```python
def even_or_odd(num):
    """This function finds even or odd"""
    if num%2==0:
    print("the number is even")
    else:
    print("the number is odd")
```

![IndentationError due to missing indentation block](hover-notes-images/screenshot-01M8P2WS2JXN5XQN8PWA0WMJE9.jpg)
[00:05:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Error Message]** A common error when indentation is missed is: `IndentationError: expected an indented block after 'if' statement on line X`.

### Calling a Function

- Once a function is defined, it can be executed (called) anywhere in the code by using its name and providing the necessary arguments.

```python

# Call this function
even_or_odd(24)
```

![Calling the even_or_odd function with an argument](hover-notes-images/screenshot-01M8P2WS2KDRE9CRYWJYA2J6ZT.jpg)
[00:06:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Example]** Calling `even_or_odd(24)` will trigger the logic within the function and output:
    - `the number is even`

[00:06:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Definition]** A function is a block of code designed to perform a specific task.
- **[Why use functions?]** They solve the problem of having to rewrite the same logic repeatedly.
    - **Code Reusability**: Instead of writing the same code block multiple times, you can define it once in a function and call it whenever needed.
    - **Code Organization**: Functions help structure code into logical, manageable sections.
    - **Improved Readability**: Using functions makes the code easier for humans to understand, especially in professional settings where many people work on the same codebase or different models.
- **[Function Syntax]** The standard structure for defining a function in Python is:

```python

# syntax
def function_name(parameters):
    """Docstring"""

# Function body
    return expression
```

[00:07:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Functions with Multiple Parameters

- Functions are not limited to a single input; they can be defined to accept multiple parameters separated by commas.
- **[Example]** An `add` function that takes two numbers, `a` and `b`, and returns their sum:

```python

# function with multiple parameters
def add(a, b):
    """Add two numbers"""
    c = a + b
    return c
```

![Defining an add function with multiple parameters](hover-notes-images/screenshot-01M8P2YDWG2VFBWFY36MCYYYDA.jpg)
[00:08:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:08:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Refining Function Returns

- Instead of assigning a calculation to a temporary variable and then returning that variable, you can return the expression directly to make the code cleaner.

```python

# Instead of this:
def add(a, b):
    c = a + b
    return c

# Do this:
def add(a, b):
    return a + b
```

![Refactoring add function to return expression directly](hover-notes-images/screenshot-01M8P2ZHQGBK1ZCZFY99W2NTQJ.jpg)
[00:08:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Capturing Function Results

- When a function returns a value, you can assign the result of the function call to a variable.
- **[Example]** Capturing the sum of 2 and 4:

```python
result = add(2, 4)
print(result)
```

![Calling add function and storing the result in a variable](hover-notes-images/screenshot-01M8P2ZHQGGJNPNJP3VS81ZKGY.jpg)
[00:09:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Execution Flow]**
    1. The function `add(2, 4)` is called.
    2. The function calculates `2 + 4` and returns `6`.
    3. The value `6` is stored in the variable `result`.
    4. `print(result)` outputs `6` to the console.
- **[Flexibility]** Functions are highly customizable; you can use any number of parameters and write any logic you need within the function body.

[00:09:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Default Parameters

- You can assign default values to parameters within a function definition.
- **[Why use them?]** This allows the function to be called with fewer arguments than it is defined to accept, as the function will fall back to the pre-defined default value if an argument is not provided.
- **[Example]** Defining a `greet` function with a default `name` parameter:

```python

# Default Parameters
def greet(name):
    print(f"Hello {name}")
```

![Defining a function with a default parameter](hover-notes-images/screenshot-01M8P308FEC6J5QG994W6F2WW0.jpg)
[00:10:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:10:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Using Parameters in F-Strings

- Parameters can be used directly inside f-strings to create dynamic messages.
- When a function is called with a specific value, that value is injected into the placeholder defined in the f-string.
- **[Example]** A `greet` function that welcomes a user by name:

```python

# Default Parameters
def greet(name):
    print(f"Hello {name} Welcome To the paradise")

greet("Krish")
```

![Defining a greet function with an f-string parameter](hover-notes-images/screenshot-01M8P32T7NG0XC57HT2EDDJ35J.jpg)
[00:11:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Output]**
    - `Hello Krish Welcome To the paradise`
- **[How it works]**
        - The string `f"Hello {name} Welcome To the paradise"` uses `{name}` as a placeholder.
        - When `greet("Krish")` is executed, the variable `name` becomes `"Krish"`.
        - The f-string evaluates and replaces `{name}` with the actual value, resulting in the personalized greeting.

[00:11:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Handling Missing Arguments with Default Values

- If a function is defined with a parameter but called without providing an argument for it, Python raises a `TypeError`.
- **[Example]** Calling `greet()` without providing the required `name` argument:

```python

# Function definition
def greet(name):
    print(f"Hello {name} Welcome To the paradise")

# Calling without the required argument
greet()
```

![TypeError when calling a function with missing positional argument](hover-notes-images/screenshot-01M8P326A6MQGJQ0MXWNHQVK7R.jpg)
[00:12:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Error Message]** `TypeError: greet() missing 1 required positional argument: 'name'`
- **[Solution]** Assign a default value to the parameter in the function definition. This makes the argument optional during the function call.
- **[Example]** Defining `greet` with a default value of "Guest":

```python

# Function with a default parameter
def greet(name="Guest"):
    print(f"Hello {name} Welcome To the paradise")

# Now this call works without arguments
greet()
```

![Function definition using a default parameter](hover-notes-images/screenshot-01M8P326A6HB60P66WRYXJNC7D.jpg)
[00:12:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Execution Flow]**
    - Python checks if an argument was provided for `name`.
    - If no argument is provided, it uses the default value (`"Guest"`) instead of raising an error.

[00:12:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Default Parameters in Practice

- When a function is called without providing an argument for a parameter with a default value, the default value is used.
- **[Example]** Using a `greet` function with `name="Guest"`:

```python

# Function definition
def greet(name="Guest"):
    print(f"Hello {name} Welcome To the paradise")

# Calling without an argument uses the default
greet()

# Output: Hello Guest Welcome To the paradise

# Calling with an argument replaces the default
greet("Krish")

# Output: Hello Krish Welcome To the paradise
```

![Executing a function with and without arguments](hover-notes-images/screenshot-01M8P337GKYD53PNYZKPDQBVSD.jpg)
[00:12:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Variable Length Arguments

- Functions can be designed to accept a variable number of arguments.
- This topic is divided into two main types:
    - Positional arguments
    - Keyword arguments

[00:13:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Using `*args` for Multiple Parameters

- When a function needs to accept many different parameters, defining each one individually can be cumbersome.
- **[Solution]** Use a single positional argument to capture all passed values.
- While any name can be used (e.g., `*fish`), it is standard practice to use `*args` to represent variable-length positional arguments.

**[Example]** Defining a function with `*args` to handle multiple numbers:

```python
def print_numbers(*args):

# 'args' will capture all passed positional arguments into a tuple
    print(args)
```

![Defining a function with *args to capture multiple parameters](hover-notes-images/screenshot-01M8P345W3XSD4HQ6Q3WVV8NBG.jpg)
[00:14:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Mechanism]**
    - The `*` operator tells Python to collect all extra positional arguments into a single tuple named `args` (or whatever name is chosen).
    - This allows the function to be called with any number of arguments without raising a `TypeError` for missing parameters.

[00:14:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Best Practices for Variable-Length Arguments

- While any name can be used with the `*` operator (e.g., `*krish`), the industry standard and best practice is to use `*args` to represent variable-length positional arguments.
- **[Mechanism]** The `*` prefix collects all passed positional arguments into a single collection (a tuple) that can be iterated over within the function.

**[Example]** Using a custom name `*krish` to iterate through passed numbers:

```python
def print_numbers(*krish):
    for number in krish:
        print(number)

# Calling the function with multiple arguments
print_numbers(1, 2, 3, 4, 5, 6)
```

![Defining a function with a custom star argument name](hover-notes-images/screenshot-01M8P3532DVS6CSYS7DWJY3RB3.jpg)
[00:14:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:15:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Positional Arguments

- Arguments passed to a function in a specific order are known as positional arguments.
- **[Mechanism]** When using a star operator (e.g., `*krish`) in a function definition, that variable acts as a collector for all positional arguments passed during the function call.

**[Example]** Capturing multiple positional arguments with `*krish`:

```python
def print_numbers(*krish):
    for number in krish:
        print(number)

# Passing multiple positional arguments
print_numbers(1, 2, 3, 4, 5, 6, 7, 8, "Krish")
```

![Demonstrating positional arguments captured by *krish](hover-notes-images/screenshot-01M8P363JF2BB7JPQAJQXA1DTE.jpg)
[00:16:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- In the example above, `*krish` captures the integers `1` through `8` as well as the string `"Krish"` into a single collection, which is then iterated over.

### Best Practices for Naming

- While any identifier can follow the `*` (such as `*krish`), it is standard industry practice to use `*args` to represent these variable-length positional arguments.

```python
def print_numbers(*args):
    for number in args:
        print(number)
```

![Using the standard *args naming convention](hover-notes-images/screenshot-01M8P363JFXAA8Q9D8N3T5P2QG.jpg)
[00:16:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:16:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Keyword Arguments

- While positional arguments (`*args`) collect values into a tuple, keyword arguments allow for more flexible function calls by passing named parameters.
- **[Mechanism]** Use the double star (`**`) operator to capture keyword arguments.
- **[Best Practice]** The industry standard name for this parameter is `**kwargs`.

**[Example]** Defining a function with `**kwargs` to capture named parameters:

```python
def print_details(**kwargs):
    print(kwargs)
```

![Defining a function with **kwargs to capture keyword arguments](hover-notes-images/screenshot-01M8P36XEG9MR1HKG37EN1WNDQ.jpg)
[00:17:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[How it works]**
    - When calling the function with named arguments (e.g., `key=value`), Python collects them into a dictionary named `kwargs`.
    - This allows the function to handle any number of named parameters without explicitly defining them in the function signature.

[00:17:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Iterating Through Keyword Arguments

- Since keyword arguments are collected into a dictionary via `**kwargs`, they can be accessed using standard dictionary methods.
- **[Mechanism]** To access both the parameter name (key) and its assigned value, use the `.items()` method within a loop.

**[Example]** Iterating over `kwargs` using `.items()`:

```python
def print_details(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")
```

![Iterating through kwargs using the .items() method](hover-notes-images/screenshot-01M8P3827E3N0QABNNZV8Y6K4J.jpg)
[00:18:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

[00:18:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Providing Keyword Arguments

- Keyword arguments are passed to a function by explicitly specifying the parameter name followed by an equals sign and the value (`key=value`).
- **[Mechanism]** When a function is defined with `**kwargs`, any arguments passed in this `key=value` format are collected into a dictionary.

**[Example]** Passing named parameters to a function:

```python
def print_details(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}:{value}")

# Passing keyword arguments
print_details(name="Krish", age=32, country="India")
```

![Passing keyword arguments to print_details](hover-notes-images/screenshot-01M8P38ZDC7E0GKH6S9P58WYF6.jpg)
[00:19:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- In the example above:
    - The arguments `name="Krish"`, `age=32`, and `country="India"` are all captured by `**kwargs`.
    - The resulting `kwargs` dictionary contains the key-value pairs: `{'name': 'Krish', 'age': 32, 'country': 'India'}`.
    - Because they are in a dictionary, they can be easily iterated over using the `.items()` method to print each key and its corresponding value.

[00:19:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Combining Positional and Keyword Arguments

- Python allows you to use both `*args` and `**kwargs` in the same function signature to handle any combination of arguments.
- **[Rule]** When combining them, the positional parameter (`*args`) must come before the keyword parameter (`**kwargs`).

**[Example]** A function that prints both positional values and keyword pairs:

```python
def print_details(*args, **kwargs):
    for val in args:
        print(f"{val}")
    for key, value in kwargs.items():
        print(f"{key}: {value}")
```

![Combining *args and **kwargs in a single function](hover-notes-images/screenshot-01M8P3A3AWJ82PVGPVN624ASCF.jpg)
[00:20:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[How it works]**
    - The `*args` collects all extra positional arguments into a tuple.
    - The `**kwargs` collects all extra keyword arguments into a dictionary.
    - Using f-strings inside the loops allows for clean, formatted output for both types of data.

**[Execution Output]**

If called with `print_details(1, 2, 3, name="Krish", age=32)`:

- The positional loop prints `1`, `2`, and `3`.
- The keyword loop prints `name: Krish` and `age: 32`.

[00:20:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Argument Ordering Rules

- When calling a function that accepts both positional and keyword arguments, the order of arguments is strictly enforced.
- **[The Rule]** All positional arguments must be specified **before** any keyword arguments.

**[Error Example]** Attempting to place a positional argument after a keyword argument:

```python
def print_details(*args, **kwargs):
    for val in args:
        print(f"Positional argument: {val}")
    for key, value in kwargs.items():
        print(f"{key}: {value}")

# This will cause a SyntaxError
print_details(1, 2, 3, name="Krish", age=32, country="India", 4, "Krish")
```

![Syntax error when positional arguments follow keyword arguments](hover-notes-images/screenshot-01M8P3AXJXNGXFYARM6JYT8H3S.jpg)
[00:21:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Error Message]** `Positional argument cannot appear after keyword arguments`
- This error occurs because Python needs to know which values belong to which parameters; once you start using `key=value` syntax, Python assumes all subsequent values must also be named to avoid ambiguity.

**[Correct Implementation]** To avoid this error, ensure all non-named values come first:

```python

# Correct order: Positional arguments first, then keyword arguments
print_details(1, 2, 3, 4, "Krish", name="Krish", age=32, country="India")
```

[00:21:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Positional vs. Keyword Arguments

Understanding the difference between these two types of arguments is essential for proper function calls.

- **Positional Arguments**
    - These are passed to a function based on their order (position).
    - You only provide the values; you do not specify the parameter names.
    - **[Example]** `print_details(1, 2, 3, 4, "Krish")`
        - Here, `1`, `2`, `3`, `4`, and `"Krish"` are treated as positional arguments.
- **Keyword Arguments**
    - These are passed by explicitly associating a name (key) with a value.
    - They are passed in a `key=value` format.
    - **[Example]** `name="Krish", age=32, country="India"`
        - The function knows exactly which parameter each value belongs to because of the explicit labels.

![Comparison of positional and keyword arguments in function call](hover-notes-images/screenshot-01M8P3D00XAC4M1T79A1E5ZWE8.jpg)
[00:21:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

| Argument Type | Syntax | Identification Method |
| --- | --- | --- |
| **Positional** | `value1, value2` | Based on the order in which they are passed |
| **Keyword** | `key1=value1, key2=value2` | Based on the explicit parameter names provided |

### Return Statements

- The next topic involves understanding how functions send data back to the caller using the `return` statement.

[00:22:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Return Statements

- The `return` statement is used to exit a function and send a value back to the caller.
- **[Returning a single value]** A function can perform a calculation and return the result.

```python
def multiply(a, b):
    return a * b

multiply(2, 3)
```

![Function returning a single product](hover-notes-images/screenshot-01M8P3D92BYC9DZ5ZS25DR2J2S.jpg)
[00:22:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

- **[Returning multiple values]** Functions can return more than one value by separating them with commas in the `return` statement.

```python
def multiply(a, b):
    return a * b, a

multiply(2, 3)
```

![Function returning multiple values](hover-notes-images/screenshot-01M8P3D92CSZG8FBSM0MZ4QXE8.jpg)
[00:23:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

**[Execution Output]**

When calling `multiply(2, 3)` with the multiple return logic:

- The output is `(6, 2)`
- **[Why this happens]** Python automatically packs the comma-separated values into a single tuple.

[00:23:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

### Returning Multiple Parameters

- A function can return more than one value by separating them with commas in the `return` statement.
- When multiple values are returned this way, Python essentially returns them as a single tuple.

**[Code Example]**

```python

### Return multiple parameters
def multiply(a, b):
    return a*b, a

multiply(2, 3)
```

![Function returning multiple parameters](hover-notes-images/screenshot-01M8P3EA4Y62VGQCK2FD1989FZ.jpg)
[00:23:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50047865#overview)

**[Execution Output]**

If `multiply(2, 3)` is called:

- The first value is the result of `a * b` (e.g., $$2 \times 3 = 6$$).
- The second value is the original value of `a` (e.g., $$2$$).
- The output is `(6, 2)`.

---

### Upcoming Function Topics

- Random functions
- Extra functions
- Higher-order functions

[00:00:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Temperature Conversion Example

- To demonstrate practical function usage, a function is created to handle temperature conversions between Celsius and Fahrenheit.
- **[Function Logic]** The function takes two parameters:
    - `temp`: The temperature value to be converted.
    - `unit`: A string indicating the current unit ('C' for Celsius or 'F' for Fahrenheit).

```python
def convert_temperature(temp, unit):
    """This function converts temperature from Celsius to Fahrenheit or vice versa"""
```

![Temperature conversion function definition with docstring](hover-notes-images/screenshot-01M8P3EPTPECC9D4PGAD03SD8C.jpg)
[00:01:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:01:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Temperature Conversion Implementation

- A function `convert_temperature` is defined to handle conversions between Celsius and Fahrenheit.
- **[Logic]** The function checks the `unit` parameter to determine the conversion direction.

```python
def convert_temperature(temp, unit):
    """This function converts temperature between Celsius and Fahrenheit"""
    if unit == 'C':
        return temp * 9/5 + 32  # Celsius To Fahrenheit
```

![Temperature conversion function implementation](hover-notes-images/screenshot-01M8P3FMXAA2MBTYKRNM1CW40V.jpg)
[00:01:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Formula]** To convert Celsius to Fahrenheit, the temperature is multiplied by $\frac{9}{5}$ and then $$32$$ is added to the result.

[00:02:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Temperature Conversion Implementation (Continued)

- The function includes logic to handle the conversion from Fahrenheit to Celsius.
- **[Formula]** To convert Fahrenheit to Celsius, subtract 32 from the temperature and then multiply by $$5/9$$.

```python
def convert_temperature(temp, unit):
    """This function converts temperature between Celsius and Fahrenheit"""
    if unit == 'C':
        return temp * 9/5 + 32  # Celsius To Fahrenheit
    elif unit == 'F':
        return (temp - 32) * 5/9  # Fahrenheit to celsius
```

![Implementation of Fahrenheit to Celsius conversion logic](hover-notes-images/screenshot-01M8P3GEM1Y85G64QBXQRVP2RV.jpg)
[00:02:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:03:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Temperature Conversion Implementation (Continued)

- To handle cases where the provided unit is neither 'C' nor 'F', an `else` statement is added to return `None`.

```python
def convert_temperature(temp, unit):
    """This function converts temperature between Celsius and Fahrenheit"""
    if unit == 'C':
        return temp * 9/5 + 32  # Celsius To Fahrenheit
    elif unit == 'F':
        return (temp - 32) * 5/9  # Fahrenheit to celsius
    else:
        return None
```

![Temperature conversion function with else clause](hover-notes-images/screenshot-01M8P3HBV6HNQS3CBRFZVT207G.jpg)
[00:03:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Testing the Function]** The function is called with specific values to verify the conversion logic:
    - Converting 25 degrees Celsius: `print(convert_temperature(25, 'C'))` $\rightarrow$ Output: `77.0`
    - Converting 77 degrees Fahrenheit: `print(convert_temperature(77, 'F'))` $\rightarrow$ Output: `25.0`

[00:04:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Password Strength Checker

- A practical example of using functions to implement validation logic.
- **[Purpose]** To determine if a user-provided password meets strength requirements, preventing the use of weak passwords (e.g., "123455").

```python
def is_strong_password(password):
    """This function checks if the password is..."""
```

![Starting definition of a password strength checker function](hover-notes-images/screenshot-01M8P3JBXKSGEBCH3KYK4S2RV1.jpg)
[00:05:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:05:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Password Strength Checker Implementation

- The function `is_strong_password` is designed to evaluate whether a given password meets security criteria.
- **[Rule 1: Minimum Length]** A password must be at least eight characters long.
    - If `len(password) < 8`, the function returns `False`.

![Implementation of minimum password length check](hover-notes-images/screenshot-01M8P3K72VDTQ5Z6NKTNV0Z24H.jpg)
[00:05:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
```

- **[Rule 2: Presence of Digits]** The speaker begins to implement a check to see if the password contains any numeric digits using the `any()` function.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(...):
```

[00:06:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Password Strength Checker Implementation (Continued)

- **[Digit Validation Rule]** A strong password must contain at least one digit.
- To implement this, the code iterates through each character in the password string using a `for` loop.
- The `.isdigit()` method is used on each character to check if it is a numeric digit.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password)<8:
        return False
    if not any(char.isdigit() for char in password):
        return False
```

![Implementing digit validation in password strength checker](hover-notes-images/screenshot-01M8P3M3E1B3CRRHYC98011NZN.jpg)
[00:06:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:07:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Password Strength Checker Implementation (Continued)

- **[Rule 3: Presence of Lowercase Characters]** A password must contain at least one lowercase letter.
    - This is implemented by checking if it is **not** true that all characters are lowercase.
    - Specifically, the function uses `any()` combined with the `.islower()` method to verify the presence of lowercase characters.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(char.isdigit() for char in password):
        return False
    if not any(char.islower() for char in password):
        return False
```

![Implementing lowercase character check in password strength function](hover-notes-images/screenshot-01M8P3N4F22FMBR0P0SN2ZR0CH.jpg)
[00:07:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Next Step]** The speaker prepares to implement a similar check for uppercase characters to ensure the password has variety.

[00:08:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Rule 3: Presence of Uppercase Characters]** A strong password must contain at least one uppercase letter.
- To check this, the `any()` function is used in conjunction with the `.isupper()` method to iterate through the password.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(char.isdigit() for char in password):
        return False
    if not any(char.islower() for char in password):
        return False
    if not any(char.isupper() for char in password):
        return False
```

![Password strength checker implementation with multiple rules](hover-notes-images/screenshot-01M8P3P4M7AFCWF06Q5GJKR3W3.jpg)
[00:08:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Rule 4: Presence of Special Characters]** The speaker begins to implement a check for special characters (e.g., `!@#$%&*+_`).
- The logic involves checking if the password contains any characters from a predefined set of special symbols.
- If no special character is found, the function returns `False` to indicate a weak password.

[00:09:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Final Validation Rules]** To complete the checker, the function must verify the presence of uppercase characters and special characters.
- If any of these specific conditions are not met, the function returns `False`.
- If all conditions are satisfied, the function returns `True`, indicating a strong password.

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(char.isdigit() for char in password):
        return False
    if not any(char.islower() for char in password):
        return False
    if not any(char.isupper() for char in password):
        return False
    if not any(char in "!@#$%^&*_+" for char in password):
        return False
    return True
```

![Complete password strength checker function logic](hover-notes-images/screenshot-01M8P3PZWEGAP3A8KKAMZ5K439.jpg)
[00:09:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Testing the Function]** The speaker tests the function by passing a string that lacks certain required elements.
    - For example, a password like `"WeakPwd"` might fail if it lacks a digit or a special character.
    - In the demonstration, a password containing only uppercase and lowercase letters without digits or special characters is expected to return `False`.

```python
print(is_strong_password("WeakPwd"))
```

[00:10:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Testing the Password Strength Checker

- The completed function is tested with various inputs to verify that all validation rules work correctly in tandem.
- **[Test Case 1: Weak Password]** `"WeakPwd"`
    - This fails because it lacks a digit and a special character.
    - Result: `False`
- **[Test Case 2: Strong Password]** `"Str0ngPwd!"`
    - This passes because it meets all criteria: length $\ge$ 8, contains a digit (`0`), a lowercase letter, an uppercase letter, and a special character (`!`).
    - Result: `True`

![Testing is_strong_password with different inputs](hover-notes-images/screenshot-01M8P3QTQCGJ3AYZ21H68KZPEX.jpg)
[00:10:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def is_strong_password(password):
    """This function checks if the password is strong or not"""
    if len(password) < 8:
        return False
    if not any(char.isdigit() for char in password):
        return False
    if not any(char.islower() for char in password):
        return False
    if not any(char.isupper() for char in password):
        return False
    if not any(char in '!@#$%&*+_' for char in password):
        return False
    return True

# calling the function
print(is_strong_password("WeakPwd"))
print(is_strong_password("Str0ngPwd!"))
```

- **[Key Takeaway]** A single function can effectively manage multiple layers of validation by returning `False` as soon as any single requirement is not met.

[00:11:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Real-World Application: Shopping Cart Total Cost

- **[Goal]** To create a function that calculates the total cost of all items within a shopping cart.
- The cart is modeled as a list of dictionaries to handle multiple items, where each dictionary represents a single product with its own attributes.

```python
def calculate_total_cost(cart):
    pass
```

![Example 3: Calculate the Total Cost of Items in a Shopping Cart](hover-notes-images/screenshot-01M8P3RTRE97FTWC6DA971YNXE.jpg)
[00:11:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Data Structure]** The `cart` variable is implemented as a list containing dictionaries for each item:
    - Each dictionary holds key-value pairs such as `name` and `price`.

```python
cart = [
    {"name": "item1", "price": 10},
    {"name": "item2", "price": 20}
]
```

[00:12:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Real-World Application: Shopping Cart Total Cost

- To simulate a real-world shopping cart, a list of dictionaries is used.
- Each dictionary in the list represents a single product with three specific attributes: `name`, `price`, and `quantity`.

![Example cart data structure with Apple and Banana](hover-notes-images/screenshot-01M8P3SQYEFEQ8FW6EA5Y67G8D.jpg)
[00:12:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def calculate_total_cost(cart):
    pass

# Example cart data
cart = [
    {'name': 'Apple', 'price': 0.5, 'quantity': 4},
    {'name': 'Banana', 'price': 0.3, 'quantity': 6},
    {'name': 'Orange', 'price': 0.7, 'quantity': 3}
]
```

- **[Data Structure Breakdown]**
    - **List**: The outer container `cart` holds all the items.
    - **Dictionaries**: Each item (e.g., Apple, Banana, Orange) is a dictionary providing a structured way to store the item's details.
    - **Attributes**:
        - `name`: A string representing the product name.
        - `price`: A float representing the cost per unit.
        - `quantity`: An integer representing how many units are being purchased.

[00:13:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

#### Implementing the Calculation Logic

- **[Goal]** Iterate through the cart and accumulate the total cost.
- Initialize a `total_cost` variable to `0` to serve as an accumulator.
- Use a `for` loop to traverse each `item` dictionary within the `cart` list.
- For each item, multiply its `price` by its `quantity` and add the result to `total_cost` using the `+=` operator.

![Implementing the total cost calculation logic](hover-notes-images/screenshot-01M8P3TJ5352WSHS0936V363KT.jpg)
[00:13:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def calculate_total_cost(cart):
    total_cost = 0
    for item in cart:
        total_cost += item['price'] * item['quantity']
    return total_cost

# Example cart data
cart = [
    {'name': 'Apple', 'price': 0.5, 'quantity': 4},
    {'name': 'Banana', 'price': 0.3, 'quantity': 6},
    {'name': 'Orange', 'price': 0.7, 'quantity': 3}
]
```

[00:14:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Implementing the Calculation Logic

- The function iterates through the `cart` list, accessing each item's `price` and `quantity` to update a running total.

```python
def calculate_total_cost(cart):
    total_cost = 0
    for item in cart:
        total_cost += item['price'] * item['quantity']
    return total_cost
```

![Implementation of the total cost calculation loop](hover-notes-images/screenshot-01M8P3VG76EFGBRR1T235NT1MC.jpg)
[00:14:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[Execution]** To see the result, the function is called with the `cart` data, and the returned value is printed.

```python

# Example cart data
cart = [
    {'name': 'Apple', 'price': 0.5, 'quantity': 4},
    {'name': 'Banana', 'price': 0.3, 'quantity': 6},
    {'name': 'Orange', 'price': 0.7, 'quantity': 3}
]

# calling the function
total_cost = calculate_total_cost(cart)
print(total_cost)
```

- **[Output]** The final result for this specific cart is `5.899999999999999` (due to floating-point precision).

---

[00:15:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Palindrome Detection Example

- **[Concept]** A palindrome is a string that reads the same from both the front and the back.
    - Example: "ABA" is a palindrome because it is identical when read forwards or backwards.
- **[Goal]** Create a function that takes a string as input and determines whether it is a palindrome by comparing the original characters to their reversed sequence.

![Outline showing upcoming examples including Palindrome check](hover-notes-images/screenshot-01M8P3WCTXJTG833618CCWT4XK.jpg)
[00:15:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:16:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Palindrome Detection Implementation

To check if a string is a palindrome (reads the same forwards and backwards), the input must first be normalized to ensure that case sensitivity and whitespace do not interfere with the comparison.

- **Normalization Steps**:
    - Convert the string to lowercase using `.lower()`.
    - Remove spaces using `.replace(" ", "")`.
- **Reversal Technique**:
    - Use Python's slicing syntax `[::-1]` to create a reversed version of the normalized string.
- **Comparison**:
    - Compare the normalized string with its reversed counterpart using the `==` operator.

![Implementation of the is_palindrome function](hover-notes-images/screenshot-01M8P3XF3TQF52K8ZPZN55XWFJ.jpg)
[00:16:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def is_palindrome(s):
    s = s.lower().replace(" ", "")
    return s == s[::-1]
```

- **[Logic Flow]**:
    1. Input string `s` is processed.
    2. `s.lower()` handles case insensitivity.
    3. `.replace(" ", "")` removes spaces so phrases like "race car" are correctly identified as palindromes.
    4. `s[::-1]` generates the reverse.
    5. The function returns `True` if they match, otherwise `False`.

[00:17:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Palindrome Detection Implementation

- **[Logic]** To check if a string is a palindrome, the function compares the string to its reverse after normalizing it.
    - Normalization involves converting the string to lowercase and removing all spaces.

![Palindrome detection function and test cases](hover-notes-images/screenshot-01M8P3YAHZTMZQGVAP10KYR1VE.jpg)
[00:17:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def is_palindrome(s):
    s = s.lower().replace(" ", "")
    return s == s[::-1]

print(is_palindrome("A man a plan a canal Panama"))
print(is_palindrome("hello"))
```

- **[Test Cases]**
    - **Palindrome**: "A man a plan a canal Panama" returns `True` because the characters are identical forwards and backwards once spaces are removed.
    - **Non-Palindrome**: "hello" returns `False` because the reversed sequence does not match the original.

---

### Example 5: Calculate the factorials of a number using recursion

[00:18:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Palindrome Detection Results

Testing the `is_palindrome` function with different inputs demonstrates the effectiveness of the slicing and normalization logic:

- **[Test Case 1]** `"A man a plan a canal Panama"` returns `True` (correctly identifies the phrase as a palindrome).
- **[Test Case 2]** `"Hello"` returns `False` (correctly identifies it is not a palindrome).

![Output of palindrome detection tests](hover-notes-images/screenshot-01M8P3ZFEEPGCSVJEFJSKJ25GY.jpg)
[00:18:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

---

### Factorial Using Recursion

#### Recursion Concept

- **Definition**: Recursion occurs when a function calls itself within its own body.

#### Factorial Logic

- **Mathematical Definition**: The factorial of a number is the product of all positive integers less than or equal to that number.
    - Example: $$5! = 5 \times 4 \times 3 \times 2 \times 1$$
- **Recursive Approach**: To calculate a factorial, the function will call itself with a decremented value until it reaches a base case.

![Starting definition of factorial function](hover-notes-images/screenshot-01M8P3ZFEEZHF5BXRPQ5WM14KH.jpg)
[00:19:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:19:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Calculating Factorials Using Recursion

Recursion is used to solve the problem of finding a factorial by having a function call itself with a progressively smaller value.

![Implementation of the factorial function using recursion](hover-notes-images/screenshot-01M8P401YWER9TXEHTNJRBATEP.jpg)
[00:19:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def factorial(n):
    if n == 0:
        return 1
    else:
        return n * factorial(n-1)
```

- **[The Logic]**
    - **Base Case**: If `n == 0`, the function returns `1`. This is crucial to stop the recursion from continuing indefinitely.
    - **Recursive Step**: If `n` is not 0, the function returns `n * factorial(n-1)`.
- **[Execution Flow for&#32;`factorial(5)`]**
    - The process cascades down until it reaches the base case:
        - `5 * factorial(4)`
        - `4 * factorial(3)`
        - `3 * factorial(2)`
        - `2 * factorial(1)`
        - `1 * factorial(0)`
    - Once `factorial(0)` returns `1`, the values are multiplied back up the chain to produce the final result.

```python
print(factorial(5))

# Output: 120
```

[00:20:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Recursion Summary

- **[Core Mechanic]** Recursion involves a function calling itself within its own body.
- **[Termination]** The function continues to execute its recursive calls until a specific condition is met, preventing infinite loops.

---

### Example 6: A Function To Read A File and count the frequency of each word

- **[Objective]** Create a function that reads the contents of a text file and determines how many times each individual word appears.
- **[Setup]** The example uses a sample text file (`sample.txt`) containing the following content:
    - "Hello, how are you? My name is Krish."

![Example 6 heading in editor](hover-notes-images/screenshot-01M8P41MX0YN92CK05SYQWW36P.jpg)
[00:20:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:21:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Reading Files and Counting Word Frequency

To count the frequency of each word in a file, the most efficient and safe way to handle the file is by using the `with open()` function.

![Implementing a function to count word frequency from a file](hover-notes-images/screenshot-01M8P42YASGRCZ68XJ0AKE2V0V.jpg)
[00:21:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def count_word_frequency(file_path):
    word_count = {}
    with open(file_path, 'r') as file:
        for line in file:
            words = line.split()
```

- **[The&#32;`with`&#32;Statement]**
    - Using `with open(...) as file:` is the recommended approach for reading files.
    - It manages the file resource automatically, ensuring the file is properly closed after the code block finishes.
- **[File Modes]**
    - The `open()` function accepts a mode parameter.
    - `'r'` is used for **read mode**, allowing the program to read the content of the file.
    - Other modes like `'w'` (write) and `'a'` (append) exist but will be covered in later sessions.
- **[Processing Content]**
    - The `for line in file:` loop allows for iterating through the file line by line.
    - `line.split()` is used to break each line into a list of individual words based on whitespace.

[00:22:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Implementation of Word Frequency Logic

- **[Parsing Lines into Words]**
    - The `split()` method is used on each line to retrieve a list of words.
    - `split()` works by using whitespace as the default delimiter to separate the string into individual elements.
- **[Word Normalization]**
    - To ensure accurate counting, words must be standardized using the following methods:
        - `.lower()`: Converts the word to lowercase so that capitalization does not result in duplicate entries (e.g., "Hello" and "hello" become identical).
        - `.strip()`: Removes leading and trailing characters, such as punctuation or extra whitespace, ensuring the core word is isolated.

```python
def count_word_frequency(file_path):
    word_count = {}
    with open(file_path, 'r') as file:
        for line in file:
            words = line.split()
            for word in words:
                word = word.lower().strip(',!?:;"\'")
                if word in word_count:
                    word_count[word] += 1
                else:
                    word_count[word] = 1
    return word_count
```

![Implementation of word normalization in count_word_frequency](hover-notes-images/screenshot-01M8P4346JNS19Z60T4ETG42DW.jpg)
[00:23:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

[00:23:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Implementation of Word Frequency Logic

- **[Normalization]** To ensure words are counted accurately regardless of case or punctuation, each word is processed:
    - Converted to lowercase using `.lower()`
    - Stripped of common punctuation marks like `',', '?', ':', '!'` using `.strip()`
- **[Counting with&#32;`.get()`]** The dictionary `.get()` method is used to manage the word counts:
    - `word_count.get(word, 0)`
    - **[How it works]** It looks for the `word` in the dictionary. If the word is not found, it returns the default value of `0` instead of raising an error.
    - The result is then incremented by `1` and reassigned to that word in the dictionary.

![Using the .get() method for word frequency counting](hover-notes-images/screenshot-01M8P44VM3CK25ZWS4CK322GK3.jpg)
[00:24:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def count_word_frequency(file_path):
    word_count = {}
    with open(file_path, 'r') as file:
        for line in file:
            words = line.split()
            for word in words:
                word = word.lower().strip(',?!:;\"')
                word_count[word] = word_count.get(word, 0) + 1
    return word_count
```

### Example 7: Validate Email Address

[00:24:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Calling the Word Frequency Function

- **[Executing the Function]**
    - To use the `count_word_frequency` function, call it with the target file's path as a string argument.
    - The result (the dictionary of word counts) can be assigned to a variable for later use or printed directly.

```python
filepath = 'sample.txt'
word_frequency = count_word_frequency(filepath)
print(word_frequency)
```

- **[Critical Note on Indentation]**
    - In Python, indentation is a fundamental requirement for defining code blocks (like those inside functions, loops, or `with` statements).
    - Incorrect indentation is a common source of errors when implementing logic.

[00:25:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Debugging UnboundLocalError

- **[The Error]** An `UnboundLocalError` occurs when the code attempts to access a local variable that has not been assigned a value.
- **[The Cause]** In the word frequency function, the loop was incorrectly written as `for words in word:`.
    - Because `word` was the variable being defined within the loop, the interpreter could not find a pre-existing `word` to iterate over.
- **[The Fix]** The loop must iterate over the list of words created by `split()`, so the syntax should be `for word in words:`.

```python

# Corrected loop logic
for word in words:
    word = word.lower().strip(',!?:;\"\'\"')
    word_count[word] = word_count.get(word, 0) + 1
```

### Final Implementation: Word Frequency Counter

- **[Functionality]** The function reads a file, normalizes each word (lowercase and stripped of punctuation), and counts occurrences using a dictionary.
- **[Execution Example]** Calling `count_word_frequency('sample.txt')` results in a dictionary mapping each unique word to its frequency.

![Complete count_word_frequency function implementation](hover-notes-images/screenshot-01M8P466J5KETWXVAP8RK3938Y.jpg)
[00:26:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
def count_word_frequency(file_path):
    word_count = {}
    with open(file_path, 'r') as file:
        for line in file:
            words = line.split()
            for word in words:
                word = word.lower().strip(',!?:;\"\'\"')
                if word in word_count:
                    word_count[word] += 1
                else:
                    word_count[word] = 1
    return word_count

filepath = 'sample.txt'
word_frequency = count_word_frequency(filepath)
print(word_frequency)
```

- **[Output Analysis]**
    - Given a sample file, the output is a dictionary like: `{'hello': 1, 'world': 1, 'push': 2, ...}`.
    - This confirms the function correctly identifies and counts words, including handling repeated words like "push".

[00:26:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

- **[The Problem]** When collecting data like email subscriptions, it is necessary to validate that the input matches a correct format (e.g., `username@domain.com`) to prevent invalid data entry.
- **[Implementation via Regular Expressions]** The task is solved using Python's `re` module to match the input string against a predefined pattern.

![Email validation function using regular expressions](hover-notes-images/screenshot-01M8P46MS8FKZ1A80W4C0JS2NR.jpg)
[00:26:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
import re

# Email validation function
def is_valid_email(email):
    """This function checks if the email is valid."""
    pattern = r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
    return re.match(pattern, email) is not None

# Calling the function
print(is_valid_email("test@example.com")) # Output: True
print(is_valid_email("invalid-email")) # Output: False
```

- **[Pattern Breakdown]**
    - The `pattern` variable contains a regular expression string that defines the structure of a valid email.
    - `re.match(pattern, email)` checks if the provided `email` string conforms to that pattern.
    - The function returns `True` if a match is found and `False` otherwise.

[00:27:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

### Implementing Email Validation with Regular Expressions

- **[Regular Expressions]** To validate the format of an email, the `re` module is imported to use regular expression patterns.
- **[Pattern Breakdown]** The regex pattern used is `r'[a-zA-Z0-9._-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9.-]+$'`:
    - `[a-zA-Z0-9._-]+`: Matches the username part (letters, numbers, dots, underscores, or hyphens).
    - `@`: Matches the literal "@" symbol.
    - `[a-zA-Z0-9-]+`: Matches the domain name.
    - `\.[a-zA-Z0-9.-]+$`: Matches the dot followed by the top-level domain (e.g., .com, .net) at the end of the string.
- **[Implementation]** The function `is_valid_email(email)` uses `re.match(pattern, email)` to check if the input string conforms to the pattern. If a match is found, it returns `True`; otherwise, it returns `False`.

![Email validation function implementation using regex](hover-notes-images/screenshot-01M8P4839A0196WSDNFQDHCEDB.jpg)
[00:27:20](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062285#overview)

```python
import re

# Email validation function
def is_valid_email(email):
    """This function checks if the email is valid."""
    pattern = r'[a-zA-Z0-9._-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9.-]+$'
    return re.match(pattern, email) is not None

# Calling the function
print(is_valid_email("test@example.com")) # Output: True
print(is_valid_email("invalid-email"))   # Output: False
```

- **[Testing Results]**
    - Valid inputs like `test@example.com` return `True`.
    - Invalid inputs like `invalid-email` return `False`.

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

## Lambda Functions in Python

![Definition and syntax of Lambda functions](hover-notes-images/screenshot-01M8P48E29HV4YYB57RSD0GMEN.jpg)
[00:00:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Definition]** Lambda functions are small, anonymous functions defined using the `lambda` keyword.
    - **Anonymous** means the function does not have a formal name.
- **[Key Characteristics]**
    - They can accept any number of arguments.
    - They are restricted to having only one expression (one single piece of logic).
    - They are commonly used for short, quick operations or as arguments passed into higher-order functions.
- **[Syntax]**

```python
lambda arguments: expression
```

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Comparing Regular Functions and Lambda Functions

- **[Standard Function Definition]** A traditional function requires the `def` keyword, a specific name, defined parameters, and an explicit `return` statement.

```python
def addition(a, b):
    return a + b

addition(2, 3) # Output: 5
```

- **[Lambda Function Concept]** Lambda functions are also known as anonymous functions because they are functions without a name.
- **[When to use]** They are ideal for situations where you need a small, simple function that contains only one expression or logic operation.
- **[Comparison]** Instead of writing a wholesome function definition, a lambda function can handle the task more concisely if there is just one expression, even if there are multiple parameters.

![Standard function definition for addition](hover-notes-images/screenshot-01M8P49HBA13ZXTYX2Z71HEBP9.jpg)
[00:01:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Lambda Syntax Overview]**
    - The general syntax is: `lambda arguments: expression`
    - They can take any number of arguments but are limited to a single expression.
    - They are commonly used for short operations or as arguments to higher-order functions.

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Converting Regular Functions to Lambda Functions

- A standard function can be refactored into a lambda function to make it more concise
- **[Syntax]**

```python
lambda arguments: expression
```

        - `lambda`: The keyword that initiates the anonymous function
        - `arguments`: The inputs passed to the function (e.g., `a, b`)
        - `expression`: The single operation or task the function performs (e.g., `a + b`)
- **Assigning Lambda to a Variable**
    - While lambda functions are anonymous, you can assign them to a variable to call them later
    - This allows you to use the function without the `def` keyword

```python

# Converting a standard function to a lambda assigned to 'addition'
addition = lambda a, b: a + b

# Calling the lambda function
print(addition(2, 3))
```

![Calling an assigned lambda function](hover-notes-images/screenshot-01M8P4AA3PZHAX00RDZG1YYC8X.jpg)
[00:02:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Verification]**
    - Using `type(addition)` will confirm that the variable holds a `<class 'function'>` type, even though it was defined via `lambda`.

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Calling Lambda Functions

- **[Execution]** To use a lambda function, call the variable name and pass the required arguments in parentheses.
- **[Automatic Evaluation]** The expression within the lambda is automatically evaluated based on the provided arguments.

```python
addition = lambda a, b: a + b
print(addition(5, 6))

# Output: 11
```

![Calling a lambda function with arguments](hover-notes-images/screenshot-01M8P4B3VTSN6QQZ2JA35H4WGM.jpg)
[00:03:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Creating a Conditional Function

- **[Purpose]** Standard functions can be used to implement logic like checking if a number is even.
- **[Logic]** Use the modulo operator `%` to check if the remainder of a number divided by 2 is equal to 0.

```python
def even(num):
    if num % 2 == 0:
        return True

even(24)

# Output: True
```

![Defining an even number check function](hover-notes-images/screenshot-01M8P4B3VT36R11MBYQ6XDYC8B.jpg)
[00:03:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Refactoring Parity Check to Lambda

- A standard function used to check if a number is even can be converted into a lambda function for brevity
- **[Implementation]**

```python

# Standard function version
def even(num):
    if num%2==0:
        return True

# Lambda function version
even1 = lambda num: num%2==0

print(even1(12)) # Output: True
```

![Lambda function version of even check](hover-notes-images/screenshot-01M8P4C5HNWJGQDZ8BEE1CC75F.jpg)
[00:04:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Argument Naming]**
    - The names used for parameters in a lambda function (e.g., `num`, `a`, `b`, `x`) are entirely arbitrary
    - You can choose any identifier that makes sense for your specific logic

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Refactoring Addition to a Lambda Function

- **[Standard Function Approach]** A regular function can be defined using `def` to handle multiple parameters and return a result.

```python
def addition(x, y, z):
    return x + y + z

addition(12, 13, 14)

# Output: 39
```

- **[Lambda Function Approach]** The same logic can be condensed into a single line using `lambda`. This is useful for saving time and reducing verbosity for simple tasks.

```python
addition1 = lambda x, y, z: x + y + z

# Calling the lambda function
print(addition1(12, 13, 14))

# Output: 39
```

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Advanced Lambda Applications

- **[Power of Lambda]** While lambda functions are limited to a single expression, they can be used to perform complex operations on entire collections when combined with specific built-in functions.
- **[Upcoming Concepts]** To unlock more advanced features, it is necessary to understand:
    - `map()`: Used for applying a function to every item in a collection.
    - `filter()`: Used for selecting items from a collection based on a condition.

#### Preview: Using Lambda with `map()`

- **[Scenario]** Given a list of numbers (e.g., `[1, 2, 3, 4, 5, 6]`), a lambda function can be used to find the square of each number in a single line of code.

```python

## map() concept preview
numbers = [1, 2, 3, 4, 5, 6]

# Goal: find the square of each number
```

![Previewing the map() function with a list of numbers](hover-notes-images/screenshot-01M8P4DZXAZFCBEEW0DZ5DWZ28.jpg)
[00:06:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Calculating Squares with Functions

- **[Single Value Approach]** A simple function can be defined to take one number and return its square using the exponentiation operator `**`.

```python

# nap()
numbers = [1, 2, 3, 4, 5, 6]

def square(number):
    return number**2

print(square(2))

# Output: 4
```

![Defining a function to square a number](hover-notes-images/screenshot-01M8P4EXB0QQN4KH1NPZ1B99E0.jpg)
[00:07:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[List Processing Approach]** To apply this logic to an entire list of numbers, the function must be refactored to accept the list as a parameter and use a `for` loop to iterate through each element.
    - The function iterates through the collection
    - It performs the operation on each item
    - It returns the resulting collection

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### The `map()` Function

- **[Definition]** `map()` is a built-in function that applies a given function to every item in an iterable (such as a list or any other collection).
- **[Parameters]** `map()` requires two primary arguments:
    - **Function**: The logic/operation to be applied to each element.
    - **Iterables**: The collection of items to be processed.

#### Using `map()` with `lambda` Functions

- Instead of defining a full function using `def`, you can pass a `lambda` function directly into `map()` for concise code.
- **[Example: Squaring Numbers]**
    - To square every number in a list, you can pass a lambda that takes `x` and returns `x**2`.

```python

# numbers = [1, 2, 3, 4, 5, 6]

# Goal: square each number
map(lambda x: x**2, numbers)
```

![Documentation for the map function](hover-notes-images/screenshot-01M8P4FWS5GJS1569A5PRWW0DC.jpg)
[00:08:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[How it works]**
    - The lambda function `lambda x: x**2` defines the operation.
    - The `numbers` list provides the data.
    - `map()` iterates through `numbers`, applies the squaring logic to each, and returns a map object.

> **Note on the return type**: `map()` returns a map object, which is an iterator that computes the function using arguments from each of the iterables. It stops when the shortest iterable is exhausted.

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

### Using `map()` with Lambda Functions

- **[The&#32;`map()`&#32;Function]** Applies a specific function to every item in a provided collection (like a list).
- **[Lazy Loading]**
    - By default, `map()` returns a `map object` rather than a new list.
    - This object uses a **lazy loading** technique, meaning the elements are not fully initialized or computed until they are explicitly requested.
    - To view the actual transformed values, you must convert the map object into a list using the `list()` constructor.

![The map object being returned instead of a list](hover-notes-images/screenshot-01M8P4G1K53VQ1W4W8ZAHZHMTB.jpg)
[00:09:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Practical Implementation]** Combining `list()`, `map()`, and `lambda` allows for concise data transformation.

```python

# map(-): applies a function to all items in a list
numbers = [1, 2, 3, 4, 5, 6]

def square(number):
    return number**2

# Using map with a lambda function to square every number
list(map(lambda x: x**2, numbers))

# Output: [1, 4, 9, 16, 25, 36]
```

![Converting a map object to a list to see the results](hover-notes-images/screenshot-01M8P4G1K6AA1Y4BS60A4HC2EJ.jpg)
[00:09:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062299#overview)

- **[Upcoming Concepts]**
    - `filter()`: A function used for selecting specific items from a collection based on a condition (to be covered in detail later).

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Definition]** Applies a given function to all items in an input list (or any other iterable)
    - It returns a `map object`, which is an iterator
    - It is particularly useful for transforming data in a list comprehensively

### Demonstrating Transformation with a `square` function

- To illustrate why `map()` is used, a custom function can be created to perform specific arithmetic on each element

```python
def square(x):
    return x * x
```

- **[Testing the function]** Calling the function with a single integer to verify the logic:
    - `square(4)` returns `16`
    - `square(10)` returns `100`

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Manual Transformation vs. `map()`

- **[The Manual Approach]** To apply an operation to every element in a list without `map()`, one must:
    - Create an empty list
    - Iterate through every element in the source list
    - Perform the operation on each element
    - Use the `.append()` method to add the result to the new list
- **[The&#32;`map()`&#32;Advantage]** Instead of writing multiple lines of boilerplate code for iteration and appending, `map()` can be used to directly apply a function to all items in an iterable.

```python

# Manual way (verbose)
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
new_list = []
for n in numbers:
    new_list.append(n * n)

# Using map (concise)

# list(map(lambda x: x*x, numbers))
```

![Defining a list of numbers for transformation](hover-notes-images/screenshot-01M8P4JJMCS4YHSXS1VTMW7XQD.jpg)
[00:01:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Comparing the logic]**
    - The manual way requires managing the state of a new list and the loop mechanics.
    - `map()` abstracts these steps away, focusing only on the function to be applied and the data source.

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Mechanics of the `map()` Function

- **[Input Parameters]** The `map()` function typically requires two arguments:
    - The **function name** (the operation to perform).
    - The **iterable** (the collection of data to transform).
- **[Syntax Detail]** When passing the function as an argument, you do not use parentheses after the function name.

```python

# numbers is the iterable
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

# map(function, iterable)

# Note: 'square' is passed without brackets
map(square, numbers)
```

- **[Execution Flow]**
    - `map()` iterates through every number in the collection.
    - It calls the specified function for each individual element.
    - In the example, it applies the `square` operation to every number in the `numbers` list.
- **[Converting Results]**
    - Executing `map()` alone returns a `map object` (an iterator at a specific memory location).
    - To obtain the actual transformed values as a usable collection, wrap the call in the `list()` constructor.

```python

# Converting the map object to a list to see the squared values
list(map(square, numbers))
```

![Executing map() with a function and an iterable](hover-notes-images/screenshot-01M8P4KEZZQBQTHJYGZK0BG6WZ.jpg)
[00:02:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Basic&#32;`map()`&#32;usage]** A standard function can be passed as the first argument to `map()` to transform an entire list
    - Example: `list(map(square, numbers))` applies the `square` function to every element in `numbers`

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
list(map(square, numbers))

# Output: [1, 4, 9, 16, 25, 36, 49, 64]
```

![Applying the square function to a list using map()](hover-notes-images/screenshot-01M8P4MAEQZQH5X40QV4T074BC.jpg)
[00:03:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Combining&#32;`map()`&#32;and&#32;`lambda`]** For simple, single-expression operations, a `lambda` function can be used directly inside `map()` to make the code more concise
    - This eliminates the need to write a separate `def` block for a simple task

```python

# Using map with a lambda function for the same operation
list(map(lambda x: x**2, numbers))

# Output: [1, 4, 9, 16, 25, 36, 49, 64]
```

![Using map with a lambda function for concise transformation](hover-notes-images/screenshot-01M8P4MAERVNJBRXKJ5K5FES2K.jpg)
[00:03:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Flexibility of Operations]** The lambda function passed to `map()` can perform any arbitrary operation, such as:
    - Squaring a number (`x * x`)
    - Adding a constant (`x + 10`)
    - Multiplication or division
- **[Implementation Example]**

```python

# Using a lambda function to square numbers in a list
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
list(map(lambda x: x*x, numbers))
```

![Using map() with a lambda function to square numbers](hover-notes-images/screenshot-01M8P4NBRRZ1H47RAKE15KMKVR.jpg)
[00:04:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Resulting Output]**
    - The operation is applied to each element, yielding a new collection of transformed values.
    - Example output: `[1, 4, 9, 16, 25, 36, 49, 64]`

### Mapping Multiple Iterables

- **[The Concept]** Beyond single collections, it is possible to use `map()` to process multiple iterables simultaneously.
- **[Setup for demonstration]**

```python

### Map multiple iterables
numbers1 = [1, 2, 3]
```

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Mapping Multiple Iterables

- The `map()` function can accept multiple iterables to perform element-wise operations between them
    - The function passed to `map()` must be able to accept the same number of arguments as there are iterables being passed
    - In the example, the lambda function takes two parameters (`x` and `y`) because two lists are provided

```python
numbers1 = [1, 2, 3]
numbers2 = [4, 5, 6]

# Using map with two iterables and a lambda function that adds them
added_numbers = map(lambda x, y: x + y, numbers1, numbers2)
```

![Mapping multiple iterables with a lambda function](hover-notes-images/screenshot-01M8P4P7KKW7FDBRT5RNDQG57F.jpg)
[00:05:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[Key Behavior]**
        - `map(func, *iterables)` creates an iterator that computes the function using arguments from each of the iterables
        - **[Termination Condition]** The process stops automatically when the shortest iterable is exhausted

```mermaid
flowchart TD
    A[Start map with multiple iterables] --> B{Are all iterables exhausted?}
    B -- No --> C[Take next element from each iterable]
    C --> D[Apply function to elements]
    D --> B
    B -- Yes: Shortest list is finished --> E[Stop iteration]
```

[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Mapping Multiple Iterables (Continued)

- **[Implementation]** By providing a second list as an argument, `map()` can combine elements from both iterables using a lambda function

```python
numbers1 = [1, 2, 3]
numbers2 = [4, 5, 6]
added_numbers = list(map(lambda x, y: x + y, numbers1, numbers2))
print(added_numbers)

# Output: [5, 7, 9]
```

![Adding two lists element-wise using map()](hover-notes-images/screenshot-01M8P4Q4FVE8WHKW598H0P3YJK.jpg)
[00:06:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Using `map()` for Type Conversion

- **[Converting Strings to Integers]** `map()` is highly effective for performing typecasting on every element in a collection at once
    - This is useful when dealing with data that arrives as strings but needs to be processed as numbers

```python

# map() to convert a list of strings to integers
str_numbers = ['1', '2', '3', '4', '5']
int_numbers = list(map(int, str_numbers))
print(int_numbers)

# Output: [1, 2, 3, 4, 5]
```

![Converting a list of strings to integers using map(int, ...)](hover-notes-images/screenshot-01M8P4Q4FVBDKW0G2VM0SJ0THW.jpg)
[00:06:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[How it works]** The `int` function is passed as the first argument to `map()`, applying it to each string in `str_numbers` to produce a new list of integers.

[00:07:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Using Built-in Functions with `map()`

- **[The Versatility of&#32;`map()`]** Beyond lambda functions, `map()` can accept any built-in Python function to perform transformations
    - For example, `int` can be used to convert a list of numeric strings into actual integers

```python

# map() to convert a list of strings to integers
str_numbers = ['1', '2', '3', '4', '5']
int_numbers = list(map(int, str_numbers))

print(int_numbers) # Output: [1, 2, 3, 4, 5]
```

- **[Critical Syntax Rule]** When passing a function to `map()`, do **not** use parentheses
    - **Correct**: `map(int, str_numbers)`
    - **Incorrect**: `map(int(), str_numbers)` (this would attempt to call the function immediately rather than passing it as a reference)

### Applying String Methods with `map()`

- **[Transforming Text]** You can use `map()` to apply string methods to an entire list of words to normalize or change their casing
- **[Implementation Example]**

```python
words = ['apple', 'banana', 'cherry']

# Applying the .upper() method to every word in the list
upper_words = list(map(str.upper, words))
```

![Applying the .upper() method using map()](hover-notes-images/screenshot-01M8P4R0DM7BBNK6GTV97BX9SE.jpg)
[00:07:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Transforming Strings to Uppercase

- **[Implementation]** Using `str.upper` as the function passed to `map()` allows for a concise way to convert all elements in a list to uppercase.

```python
words = ['apple', 'banana', 'cherry']
upper_word = list(map(str.upper, words))
print(upper_word)

# Output: ['APPLE', 'BANANA', 'CHERRY']
```

### Mapping Over a List of Dictionaries

- **[The Problem]** When dealing with a list of dictionaries (e.g., a list of user profiles), you often need to extract a specific value from every dictionary in that list.
- **[The Solution]** You can define a helper function that takes a single dictionary as an argument and returns the desired value, then pass that function to `map()`.

```python

# Helper function to extract a name from a dictionary
def get_name(person):
    return person['name']

# Example of applying map to a list of dictionaries

# (Setup for the next steps)
people = [
    {'name': 'Alice', 'age': 25},
    {'name': 'Bob', 'age': 30}
]
```

![Defining a helper function to extract a value from a dictionary](hover-notes-images/screenshot-01M8P4RZ3JPSW6GHFHM4QBY22Z.jpg)
[00:08:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Using `map()` with Custom Functions on Dictionaries

- **[Extracting Data from Collections]** `map()` can be used to process a list of dictionaries by passing a function that targets a specific key
- **[Implementation Example]**

```python
def get_name(person):
    return person['name']

people = [
    {'name': 'Krish', 'age': 32},
    {'name': 'Jack', 'age': 33}
]

# Using map() to extract only the names from the list of dictionaries
names = list(map(get_name, people))
print(names)

# Output: ['Krish', 'Jack']
```

![Using map() to extract names from a list of dictionaries](hover-notes-images/screenshot-01M8P4T775QBDAK5W35RXHQQCR.jpg)
[00:10:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

- **[The Process]**
    - A helper function `get_name` is defined to accept a dictionary and return the value associated with the `'name'` key
    - `map(get_name, people)` applies this logic to every dictionary within the `people` list
    - The resulting map object is converted to a `list` to make the extracted names accessible and printable

[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

### Conclusion: The Power of `map()`

- **[Versatility]** The `map()` function is a versatile tool for applying transformations to any iterable data structure
    - It works with regular functions
    - It works with `lambda` functions
    - It can handle multiple iterables simultaneously
- **[Efficiency & Readability]** Using `map()` allows for more efficient and readable code by performing transformations in a single line without the need for explicit manual loops

![Results of mapping a custom function over a list of dictionaries](hover-notes-images/screenshot-01M8P4V6PNZ2G4EMPMWPZ8X6H5.jpg)
[00:10:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

```python

# Example of extracting names from a list of dictionaries using map()
def get_name(person):
    return person['name']

people = [
    {'name': 'Krish', 'age': 32},
    {'name': 'Jack', 'age': 33}
]

print(list(map(get_name, people)))

# Output: ['Krish', 'Jack']
```

![Summary of the map() function's capabilities](hover-notes-images/screenshot-01M8P4V6PNY41V0FA10DSXDJX6.jpg)
[00:10:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062303#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

## The `filter()` Function in Python

![Definition of the filter() function](hover-notes-images/screenshot-01M8P4VY4MYW9VM9MD9G7NNA6C.jpg)
[00:00:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

- **[Definition]** The `filter()` function constructs an iterator from elements of an iterable for which a provided function returns `True`.
- **[Purpose]** It is used to filter out items from a list (or any other iterable) based on a specific condition.

### Implementing a Condition for Filtering

- **[The Logic]** To use `filter()`, you first need a function that evaluates each element and returns a boolean (`True` or `False`).
- **[Example: Even Number Check]** A function can be defined to check if a number is even by using the modulo operator (`%`).

```python
def even(num):
    if num % 2 == 0:

# (Logic to return True if even)
```

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering Elements with `filter()`

- **[Core Purpose]** The `filter()` function is used to construct an iterator from elements of an iterable for which a specific function returns `True`.
- **[Problem Statement]** Given a list of elements, how can we efficiently filter out only the items that satisfy a specific condition?

![Defining a list of numbers to be filtered](hover-notes-images/screenshot-01M8P4WZ62AQ261JNZNEBEGSY2.jpg)
[00:01:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# A list of numbers to test against a condition
lst = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
```

- **[Manual Approach vs.&#32;`filter()`]**
    - A manual way would involve iterating through all elements in the list
    - Checking the condition for each element
    - Appending the elements that return `True` to a new list
    - `filter()` provides a more direct, built-in way to perform this task

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Using `filter()` with a Predicate Function

- **[Parameters]** The `filter()` function typically takes two arguments:
        - A function (the predicate) that defines the condition.
        - An iterable (the collection to be filtered).
- **[Logic]** The function is applied to each element in the iterable. Only elements that satisfy the condition (i.e., the function returns `True`) are included in the output.
- **[Implementation]** Because `filter()` returns a filter object (an iterator), you must wrap it in `list()` to view the resulting elements.

![Syntax for filter(function, iterable)](hover-notes-images/screenshot-01M8P4XY5TKA8E9SKW1PGYDKCM.jpg)
[00:02:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python
def even(num):
    if num % 2 == 0:
        return True

lst = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]

# Converting the filter object to a list to see the results
list(filter(even, lst))
```

![Executing filter() and converting to a list](hover-notes-images/screenshot-01M8P4XY5VZ9CFCAN5AKKAHHXC.jpg)
[00:02:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

- **[Result]** In the example above, the output is a list containing only the even numbers from the original list:
    - `[2, 4, 6, 8, 10, 12]`

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering with `filter()` and `lambda`

- **[The Goal]** To extract specific items from a list (e.g., numbers greater than 5) using a single line of code.
- **[Implementation]** By passing a `lambda` function as the first argument to `filter()`, the condition can be defined inline.

![Filtering numbers greater than five using a lambda function](hover-notes-images/screenshot-01M8P4YQ8X6HARSEW4AVAKCVGQ.jpg)
[00:03:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# goal: get numbers > 5

greater_than_five = list(filter(lambda x: x > 5, numbers))

# Result: [6, 7, 8, 9]
```

- **[Breakdown of the Lambda]**
    - `lambda x: x > 5`: The `x` represents the individual element being checked, and `x > 5` is the expression that returns `True` or `False`.
    - The `filter()` function applies this logic to every item in the `numbers` list.
    - `list()` is used to convert the resulting filter object back into a viewable list.

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering with Multiple Conditions

- **[Goal]** To filter an iterable based on more than one requirement (e.g., a number must be both even AND greater than a certain threshold).
- **[Implementation]** Use logical operators like `and` within the lambda expression to combine conditions.

![Filtering with a lambda function and multiple conditions](hover-notes-images/screenshot-01M8P4ZN26E1ER42QCH147S6VG.jpg)
[00:04:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# Numbers to be filtered
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Filter for numbers that are even AND greater than 5
even_and_greater_than_five = list(filter(lambda x: x % 2 == 0 and x > 5, numbers))

print(even_and_greater_than_five)
```

- **[Logic Breakdown]**
    - `x % 2 == 0`: Checks if the number is even.
    - `x > 5`: Checks if the number is greater than 5.
    - `and`: Ensures the element is only included if both parts are `True`.
- **[Result]** Given the input `[1, 2, 3, 4, 5, 6, 7, 8, 9]`, only `[6, 8]` would satisfy both conditions.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering with Multiple Conditions

- **[The Goal]** To extract elements from a list that satisfy more than one requirement (e.g., being both greater than a certain value AND being even).
- **[Implementation]** By using logical operators like `and` within the `lambda` expression, multiple predicates can be evaluated for each item.

![Filtering with multiple conditions using lambda and and](hover-notes-images/screenshot-01M8P51R44T2YC9SN99THW616K.jpg)
[00:05:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Goal: get numbers > 5 AND even numbers
even_and_greater_than_five = list(filter(lambda x: x > 5 and x % 2 == 0, numbers))

print(even_and_greater_than_five)
```

- **[Logic Breakdown]**
    - `x > 5`: The first condition.
    - `and`: The logical operator requiring both sides to be `True`.
    - `x % 2 == 0`: The second condition (checking for evenness).
- **[Result]** For the list `[1, 2, 3, 4, 5, 6, 7, 8, 9]`, the output is `[6, 8]`.
    - `6` and `8` are the only numbers that are both greater than 5 and divisible by 2.
    - Other numbers like `7` are greater than 5 but odd, so they are excluded.

[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering Dictionaries with `filter()`

- **[The Goal]** To filter a list of dictionaries based on a specific value within each dictionary (e.g., finding people older than 25).
- **[Implementation]** The `filter()` function can be used alongside a `lambda` function that accesses a specific key in the dictionary to evaluate the condition.

![Filtering a list of dictionaries by age](hover-notes-images/screenshot-01M8P519F7R2270A20V0EKWHV6.jpg)
[00:06:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# List of dictionaries representing people
people = [
    {'name': 'Krish', 'age': 32},
    {'name': 'Jack', 'age': 33}
]

# Filter to find people where age > 25

# Note: The speaker begins defining the function/logic here

# def age_greater_than_25(person):

# return person['age'] > 25
```

- **[Logic]**
    - The `lambda` (or a defined function) receives a single dictionary from the list as its argument.
    - It accesses the value using the key: `person['age']`.
    - It returns `True` if the value meets the condition, allowing `filter()` to include that dictionary in the result.

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Filtering a List of Dictionaries

- **[The Goal]** To filter a collection of dictionaries based on a specific value within each dictionary (e.g., finding people older than 25).
- **[Implementation]** Define a helper function that accepts a single dictionary as an argument and returns a boolean based on the desired condition. This function is then passed to `filter()`.

![Filtering dictionaries by age using a custom function](hover-notes-images/screenshot-01M8P52RND4RRV89R9DQQ2626E.jpg)
[00:07:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

```python

# A list of dictionaries representing people
people = [
    {'name': 'Krish', 'age': 32},
    {'name': 'Jack', 'age': 33},
    {'name': 'John', 'age': 25}
]

# Helper function to check the condition
def age_greater_than_25(person):
    return person['age'] > 25

# Apply filter using the helper function
result = list(filter(age_greater_than_25, people))

print(result)
```

- **[Logic Breakdown]**
    - `def age_greater_than_25(person):`: The function takes one parameter, `person`, which represents an individual dictionary from the list.
    - `return person['age'] > 25`: The function accesses the value of the `'age'` key and evaluates if it is strictly greater than 25.
    - `filter(age_greater_than_25, people)`: The `filter()` function iterates through the `people` list, calling the helper function for each dictionary. Only those that return `True` are kept.
- **[Result]** The output is a list containing only the dictionaries where the age is greater than 25:
    - `[{'name': 'Krish', 'age': 32}, {'name': 'Jack', 'age': 33}]`

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

### Conclusions on `filter()`

- **[Core Purpose]** A powerful tool for creating iterators that filter items out of an iterable based on a specific function.
- **[Common Use Cases]**
    - Data cleaning
    - Filtering specific objects
    - Removing unwanted elements from lists and collections
- **[Benefits]** Provides more concise and efficient code for processing and manipulating collections in Python.

![Summary of filter() function conclusions](hover-notes-images/screenshot-01M8P53XBQ4RX0YXAFC8HF9ZRG.jpg)
[00:08:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062305#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

## Modules and Packages

- **[Purpose]** Modules and packages help organize and reuse code
    - This allows you to use existing functions instead of writing everything from scratch

### Importing Modules

- To use the functions within a module, you must first import it
- **[Example]** Importing the `math` module:

```python
import math
```

![Importing the math module in Python](hover-notes-images/screenshot-01M8P543KXQ4WPP29X3KNK4E0P.jpg)
[00:00:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Using Inbuilt Mathematical Functions

- Modules provide access to many inbuilt functions, particularly for mathematical operations
- **[Example]** Calculating a square root using the `math` module:

```python
import math
math.sqrt(16)
```

![Using math.sqrt() to find the square root of 16](hover-notes-images/screenshot-01M8P55DEADS6WNTJBS9HNGD8J.jpg)
[00:01:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- Executing `math.sqrt(16)` returns `4.0`
- If a package (like `numpy`) is not already installed on the system, it must be installed before it can be imported via the `import` keyword

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing Specific Members from a Module

- You can import specific functions or constants directly from a module using the `from` keyword
- **[Benefit]** This allows you to call the functions directly by name without using the module prefix (e.g., calling `sqrt()` instead of `math.sqrt()`)
- **[Example]** Importing both `sqrt` and `pi` from the `math` module:

```python
from math import sqrt, pi

print(sqrt(16))
print(sqrt(25))
print(pi)
```

![Importing sqrt and pi from the math module](hover-notes-images/screenshot-01M8P569RY1AHYBG9Y8R3404HP.jpg)
[00:02:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- When you use this syntax, you can access the imported members directly:
    - `sqrt(16)` returns `4.0`
    - `pi` returns the constant value (approximately `3.141592653589793`)

### Exploring Module Contents

- You can discover available functions and constants within a module by typing the module name followed by a dot in an interactive environment
- **[Example]** Typing `math.` in a Python shell/notebook will trigger autocomplete, showing available members such as:
    - `pow`
    - `pi`
    - `sqrt`
    - `isdecimal`
    - `isdigit`
    - (and many others)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing Specific Members from a Module

- Packages often contain multiple functions that can be used directly
- To import specific functions rather than the whole module, use the `from ... import ...` syntax
- **[Example]** Importing `sqrt` and `pi` from the `math` module:

```python
from math import sqrt, pi

print(sqrt(16))
print(sqrt(25))
print(pi)
```

![Importing specific functions from the math module](hover-notes-images/screenshot-01M8P5750ADSQ8GMBN4W6836PM.jpg)
[00:03:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Using Aliases for Modules

- An alias is a shorthand name given to a module to make it easier to reference in code
- **[Example]** Importing `numpy` with the alias `np`:

```python
import numpy as np
```

![Importing numpy with an alias](hover-notes-images/screenshot-01M8P5750BCGEHYQCWZE96BD13.jpg)
[00:03:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- Instead of writing the full module name (e.g., `numpy.array()`), you can use the alias (e.g., `np.array()`)
- **[Note]** NumPy is a library specifically used for creating and performing operations on arrays

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Handling Missing Modules

- When attempting to import a package that is not installed on the system, Python raises a `ModuleNotFoundError`
- **[Example]** Attempting to import `numpy` without prior installation:

```python
import numpy as np
```

![ModuleNotFoundError when importing numpy](hover-notes-images/screenshot-01M8P58A139A808JJ5SAPKSFHW.jpg)
[00:04:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Why this happens]** While some packages are included by default in a Python environment, many external libraries must be manually installed

### Managing Dependencies with `requirements.txt`

- To ensure all necessary packages are available, you can create a `requirements.txt` file
- **[Process]**
    1. Create a file named `requirements.txt` in your project directory
    2. List the required packages inside the file (one per line)

![Contents of requirements.txt with ipykernel and numpy](hover-notes-images/screenshot-01M8P58A133EG3REX2YG92TNXW.jpg)
[00:04:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

```text
ipykernel
numpy
```

- Once the file is saved, you can install all listed dependencies at once using the terminal
- **[Command]** Use `pip` with the `-r` flag to point to your requirements file:

```bash
pip install -r requirements.txt
```

![Installing requirements via terminal](hover-notes-images/screenshot-01M8P58A14JP495W58MV2PYT9J.jpg)
[00:04:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- This method is efficient for setting up environments and ensuring that all collaborators have the same library versions installed.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Installing Packages via requirements.txt

- Dependencies for a project can be listed in a file named `requirements.txt`
- **[Process]** To install all listed packages into the current virtual environment, use the `pip install` command followed by the filename in the terminal
- **[Example]** If `requirements.txt` contains:

```text
ipykernel
    numpy
```

  Running `pip install numpy` (or installing from the file) will download and install the specified libraries into the `venv` directory

![requirements.txt file contents](hover-notes-images/screenshot-01M8P59436DVTQ59AM4K39CMGR.jpg)
[00:05:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Using NumPy

- Once a package like NumPy is installed, it can be imported into a Python script or notebook
- **[Example]** Importing NumPy with an alias and creating a basic array:

```python
import numpy as np

# Creating a simple array
print(np.array([1, 2, 3, 4]))
```

![Importing and using NumPy to create an array](hover-notes-images/screenshot-01M8P59436SXVN428T2XJWR3T2.jpg)
[00:05:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- The output of `np.array([1, 2, 3, 4])` is a NumPy array object

### Importing All Members from a Module

- You can import every function, constant, and class from a module at once using the asterisk (`*`) wildcard
- **[Syntax]** `from module_name import *`
- **[Example]** Importing everything from the `math` module:

```python
from math import *
```

- **[Note]** This makes all members of the module available in the current namespace without needing a prefix (e.g., you can use `sqrt()` instead of `math.sqrt()`)

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing All Members Using Wildcard

- Using `from module import *` allows you to access all functions, classes, and constants within a module directly, without needing to use the module name as a prefix
- **[Example]** Importing everything from the `math` module:

```python
from math import *

print(sqrt(16))
print(pi)
```

![Using from math import * to access sqrt and pi directly](hover-notes-images/screenshot-01M8P5AEPK6H2ZQDECJ6SGW93D.jpg)
[00:06:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Result]** In this example, `sqrt(16)` returns `4.0` and `pi` returns `3.141592653589793` because the functions are available in the local namespace
- **[Note]** This syntax is a way to import a package or module so that all its contents are accessible immediately.

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Creating a Custom Package

- Just as you can import built-in libraries like `math`, you can create your own custom modules or packages to be used across different files in your project
- **[Process]** To create a package, you must organize your modules within a specific folder structure

![Creating a new package folder in the file explorer](hover-notes-images/screenshot-01M8P5B9Y5CBVKZNNAHXSPFBZM.jpg)
[00:07:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Requirement]** A folder must contain an `__init__.py` file to be recognized by Python as a package

![Creating the required __init__.py file inside the package folder](hover-notes-images/screenshot-01M8P5B9Y6F330YFENBFY3SJA3.jpg)
[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### The Role of `__init__.py`

- `__init__.py` is a special file used in Python to define packages
    - It is used to initialize the package's namespace

![__init__.py file with purpose comment](hover-notes-images/screenshot-01M8P5CXKQ9BX5WWK88JY2W8JW.jpg)
[00:08:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

```python
"""
__init__.py is a special file used in Python to define
packages and initialize their namespaces
"""
```

### Creating Module Files within a Package

- Once a package is set up, you can create individual module files within that directory to store logic
- **[Example]** Creating a `maths.py` file inside the `package` directory to define mathematical functions

![File explorer showing maths.py inside the package directory](hover-notes-images/screenshot-01M8P5CXKSTRZNM7PH9ZTB3NPG.jpg)
[00:08:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Defining Functions within a Module

- A module is simply a `.py` file within a package folder
- **[Example]** Creating an `addition` function in `maths.py`:

```python
def addition(a, b):
    return a + b
```

![Defining an addition function in maths.py](hover-notes-images/screenshot-01M8P5D2SQQAEV52YGM41EG8JX.jpg)
[00:09:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### The Role of `__init__.py` in Packages

- To initialize a folder as a Python package, it must contain an `__init__.py` file
- **[Note]** This file can be completely empty, but its presence is what defines the directory as a package
- Without this file, Python will not recognize the folder as a collection of modules

### Importing from a Custom Package

- Once a package is structured with `__init__.py` and modules, you can import specific functions from them into your main script
- **[Syntax]** `from package_name.module_name import function_name`
- **[Example]** To use the `addition` function from the `maths.py` module inside the `package` folder:

```python
from package.maths import addition

print(addition(5, 10))
```

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing from a Custom Package

- To use functions defined in a custom module, you use dot notation to navigate the package hierarchy
- **[Requirement]** The script must be in the same location (or a compatible path) relative to the package to successfully call the import
- **[Syntax 1]** Importing a specific function directly:
    - `from package.module import function_name`

```python
from package.maths import addition

# Calling the imported function
print(addition(2, 3))
```

- **[Result]** In the example above, `addition(2, 3)` returns `5` because the `addition` function was pulled directly from `package.maths` into the local namespace
- **[Syntax 2]** Importing the module itself:
    - `from package import module_name`

```python
from package import maths

# To call functions, you must now use the module prefix

# addition(2, 3) would fail here; you'd need maths.addition(2, 3)
```

![Visualizing the package structure and module contents](hover-notes-images/screenshot-01M8P5FD3EAD4JR91XS03DSWCD.jpg)
[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Calling Functions from a Package

Functions defined within a module inside a package can be accessed using different import styles:

- **Option 1: Importing a specific function directly from the module**
    - Syntax: `from package.module import function`
    - This allows you to call the function by its name alone.
- **Option 2: Importing the entire module**
    - Syntax: `from package import module`
    - This requires you to use dot notation (`module.function`) to call the function.

![Different import syntaxes for package functions](hover-notes-images/screenshot-01M8P5ESS6W6Q845PWJKA77ESW.jpg)
[00:11:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

```python

# Option 1
from package.maths import addition
addition(2, 3)

# Option 2
from package import maths
maths.addition(2, 3)
```

### Expanding a Module

- You can add any number of custom functions to a module file to increase its utility.
- **[Example]** Adding a `subtraction` function to `maths.py`:

```python
def subtraction(a, b):
    return a - b
```

![Adding a subtraction function to maths.py](hover-notes-images/screenshot-01M8P5ESS6YNECMHSRDYT75B8R.jpg)
[00:11:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:12:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Testing Functions from a Custom Package

- To verify that functions in a custom module work as expected, it is best practice to create a dedicated test file
- **[Example]** Creating `test.py` to call functions from the `package.maths` module

![Creating test.py to import package functions](hover-notes-images/screenshot-01M8P5HJTN7CBYHD92K2M3W0DK.jpg)
[00:12:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Import Syntax]** Using the asterisk (`*`) allows you to import all functions from a specific module at once:

```python
from package.maths import *
```

- **[Execution]** Once the test script is written, it can be executed via the terminal to see the results of the function calls

![Executing test.py in the terminal](hover-notes-images/screenshot-01M8P5HJTNRN281JHM189N63D1.jpg)
[00:12:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Critical Requirement]** When running scripts that import from local packages, you must be inside the correct directory in your terminal (the parent directory of the package) to avoid import errors

```python

# Contents of test.py
from package.maths import *

print(addition(2, 3))
print(subtraction(4, 3))
```

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Executing Python Scripts via Terminal

- When running a `.py` file, ensure you have navigated to the correct directory using the `cd` command.
- **[Example]** Navigating to the `5-Modules` directory and running `test.py`:

```bash
cd 5-Modules
python test.py
```

![Terminal output after running test.py](hover-notes-images/screenshot-01M8P5HGP3NGG9DSFDN9HVV9MC.jpg)
[00:13:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- The terminal output confirms the successful execution of functions imported from the custom package:
    - `addition(2, 3)` returns `5`
    - `subtraction(4, 3)` returns `1`

### Sub-package Imports

- Beyond simple module imports, Python allows for importing from sub-packages within a larger package structure.

[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Creating Subpackages

- A subpackage is a package located inside another package, allowing for a hierarchical and organized directory structure.
- **[Requirement]** To make a subfolder a package that can be imported, it must contain an `__init__.py` file.

![Creating a subpackages folder inside the package directory](hover-notes-images/screenshot-01M8P5J1GVTRQCPZ8N36179CMR.jpg)
[00:14:29](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

1. Create a new folder inside the existing package (e.g., `subpackages`).
2. Add an `__init__.py` file inside the new folder to enable its use as a package.
3. Create new module files within this subpackage to house related functions.

#### Defining a Module in a Subpackage

- New modules can be added to the subpackage to perform specific operations.
- **[Example]** Creating `mult.py` inside `subpackages` to handle multiplication:

```python

# Inside package/subpackages/mult.py

def multiply(a, b):
    return a * b
```

![Defining a multiply function in mult.py](hover-notes-images/screenshot-01M8P5J1GVZ61A29378ZJ9KB9J.jpg)
[00:15:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Importing from a Subpackage

- You can organize code into deeper hierarchies by creating subpackages within a main package
- **[Requirement]** A folder is only recognized as a package if it contains an `__init__.py` file
- To access functions in a subpackage, you must include the subpackage name in your import statement

**[Syntax]**

`from package.subpackage.module import function_name`

![Importing a function from a subpackage using dot notation](hover-notes-images/screenshot-01M8P5MX5KF2DJ8PMG1S35BT5E.jpg)
[00:15:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

```python

# Importing the multiply function from the subpackage
from package.subpackages.mult import multiply

# Calling the function
print(addition(2, 3))
print(subtraction(4, 3))
print(multiply(2, 3))
```

- In the example above, the path follows the hierarchy: `package` $\rightarrow$ `subpackages` $\rightarrow$ `mult.py` $\rightarrow$ `multiply` function

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Summary of Package Usage

- There are two primary categories of packages used in Python:
    - **Default/Open-source Packages**: Pre-installed or widely available libraries like `math` or `numpy`.
    - **Custom Packages**: Packages and modules defined by the user within their own directory structures.
- **[Example]** Final execution of `test.py` to verify functions from both `package.maths` and `package.subpackages.mult`:

```python
from package.maths import *
from package.subpackages.mult import multiply

print(addition(2,3))
print(subtraction(4,3))
print(multiply(4,5))
```

![Code in test.py calling multiple package functions](hover-notes-images/screenshot-01M8P5M0B075E5B6W4C4ZBJTEM.jpg)
[00:16:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

- **[Execution Results]** Running `python test.py` in the terminal yields the following outputs:
    - `addition(2,3)` $\rightarrow$ `5`
    - `subtraction(4,3)` $\rightarrow$ `1`
    - `multiply(4,5)` $\rightarrow$ `20`

![Terminal output showing results of test.py execution](hover-notes-images/screenshot-01M8P5M0B09B98AMP8NPVC6P9A.jpg)
[00:16:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062311#overview)

### Python Standard Library Overview

- The Standard Library is a vast collection of modules and packages bundled with Python.
- **[Benefit]** It provides a wide range of functionalities immediately upon installation without needing to install external packages.

![Standard Library Overview notebook cell](hover-notes-images/screenshot-01M8P5KS4665ETZ8E4NE2XN2YC.jpg)
[00:00:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:00:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## Python Standard Library Overview

- A vast collection of modules and packages bundled with Python
    - Provides a wide range of functionalities out of the box

### The `array` Library

- Used to create arrays where items are restricted by a specific type code
- **[Syntax]** The `array.array()` constructor requires two primary parameters:
    - `typecode`: A single character representing the data type
    - `initializer`: An optional list, string, or iterable containing the initial elements

![Syntax and usage of array.array() in Python](hover-notes-images/screenshot-01M8P5NZK7P3PM6D87BRTY4ZAW.jpg)
[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

```python
import array

# Creating an array of integers ('i') with an initializer
arr = array.array('i', [1, 2, 3, 4])
```

- **[Behavior]** These arrays behave much like lists, except the type of objects stored within them is constrained by the type code.

[00:01:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Using the `math` Module

- **[Example]** Calculating the square root of 16 and accessing the value of $\pi$:

```python
import math

print(math.sqrt(16))
print(math.pi)
```

![Using math.sqrt() and math.pi functions](hover-notes-images/screenshot-01M8P5Q64QWCBGH1FXFKG39MR0.jpg)
[00:01:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:02:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Using the `random` Module

- The `random` module provides tools for generating random numbers and making random selections.

#### `random.randint(a, b)`

- Generates a random integer between the specified range $[a, b]$, including both endpoints.
- **[Example]**

```python
import random
  print(random.randint(1, 10))
```

    - If the input is `1`, it picks a single random integer between 1 and 10.

#### `random.choice(sequence)`

- Selects a single random element from a non-empty sequence (like a list or a string).
- **[Example]**

```python
import random
  print(random.choice(['apple', 'banana', 'cherry']))
```

    - This picks one value (e.g., 'cherry') from the provided collection.

![Using randint and choice from the random module](hover-notes-images/screenshot-01M8P5PRD6RD0NCMKVYTQTZE8S.jpg)
[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:03:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## The `os` Module

- A common library used for file and directory access
- Essential for tasks like file handling and various operating system operations

### File and Directory Access

![Using os.getcwd() to find current working directory](hover-notes-images/screenshot-01M8P5RDWVDTD7GMDR1CP2YFPX.jpg)
[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Getting the current path]** Use `os.getcwd()` (Get Current Working Directory) to identify the folder location where the current project is executing

```python
import os

# Get the current working directory
print(os.getcwd())
```

- **[Creating a directory]** Use `os.mkdir()` to create a new folder in the current working location

```python

# Create a new directory named 'test_dir'
os.mkdir('test_dir')
```

[00:04:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### File and Directory Access with the `os` Module

- The `os` module allows for interaction with the operating system, such as managing files and directories.
- **`os.mkdir(name)`**
    - Creates a new directory with the specified name.
    - **[Example]**

```python
import os

# Creating a new directory named 'test_dir'
os.mkdir('test_dir')
```

![Creating a directory using os.mkdir()](hover-notes-images/screenshot-01M8P5RG6W5Q06YQS6YF8MCHQ5.jpg)
[00:04:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### High-Level File Operations with `shutil`

- For more advanced or high-level operations involving files and collections of files, the `shutil` module is used.
- **[Example]**

```python
import shutil

# Used for high-level operations on files and collections of files
```

![Importing shutil for high-level file operations](hover-notes-images/screenshot-01M8P5RG6WTK7EA72HKRNYCWQM.jpg)
[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:05:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### High-level File Operations with `shutil`

- The `shutil` module is used for high-level file operations and managing collections of files.
- **[Example]** Copying a file from one location to another:

```python
import shutil

# Copying source.txt to destination.txt
shutil.copyfile('source.txt', 'destination.txt')
```

![Using shutil.copyfile to copy files](hover-notes-images/screenshot-01M8P5STV4TKPXHQ4K9BMDFRYM.jpg)
[00:05:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

    - This operation effectively replicates the content of the source file into the destination file.
    - **[Note]** Ensure that the working directory contains the source file before running the command to avoid errors.

[00:06:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## Data Serialization

- The process of converting data structures into a format that can be easily stored or transmitted
- **[JSON]** JavaScript Object Notation is a vital format in web development
    - Used as the standard response type when interacting with APIs
    - Common when retrieving data from NoSQL databases

### Working with JSON

- The `json` library is used to handle serialization tasks
- **[Example]** Initializing data to be converted:

```python
import json

data = {'name': 'Krish', 'age': 25}
```

![Initializing data for JSON serialization](hover-notes-images/screenshot-01M8P5TAYQ5F7TZ7PTRVRJ2RQZ.jpg)
[00:07:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:07:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Data Serialization with `json`

- **[Serialization]** Converting a Python data structure (like a dictionary) into a JSON-formatted string
    - Use `json.dumps(data)` to perform this conversion
    - The resulting output is of type `str`

![Converting a dictionary to a JSON string using json.dumps()](hover-notes-images/screenshot-01M8P5VCABF5E992S9RDBHB0T1.jpg)
[00:07:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

```python
import json

data = {'name': 'Krish', 'age': 25}

# Convert dictionary to JSON string
json_str = json.dumps(data)

print(json_str)
print(type(json_str))
```

- **[Deserialization]** Converting a JSON string back into a Python dictionary
    - Use `json.loads(json_string)` to parse a JSON string
    - This is essential when interacting with web APIs that return data in JSON format.

```python

# Example of converting JSON string back to a dictionary

# (Conceptually, as discussed)

# data_dict = json.loads(json_str)
```

[00:08:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Deserializing JSON Strings

- **[Converting back to Python]** Use `json.loads()` to transform a JSON-formatted string back into a Python dictionary or list
    - This is essential when working with APIs, as they typically return data in string format

```python
import json

data = {'name': 'Krish', 'age': 25}
json_str = json.dumps(data)

# Convert the JSON string back into a dictionary
parsed_data = json.loads(json_str)

print(parsed_data)
print(type(parsed_data))
```

![Converting JSON string back to a dictionary with json.loads()](hover-notes-images/screenshot-01M8P5VXR1NP3BR729YR0Q6TA1.jpg)
[00:09:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Workflow Summary]**
    - `json.dumps(data)` $\rightarrow$ converts dictionary to `str` class
    - `json.loads(json_str)` $\rightarrow$ converts string back to `dict` class

[00:09:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## The `csv` Module

- A standard library used for reading and writing CSV (Comma Separated Values) files
- Essential for data manipulation tasks, often used alongside libraries like `pandas` later on

### Working with CSV Files

- To interact with a CSV file, the `csv` module must be imported
- The `with open()` statement is used to handle file operations safely
    - **[Parameters]** When using `open()`, you must specify:
        - The file name (e.g., `'example.csv'`)
        - The mode (e.g., `'w'` for writing, or `'w+'` for reading and writing)

```python
import csv

# Opening a file for writing
with open('example.csv', mode='w') as file:
    pass
```

![Initial syntax for importing csv and opening a file](hover-notes-images/screenshot-01M8P5WY2E8ZR5V6RG90MA77Z0.jpg)
[00:09:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:10:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Writing to CSV Files

- The `csv` module can be used to write data into a file in a structured format
- **[Opening the file]** When opening a file for writing CSV data, it is important to use `newline=''` to ensure consistent line endings across different platforms

```python
import csv

# Open a file in write mode ('w') with newline='' to avoid extra blank lines
with open('example.csv', mode='w', newline='') as file:

# Create a writer object
    writer = csv.writer(file)
```

![Creating a csv writer object](hover-notes-images/screenshot-01M8P5XWQEG53RKNSZKJTR2X0P.jpg)
[00:10:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Writing data]** Use the `writerow()` method to add a single row of data to the file
    - The data for each row must be provided in the form of a list or a similar collection
    - You can write a header row first, followed by the actual data rows

```python
import csv

with open('example.csv', mode='w', newline='') as file:
    writer = csv.writer(file)

# Write the header row (column names)
    writer.writerow(['name', 'age'])

# Write a data row
    writer.writerow(['Krish', 32])
```

![Writing header and data rows using writerow()](hover-notes-images/screenshot-01M8P5XWQF9MK123K5DBHPEYAZ.jpg)
[00:11:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:11:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Reading from CSV Files

- After writing data to a file, you can read it back by changing the file mode to `'r'`
- Use `csv.reader()` to create a reader object that allows you to iterate through the rows of the file

```python
import csv

# Writing to a CSV file
with open('example.csv', mode='w', newline='') as file:
    writer = csv.writer(file)
    writer.writerow(['name', 'age'])
    writer.writerow(['Krish', 32])

# Reading from the same CSV file
with open('example.csv', mode='r') as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
```

![Writing and then reading from a CSV file](hover-notes-images/screenshot-01M8P5ZP8A03H24ZSY9Z5BXTZG.jpg)
[00:11:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:12:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Reading from CSV Files

- **[Reading data]** After writing to a file, you can read the contents back using `csv.reader` by changing the file mode from `'w'` to `'r'`

```python
import csv

# Open the file in read mode ('r')
with open('example.csv', mode='r') as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
```

![Reading CSV data using csv.reader()](hover-notes-images/screenshot-01M8P5ZV5ZYSV6RDBESPMKXPWM.jpg)
[00:12:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- The output of the reader is an iterable where each `row` is represented as a list of strings

### The `datetime` Module

- A standard library used for working with dates and times
- **[Importing components]** You can import the entire module or specific classes/functions from it

```python

# Importing the datetime class and the timedelta class
from datetime import datetime, timedelta
```

![Importing datetime and timedelta from the datetime module](hover-notes-images/screenshot-01M8P5ZV5ZW5VZA7FDRWVQDAVZ.jpg)
[00:13:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Getting current time]** The `datetime.now()` method is used to retrieve the current local date and time

```python

# Example of getting the current time
print(datetime.now())
```

[00:13:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Working with `datetime` and `timedelta`

- The `datetime` module provides classes for manipulating dates and times
- **[Current Time]** `datetime.now()` returns the current local date and time
- **[Date Arithmetic]** The `timedelta` class is used to represent a duration or difference between two dates/times
    - This allows for adding or subtracting time intervals (days, seconds, etc.) from a `datetime` object

```python
from datetime import datetime, timedelta

now = datetime.now()
print(now)

# Calculate the time exactly one day ago
yesterday = now - timedelta(days=1)
print(yesterday)
```

![Calculating yesterday's date using timedelta](hover-notes-images/screenshot-01M8P61DE02HG22ACXMKD3VN4F.jpg)
[00:14:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:14:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## The `time` Module

- A standard library used for handling time-related tasks
- **[Pausing execution]** The `time.sleep()` function allows a program to pause for a specific duration

```python
import time

print(time.time())

# Pause the program for 2 seconds
time.sleep(2)
print(time.time())
```

![Using time.sleep() to pause execution](hover-notes-images/screenshot-01M8P61KSWC7TK6STM4NDBRZMK.jpg)
[00:15:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- When executed, the difference between the two printed timestamps will reflect the sleep duration (e.g., a 2-second gap).

[00:15:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

## Regular Expressions

- A common library used to match specific patterns within a string or an entire dataset
- The library is imported using `import re`

### Pattern Matching with `re`

- **[The Concept]** You define a specific pattern (a rule) and then instruct the library to check if that pattern exists within a target text
- **[Example]** Using a pattern to find digits in a sentence:

```python
import re

# Define a pattern (e.g., r'\d+' matches one or more digits)
pattern = r'\d+'
text = 'There are 123 apples'

# Check if the pattern exists in the text
match = re.match(pattern, text)
```

![Defining a regular expression pattern and text](hover-notes-images/screenshot-01M8P646HZVQDVH3VRB01R0W6X.jpg)
[00:16:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

[00:16:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Searching with Regular Expressions

- The `re` module is used to perform pattern matching within text
- **[Pattern Matching]** `re.search(pattern, text)` scans through a string looking for the first location where the regular expression pattern produces a match

```python
import re

pattern = r'\d+'
text = 'There are 123 apples'
match = re.search(pattern, text)
print(match.group())
```

![Using re.search to find digits in a string](hover-notes-images/screenshot-01M8P653W43363YEDYEM3BAG7N.jpg)
[00:16:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- **[Extracting the Match]** Once a match is found, the `.group()` method is used to retrieve the specific part of the string that matched the pattern
    - In the example above, `\d+` matches one or more consecutive digits, so it returns `'123'`
- **[Behavior of&#32;`re.search()`]** The function stops after finding the first successful match

```python
import re

pattern = r'\d+'
text = 'There are 123 apples 456'
match = re.search(pattern, text)
print(match.group())
```

![re.search stopping after the first continuous digit match](hover-notes-images/screenshot-01M8P653W4ND27CJ98YVFBW7YS.jpg)
[00:17:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

- Even if there are more matches later in the string (like `'456'`), `re.search()` only returns the first occurrence (`'123'`)

[00:17:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062315#overview)

### Conclusion on the Python Standard Library

- The Standard Library is extensive, providing tools for almost any task imaginable
    - Includes capabilities ranging from file handling to web services
    - Covers data serialization to concurrent execution
- **[Key Takeaway]** Familiarizing yourself with the available modules and packages can significantly enhance your ability to write efficient and effective Python programs
- Continuous practice is essential to understanding how to apply these different libraries to various real-world scenarios

[00:00:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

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

![Syntax for opening a file in read mode](hover-notes-images/screenshot-01M8P66346SWXEN60RBW7GAX01.jpg)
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

![Using .read() to capture entire file content](hover-notes-images/screenshot-01M8P6828RPT4PHEB6XH6PT9P2.jpg)
[00:01:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Potential Error]** If the target file (e.g., `example.txt`) does not exist in the directory, Python will raise a `FileNotFoundError`.

```text
FileNotFoundError: [Errno 2] No such file or directory: 'example.txt'
```

![FileNotFoundError traceback when file is missing](hover-notes-images/screenshot-01M8P6828SNNM3KBTC8HJWWHTX.jpg)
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

![Reading entire file content with file.read()](hover-notes-images/screenshot-01M8P67X1N5NKK9F6X3G717WKJ.jpg)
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

![Iterating through a file object with a for loop](hover-notes-images/screenshot-01M8P685H2JTFWH4CSFCK50P0C.jpg)
[00:03:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Fixing Output Formatting]** To remove the trailing newline character from each line, use the `.strip()` method

```python

# Reading a file and stripping newline characters
with open('example.txt', 'r') as file:
    for line in file:
        print(line.strip())
```

![Using line.strip() to clean up file output](hover-notes-images/screenshot-01M8P685H32KV6ATXE4HRB3BQ0.jpg)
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

![Using .strip() to remove newline characters during file iteration](hover-notes-images/screenshot-01M8P69E89SJ4NGB4JQPDB45MC.jpg)
[00:04:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Writing to a File

- To create a new file or overwrite an existing one, use the `'w'` mode in the `open()` function
- **[Process]** Once the file is opened in write mode, the `.write()` method is used to insert content

```python

# Writing a file (Overwriting)
with open('example.txt', 'w') as file:
    file.write("new content")
```

![Syntax for opening a file in write mode to overwrite content](hover-notes-images/screenshot-01M8P69E89M6YGVXYK0Z4Y61MV.jpg)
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

![Code demonstrating file.write() in write mode](hover-notes-images/screenshot-01M8P6ANSQY81A47G8KZRB5DK6.jpg)
[00:05:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Example Behavior]** If a file previously contained multiple lines of text and is then opened with `open('example.txt', 'w')`, the original content is lost, and only the newly written strings remain.

```text
Hello World!
this is a new line
```

![File content after being overwritten in write mode](hover-notes-images/screenshot-01M8P6ANSQ4785WQS321YJ5X4H.jpg)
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

![Code demonstrating append mode to prevent overwriting](hover-notes-images/screenshot-01M8P6C8SXP5M1WHCSGXXFTDF4.jpg)
[00:06:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Result of Append Mode]** When using `'a'`, the new string is simply added to the end of the current file content rather than replacing it.

```text
Hello World!
this is a new line.
Append operation taking place!
```

![File content showing appended text at the end](hover-notes-images/screenshot-01M8P6C8SYEGWERAG6XM9NYDPA.jpg)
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

![Writing multiple lines with newline characters](hover-notes-images/screenshot-01M8P6C5SB50TMA9AQ2DYYR248.jpg)
[00:07:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Appending vs. Overwriting]** While `'w'` mode overwrites the entire file, the `'a'` (append) mode allows you to add new content to the end of the existing file without deleting what is already there

```python

# Write a file (without Overwriting)
with open('example.txt', 'a') as file:
    file.write('Append operation taking place!\n')
```

![Using append mode to add content without overwriting](hover-notes-images/screenshot-01M8P6C5SFYY8Y2NPH4KPGB2V5.jpg)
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

![Using .writelines() to append a list of strings to a file](hover-notes-images/screenshot-01M8P6DH8XJBYVCD783QWDN4EQ.jpg)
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

![Content of example.txt after appending multiple lines](hover-notes-images/screenshot-01M8P6DH8XS464Y0ZFA05KBPMK.jpg)
[00:09:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:09:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

## Binary Files

- Unlike text files, binary files are used to store data in a non-text format
- **[File Extensions]** They often use the `.bin` extension (e.g., `example.bin`)
- **[Data Type]** When working with binary files, the operations focus on updating and manipulating **bytes** rather than characters or strings

![Binary files section in code editor](hover-notes-images/screenshot-01M8P6EYDZC6H22J3GGHZH58ZM.jpg)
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

![Writing a bytes object to a binary file](hover-notes-images/screenshot-01M8P6F4EQXADYTT1S1ZR3G5AH.jpg)
[00:10:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

- **[Reading Bytes]** To retrieve the data, open the file in `'rb'` mode and use `.read()`

```python

# Reading a binary file
with open('example.bin', 'rb') as file:
    content = file.read()
    print(content)
```

![Reading content from a binary file](hover-notes-images/screenshot-01M8P6F4EQYZC2RJMHRACYV5CY.jpg)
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

![Code for reading from a source file and writing to a destination file](hover-notes-images/screenshot-01M8P6FV2DEHH3AWC1DEQ007V0.jpg)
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

![Content of the newly created destination.txt file](hover-notes-images/screenshot-01M8P6FV2EJ56YFWKNXMJC52TF.jpg)
[00:12:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:12:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Assignment: Analyzing Text File Metadata

- **[The Task]** Read a text file and calculate three specific metrics:
    - Total number of lines
    - Total number of words
    - Total number of characters
- **[Implementation Strategy]** Use `.readlines()` to pull the file content into a list of strings, then iterate or use generator expressions to aggregate the counts.

![Function to count lines, words, and characters in a file](hover-notes-images/screenshot-01M8P6KP9NPYE2VGMQ8S3R7A9A.jpg)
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

![Explanation of the w+ mode in Python](hover-notes-images/screenshot-01M8P6JK1FW262KXWGZD4MZC67.jpg)
[00:13:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

```python

# Writing and then reading a file
with open('example.txt', 'w+') as file:
    file.write("Hello world\n")
    file.write("This is a test\n")
```

![Code demonstrating writing to a file in w+ mode](hover-notes-images/screenshot-01M8P6JK1GZGWWN3EE2TGA2MW8.jpg)
[00:14:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

[00:14:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062319#overview)

### Managing the File Cursor with `seek()`

- **[The Cursor Problem]** When opening a file in a mode like `'w+'` (which allows both reading and writing), the file cursor moves forward as you write data.
    - After writing lines of text, the cursor remains at the end of the last line written.
    - Attempting to read immediately after writing will result in an empty output because there is no content left after the cursor's current position.

![Moving the file cursor to the beginning using seek(0)](hover-notes-images/screenshot-01M8P6KEBD5XR7AZX0G9EQ2SPM.jpg)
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

![Code demonstrating writing and then reading a file using w+ mode](hover-notes-images/screenshot-01M8P6PK5DPRM9SV5NC4D6FH2T.jpg)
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

![Resetting file cursor with seek(0) before reading](hover-notes-images/screenshot-01M8P6QE37W86T1J0D2F14RW16.jpg)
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

![Using os.listdir() to list directory contents](hover-notes-images/screenshot-01M8P6PZ018NCQJJBTM08S1CVD.jpg)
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

![Listing files and directories using os.listdir('.')](hover-notes-images/screenshot-01M8P6RSA44Q7PW2F5KJWHYF0D.jpg)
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

![Using os.path.join to construct a file path](hover-notes-images/screenshot-01M8P6T6C0E1DA1280DR8GR0YW.jpg)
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

![Constructing a full path using os.path.join and os.getcwd](hover-notes-images/screenshot-01M8P6T9WYFCYEXNX8BM9PTA0B.jpg)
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

![The os.path.join function signature and usage](hover-notes-images/screenshot-01M8P6T9WY1NF28BCQE7EGY7G9.jpg)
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

![Checking file existence using os.path.exists()](hover-notes-images/screenshot-01M8P6T22YMNGQTJ0T0YD5S1BW.jpg)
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

![Checking if a path is a file or directory](hover-notes-images/screenshot-01M8P6ZQNTNWW81KA425CCX550.jpg)
[00:06:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

[00:06:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Relative vs. Absolute Paths

- **Relative Path**
    - Refers to a file or directory location relative to the current working directory
    - Example: `example.txt` refers to a file within the current folder
- **Absolute Path**
    - Provides the complete, full path from the root of the file system to the specific file or directory
    - Used when an unambiguous location is required regardless of where the script is executed

![Code demonstrating absolute and relative path concepts](hover-notes-images/screenshot-01M8P6ZVVKTWA55Y4G80HZBWR3.jpg)
[00:07:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

[00:07:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062323#overview)

### Obtaining Absolute Paths with `os.path.abspath()`

- **[The Goal]** To retrieve the full, complete path from the root of the file system for a given relative path.
- **[The&#32;`os.path.abspath()`&#32;Method]** This method takes a relative path as an argument and returns its absolute counterpart.
- **[Comparison with&#32;`os.path.join()`]**
    - While you can build an absolute path by joining the current working directory with a relative path using `os.path.join(os.getcwd(), relative_path)`, using `os.path.abspath()` is more direct and cleaner.

![Using os.path.abspath to get the full path](hover-notes-images/screenshot-01M8P6XFZRQH71KJN3JK3NRP4W.jpg)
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

![Common Python exceptions and their descriptions](hover-notes-images/screenshot-01M8P6XPSAFVGBJ3Z9FHFECP3K.jpg)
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

![Common exception types in Python](hover-notes-images/screenshot-01M8P717RJNNAF64J31R87C2XT.jpg)
[00:01:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### Demonstrating NameError

- **[The Scenario]** An error occurs when attempting to use a variable that has not been previously defined.
- **[Example]**

```python
a = 10
    a = b  # Error occurs here because 'b' is not defined
```

- **[Result]** Python raises a `NameError` stating that the specific name is not defined.

![NameError traceback in a Jupyter Notebook](hover-notes-images/screenshot-01M8P717RKZQ4JZPNKZW1CCRTY.jpg)
[00:01:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

[00:02:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

### The `NameError` Exception

- **[Definition]** A specific type of exception that occurs when a program tries to access a variable name that has not been defined.
- **[Example]** Attempting to assign `a = b` when `b` has no assigned value will trigger this error.

![NameError traceback in Python](hover-notes-images/screenshot-01M8P779NN8SZBV3Y3BRA4GXAV.jpg)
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

![Implementing a try-except block to catch a NameError](hover-notes-images/screenshot-01M8P73FV6DM4CFK7YJP3FEJJ3.jpg)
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

![Using the 'as' keyword to capture a NameError exception](hover-notes-images/screenshot-01M8P74JZT1W24WZWKEXSWC78G.jpg)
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

![Handling NameError in a try-except block](hover-notes-images/screenshot-01M8P75T5Q36FN1002QD5H1FXY.jpg)
[00:05:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Example Output]** `name 'b' is not defined`
- **[Handling&#32;`ZeroDivisionError`]** This exception is raised when the second argument of a division or modulo operation is zero.

```python
result = 1 / 0
```

![Demonstrating a ZeroDivisionError in Python](hover-notes-images/screenshot-01M8P75T5QJFXBRGZDT1NZ30XV.jpg)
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

![Capturing ZeroDivisionError using the as keyword](hover-notes-images/screenshot-01M8P78GQHYP55BQ7MNZWW26F8.jpg)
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

![Handling ZeroDivisionError with a specific exception class](hover-notes-images/screenshot-01M8P78RKC0NW3XVNTM02NQWPD.jpg)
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

![NameError raised when using an undefined variable](hover-notes-images/screenshot-01M8P78RKCE37JJR7DHZSW35D9.jpg)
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

![NameError occurring when the specific exception is not caught](hover-notes-images/screenshot-01M8P7A2J3WT238JWRJKEF7M83.jpg)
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

![Capturing the exception object using 'as ex](hover-notes-images/screenshot-01M8P7A2J3E88FE8KZBR367BWS.jpg)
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

![Catching specific and general exceptions in sequence](hover-notes-images/screenshot-01M8P7BEKS33GB8NAV1YYNWP9W.jpg)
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

![Multiple except blocks for ValueError and ZeroDivisionError](hover-notes-images/screenshot-01M8P7DA22T57WEV1R2DFBMJ10.jpg)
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

![Handling ValueError and ZeroDivisionError in a try-except block](hover-notes-images/screenshot-01M8P7DRZB898A479PGWNKY9QQ.jpg)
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

![Using a generic Exception handler to catch unforeseen errors](hover-notes-images/screenshot-01M8P7DRZCQH2ZZ0EQT5BNH5Z4.jpg)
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

![Implementing multiple except blocks for ValueError and ZeroDivisionError](hover-notes-images/screenshot-01M8P7EV23DX3SZTF5XQ4QACNE.jpg)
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

![Structure of a try-except-else block in Python](hover-notes-images/screenshot-01M8P7EV23GYSVSYF9KFRPNHXY.jpg)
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

![Implementation of try-except-else block](hover-notes-images/screenshot-01M8P7F449278JBW5HVZYK6JAD.jpg)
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

![try-except-else block implementation](hover-notes-images/screenshot-01M8P7FH1XE0F36EY218RXN7P3.jpg)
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

![Python code demonstrating try, except, else, and finally blocks](hover-notes-images/screenshot-01M8P7GFBSDEQHCWF5GGD44X4V.jpg)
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

![Code demonstrating try, except, else, and finally blocks](hover-notes-images/screenshot-01M8P7GQNGZS27ARNW7AWF5451.jpg)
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

![Demonstration of try-except-else-finally execution flow](hover-notes-images/screenshot-01M8P7GP3M92BQACYJB7EMDY1N.jpg)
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

![Combining file handling and exception handling in a try block](hover-notes-images/screenshot-01M8P7H971H2ZBQR2985VX1VEG.jpg)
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

![Safe file closing logic using locals() and file.closed](hover-notes-images/screenshot-01M8P7HFMWYBDDNSFNT70NY4J6.jpg)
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

![Implementation of broad exception handling with Exception as ex](hover-notes-images/screenshot-01M8P8CHTYWEMQ01MGRKQV6KVR.jpg)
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

![TypeError caused by using 'or' in the finally block condition](hover-notes-images/screenshot-01M8P8CHTYPDVQ93GJDET8ME18.jpg)
[00:24:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062345#overview)

- **[Correct Logic]** The `and` operator is essential because it uses short-circuit evaluation. If `'file' in locals()` is `False`, Python stops evaluating the rest of the line and never attempts to access the non-existent `file.closed` attribute.

[00:10:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### [00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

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

![Introduction to Classes and Objects in OOP](hover-notes-images/screenshot-01M8P8HVYSD0JW0V3CCWT45BWG.jpg)
[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:00:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Defining and Instantiating Classes

- **[Defining a Class]** A class is a blueprint used for creating objects. Use the `class` keyword followed by the class name to define it.

```python

# A class is a blueprint for creating objects. Attributes, methods
class Car:
    pass
```

![Defining a Car class in Python](hover-notes-images/screenshot-01M8P8K4SD63GZXJP4FV1D5Q8Q.jpg)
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

![Instantiating multiple objects from the Car class](hover-notes-images/screenshot-01M8P8K4SDBTP2GXGJH58JMASS.jpg)
[00:01:43](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Verifying Object Type]** You can use the `type()` function to confirm that an object is indeed an instance of its parent class.

[00:01:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Distinguishing Classes from Objects

- A class serves as a real-world entity or blueprint
    - It defines the structure and features that its objects will have
- An object is a specific instance instantiated from a class
    - For example, if `Car` is the class, `audi` is an object created from it

![Defining a Car class and instantiating objects](hover-notes-images/screenshot-01M8P8MCXN97MDR8SJMNJ9S9V7.jpg)
[00:02:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- Printing an object displays its class type and its unique memory location
    - Example output: `<class '__main__.Car'>` at `0x000001A007FF20`

![Output showing the Car object and its memory address](hover-notes-images/screenshot-01M8P8MCXP7HQGDK5ZHGTFMR15.jpg)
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

![Introduction to instance variables and methods](hover-notes-images/screenshot-01M8P8NMXNV98312A49TDRDZW3.jpg)
[00:03:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Accessing Instance Variables]** You can access an instance variable using the dot notation (`object.variable_name`).

```python

# Example of accessing an instance variable
audi.windows = 4
print(audi.windows)
```

![Accessing the windows attribute of an audi object](hover-notes-images/screenshot-01M8P8NMXNPTGMHZ8BS28WYGY4.jpg)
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

![Manually assigning the windows attribute to the audi object](hover-notes-images/screenshot-01M8P8R2DSMTVG5QTBNRKDBCSV.jpg)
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

![AttributeError when accessing undefined attribute](hover-notes-images/screenshot-01M8P8QK8780X6AKTNC5K7MTPD.jpg)
[00:05:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Inspecting Objects with `dir()`

- The `dir()` function can be used to list all the attributes and methods available for a given object.
- This list includes both user-defined attributes and Python's built-in magic methods (e.g., `__class__`, `__init__`, `__str__`).

```python
dir(tata)
```

![Output of dir(tata) showing built-in methods](hover-notes-images/screenshot-01M8P8QK87TMTSK83836M5JBSM.jpg)
[00:05:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

```python

# Example of the types of attributes returned by dir()
['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getstate__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', 'doors']
```

![Detailed list of attributes and methods for the tata object](hover-notes-images/screenshot-01M8P8QK87XZBVG6RRP5W01A09.jpg)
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

![The __init__ method being defined in a Dog class](hover-notes-images/screenshot-01M8P8QZNPGMHJDFHY2MFP4RRK.jpg)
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

![Assigning parameters to instance variables in the __init__ method](hover-notes-images/screenshot-01M8P8SJF6JK0SS3NC0JPSXSH4.jpg)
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

![Assigning parameters to instance variables using self](hover-notes-images/screenshot-01M8P8SND9EDC4R9KY1Y41EBYY.jpg)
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

![Instantiating a Dog object with name and age](hover-notes-images/screenshot-01M8P8SNDAMB8ZSK3CQE7NAGTZ.jpg)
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

![TypeError when missing required arguments](hover-notes-images/screenshot-01M8P8V21454GRDP9Q2PGWJTW0.jpg)
[00:09:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Correct Case]** Passing the required values (e.g., "Buddy" and 3) triggers the constructor, which assigns these values to the instance variables.

```python

# Correct instantiation with required arguments
dog1 = Dog("Buddy", 3)

print(dog1)
```

![Correctly instantiating a Dog object](hover-notes-images/screenshot-01M8P8V214J15M11Y98BJ49NR4.jpg)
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

![Accessing instance variables name and age](hover-notes-images/screenshot-01M8P8V215XT3YRFZF85A7SZ0K.jpg)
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

![Accessing instance variables of a second Dog object](hover-notes-images/screenshot-01M8P8VJ2JF0QB6KDQMZD092JQ.jpg)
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

![Code defining a Dog class with instance variables](hover-notes-images/screenshot-01M8P8XD17KZEMTAG4JE6AJJ2G.jpg)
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

![Defining a bark instance method within the Dog class](hover-notes-images/screenshot-01M8P8X9FEHYWTXMM71C18GH8A.jpg)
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

![Defining a Dog class with a bark method](hover-notes-images/screenshot-01M8P8YETQRR19R17M9H18BQ3K.jpg)
[00:13:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Executing a Method]** Once an object is instantiated, you call its methods using dot notation followed by parentheses.

```python

# Creating an object
dog1 = Dog("Buddy", 3)

# Calling the bark method
dog1.bark()
```

![Calling the bark method on an instance](hover-notes-images/screenshot-01M8P8YETRAD3BZEMH6JA0YVWB.jpg)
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

![Modeling a Bank Account in code](hover-notes-images/screenshot-01M8P901F92EJBCJM8J4TTJQHP.jpg)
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

![Defining BankAccount constructor with default balance](hover-notes-images/screenshot-01M8P901F9RDNN0HX9KFR56G0Z.jpg)
[00:16:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:16:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Modeling a Bank Account

- **[Class Definition]** A `BankAccount` class is created to represent a bank account entity.
- **[The Constructor]** The `__init__` method is used to set up the initial state of the account.
    - **[Naming Conventions]** While parameter names don't *have* to match attribute names, it is a common best practice among developers to use the same names for clarity.
    - `self.owner = owner`: Assigns the provided owner name to the instance.
    - `self.balance = balance`: Assigns the initial balance to the instance.

![Bank Account class definition with __init__ method](hover-notes-images/screenshot-01M8P92591CTTG4TA796E8WS7M.jpg)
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

![Implementation of the deposit method in BankAccount class](hover-notes-images/screenshot-01M8P93QR84T5P61RMFMPKVSKM.jpg)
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

![Starting the implementation of the withdraw method with balance validation](hover-notes-images/screenshot-01M8P93QR9XGEGHZPV4K5TDW7E.jpg)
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

![Implementing the withdraw method logic](hover-notes-images/screenshot-01M8P9309GZPDE3D8P36Y2HFB8.jpg)
[00:18:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:19:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Implementing the `get_balance` Method

- **[Purpose]** A new method `get_balance` is added to allow users to check the current amount of money in the account.
- **[Implementation]** The method uses the `self` keyword to access and return the current `balance` attribute.

```python
def get_balance(self):
    return self.balance
```

![Implementation of get_balance method in BankAccount class](hover-notes-images/screenshot-01M8P94EGE3FMDV0ZW499VVHRE.jpg)
[00:19:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Instantiating a Bank Account

- **[Object Creation]** After defining all necessary methods (`deposit`, `withdraw`, and `get_balance`), a new instance of the `BankAccount` class is created.
- **[Example]** An account is initialized for an owner named "Krish".

```python

# create an account
account = BankAccount("Krish")
```

![Instantiating a BankAccount object for Krish](hover-notes-images/screenshot-01M8P94EGEKHGE292YSWJRX9HR.jpg)
[00:20:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

[00:20:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

### Instantiating and Testing the `BankAccount` Class

- **[Instantiation]** A new `BankAccount` object is created by passing an owner name and an initial balance to the constructor.

```python
account = BankAccount("Krish", 5000)
print(account.balance)
```

![Instantiating BankAccount and checking balance](hover-notes-images/screenshot-01M8P95KEMP07VK2FBJMPQBZME.jpg)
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

![Testing BankAccount methods and checking final balance](hover-notes-images/screenshot-01M8P96750T5377E8VF7SDCH7W.jpg)
[00:21:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[Execution Result]** After depositing 100 and withdrawing 300, the final balance is correctly displayed (e.g., 4800 in the demonstration).
- **[OOP Summary]** The complete system utilizes three core components:
    - **Class**: The blueprint (`BankAccount`).
    - **Instance Variables**: The state (`self.owner`, `self.balance`).
    - **Instance Methods**: The behaviors (`deposit`, `withdraw`, `get_balance`).

![Full BankAccount class implementation](hover-notes-images/screenshot-01M8P96750JX5SFXG5GNPVK9DA.jpg)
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

![Complete BankAccount class implementation](hover-notes-images/screenshot-01M8P96H137TASYY7635G5TKAH.jpg)
[00:22:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

---

### Conclusion

![OOP lesson summary notes](hover-notes-images/screenshot-01M8P96H13WGX30E3KFZ095FSH.jpg)
[00:22:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062649#overview)

- **[OOP Purpose]** Object-Oriented Programming allows you to model real-world scenarios using classes and objects.
- **[Lesson Recap]**
    - Creating classes and objects
    - Defining instance variables
    - Defining instance methods
    - Performing operations using these components

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

## Inheritance In Python

![Introduction to inheritance in Python](hover-notes-images/screenshot-01M8QYTVAEHR04F8RS20NZZ0DC.jpg)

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

![Defining the Car parent class with constructor](hover-notes-images/screenshot-01M8QYTAVE2GGG824MK1YTA31T.jpg)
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

![Assigning parameters to instance variables in the Car class](hover-notes-images/screenshot-01M8QYV73PK1F5S7FXS78YYBYA.jpg)
[00:02:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Why use self?]** It allows the class to store the passed values as attributes belonging specifically to the instance being created
- Defining an instance method `drive` to represent a behavior of the `Car` class:

```python
def drive(self):
        print("The car is driving")
```

![Defining the drive instance method within the Car class](hover-notes-images/screenshot-01M8QYV73PH63Z1MYW1EY4JDW1.jpg)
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

![Implementation of the drive method using self.enginetype](hover-notes-images/screenshot-01M8QYW9JN14G7EVPK0FZZPQSN.jpg)
[00:03:15](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Why use&#32;`self.enginetype`?]** You cannot access `enginetype` directly inside the method; you must use `self.enginetype` because it is an attribute belonging to the instance.

### Summary of the Parent Class

- The `Car` class serves as a **parent class** with the following structure:
    - **Attributes**: `windows`, `doors`, and `enginetype`
    - **Instance Method**: `drive` (which prints a message based on the engine type)

![Full Car parent class definition](hover-notes-images/screenshot-01M8QYW9JP11E3PJ5G852AGSN4.jpg)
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

![Calling the drive method on a Car instance](hover-notes-images/screenshot-01M8QYY209JZSZTC3JRBEKX44T.jpg)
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

![Defining the Tesla child class inheriting from Car](hover-notes-images/screenshot-01M8QYZPPS7CM0Q924BY7389G5.jpg)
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

![Tesla class constructor handling inherited and new attributes](hover-notes-images/screenshot-01M8QYZPPSV9PHDGS9CPVXZ338.jpg)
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

![Defining Tesla class and using super().__init__()](hover-notes-images/screenshot-01M8QZ1C1Q6NZJH5EXWB78AA2S.jpg)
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

![Tesla class implementation using super().__init__()](hover-notes-images/screenshot-01M8QZ220C752HKW2SPGCWSTGA.jpg)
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

![Tesla class with inherited attributes and new selfdriving method](hover-notes-images/screenshot-01M8QZ3B6HWPKT9YM9DX2XVANR.jpg)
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

![Full Tesla child class definition](hover-notes-images/screenshot-01M8QZ48NETB09V5YRXHWQT16H.jpg)
[00:09:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- Accessing the unique `selfdriving` method of the `Tesla` instance:

```python
print(tesla1.selfdriving())
```

- **[Output]**:
    - `Tesla supports self driving : True`
    - `None` (appears because the method uses `print()` but lacks a `return` statement)

![Executing Tesla instantiation and method call](hover-notes-images/screenshot-01M8QZ48NE2HCDT3CVDX0AK1H2.jpg)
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

![Tesla class with selfdriving method and instantiation](hover-notes-images/screenshot-01M8QZ4YQM6KD8YBYCSYKSY54P.jpg)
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

![Demonstration of single inheritance output](hover-notes-images/screenshot-01M8QZ65T8JT8TNJD6KWF606VV.jpg)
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

![Multiple inheritance setup with Animal, Pet, and Dog classes](hover-notes-images/screenshot-01M8QZ7X2RQ49NZWAVNWC2X6X6.jpg)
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

![Multiple inheritance setup with Animal and Pet classes](hover-notes-images/screenshot-01M8QZAGXEFDFJKPE63DCXAJGF.jpg)
[00:15:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- When using this explicit method, `self` must be passed as the first argument to the parent's `__init__` method
- This ensures that the instance being created is correctly updated with the attributes from all inherited base classes

[00:15:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Initializing Multiple Parent Classes

- When dealing with multiple inheritance, you can initialize attributes from different base classes by calling their `__init__` methods explicitly
    - Instead of `super()`, use the syntax `BaseClassName.__init__(self, ...)`
    - This allows you to precisely pass the required parameters to each specific parent class

![Explicitly calling multiple parent constructors in a child class](hover-notes-images/screenshot-01M8QZB0YM2P0VBFFNHKF16EGY.jpg)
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

![Testing the Dog class implementation and output](hover-notes-images/screenshot-01M8QZAP4HQHE86H2XBPVYWZQ2.jpg)
[00:17:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

- **[Output]** The execution results in `Buddy say woof`, demonstrating that the `Dog` class's `speak` method was used instead of the placeholder in the `Animal` class.

[00:17:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062659#overview)

### Testing Multiple Inheritance Output

- **[Method Priority]** When a method like `speak()` is defined in the child class (`Dog`), it takes precedence over the `speak()` method defined in the parent class (`Animal`)
    - This allows the child class to provide a specialized implementation of a shared behavior

![Dog class implementation with multiple inheritance and speak method](hover-notes-images/screenshot-01M8QZCY83HRJEZ87W8G4NX53N.jpg)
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

![Definition of polymorphism in OOP](hover-notes-images/screenshot-01M8QZD09YSBVVZWN84D1AXS71.jpg)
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

![Definition of method overriding in markdown](hover-notes-images/screenshot-01M8QZDWXDA3PHJ7NHXJAZM8WH.jpg)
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

![Base class Animal with speak method](hover-notes-images/screenshot-01M8QZFK9T8VTP5FWRQ7HKX1QN.jpg)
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

![Starting definition of the Dog derived class](hover-notes-images/screenshot-01M8QZFK9VHR46XGYDT6NWEP10.jpg)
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

![Implementation of method overriding with Animal and Dog classes](hover-notes-images/screenshot-01M8QZFV278XRP0WTJX5F29Q4M.jpg)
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

![Implementation of Dog and Cat classes overriding speak method](hover-notes-images/screenshot-01M8QZFYVYA4ZQSAMKJ9HPNZVY.jpg)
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

![Execution output showing specific sounds for Dog and Cat](hover-notes-images/screenshot-01M8QZFYVY8QW58GHJG7JVCDRS.jpg)
[00:05:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

> Because both `Dog` and `Cat` have their own `speak` method, the program knows exactly which one to run depending on whether the object is a dog or a cat.

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Demonstrating Polymorphism via a Public Function

- **[Concept]** Polymorphism can be demonstrated using a standalone function that is not part of any class
    - This function can accept an object as an attribute/parameter
    - The function calls a specific method on that object, regardless of its actual class

![Function demonstrating polymorphism in Python](hover-notes-images/screenshot-01M8QZKAF1W8H89PKY2E37F73B.jpg)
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

![Standalone function demonstrating polymorphism with Dog and Cat objects](hover-notes-images/screenshot-01M8QZK7M50FPR9XB4WSYN7HBQ.jpg)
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

![Defining the Shape base class with a generic area method](hover-notes-images/screenshot-01M8QZJDTRE4MNRWXKZP9D8QDR.jpg)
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

![Rectangle class implementation with __init__ and area methods](hover-notes-images/screenshot-01M8QZMST8297E9P3NC284EYBN.jpg)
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

![Rectangle class with area method implementation](hover-notes-images/screenshot-01M8QZNR5EAKZYXESP0D8Y2N8Z.jpg)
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

![Starting definition of the Circle class](hover-notes-images/screenshot-01M8QZNR5F33NJZ8B55AYVN0FN.jpg)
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

![Circle class implementation with radius and area method](hover-notes-images/screenshot-01M8QZNV78WBSEPXE3JFJ0E2DR.jpg)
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

![Standalone function demonstrating polymorphism via shape.area()](hover-notes-images/screenshot-01M8QZQ33PQHZHRQ386WDFBNPK.jpg)
[00:11:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

- **[How it works]** By passing different derived class instances to `print_area`, the same function executes different logic based on the object's specific class implementation.

```python

# Creating objects and passing them to the polymorphic function
rectangle = Rectangle(4, 5)
circle = Circle(3)

print_area(rectangle)
print_area(circle)
```

![Instantiating Rectangle and Circle objects to test polymorphism](hover-notes-images/screenshot-01M8QZQ33PK7PT8QWFCD3GE54E.jpg)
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

![Executing the polymorphic print_area function with different shapes](hover-notes-images/screenshot-01M8QZRTYSKEGCCRKD7PJWJJ9Y.jpg)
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

![Definition of Abstract Base Classes (ABCs)](hover-notes-images/screenshot-01M8QZQEWQTNJXZMF0QHQKKKN8.jpg)
[00:13:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062669#overview)

### Polymorphism with Abstract Base Classes

- **[Definition]** Abstract Base Classes (ABCs) are used to define common methods for a group of related objects
    - They can enforce that derived classes implement particular methods
    - This promotes consistency across different implementations

![Polymorphism with Abstract Base Classes definition](hover-notes-images/screenshot-01M8QZT62V3AVDGE2CNR8Q12Z9.jpg)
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

![Defining an abstract Vehicle class using ABC](hover-notes-images/screenshot-01M8QZT62VKD3YBFD1V6W20T33.jpg)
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

![Implementing an abstract method with @abstractmethod and pass](hover-notes-images/screenshot-01M8QZW1KSPDM7P20YR6SP0VF9.jpg)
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

![Defining the Vehicle abstract base class with start_engine method](hover-notes-images/screenshot-01M8QZWS7CHTREDBYNK6CE0YJG.jpg)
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

![Implementing the Car class by overriding start_engine](hover-notes-images/screenshot-01M8QZWS7CEE7PKZEFWP3KMCN5.jpg)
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

![Implementing Car and Motorcycle classes inheriting from Vehicle](hover-notes-images/screenshot-01M8QZWHBDKR072ZBPESW4DCJS.jpg)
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

![Executing the start_vehicle function with Car and Motorcycle objects](hover-notes-images/screenshot-01M8QZWW8AK20AZKN6RB7YXRMC.jpg)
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

![Comparison of Encapsulation and Abstraction](hover-notes-images/screenshot-01M8QZY52ND0T86YJ0MFWW6Q2H.jpg)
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

## Encapsulation

![Definition of encapsulation in a notebook](hover-notes-images/screenshot-01M8QZYCJWGMZEN2VRKYJHMTGV.jpg)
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

![Person class with public instance variables](hover-notes-images/screenshot-01M8R005GJ28CMG273KETN1EFB.jpg)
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

![Implementation of a Person class with public variables](hover-notes-images/screenshot-01M8R0072263MCK6SJAYQXGDD2.jpg)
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

![Using dir() to inspect object attributes](hover-notes-images/screenshot-01M8R017FEBVWVNCRAG9265W02.jpg)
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

![Accessing a public variable through a standalone function](hover-notes-images/screenshot-01M8R01ZR64S0M2ZSPAC2S69M4.jpg)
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

![Defining a Person class with private variables](hover-notes-images/screenshot-01M8R03TKRMDHG8C321ANSA4SG.jpg)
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

![Defining a Person class with private and public variables](hover-notes-images/screenshot-01M8R03MV3Q0QVBRJJN2SVYD3Z.jpg)
[00:07:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Hiding Data from `dir()`

- When using `dir()` on an object, private variables (those with the `__` prefix) are not listed in the output
- Public variables, however, remain visible and accessible

```python

# If __name and __age are private, dir(person) will not show them
dir(person)
```

![Using dir() to show that private variables are hidden](hover-notes-images/screenshot-01M8R03MV4D8R7N7RMRJJ1ZR9C.jpg)
[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- In the example, `gender` is a public variable because it does not have the double underscore prefix, making it accessible to the rest of the program

[00:08:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

### Name Mangling of Private Variables

- When a variable is defined with a double underscore prefix (e.g., `__name`), Python performs name mangling to make it harder to access from outside the class
    - The variable is internally renamed to include the class name
    - The format is `_ClassName__variableName`

![Internal representation of private variables via name mangling](hover-notes-images/screenshot-01M8R23NYGA7DHZ6679GG00GYW.jpg)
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

![TypeError when passing incorrect number of arguments to __init__](hover-notes-images/screenshot-01M8R23NYGH0HD0Q1RM31RB396.jpg)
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

![Attempting to access private variable via function](hover-notes-images/screenshot-01M8R2515WJ8V0052X007NHSCW.jpg)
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

![AttributeError when attempting to access private variable via function](hover-notes-images/screenshot-01M8R264B8S79NZ6QVSKP0CB5V.jpg)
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

![Implementing an Employee class that inherits from Person](hover-notes-images/screenshot-01M8R2830F9BRAWGNRJZ13VE2Q.jpg)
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

![Implementing protected variables in Person and Employee classes](hover-notes-images/screenshot-01M8R29R4C01DG840VJJVKS22E.jpg)
[00:13:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062673#overview)

- **[Using&#32;`super()`]**
    - In a derived class, `super().__init__(...)` is used to call the constructor of the parent class
    - This ensures that the protected attributes of the parent class are correctly initialized for the child instance

```python

# Example of instantiating the derived class
employee = Employee("Krish", 34, "Male")
```

![Instantiating an Employee object](hover-notes-images/screenshot-01M8R29R4CM261H646G9H24X5T.jpg)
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

![Accessing a protected variable from an Employee instance](hover-notes-images/screenshot-01M8R29V23FV8B7SMHHM7P9FP4.jpg)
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

![Starting implementation of encapsulation with getters and setters](hover-notes-images/screenshot-01M8R2B9GNZR8YGY3EZJM5E1PE.jpg)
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

![Implementation of a Person class with a getter method](hover-notes-images/screenshot-01M8R2CD2KG1K8SY085RSMVE5N.jpg)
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

![Implementation of Person class with getter and setter methods](hover-notes-images/screenshot-01M8R2DD3GD5MJ8J7FTRZGHF20.jpg)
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

![Implementation of setter method with age validation](hover-notes-images/screenshot-01M8R2E3FDEMNASVQC5HR00DNB.jpg)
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

![Using getter and setter methods on a Person instance](hover-notes-images/screenshot-01M8R2FEXGS800VWAFXSQDB4CX.jpg)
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

![Executing setter validation in a notebook cell](hover-notes-images/screenshot-01M8R2GN7DE833YH8GRA7QM915.jpg)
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

![Definition of abstraction in a notebook](hover-notes-images/screenshot-01M8R2HBAEG49BHJ1S01813EGH.jpg)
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

![Definition of abstraction in a notebook](hover-notes-images/screenshot-01M8R2JBS22NB6APP8C9JJD927.jpg)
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

![Creating an abstract base class Vehicle inheriting from ABC](hover-notes-images/screenshot-01M8R2M3KK1RNG76ESS7HBAQMB.jpg)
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

![Implementation of a normal method within an abstract class](hover-notes-images/screenshot-01M8R2M3KM3Q99CM4JN48T01K3.jpg)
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

![Implementing start_engine in the Car subclass](hover-notes-images/screenshot-01M8R2PNNG1WSBXYKG69XRJS15.jpg)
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

![Implementation of abstract class and standalone function](hover-notes-images/screenshot-01M8R2RV4TE461XNX4SFRWQ3QP.jpg)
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

![Implementation of Vehicle abstract class and Car subclass](hover-notes-images/screenshot-01M8R2TAD11XRGK8RNVQZ93ZJZ.jpg)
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

![Output of the operate_vehicle function showing abstraction in action](hover-notes-images/screenshot-01M8R2WJDQCEGV20B4S5RFWWT2.jpg)
[00:08:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062699#overview)

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

## Magic Methods

- **[Definition]** Magic methods are predefined methods in Python that can be overridden to change the behavior of objects
    - They are also known as **dunder methods** (short for "double underscore" methods)
    - They are characterized by starting and ending with double underscores (e.g., `__init__`)
- **[Purpose]** They enable you to define how objects behave during built-in operations
    - This includes arithmetic operations, comparisons, and more

![Definition and examples of magic methods](hover-notes-images/screenshot-01M8R2VXSJ1T9KWJF8HNVD64SM.jpg)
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

![Common Python magic methods](hover-notes-images/screenshot-01M8R2WV45CH6D18C1VAB7X7MS.jpg)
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

![List of magic methods in a notebook cell](hover-notes-images/screenshot-01M8R2WR0Y767VGEJ2JTWCH02X.jpg)
[00:02:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

```python

# Default behavior when printing an object without __str__ defined
print(person)

# Output: <__main__.Person object at 0x800029E5D9940>
```

![Default string representation of a Person object](hover-notes-images/screenshot-01M8R2WR0YV6PQBW68E8S5KVJY.jpg)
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

![Defining the Person class with __init__ method](hover-notes-images/screenshot-01M8R2YRMG8AGVK8GB9QMPC70H.jpg)
[00:03:49](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

- **[Note on Indentation]** Proper indentation is critical when defining methods within a class to ensure the Python interpreter recognizes them as part of the class scope.

[00:04:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### Overriding the `__str__` Magic Method

- **[Default Behavior]** When you print an object without defining a `__str__` method, Python provides a default string representation that includes the object's class name and its memory address

```python

# Default output when __str__ is not overridden
<__main__.Person object at 0x8000029E5D31D4C0>
```

![Default object representation showing memory address](hover-notes-images/screenshot-01M8R30JA6PR2YEDGVFNE55SCF.jpg)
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

![Implementation of the __str__ magic method for custom string representation](hover-notes-images/screenshot-01M8R30JA6K4ZK5FZ6Y6R6RQ0Q.jpg)
[00:05:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

- **[Result]** Instead of a memory address, `print(person)` now outputs the specific details defined in the `__str__` method, such as `Krish, 34 years old`.

[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062707#overview)

### Customizing Object Representation with `__str__`

- **[Overriding&#32;`__str__`]** By providing a specific implementation of `__str__`, you change how the object is displayed when passed to `print()`
    - Instead of the default `<__main__.Person object at ...>`
    - It returns a custom string defined by your logic

![Implementing the __str__ magic method in a Person class](hover-notes-images/screenshot-01M8R2YX7PNMYZYW2ZBP2WS7TY.jpg)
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

![Implementing the `__repr__` magic method in a Person class](hover-notes-images/screenshot-01M8R34CV7MHR7R1YBNMC2YAZV.jpg)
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

![Summary of common magic methods and their purposes](hover-notes-images/screenshot-01M8R35GXFQVTSKS5R1CPAREC6.jpg)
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

![Operator overloading implementation for ComplexNumber class](hover-notes-images/screenshot-01M8R34VA8J7KHW3ADMJ3GDAKT.jpg)
[00:08:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062715#overview)

- **[Summary]** Magic methods and operator overloading are powerful features that enable complete customization of operator functionality based on the specific requirements of an application.

[00:08:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062715#overview)

- **[Mechanism]** Abstract base classes allow for a mix of functionalities:
    - **Concrete methods**: Certain features (like `drive`) can be implemented in the base class and used directly by child classes.
    - **Abstract methods**: Complex implementation details are hidden and left to be overridden by specific child classes (like `Delight`).
- **[Core Definition]** Abstraction is the concept of hiding complex implementation details and showing only the necessary features of the object.

[00:00:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

### Custom Exceptions (Raise and Throw an exception)

![Introduction to custom exception handling](hover-notes-images/screenshot-01M8R3610ST5BZ7J86EQGR76GS.jpg)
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

![Defining a generic Error class inheriting from Exception](hover-notes-images/screenshot-01M8R372TPK4W75A2QBHXGKR9R.jpg)
[00:01:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

- **[Specific Exceptions]** You can then create specialized exception classes by inheriting from your generic custom error class
    - This allows you to categorize different types of errors within your application

```python
class dobException(Error):
    pass
```

![Defining a specific dobException inheriting from the custom Error class](hover-notes-images/screenshot-01M8R372TP327Y1Z0RZK2W7Y5J.jpg)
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

![Custom exception class hierarchy](hover-notes-images/screenshot-01M8R388EBR1YTM65CXSA0SP86.jpg)
[00:02:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

- **[Practical Implementation]** To trigger these exceptions, user input can be captured and validated
    - Using `input()` captures data as a string, so it must be cast to `int()` for numerical operations like age calculation

```python
year = int(input("Enter the dob"))

# age calculation logic follows...
```

![Prompting user for input to trigger exception](hover-notes-images/screenshot-01M8R388EB5Y9SZ2KC9MM5H47W.jpg)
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

![Implementation of age validation logic in Python](hover-notes-images/screenshot-01M8R3947J89M58FW7GH92KCNA.jpg)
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

![Implementing try-except block to handle dobException](hover-notes-images/screenshot-01M8R38QZ4GM7J1R2MB9WXQNNM.jpg)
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

![Implementation of try-except block to catch dobException](hover-notes-images/screenshot-01M8R38XB7074NF3F23APKHP6Y.jpg)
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

![Executing age validation with custom exception handling](hover-notes-images/screenshot-01M8R3A5BBYYKA6YB9YVDRQ7JS.jpg)
[00:06:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062723#overview)

[00:00:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

## Iterators

- **[Definition]** Advanced Python concepts that enable efficient looping and memory management
    - They provide a way to access elements of a collection sequentially
    - This is achieved without exposing the underlying structure of the collection

![Definition of Iterators and their benefits](hover-notes-images/screenshot-01M8R3ATKHDSAJB5Q99T2CJBV9.jpg)
[00:00:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

- **[Basic Iteration Example]** A standard way to traverse a collection is using a `for` loop

```python
my_list = [1, 2, 3, 4, 5, 6]

for i in my_list:
    print(i)
```

![Iterating through a list using a for loop](hover-notes-images/screenshot-01M8R3ATKHV11DXXQSFW708J89.jpg)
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

![Creating an iterator from a list and checking its type](hover-notes-images/screenshot-01M8R3AQG9D2WTX4YK9TN9B98W.jpg)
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

![Using the next() function to retrieve an element from an iterator](hover-notes-images/screenshot-01M8R3CHGHJAJXSW5H2F49JGYK.jpg)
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

![StopIteration error when next() is called on an empty iterator](hover-notes-images/screenshot-01M8R3CHGJQP3ND9YTGTRFDT21.jpg)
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

![Implementing try-except to handle StopIteration](hover-notes-images/screenshot-01M8R3G6ARXXRJV492SMB3BQ5M.jpg)
[00:04:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

[00:04:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

### Execution Flow of Iterator Handling

- **[Process]** When executing a `try-except` block with an iterator, the program follows a specific lifecycle:
        - The `next()` function is called repeatedly
        - Each call retrieves the subsequent element (e.g., 2, 3, 4, 5, 6)
        - Once the last element is reached, the next call triggers the `StopIteration` exception
        - The `except` block catches the error and executes the fallback logic

![Output of handling StopIteration with a custom message](hover-notes-images/screenshot-01M8R3H4SGP5CJZPGTH3FP871A.jpg)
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

![Iterating through a string using an iterator](hover-notes-images/screenshot-01M8R3J41KGP6FTQ25YK0FFYER.jpg)
[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50062731#overview)

- **[Benefit]** Using iterators on strings provides efficient looping and memory management by accessing characters one by one