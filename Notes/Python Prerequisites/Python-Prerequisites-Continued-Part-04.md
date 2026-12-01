# Python Prerequisites Continued: Part 4 of 5

[← Previous](./Python-Prerequisites-Continued-Part-03.md) · [Index](./Python-Prerequisites-Continued.md) · [Next →](./Python-Prerequisites-Continued-Part-05.md)

## Pydantic

![Pydantic documentation home page](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBGEGDCFYASHW00TM9AQ3M.jpg)
[00:00:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

- A critical module for Python developers, specifically used for data validation
    - It is described as the most widely used data validation library for Python
- **[Why it is important]** Many modern frameworks rely on Pydantic for their core functionality
    - It is used extensively in frameworks like LangGraph
    - Learning it is considered an essential extension of general Python knowledge

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Why use Pydantic?

![Key features and advantages of Pydantic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBHGF0S4KFGXP1R2MAEDE0.jpg)
[00:01:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

- **Fast and extensible**
    - It integrates seamlessly with linters and IDEs/brains
- **Powered by type hints**
    - Schema validation and serialization are controlled by type annotations
    - Results in less code to write and easier learning
- **High performance (Speed)**
    - The core validation logic is written in Rust
    - This makes it one of the fastest data validation libraries for Python
- **Flexible validation modes**
    - **Strict mode**: Data is not converted
    - **Lax mode**: Pydantic attempts to coerce data to the correct type
- **Broad Ecosystem and Support**
    - Supports standard library types like `dataclasses` and `TypedDicts`
    - Can emit JSON Schema for easy integration with other tools
    - Widely used in the ecosystem (e.g., FastAPI, huggingface, Django Ninja, SQLModel, and LangChain)

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Pydantic Popularity and Integration

- **Extensive PyPI Presence**
    - Approximately 8,000 packages on PyPI utilize Pydantic, demonstrating its widespread adoption in the Python community.
- **Framework Integration**
    - Beyond general use, it is a foundational component for specialized frameworks including:
        - FastAPI
        - Hugging Face
        - Django Ninja
        - SQLModel
        - LangChain
        - LangGraph (a primary focus for upcoming study material)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Practical Usage in Web Development

- Pydantic is frequently used when developing APIs
    - It can be used in applications built with Django, LangChain, or other frameworks
- **[FastAPI Integration]** FastAPI has Pydantic integrated internally
    - When building FastAPI applications, Pydantic is used to handle the data for different API endpoints

![FastAPI API endpoint example](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBKE1A3M6BFFFGPJPV5J77.jpg)
[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### API Response Formats

- When a front-end application hits an API endpoint (e.g., `/get-results`), the server sends back a response
- **[JSON Format]** The most common format for these responses is JSON (JavaScript Object Notation)
    - Data is structured as key-value pairs
    - This format allows the data to be easily read and displayed in web applications or on user machines

![API request and JSON response flow](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBMA4TH71R9JA0YCZPZS2M.jpg)
[00:04:25](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```json
{
  "name": "KRISH",
  "age": 35
}
```

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Data Type Validation in APIs

- API responses (like those from FastAPI) arrive as JSON containing various data types
    - Examples of common types include:
            - `str` (e.g., `"name": "KRISH"`)
            - `int` (e.g., `"age": 35`)
            - `float` (e.g., feature values)
            - `bool` (e.g., status flags)
- **[The Problem]** While data can be typecast, API responses are inherently dynamic and can return unexpected types
- **[The Solution]** Define a fixed set of rules (schemas) to enforce specific data types for each field
    - This ensures the application receives data in the expected format (e.g., ensuring a name is always a string and not an integer)

![Mapping API JSON response fields to specific data types](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBNFN15GBGAMJB5YKPVNKJ.jpg)
[00:05:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart LR
    A[FastAPI] -->|JSON Response| B[Data Types: str, int, float, bool]
    B --> C[Pydantic Schema Validation]
```

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### The Role of Pydantic in Data Validation

- **[The Problem: Type Mismatches]** API responses are dynamic and can return unexpected data types due to errors or changes in the source system
    - A field expected to be a `str` might arrive as an `int`
    - A field expected to be an `int` might arrive as a `str`
    - A field expected to be a `float` might arrive as a `bool`
- **[Limitation of Standard Classes]** If you use a normal Python class to handle these responses, automatic data validation does not occur
- **[The Solution: Pydantic]** Pydantic acts as a mechanism to validate data immediately upon receiving an API response
    - It ensures the data conforms to the defined schema before the rest of the application processes it

![Flow of API response data and potential type mismatches](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBPFTC7K4XTGKV6TKAPEPT.jpg)
[00:06:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart LR
    A[FASTAPI] -->|API's /get-results Response| B[JSON]
    B --> C{"Type Mismatch?"}
    C -->|Expected str, got int| D[Validation Error]
    C -->|Expected int, got str| D
    C -->|Expected float, got bool| D
    C -->|Correct Types| E[Valid Data]
    D -.->|Handled by| F[Pydantic]
    E -.->|Handled by| F
```

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Pydantic as a Data Validation Engine

- **[Sources of Data]** Data requiring validation can originate from various external or internal sources:
    - Third-party APIs
    - Internal databases
    - Large Language Models (LLMs)
    - Other applications
- **[The Necessity of Pydantic]** Without a validation module like Pydantic, it is not possible to guarantee that incoming data conforms to a required format
    - It enforces that specific fields must be of certain types (e.g., `str`, `int`, `float`, or `bool`)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Automated Content Generation Use Case

- **[The Goal]** Build an application to automatically convert YouTube videos into blog posts as soon as they are uploaded
- **[Tools]** LangChain or LangGraph can be used to orchestrate the multi-step workflow
- **[Workflow Steps]** The conversion process requires several distinct stages:
    1. Generate a Title
    2. Generate a Description
    3. Generate the main Content

![Use case: YouTube videos to blog generation workflow](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBR0SV5R8D9JERJGQ7QETB.jpg)
[00:08:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### YouTube to Blog Generation Workflow

- **[Goal]** Automate the conversion of uploaded YouTube videos into structured blog posts
- **[Orchestration]** Use LangChain or LangGraph to manage the multi-step process
- **[Workflow Definition]** A workflow defines the sequence of actions triggered by a specific event (e.g., a video upload)
    - **[Trigger]** The user provides a YouTube URL
    - **[Internal Logic]** Large Language Models (LLMs) are used to process the data at each stage
    - **[Output Tasks]** The workflow aims to generate three specific components:
        1. Title
        2. Description
        3. Conclusion

```mermaid
flowchart TD
    A[User provides YT URL] --> B[Workflow Triggered]
    B --> C[LLM Processing]
    C --> D[Generate Title]
    C --> E[Generate Description]
    C --> F[Generate Conclusion]
```

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Implementing the YouTube-to-Blog Workflow

- **[Initial Step]** The first requirement is to convert the YouTube video into a transcript
    - This can be achieved using various libraries within the LangChain ecosystem
- **[Data Structuring]** Because the transcript is an intermediate output that must be passed to subsequent nodes, it needs to be saved and structured
    - A data model will be created to hold the transcript data
    - This model will inherit from `Pydantic` to ensure the transcript conforms to the expected schema

![Workflow step: YouTube to Transcript using LangChain and Pydantic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBSXWBTT14PAT7T8Z50TRF.jpg)
[00:10:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart LR
    A[YouTube Video] --> B[LangChain Library]
    B --> C[Transcript Output]
    C --> D[Pydantic Data Model]
```

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Defining the State Data Model with Pydantic

- **[Purpose]** To ensure that the data passed between different stages of the workflow (like the transcript) adheres to a strict schema
- **[Implementation]** Create a class that inherits from `Pydantic` to enforce type constraints
    - For the YouTube-to-blog workflow, a `State` class is used to hold the current status of the process
    - The `transcript` variable is explicitly typed as a string (`str`) because it contains the text description of the video content
- **[Data Validation]** By specifying types, Pydantic acts as a guardrail
    - If the module produces a value that does not match the defined type (e.g., an integer instead of a string), Pydantic will trigger an error

![Defining the State class with a transcript string field](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBTT1PEV93ACZ0TV60CBAQ.jpg)
[00:11:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```python
from pydantic import BaseModel

class State(BaseModel):
    transcript: str
```

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Expanding the State Data Model

- **[Workflow Expansion]** Once the transcript is generated, the next phase is converting that transcript into a blog
    - The blog generation process results in three distinct components:
        1. Title
        2. Description
        3. Conclusion
- **[Data Type Definition]** Since these components are text-based, they are all defined as strings (`str`) within the Pydantic model
- **[Purpose of Pre-defining Fields]** By adding these to the `State` class, we pre-define the exact data types the workflow will require as it progresses through different nodes

![Workflow expansion from transcript to blog components](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBVM082E3JRZZNS6R1SJPS.jpg)
[00:12:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart TD
    A[YT Video] --> B[Transcript]
    B --> C[Blog Generation]
    C --> D[Title: str]
    C --> E[Description: str]
    C --> F[Conclusion: str]
```

```python
from pydantic import BaseModel

class State(BaseModel):
    transcript: str
    title: str
    description: str
    conclusion: str
```

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

### Using Pydantic for Structured LLM Output

- **[The LLM's Role]** The LLM is responsible for the actual conversion of a transcript into a blog post
- **[Enforcing Structure]** The Pydantic model acts as a set of instructions for the LLM
    - It tells the LLM that the output must be structured according to the defined schema
    - It specifies that the `title`, `description`, and `conclusion` must all be strings (`str`)
- **[Benefits]** Using this approach enables automated and efficient internal data validation
    - As soon as the LLM provides the output, the system can immediately verify if the data types are correct

![Workflow showing LLM producing structured output via Pydantic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBWYGEGJX14BSKMRF2YVMW.jpg)
[00:13:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

```mermaid
flowchart TD
    A[YT Video] --> B[Transcript]
    B --> C[Langchain]
    C --> D[LLM]
    D --> E["Structured Output (Pydantic)"]
    E --> F[Title: str]
    E --> G[Description: str]
    E --> H[Conclusion: str]
```

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Data Validation with Jupyter Notebooks

- **[Environment Setup]** A dedicated module named `1-Pydantic` is being used for the upcoming data validation exercises
- **[Notebook Initialization]** The workflow begins with an introductory Jupyter Notebook file: `intro.ipynb`
- **[Kernel Installation]** To run the notebook within the current environment, the `ipykernel` must be installed via pip

![Installing ipykernel in the terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBXQ1DRA3Q26X3EB5EK7JV.jpg)
[00:00:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```bash
pip install ipykernel
```

- **[Workflow Goal]** Once the kernel is set, the notebook will be used to step-by-step demonstrate how the module can be applied to data validation tasks

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Basics: Creating and Using Models

![Markdown cell defining Pydantic basics](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBYQHFE2KXZNC1EJ2P4D27.jpg)
[00:01:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Core Functionality]** Pydantic models are the foundation of data validation in Python
    - They use Python type annotations to define the structure of data
    - They provide data validation at runtime
- **[Learning Objectives]** The upcoming exercises will cover:
    - Creating and using simple models
    - Inheriting from a `BaseModel` to implement data validation

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Resolving Pydantic Import Errors

- **[The Issue]** An error occurs when attempting to import Pydantic in a notebook if the library is not installed in the current environment
    - Example error: `Import "pydantic" could not be resolved` (Pylance)
- **[The Solution]** Use a `requirements.txt` file to manage and install necessary libraries
    - Create a `requirements.txt` file and add the required package name
    - Install the dependencies using the terminal

![requirements.txt file containing pydantic](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBZHG3YQESGARSXKMAK6PX.jpg)
[00:02:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```text
pydantic
```

- **[Installation Command]** Run the following in the terminal to install all packages listed in the requirements file:

```bash
pip install -r requirements.txt
```

![Terminal output showing successful installation of pydantic and its dependencies](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBZHG3Y7NQ2ZEN5S52C9GM.jpg)
[00:03:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Implementing a Basic Pydantic Model

- **[Importing the Base Class]** To create validation models, you must first import `BaseModel` from the `pydantic` library.

```python
from pydantic import BaseModel
```

- **[The Role of&#32;`BaseModel`]**
    - It serves as the base class for all Pydantic models
    - It provides the core logic required to perform data validation at runtime

![Pydantic BaseModel documentation tooltip](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC0EK54A09G1C041AWNNSC.jpg)
[00:03:19](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Creating a Custom Model]** To define a new data structure, create a class that inherits from `BaseModel` and specify fields using type annotations.

```python
class Person(BaseModel):
    name: str
```

![Defining a Person model inheriting from BaseModel](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC0EK6SBQSE8GET78612VR.jpg)
[00:04:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Defining Model Fields and Instantiation

- **[Defining Fields]** When a class inherits from `BaseModel`, you define its structure by specifying variable names and their corresponding types.
    - This tells Pydantic what kind of data to expect for each field
    - Example fields:
        - `name: str` (expects a string)
        - `age: int` (expects an integer)
        - `city: str` (expects a string)

![Defining Person model with typed fields](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC1EH8TTGD15AXXDDSWVH6.jpg)
[00:04:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel

class Person(BaseModel):
    name: str
    age: int
    city: str
```

- **[Creating an Instance]** Once the model is defined, you can create an instance by passing the field values as keyword arguments to the class constructor.

![Instantiating a Person model with data](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC1EH8GK166FX7EDHNWBVX.jpg)
[00:04:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
person = Person(name="Krish", age=35, city="Bangalore")
```

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Comparing Pydantic Models and Python Dataclasses

- **[Pydantic Model Output]** Printing a Pydantic model instance displays its contents as a structured object.

```python
from pydantic import BaseModel

class Person(BaseModel):
    name: str
    age: int
    city: str

person = Person(name="Krish", age=35, city="Bangalore")
print(person)
```

![Printing a Pydantic Person model instance](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC2CBGFXP9T22JWVHBJEE2.jpg)
[00:05:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Using Python Dataclasses]** Python provides a built-in `dataclass` decorator that can be used to create similar data-holding classes without inheriting from `BaseModel`.
    - This is useful when you only need to store data and don't require the strict runtime validation provided by Pydantic.

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
    age: int
    city: str

person = Person(name="Krish", age=35, city="Bangalore")
print(person)
```

![Implementing a Person class using the @dataclass decorator](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC2CBGHQF5AP2TMW9GVHZW.jpg)
[00:05:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Key Difference]**
    - **Pydantic**: Inherits from `BaseModel` and performs automatic data validation and type coercion at runtime.
    - **Dataclasses**: Uses a decorator (`@dataclass`) to automatically generate special methods (like `__init__` and `__repr__`) for a class, primarily for data storage without built-in validation logic.

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Runtime Validation

- **[Triggering a Validation Error]** Because the `Person` model defines `city` as a `str`, providing an integer instead of a string causes Pydantic to catch the mismatch during instantiation.

![Attempting to instantiate Person with an integer for city](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC4X69JET1D53DQS95MZB5.jpg)
[00:06:34](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
person1 = Person(name="Krish", age=35, city=12)
print(person1)
```

- **[The ValidationError]** When the code is executed, Pydantic raises a `ValidationError` rather than allowing the object to be created with incorrect types.

![Pydantic ValidationError output in terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC4X6AJTB9HPGV10V9Z2T0.jpg)
[00:06:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Error Details]** The error message is highly descriptive, specifying:
    - The type of error: `ValidationError`
    - The field causing the issue: `city`
    - The reason: `Input should be a valid string`
    - The specific value provided: `input_value=12`
    - The expected type: `input_type=int` (indicating that an integer was provided where a string was expected)

![Detailed breakdown of the ValidationError message](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC4X6AA8GAECF9EPKHQ8JT.jpg)
[00:06:38](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Why this matters]** This automatic validation ensures that once a model instance is successfully created, you can trust that the data adheres strictly to your defined schema, preventing type-related bugs further down the application logic.

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Runtime Data Validation

- **[The Dataclass Limitation]** When using standard Python `dataclasses`, the class does not enforce type constraints during instantiation.
    - Passing a string (e.g., `"Bangalore"`) to a field expected to be an integer (e.g., `age`) will not trigger an error.
- **[Pydantic's Enforcement]** Unlike dataclasses, Pydantic models actively validate data types at runtime.
    - If the input data does not match the specified type in the model, Pydantic raises a `ValidationError`.
    - This ensures that the application only works with data that adheres to the expected schema.

![Pydantic ValidationError when passing incorrect types](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC48109Y8ZNVF001XKC1BP.jpg)
[00:07:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
class Person1(BaseModel):
    name: str
    age: int
    city: str

# This will cause a ValidationError because 'Bangalore' is passed to 'city' (correct),

# but if we passed a string to 'age', it would fail validation.
person1 = Person1(name="Krish", age=35, city="Bangalore")
```

![Traceback showing Pydantic ValidationError](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC481098YW09PF0DM8A96S.jpg)
[00:07:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Performance and Optional Fields

- **[High Performance]** Pydantic's data validation is highly efficient because the underlying engine is written in Rust.
- **[Handling Optional Fields]** Models can be designed to include fields that are not mandatory by using the `Optional` type from the `typing` module.

```python
from typing import Optional
```

![Importing Optional from typing](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC599G762S7ZWAGBFRAR8B.jpg)
[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Defining Models with Optional Fields

- **[Using&#32;`Optional`]** The `Optional` type from the `typing` module allows a field to accept `None` as a valid value.
- **[Assigning Default Values]** You can combine `Optional` with a default value to ensure the field has a specific state if not provided during instantiation.
    - `salary: Optional[float] = None`: This indicates the field is a float but can be omitted, in which case it defaults to `None`.
    - `is_active: Optional[bool] = True`: This indicates the field is a boolean that defaults to `True` if not explicitly provided.

![Pydantic model definition with Optional fields](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC630PHD1PRYJJHNC0S7AZ.jpg)
[00:09:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from typing import Optional
from pydantic import BaseModel

class Employee(BaseModel):
    id: int
    name: str
    department: str
    salary: Optional[float] = None  # Optional with default value
    is_active: Optional[bool] = True  # Optional with default True
```

- **[Behavior during instantiation]** When a model is created without these optional fields, Pydantic automatically fills them with their respective default values.

```python

# Example instantiation omitting optional fields
emp1 = Employee(id=1, name="John", department="IT")
print(emp1)

# Output: id=1 name='John' department='IT' salary=None is_active=True
```

![Output of instantiating an Employee with default optional values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC630P29B0N3X0GQEFNVRQ.jpg)
[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Automatic Typecasting

- **[Automatic Conversion]** Pydantic can automatically cast values to the required type if the provided value is compatible.
    - For example, passing an integer (e.g., `60000`) to a field defined as `Optional[float]` will result in the value being stored as a floating-point number (`60000.0`).

```python

# Example of automatic typecasting to float
emp2 = Employee(id=2, name="Jane", department="HR", salary=60000, is_active=False)
print(emp2)

# Output: id=2 name='Jane' department='HR' salary=60000.0 is_active=False
```

![Output showing automatic float conversion for salary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC7229Z06SW9QV4170ZYZF.jpg)
[00:10:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Definition Summary

- **`Optional[type]`**: Indicates the field can be `None`.
- **Default values**: Setting a default (e.g., `= None` or `= True`) makes the field optional during instantiation.
- **Validation**: Pydantic still validates types even for optional fields when a value is explicitly provided.

[00:11:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Models with List Fields

- **[Using List types]** Pydantic can validate fields that contain collections of specific types by using `List` from the `typing` module.
    - For example, `students: List[str]` ensures the field is a list and that every element within that list is a string.

![Pydantic model definition with Liststr field](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC7W8C903CMFESV1QT8Z23.jpg)
[00:11:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel
from typing import List

class Classroom(BaseModel):
    room_number: str
    students: List[str]  # A list containing only strings
    capacity: int
```

- **[Validation behavior]** Even when using complex types like lists, Pydantic applies its standard data validation to all variables within the model.

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Collection Typecasting and Validation

- **[Typecasting with Tuples]** Pydantic is flexible with collection types; if a field is defined as a `List`, providing a `tuple` will still work because Pydantic automatically casts the tuple into a list.

![Pydantic casting a tuple to a list](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC8T8KY4ZPZ132S0QBP7HZ.jpg)
[00:12:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python

# Providing a tuple instead of a list
classroom = Classroom(
    room_number="A101",
    students=("Alice", "Bob", "Charlie"),
    capacity=30
)
print(classroom)

# Output: room_number='A101' students=['Alice', 'Bob', 'Charlie'] capacity=30
```

- **[Validation Errors]** Passing an incompatible type (like a `dict`) to a field expecting a collection of strings will trigger a `ValidationError`.
- **[Error Handling]** To prevent a program from crashing when encountering invalid data, validation attempts can be wrapped in a `try-except` block.

```python
try:
    invalid_val = Classroom(
        room_number="A101",
        students={"Alice": "Bob"}, # Incorrect type: dictionary instead of list/tuple
        capacity=30
    )
except Exception as e:
    print(e)
```

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Pydantic Validation Errors

- **[Triggering Errors]** If data provided during instantiation does not match the defined types in the Pydantic model, a `ValidationError` is raised.
    - In the example, passing `1, 2, 3` (integers) to the `students` field (which expects `List[str]`) causes the error.

![Pydantic code attempting to pass integers to a string list field](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC9QJY1XB8PP0NJ4YGVE7C.jpg)
[00:13:47](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
try:
    invalid_val = Classroom(
        room_number="A1",
        students=[1, 2, 3],  # Incorrect type: integers instead of strings
        capacity=30
    )
except ValueError as e:
    print(e)
```

- **[Error Details]** The resulting error message is highly descriptive, helping to identify exactly what went wrong:
    - It identifies the specific object: `1 validation error for Classroom`.
    - It points to the problematic field: `students.1` (the second element in the list).
    - It specifies the nature of the mismatch: `Input should be a valid string`.
    - It provides context on the input received: `input_value=123, input_type=int`.

![Detailed Pydantic ValidationError message in terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RC9QJZW0FPP5X2BW686VBB.jpg)
[00:13:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

> **Note**: While the code uses `except ValueError`, Pydantic specifically raises a `ValidationError`. In many contexts, `ValidationError` is a subclass of `ValueError`, but catching the specific Pydantic error is best practice for precise error handling.

[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Models with Nested Models

- **[Complex Structures]** Pydantic allows for modeling complex, hierarchical data by nesting one `BaseModel` inside another.
- **[Implementation]** To create a nested model, define a separate class inheriting from `BaseModel` and use that class as a type hint for a field in a parent class.

![Implementation of nested Address and Customer models](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCAM3P2Y9KXJAPWGCR91KY.jpg)
[00:14:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel

class Address(BaseModel):
    street: str
    city: str
    zip_code: str

class Customer(BaseModel):
    customer_id: int
    name: str
    address: Address  # Nested model

# Creating a customer with nested address
customer = Customer(
    customer_id=1,
    name="Emma",
    address={
        "street": "123 Main St",
        "city": "Boston",
        "zip_code": "02108"
    }
)

print(customer)
```

- **[Data Input]** When instantiating the parent model, the nested field can be passed as a dictionary. Pydantic will automatically validate the dictionary against the nested model's schema and convert it into an instance of that nested class.

[00:15:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

- **[Coercion]** Pydantic automatically converts compatible data types to match the defined model schema.
    - For example, if a field is defined as `int` but a string (e.g., `"02108"`) is provided, Pydantic will successfully typecast it to an integer.

### Pydantic Field Customization and Constraints

- **[Beyond Type Hints]** The `Field` function enhances model fields by providing capabilities that standard type hints cannot.
- **[Capabilities]** Using `Field` allows a developer to specify:
    - Validation rules (constraints on values)
    - Default values
    - Aliases (mapping different names to the same field)

![Pydantic Fields: Customization and Constraints overview](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCBJ5WWBM728TVFR8Y57FA.jpg)
[00:16:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

[00:16:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Implementing Custom Validation with `Field`

- **[Beyond Type Hints]** While standard type hints handle basic type validation, the `Field` function allows for more granular control over field constraints.
- **[Validation Rules]** `Field` can be used to define specific rules such as:
    - Minimum/maximum length for strings
    - Minimum/maximum values for numbers
    - Other specific data constraints

![Defining Item model with min_length constraint](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCCGF8ST885XC5ZQZH48PF.jpg)
[00:17:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel, Field

class Item(BaseModel):
    name: str = Field(min_length=3)
```

- **[Usage]** In the example above, the `name` field is constrained to have a minimum length of 3 characters. If a string shorter than this is provided, Pydantic will raise a validation error.

[00:17:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Advanced Constraints with `Field`

- **[String Constraints]** For string fields, `Field` can enforce specific length requirements:
    - `min_length`: The minimum number of characters allowed.
    - `max_length`: The maximum number of characters allowed.

```python
from pydantic import BaseModel, Field

class Item(BaseModel):
    name: str = Field(min_length=2, max_length=50)
```

- **[Numerical Constraints]** For numeric types like `float` or `int`, `Field` can define valid ranges using comparison operators:
    - `gt`: Greater than
    - `lt`: Less than
    - `ge`: Greater than or equal to
    - `le`: Less than or equal to

![Defining Item model with numeric range constraints](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCDDYK58EPR0TMFD7D4817.jpg)
[00:17:59](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
class Item(BaseModel):
    name: str = Field(min_length=2, max_length=50)
    price: float = Field(gt=0, lt=1000)
```

- **[Layered Validation]** These specific constraints are applied on top of the standard type validation (e.g., ensuring a value is a `float`) provided by the type hint.

[00:18:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Further Field Customization

- **[Required Fields with Constraints]** A field can be made required while simultaneously enforcing specific numerical bounds using `Field`.
- **[Example: Quantity Constraint]** In the following example, `quantity` is an integer that must be greater than or equal to 0.

![Defining Item model with quantity constraint](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCEAS30GGT6PZDEG6A7HGC.jpg)
[00:18:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel, Field

class Item(BaseModel):
    name: str = Field(min_length=2, max_length=50)
    price: float = Field(gt=0, le=1000)
    quantity: int = Field(ge=0)
```

- **[Validation in Action]** When the model is instantiated with valid data, it works perfectly:
    - `item = Item(name="Book", price=29.99, quantity=10)`
- **[Triggering Validation Errors]** If a value is provided that violates a constraint, Pydantic raises a `ValidationError`.
    - **[Example]** Setting `price=-1` violates the `gt=0` (greater than 0) constraint.

![ValidationError when price is negative](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCEAS32G5331M52N44DRAS.jpg)
[00:18:56](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```text
ValidationError: 1 validation error for Item
price
  Input should be greater than 0 [type=greater_than, input_value=-1, input_type=int]
```

[00:19:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Expanding Field Metadata

- **[Additional Metadata]** Beyond validation constraints, `Field` can be used to provide extra information about a field:
    - `description`: A string that explains what the field represents, useful for schema documentation.
    - `default`: A value that is used if no value is provided during instantiation.
- **[Example: User Model with Metadata]** The following model demonstrates using `description` and `default` values.

![User model with description and default values](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCF979ZJQ2B36J0RC1NVJN.jpg)
[00:19:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python
from pydantic import BaseModel, Field

class User(BaseModel):
    username: str = Field(..., description="Unique username for the user")
    age: int = Field(default=18, description="User age, defaults to 18")
    email: str = Field(default_factory=lambda: "user@example.com", description="Default email address")
```

- **[Default Values and Optionality]**
    - Fields with a `default` or `default_factory` are effectively optional during model instantiation.
    - **[Example: Instantiation]**
        - `user1 = User(username="alice")` results in `age=18` and the default email.
        - `user2 = User(username="bob", age=25, email="bob@domain.com")` overrides the defaults with specific values.
- **[Default Factory]**
    - `default_factory` is used to provide a callable (like a `lambda` function) that generates a new default value every time the model is instantiated, which is useful for dynamic defaults like timestamps or unique IDs.

[00:20:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### The Purpose of Field Metadata

- **[Why include metadata?]** While `description` and `default` provide clarity in code, their primary programmatic value is for schema generation.
- **[The&#32;`.schema()`&#32;method]** This method is used to extract the model's structure, including all defined properties, descriptions, and types.
    - **[Example: Schema Output]** Calling `print(User.schema())` produces a dictionary-like structure containing the metadata defined in the `Field` objects.

![Generating model schema using User.schema()](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCG9PYN40XTQQM7141FJXK.jpg)
[00:20:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python

# Example output structure from User.schema()
{
    "title": "User",
    "type": "object",
    "properties": {
        "username": {"type": "string", "description": "Unique username for the user"},
        "age": {"default": 18, "type": "integer", "description": "User age, defaults to 18"},
        "email": {"default": "user@example.com", "description": "Default email address"}
    }
}
```

- **[Deprecation Note]** The `.schema()` method is deprecated in Pydantic V2.0 and is slated for removal in V3.0. Users should migrate to using `model_json_schema()` instead.

[00:21:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

### Generating JSON Schemas with Pydantic

- **[Using&#32;`model_json_schema()`]** Pydantic provides a built-in method to export the model's structure as a JSON schema.
    - This schema includes all defined fields, their types, and any associated metadata like `description`.
    - **[Why it matters]** It allows developers to automatically generate documentation, helping them understand exactly what an API request should look like.

![Generating JSON schema from a Pydantic User model](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCH1C83G270F83C4R3GT57.jpg)
[00:21:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046969#overview)

```python

# Generating the schema for the User model
print(User.model_json_schema())
```

- **[Example Schema Output]** The resulting dictionary contains a structured representation of the model:

```json
{
  "properties": {
    "username": {
      "description": "Unique username for the user",
      "title": "Username",
      "type": "string"
    },
    ...
  }
}
```

[00:00:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

---

[← Previous](./Python-Prerequisites-Continued-Part-03.md) · [Index](./Python-Prerequisites-Continued.md) · [Next →](./Python-Prerequisites-Continued-Part-05.md)
