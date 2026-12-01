# Python Prerequisites Continued: Part 5 of 5

[← Previous](./Python-Prerequisites-Continued-Part-04.md) · [Index](./Python-Prerequisites-Continued.md) · Next →

## Getting Started with LangChain and OpenAI

- **[Series Overview]** This module focuses on the integration of LangChain with various tools and models to build functional applications.
- **[Core Tools to be Covered]**
    - LangChain
    - LangSmith
    - LangServe
- **[Model Options]**
    - **OpenAI Models**: The primary focus for building the sample application.
    - **Open-source Models**: Can be used via **Ollama** as an alternative if an OpenAI API key is not available.

![Quickstart overview for LangChain, LangSmith, and LangServe](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCHW8TKJCWZPCPY33V9WGD.jpg)
[00:00:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

- **[Quickstart Objectives]**
    - Get setup with LangChain, LangSmith, and LangServe
    - Use basic and common LangChain components: prompt templates, models, and output parsers
    - Build a simple application with LangChain
    - Trace applications with LangSmith
    - Serve applications with LangServe

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### LangChain Series Roadmap and Tooling

- **[Learning Path]** The series will progress from basic setups to advanced implementations, covering:
    - **LangChain**: Building applications using prompt templates, models, and output parsers.
    - **LangSmith**: Essential for debugging and monitoring through application tracing.
    - **LangServe**: Converting applications into production-ready APIs.
- **[Model Implementation]**
    - **OpenAI**: The initial focus for building sample applications (requires an API key and credits).
    - **Alternative Models**: The series will explore various models to ensure flexibility in development.

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### LangSmith Overview

- **[Purpose]** Helps transition LLM applications from the prototype stage to production
- **[Ecosystem Context]** Part of the broader LangChain suite used for building Generative AI applications

![LangSmith: Get your LLM app from prototype to production](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCKRMPS5YNYS09RYPGKTRY.jpg)
[00:02:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:03:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### LangSmith Dashboard Features

- **[Core Functionalities]** The LangSmith interface provides a centralized hub for managing the development lifecycle:
    - **Projects**: Used for organizing and monitoring different application runs.
    - **Datasets & Testing**: Allows for uploading custom datasets and running experiments (e.g., running a prompt chain over a dataset).
    - **Annotation Queues**: Enables adding human feedback to LLM projects to improve quality.
    - **Prompts**: A playground to manage and organize various prompts.
- **[Deployment & Future Features]**
    - **LangGraph API Deployment**: A feature for deploying applications.
    - **Hosted Services**: Currently listed as "coming soon"; users can sign up for access to be notified when available.

[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Obtaining an OpenAI API Key

- **[Requirement]** An OpenAI API key is necessary to power the models used within the application
- **[Setup Process]**
    - Navigate to the OpenAI platform at `platform.openai.com`
    - Log in (e.g., using a Google account)
    - Locate the **API keys** section in the sidebar
    - Create a new secret API key
- **[Note]** Using the OpenAI API is not entirely free and requires an account with available credits

![OpenAI API keys management dashboard](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCNG6DN6AFVEDGHM8PWQ56.jpg)
[00:04:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:05:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Managing OpenAI Usage and Billing

- **[Usage Monitoring]** The dashboard allows for tracking cost activity and specific model usage (e.g., GPT-4o)
    - This helps in understanding which models are driving costs in your application
- **[Spending Controls]**
    - **Limits**: Users can set specific monthly spending limits to prevent unexpected costs
    - **Rate Limits**: The platform also enforces rate limits (e.g., TPM - Tokens Per Minute, RPD - Requests Per Day, RPM - Requests Per Minute) which vary by model
- **[Billing and Credits]**
    - **Credit Balance**: Users can monitor their current credit balance (e.g., 2.85 dollars)
    - **Topping Up**: If the balance is low, users can add more funds (e.g., 5 to 10 dollars) via the **Billing** section to ensure continuous API availability
    - **Payment Methods**: New payment methods can be uploaded under the **Payment methods** tab

![OpenAI usage cost dashboard showing monthly spend and model breakdown](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCPEXFZQPGSQPX84R7K8PV.jpg)
[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

![OpenAI rate limits for various models](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCPEXFV64969WK34YE4HE4.jpg)
[00:05:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

![OpenAI billing and credit balance management](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCPEXF0FC4SNH01JT7033P.jpg)
[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Project Environment Setup

- **[Core Libraries]** The project relies on several key components:
    - `langchain`: The primary library for building LLM applications
    - `ipykernel`: Required to attach the kernel to Jupyter Notebooks, enabling them to run within the project environment
- **[Configuration Management]**
    - A `.env` file will be created to store sensitive information, such as the OpenAI API key, to keep it out of the source code

```text

# requirements.txt
langchain
ipykernel
```

![Project file structure and requirements.txt](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCQADP5BHGQEX3VHSE0B3X.jpg)
[00:06:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Environment Variable Configuration

- **[Using .env Files]** A `.env` file is used to store sensitive credentials to keep them secure and out of the main source code
    - This allows for easy management of different API keys for different services

```text

# .env
OPENAI_API_KEY="your_openai_key_here"
LANGCHAIN_API_KEY="your_langchain_key_here"
```

![.env file with API key placeholders](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCRA390PQMMGM0KXN5XT4K.jpg)
[00:07:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### LangChain API Key and Monitoring

- **[Purpose of LangChain API Key]** The key is required to enable monitoring of the application's performance and activity
    - This allows developers to track requests, latency, and other metrics via the LangChain platform
- **[Locating the Key]**
    - Navigate to the LangChain platform
    - Go to **Settings** to find the **API keys** section
    - From here, you can view existing keys or create a new one to enable observability for your project

![LangChain API keys management interface](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCRA398DTNB6NRKJGQDARN.jpg)
[00:07:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Monitoring and Creating LangChain API Keys

- **[Purpose of Monitoring]** The LangChain API key is required to record and monitor all requests made to OpenAI within the LangChain portal
    - This facilitates debugging and performance tracking for the LLM applications being developed

![LangChain project dashboard showing run details and stats](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCS76694BDGTA1Z9N4TTMN.jpg)
[00:08:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

- **[Creating an API Key]**
    - Navigate to the **Settings** section in the LangChain platform
    - Select **API Keys**
    - Click **Create API Key**
    - Provide a description (e.g., "this will be my test key") to identify the key

![LangChain API Keys settings page](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCS766AE4MXHE3S3HQ531X.jpg)
[00:08:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

![Dialog for creating a new LangChain API key](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCS76695KWPDV6SN7MF3D7.jpg)
[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Configuring the LangChain Project

- **[Updating .env]** The LangChain API key is pasted into the `.env` file to allow the application to connect to the LangChain platform
- **[Defining a Project Name]** A specific project name is added to the environment variables to organize and track activities within the LangChain dashboard

```text

# .env
OPENAI_API_KEY="..."
LANGCHAIN_API_KEY="lsv2_pt_6fed0cc1663f47ebffb714a0301208d_09f7e90afe"
LANGCHAIN_PROJECT="GenAIAppwithOpenAI"
```

![Updating .env with API keys and project name](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCT1DEMA9HCRPDEV4FZ210.jpg)
[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:10:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Project Dependencies and Environment Loading

- **[Required API Keys]** The project relies on three specific environment variables:
    - `LANGCHAIN_API_KEY`
    - `LANGCHAIN_PROJECT`
    - `OPENAI_API_KEY`
- **[Adding&#32;`python-dotenv`]**
    - The library `python-dotenv` is added to `requirements.txt` to enable the loading of variables from the `.env` file into the runtime environment.
    - This is essential for accessing the stored API keys within Jupyter notebooks or `.py` files.

```text

# requirements.txt
langchain
python-dotenv
```

![requirements.txt file with dependencies](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCV1GSDKGBMTDK4JDZNBTR.jpg)
[00:10:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

- **[Note on Jupyter Kernels]** `ipykernel` is not added to `requirements.txt` because it is specific to the Jupyter notebook environment and does not need to be part of the general project dependencies.

[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

### Installing Project Dependencies

- **[Environment Setup]** The speaker activates the virtual environment and runs the installation command to ensure all required libraries are present in the local environment.

```bash
pip install -r requirements.txt
```

![Terminal showing successful installation of requirements](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCW652XAZN404FTSN9BMZ4.jpg)
[00:11:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

- **[Verification]** The terminal confirms that `langchain` and `python-dotenv` have been successfully installed.

### LangChain Quickstart Overview

- **[Core Components]** The upcoming workflow will utilize the most fundamental elements of the LangChain framework:
    - Prompt templates
    - Models
    - Output parsers
- **[Tooling]** The setup involves working with three main services:
    - **LangChain**: The core framework
    - **LangSmith**: For debugging and monitoring
    - **LangServe**: For deploying applications

![LangChain Quickstart roadmap and components](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCW653RDXA91VEZJ5T48W1.jpg)
[00:11:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50044415#overview)

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Folder Organization]** To keep the workspace clean, a single root folder will be created for the entire project, with subfolders potentially used for specific endpoints.
- **[Opening the Project in VS Code]** There are two primary ways to open the project folder in the code editor:
    - **Method 1: File Explorer**
        - Right-click on the desired folder in the Windows File Explorer.
        - Select "Open with Code" from the context menu.
    - **Method 2: Command Prompt/Terminal**
        - Navigate to the project directory path using the command prompt.
        - Use the `code` command to launch the editor directly at that location.

```bash

# Example of opening the current directory in VS Code via terminal
code .
```

![VS Code context menu options](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCX583S5924XCG70P3K3NM.jpg)
[00:00:44](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

[00:01:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Setting Up the Project Environment

- **[Opening VS Code]** The project directory is opened in VS Code using the terminal command:

```bash
code .
```

![VS Code opened in the LangChain project directory](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCY0PQFCXSTB2G62EX176E.jpg)
[00:01:18](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Virtual Environment]** A dedicated virtual environment must be created for the LangChain project.
    - **[Why?]** This ensures that all LangChain-related packages and dependencies are isolated and do not conflict with other projects or global Python installations.

[00:02:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Opening the Terminal in VS Code

- **[Manual Method]** You can open a new terminal through the top menu bar:
    - Click on **Terminal**
    - Select **New Terminal**
- **[Keyboard Shortcut]** To increase efficiency, use the following shortcut:
    - `Ctrl` + \`\` \` \`\` (backtick)
- **[Terminal Shell Options]** Depending on your operating system (Windows, Mac, etc.), you can choose from various terminal profiles:
    - PowerShell
    - Git Bash
    - Command Prompt
    - JavaScript Debug Terminal

![Available terminal shell options in VS Code](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RCYY9J25537R1RP8J275MX.jpg)
[00:02:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

[00:03:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Creating a Virtual Environment with Conda

- **[Command Execution]** A new virtual environment is created using the `conda create` command in the terminal:

```bash
conda create -p venv python=3.10 -y
```

![Creating a virtual environment via Conda terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RD082XS8J1D1R72Y686M8K.jpg)
[00:03:23](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Command Breakdown]**
    - `-p venv`: Specifies the prefix/path where the environment will be created (in this case, a folder named `venv`).
    - `python=3.10`: Forces the environment to use Python version 3.10.
    - `-y`: Automatically answers "yes" to all prompts during the installation process.
- **[Python Version Selection]**
    - **[Why 3.10?]** It is chosen because most stable libraries are currently compatible with it.
    - **[Note on 3.12]** While Python 3.12 is available, it is still undergoing significant developments and may not yet be as stable for all specific library requirements.

[00:04:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Managing Project Dependencies

- **[Creating requirements.txt]** A file is created to list the specific libraries needed for the project to ensure consistency across different environments.
    - The speaker adds `langchain` to the file as a primary dependency.

```text
langchain
```

- **[Activating the Virtual Environment]** Once the environment (e.g., `venv`) is created, it must be activated in the terminal to ensure that any subsequent installations or executions use the isolated environment rather than the global Python installation.
    - Using Conda, the activation command follows this structure:

```bash
conda activate E:\UDemy Final\Langchain\venv
```

![Terminal command to activate the Conda virtual environment](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RD0Y50YHZYRRCWKF53RDHM.jpg)
[00:05:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Installing Dependencies via requirements.txt

- **[Batch Installation]** Instead of installing packages one by one, all dependencies listed in the `requirements.txt` file can be installed simultaneously using the `-r` flag.

```bash
pip install -r requirements.txt
```

![Terminal output showing package installation from requirements.txt](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RD1R8YFSJHN798DDDFVYWH.jpg)
[00:05:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Automatic Resolution]** Running this command automatically fetches and installs all necessary sub-packages and core components, such as:
    - `langchain`
    - `langchain-core`
    - `langsmith`

### Setting up Jupyter Notebook Kernels

- **[Installing ipykernel]** To ensure that Jupyter Notebooks can interface correctly with a specific virtual environment, the `ipykernel` package must be installed.

```bash
pip install ipykernel
```

- **[Purpose]** `ipykernel` allows the user to select and use the dedicated virtual environment as the active kernel within a Jupyter Notebook file, ensuring the notebook has access to all project-specific libraries.

[00:06:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

### Virtual Environment Setup Summary

- **[Environment Creation]** The project uses Conda to create an isolated virtual environment with a specific Python version.
    - Command used:

```bash
conda create -p venv python=3.10 -y
```

- **[Project Structure & Dependencies]** The development environment is organized with a `requirements.txt` file to manage necessary libraries.
    - Current dependencies include:
        - `langchain`
        - `ipykernel` (to enable Jupyter Notebook integration)

![requirements.txt file content in VS Code](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RD2KGVEZW1TWMK90FVS031.jpg)
[00:06:16](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970541#overview)

- **[Next Steps]**
    - Creating a `.env` file to securely manage environment variables (like API keys).
    - Transitioning from basic setup to developing end-to-end projects using LangChain.

[00:00:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Important Components of LangChain

- To build Generative AI applications, several key components are used to manage the flow of data and model interactions.
- **[Core Example]** Retrieval Augmented Generation (RAG) is a primary architecture used in these applications.

#### Retrieval Augmented Generation (RAG) Workflow

![RAG workflow diagram showing Load, Split, Embed, and Store stages](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RD54KC63ZZ2R494YJ3J2Z0.jpg)
[00:00:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

- The RAG process follows a specific pipeline to transform raw data into a format suitable for model retrieval:
    - **Load**: Bringing in the initial data/documents.
    - **Split**: Breaking the loaded data into smaller, manageable chunks.
    - **Embed**: Converting those text chunks into numerical vector representations.
    - **Store**: Saving the embeddings into a specialized database for efficient retrieval during the generation phase.

[00:01:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### RAG in Practice: Using External Data Sources

- **[Concept]** RAG allows a Generative AI application to interact with external, unstructured data sources to provide contextually accurate responses.
- **[Example Scenario]** Using a massive collection of PDF files as the primary knowledge base.
    - The user submits a query to the Gen AI application.
    - The application searches through the entire data source (e.g., thousands of PDFs).
    - The relevant information is retrieved to generate the final response.

![RAG workflow with PDF data source and user query interaction](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RD656RV05FTG1H5Y0ARR79.jpg)
[00:01:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

```mermaid
flowchart TD
    A[Data Source: PDF Files] --> B[RAG Pipeline]
    B --> C[Gen AI Application]
    D[User Query] --> C
    C -->|Retrieves context from| B
    C -->|Generates response| D
```

[00:02:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Developing a Generative AI Application with RAG

- **[Goal]** To build an application that allows users to interact with large, unstructured datasets (like a massive collection of PDFs) through natural language conversation.
- **[Process]** The development involves understanding and utilizing specific LangChain components at each step of the pipeline.

#### The RAG Interaction Loop

![Interaction between user query, Gen AI, and data source](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RD6ZPZSCCE8JR2Z1B9QN0Y.jpg)
[00:02:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

- The application facilitates a continuous loop of information exchange:
    - The **User** submits a **Query**.
    - The **Gen AI** application processes the query.
    - The application retrieves relevant context from the **Data Source** (e.g., PDF files).

```mermaid
flowchart LR
    A[Data Source: PDF] --> B[Gen AI Application]
    B --> C[User Query]
    C --> B
    B -->|Retrieves Context| A
```

#### The RAG Development Pipeline

- Before the model can answer, the data must move through a structured pipeline:
    - **Load**: The first step is to ingest the dataset from its various sources.
    - **Split**: Breaking data into smaller chunks.
    - **Embed**: Converting text to vectors.
    - **Store**: Saving vectors in a database.
    - **Retrieve**: Fetching the relevant chunks when a query is made.

[00:03:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Data Ingestion and Splitting in RAG

- **[Data Sources]** RAG applications can ingest a wide variety of data formats:
    - PDF files
    - Excel files
    - JSON files
    - Images
    - Videos
    - URLs
- **Data Ingestion** is considered the most important initial component in the LangChain framework
- **Data Splitting** follows the ingestion phase
    - The purpose is to divide the loaded data into smaller, more manageable chunks for the pipeline to process

```mermaid
flowchart LR
    A[Data Ingestion: Load] --> B[Data Splitting: Split]
    B --> C[Embedding: Embed]
    C --> D[Storage: Store]
```

[00:04:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### The Necessity of Data Splitting

- **[The Problem]** LLMs have a limited **context size** (or context window)
    - This is a restriction on how much information the model can process at one time
    - Models like OpenAI, Google Gemini Pro, or open-source models (e.g., Llama 3) all have these constraints
- **[The Solution]** Data must be broken down into smaller pieces
    - Data is converted into text chunks or document chunks
    - This allows the model to selectively pick specific parts of the data to answer a query without exceeding its capacity

![LLM context size limitation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RD8QR5Q81VS3VKK6BNPY6T.jpg)
[00:04:46](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

```mermaid
flowchart LR
    A[Large Data Source] --> B[Data Splitting]
    B --> C[Small Text/Document Chunks]
    C --> D[LLM Context Window]
```

[00:05:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Data Splitting as Data Transformation

- **[The Process]** Splitting is essentially a data transformation technique
    - It takes large datasets (which could contain thousands of periods of data) and divides them into smaller text chunks
    - This transformation is the second critical component of the RAG pipeline

### Text Embedding

- **[The Step]** Embedding is the third major stage in the pipeline
- **[Definition]** Text embedding involves taking the entire text and converting it into a different format (vectors) to be processed by the system

[00:06:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Text Embedding and Similarity Search

- **[The Goal]** To enable the system to find relevant information, text must be converted into vectors
    - This transformation is known as **embedding**
- **[Why Vectors?]** Vectors allow for the use of mathematical algorithms to perform **similarity search**
    - **Cosine Similarity** is a key algorithm used to compare vectors
    - By comparing the vectors of a user's query against the vectors of the stored text chunks, the system can identify which chunks have a similar context or meaning
    - This similarity is what allows the system to retrieve the most relevant context for the LLM

![RAG pipeline showing text to vector transformation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDAP07RACWM1QF2CCKTFP3.jpg)
[00:06:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

- **[Embedding Providers]** Different models offer different embedding techniques:
    - **OpenAI**: Proprietary embeddings
    - **HuggingFace**: A wide variety of open-source embedding models
    - **Google**: Gemini Pro embeddings

[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Vector Store Database

- **[The Fourth Step]** After text is converted into vectors (embeddings), those vectors must be stored in a specialized system
- **[Why a Vector Store?]** Vectors cannot be kept in a standard local format; they require a dedicated database to facilitate efficient searching and retrieval
- **[Definition]** This specialized database is known as a **Vector Store DB**

![RAG pipeline showing the Vector Store stage](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDBJ8K7CET5W6MPSQ8S2TJ.jpg)
[00:07:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

- **[Examples of Vector Store DBs]**
    - **FAISS**
    - **Chroma DB**
    - **Astra DB**

```mermaid
flowchart LR
    A[Data Sources] --> B[Data Ingestion/Load]
    B --> C[Data Transformation/Split]
    C --> D[Embedding/Text to Vectors]
    D --> E[("Vector Store DB")]
    E -.-> F[Similarity Search]
    F --> G[Gen AI/LLM]
```

[00:08:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Querying the Vector Store

- **[The Interaction]** Once text is stored in the Vector Store DB, it can be queried directly
    - **[The Process]** A user query is compared against the stored vectors using **similarity search**
    - **[The Result]** The response from this search is not the final answer, but rather the **context information** required for the LLM to generate a response

![Flow of query and context information in RAG](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDCQGZMZH3JS1NK32T65EY.jpg)
[00:08:17](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Expanding the RAG Pipeline (Module 2)

- **[Transition]** The initial four-step process (Load, Split, Embed, Store) constitutes the first module
- **[Module 2 Components]** The next phase of the pipeline introduces user interaction and prompt management:
    - **User Questions**: Handling real-time queries from the user
    - **Prompt Design**: Creating separate, specialized prompts to guide the LLM in using the retrieved context to formulate an answer

```mermaid
flowchart TD
    subgraph Module_1 [Module 1: Data Ingestion]
        A[Data Sources] --> B[Load]
        B --> C[Split]
        C --> D[Embed]
        D --> E[("Vector Store DB")]
    end

    subgraph Module_2 [Module 2: User Interaction]
        F[User Question] --> G[Similarity Search]
        E -.-> G
        G --> H[Context Information]
        H --> I[Prompt + Context]
        I --> J[LLM]
        J --> K[Final Answer]
    end
```

[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Prompt Design and AI Persona

- **[The Role of a Prompt]** A prompt acts as a set of instructions or a message that defines how an AI assistant should behave
    - **[Persona Assignment]** You can use prompts to assign a specific role to the model, such as instructing it to "act as an AI researcher"
- **[Combining Question and Prompt]** In the RAG pipeline, the user's question is not sent alone; it is combined with a prompt template
    - **[The Workflow]** The user question is used to search the vector store for context, and then both the retrieved context and the original question are merged with the prompt to be sent to the LLM

![RAG pipeline overview with prompt and AI assistant components](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDDDAC2VBKSJYFPTB521T7.jpg)
[00:09:57](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

```mermaid
flowchart TD
    A[Question] --> B[Retrieve Context from Vector Store]
    B --> C[Combine Question + Context + Prompt]
    C --> D[LLM]
    D --> E[Final Answer]
```

[00:10:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Core Components for Vector Store Querying

To successfully retrieve context information from a vector store, two primary components must be understood:

- **Document Stuff Load Chain**: A component used to handle how retrieved documents are packaged/loaded.
- **Retrieval Chain**:
    - Acts as the interface responsible for querying the vector store database.
    - It essentially encompasses the document stuffing process as part of its workflow.

![RAG workflow components including Retrieval Chain and AI Assistant](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDF5KDKS804TT120HG9ZEE.jpg)
[00:10:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### The Complete RAG Cycle

- **[The Process]** The entire cycle involves transforming a user query into a final response through the following steps:
    - **Querying**: The user submits a question/query.
    - **Retrieval**: The system searches the Vector Store DB to find data similar to the query within the source documents (e.g., a PDF).
    - **Context Extraction**: The most relevant information (context) is picked up based on that similarity.
    - **Augmentation**: The retrieved context is combined with a specific prompt template.
    - **Generation**: The combined prompt and context are sent to the LLM to generate the final output response.

![The complete RAG cycle workflow](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDF7PQAK08NYY5AGXDJHTG.jpg)
[00:11:41](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

```mermaid
flowchart LR
    A[Question] --> B[Retrieve Context from Vector Store DB]
    B --> C[Context Info]
    C --> D[Prompt Template + Context Info]
    D --> E[LLM]
    E --> F[Output Response]
```

- **[Upcoming Topics]**
    - Exploring different types of data sources
    - The mechanics of dividing data into chunks (Data Chunking)

[00:12:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

### Upcoming LangChain Components

- **Embedding Techniques**
    - Responsible for the process of converting text data into vectors
    - Various techniques will be explored, including those for both open-source models and proprietary ones
- **Vector Databases**
    - Used to store the generated embeddings for efficient retrieval
    - Examples include FAISS, ChromaDB, and AstraDB
- **Retrieval Chain**
    - A critical component used to query the vector database to find relevant context

![Important components of LangChain and RAG workflow](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDGCTST68G1RNQMK8DD3EE.jpg)
[00:12:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970475#overview)

[00:00:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Data Ingestion

- Also referred to as **Document Loaders** in LangChain.
- The process of loading a dataset from a specific source (e.g., various file types) and converting it into a usable document format for the application.
- This serves as the first step in the RAG pipeline, enabling the transition from raw data to a structured format ready for transformation.

[00:01:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Jupyter Notebook Setup

- **[Kernel Selection]** When working with `.ipynb` files, it is essential to select the correct virtual environment as the kernel
    - This is achieved by installing `ipykernel` within the specific environment
    - This ensures the notebook has access to all project-specific packages (e.g., LangChain)

![High-level overview of RAG components and flow](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDJ95MGHXG4M6Y8XKX8YJY.jpg)
[00:01:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Utilizing Documentation

- Developing with LangChain requires a habit of frequently reading the official documentation
    - The documentation contains all necessary details and features
    - **[Challenge]** The information can sometimes feel scattered, requiring careful navigation to find specific modules or features

[00:02:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Document Loaders

- Document loaders are the specific tools used for **Data Ingestion**.
- They provide various methods to load data from different types of sources into the application.
- **[Supported Data Sources]** Examples of sources that can be loaded include:
    - Tables
    - CSV files
    - Web-based data
    - Hugging Face datasets
    - Images

![LangChain Document Loaders features table](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDK6YW1F4MNN05JVTJAX0H.jpg)
[00:02:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:03:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Data Ingestion Techniques

- **[Approach]** While the official LangChain documentation offers an exhaustive list of available loaders, practical development often focuses on a few common types.
- The first technique demonstrated is the **Text Loader**, which is specifically used to load data from `.txt` files.

### Using TextLoader

- To use a text loader, you first need a source file (e.g., a `.txt` file) within your project directory.
- Example setup:
    - Directory: `data_ingestion/`
    - File: `speech.txt`

![Project directory structure showing speech.txt](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDM46FSS90E3DQQ3XH6JSN.jpg)
[00:04:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:04:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- The `TextLoader` is used to load content from `.txt` files into the application.
- **[Implementation]** To use it, import from the `langchain_community` module.

![TextLoader implementation in a Jupyter Notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDN2VE5K0BAMG8M6DYH5B5.jpg)
[00:04:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

```python
from langchain_community.document_loaders import TextLoader

loader = TextLoader("speech.txt")

# This allows loading the speech.txt file created in the project directory
```

- **[Note]** The project directory contains various file types for testing, including `.txt`, `.pdf`, and `.xml` files.

### Installing Community Packages

- Because `TextLoader` is part of the community integrations, the `langchain-community` package must be installed.
- **[Workflow]**
    1. Ensure the terminal is active within the correct virtual environment (`venv`).
    2. Add `langchain-community` to the `requirements.txt` file.
    3. Run the installation command via the terminal.

```text
langchain
python-dotenv
ipykernel
langchain-community
```

![Installing requirements in the terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDN2VEN225RAWQE75Y0JSA.jpg)
[00:05:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- Use the command `pip install -r requirements.txt` in the terminal to install all dependencies at once.

[00:05:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Initializing TextLoader

- **[Importing]** To access document loaders, you must import them from the `langchain_community.document_loaders` module.
- **[Initialization]** Once imported, the loader must be initialized by passing the path to the target file.

```python

# Text Loader
from langchain_community.document_loaders import TextLoader

TextLoader("speech.txt")
```

![Initializing TextLoader with a file path](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDNYB79TA5VS3Y773CA9H1.jpg)
[00:06:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[File Path]** The path provided to the loader must point to an existing file in the project directory, such as `speech.txt`.
- **[Note]** While the official LangChain website lists many different types of loaders, they are all accessible through the `langchain_community.document_loaders` package.

[00:06:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Loading Document Content

- **[Initialization]** Simply initializing the `TextLoader` creates a loader object at a specific memory location, but it does not yet read the file content.
- **[Execution]** To actually convert the file's text into a usable document, you must call the `.load()` method.

```python

# Text Loader
from langchain_community.document_loaders import TextLoader

loader = TextLoader("speech.txt")

# This converts the file content into a Document object
text_documents = loader.load()

# Display the loaded content
text_documents
```

![Initializing TextLoader in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDPWEZQ56RYT2J31EFDXW6.jpg)
[00:06:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Document Structure]** After calling `.load()`, the resulting object is a list of `Document` objects. Each document contains two key attributes:
    - `page_content`: The actual text extracted from the file.
    - `metadata`: A dictionary containing information about the source (e.g., `{'source': 'speech.txt'}`).

![Structure of a loaded LangChain Document](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDPWEZJGC261KRWYV9Y500.jpg)
[00:07:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:07:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Reading PDF Files

- **[Importing]** To handle PDF documents, you must import the `PyPDFLoader` from the `langchain_community.document_loaders` module.
- **[Initialization]** The loader is initialized by passing the filename of the target PDF.

```python

# Reading a PDF File
from langchain_community.document_loaders import PyPDFLoader

PyPDFLoader('attention.pdf')
```

![Implementing PyPDFLoader in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDQVM8EKWVZ23XY70PV3NH.jpg)
[00:07:58](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Example]** In this demonstration, the file `attention.pdf` (a research paper titled "Attention is all you need") is used as the data source.

[00:08:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Resolving PyPDFLoader Dependencies

- **[The Error]** When attempting to load a PDF using `PyPDFLoader`, a `ModuleNotFoundError` may occur if the underlying `pypdf` library is not installed in the environment.

```python

# Reading a PDF File
from langchain_community.document_loaders import PyPDFLoader

PyPDFLoader('attention.pdf')
```

![ImportError: pypdf package not found](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDRT8H7591EBAV3QGXY23R.jpg)
[00:08:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[The Fix]** To resolve this, add `pypdf` to the project's `requirements.txt` file and run the installation command in the terminal.

```bash
pip install -r requirements.txt
```

- **[Verification]** Once installed, the loader can successfully process the file and return a list of `Document` objects containing the extracted text.

```python

# Loading the documents after dependency installation
loader = PyPDFLoader('attention.pdf')
docs = loader.load()
docs
```

![Successfully loaded Document objects from PDF](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDRT8H1FCC02FQGD6NAQ5F.jpg)
[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Document Content]** The loaded documents contain the text from the PDF, such as:
    - `page_content`: The extracted text from the research paper.
    - `metadata`: Information regarding the source.

[00:09:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Return Type]** The `load()` method returns a `list` of `Document` objects.
    - Each element in the list represents an individual page from the PDF.
- **[Document Structure]** Each `Document` object consists of two primary attributes:
    - `page_content`: The actual string of text extracted from that specific page.
    - `metadata`: A dictionary containing contextual information, such as the `source` file and the `page` number.

```python

# Checking the structure of the loaded documents
type(docs) # Returns <class 'list'>
type(docs[0]) # Returns langchain_core.documents.base.Document
```

![Inspecting the Document object type in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDSQC0T96S3YZM41VDE0B4.jpg)
[00:09:30](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Granularity]** Because the PDF is processed page-by-page, the list contains one `Document` per page (e.g., page 1, page 2, etc.), allowing for precise tracking of where content originated within the source file.

[00:10:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Web-Based Loader

- **[Purpose]** Used to load and read content directly from a given website URL.
- **[Implementation]** The loader is imported from the `langchain_community.document_loaders` module.

```python
from langchain_community.document_loaders import WebBaseLoader
```

![Importing WebBaseLoader in VS Code](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDTHN3ZT78ZNCRJGJXD1NZ.jpg)
[00:10:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Workflow]**
    - Provide a website URL to the loader.
    - The loader extracts the text content from that specific webpage for use in downstream tasks like text splitting or embedding.

[00:11:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Using WebBaseLoader

- **[Purpose]** To load and extract content from a website URL into LangChain `Document` objects.
- **[Implementation]** The loader is initialized by passing a list of URLs to the `web_paths` parameter.

```python
from langchain_community.document_loaders import WebBaseLoader

# Initializing the loader with a specific website URL
loader = WebBaseLoader(web_paths=["https://lilianweng.github.io/posts/2023-06-23-agent/"])
```

![Initializing WebBaseLoader with a URL](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDVK3V0F3YG14WJDTZZ39M.jpg)
[00:12:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Potential Issue: USER\_AGENT Warning]** When executing the loader, a warning may appear stating that the `USER_AGENT` environment variable is not set.
    - This variable is used to identify your requests to the website.
    - To avoid this, consider setting the `USER_AGENT` environment variable in your environment configuration.

[00:12:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Loading Multiple URLs with `WebBaseLoader`

- **[Multi-URL Support]** The `web_paths` parameter accepts a sequence of strings, allowing you to pass multiple URLs at once.
    - By providing a list of URLs, the loader can process multiple web pages in one go.

```python
from langchain_community.document_loaders import WebBaseLoader

# Initializing the loader with multiple URLs in a list
loader = WebBaseLoader(web_paths=["https://lilianweng.github.io/posts/2023-06-23-agent/"])
```

- **[Extraction Process]** Once initialized, calling the `.load()` method triggers the content extraction.
    - This returns the full page content for each URL provided in the list.

```python

# Executing the load method to extract content
loader.load()
```

![Executing the load method to extract page content](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDWD52MYC3Z1CF37ZJH784.jpg)
[00:13:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Resulting Content]** The output contains the text content from the webpage, which can then be used for downstream tasks like text splitting or embedding.

[00:13:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Web Scraping Dependency: BeautifulSoup

- **[Requirement]** When using loaders designed for web scraping (like `WebBaseLoader`), the `beautifulsoup4` library is a necessary dependency.
- **[Installation]** To ensure the environment can handle scraping tasks, add `bs4` to the `requirements.txt` file and install it.

```text

# Adding dependency to requirements.txt
langchain
python-dotenv
ipykernel
langchain_community
bs4
```

![Adding bs4 to requirements.txt](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDXDANATEX54CBGKMCN899.jpg)
[00:13:48](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Verification]** After updating the requirements file, run the installation command in the terminal to sync the environment.

```bash
pip install -r requirements.txt
```

[00:14:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Targeted Content Extraction with `bs_kwargs`

- **[Problem: Excessive Data]** By default, `WebBaseLoader` extracts all text content from a webpage, including elements like posts, archives, search bars, tags, and footers.
- **[Solution: CSS Selectors]** You can use the `bs_kwargs` parameter to specify exactly which HTML classes you want to extract.
    - This is done by passing a dictionary to `web_paths` that contains the desired CSS selectors.

![WebBaseLoader initialization with bs_kwargs dictionary](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDY9SA8Y58DDGBKR0YDV5Y.jpg)
[00:15:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Example Scenario]** If you only want specific parts of a blog post, you can target classes such as:
    - `post-title` for the heading
    - `post-content` for the main body text
    - `post-header` for the top section

```python

# Example structure for passing specific classes via bs_kwargs
loader = WebBaseLoader(
    web_paths=["https://lilianweng.github.io/posts/2023-06-23-agent/"],
    bs_kwargs={"parse_only": "..."} # The speaker begins to demonstrate the dictionary format
)
```

![Code snippet showing bs_kwargs dictionary implementation](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDY9SBRE183X6B5QY9Q7QG.jpg)
[00:15:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:15:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Implementing Targeted Extraction with `SoupStrainer`

- **[Implementation]** To extract only specific parts of a webpage, use the `bs_kwargs` parameter in `WebBaseLoader` combined with `bs4.SoupStrainer`.
- **[Using&#32;`SoupStrainer`]** By importing `bs4` and using `bs4.SoupStrainer`, you can define a filter for specific HTML classes to be parsed.

![Implementing WebBaseLoader with SoupStrainer](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDZJTE4RTEHFN170H4HHNB.jpg)
[00:15:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

```python
from langchain_community.document_loaders import WebBaseLoader
import bs4

# Define the classes we want to extract
loader = WebBaseLoader(
    web_paths="https://lilianweng.github.io/posts/2023-06-23-agent/",
    bs_kwargs=dict(
        parse_only=bs4.SoupStrainer(
            class_=['post-title', 'post-content', 'post-header']
        )
    )
)
```

![WebBaseLoader using SoupStrainer for specific classes](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RDZJTEVKVV01DRD5BNDS36.jpg)
[00:16:07](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

- **[Targeted Classes]** In the example, the loader is configured to retrieve only elements with the following classes:
    - `post-title`
    - `post-content`
    - `post-header`
- **[Benefit]** This approach ensures that only the desired information is retrieved from the URL, filtering out irrelevant webpage elements automatically.

[00:16:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Data Cleaning during Web Loading

- **[Cleaning with BeautifulSoup]** By using the `parse_only` parameter with `SoupStrainer`, you can extract only the specific HTML elements required, effectively cleaning the data as it is loaded.
    - This process helps remove unwanted noise like excessive newlines (`\n`) or irrelevant metadata.

![WebBaseLoader output showing cleaned content](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE0GYB09T6VKQPVMSWX6NM.jpg)
[00:16:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

```python
loader = WebBaseLoader(
    web_paths=["https://lilianweng.github.io/posts/2023-06-23-agent/"],
    bs_kwargs=dict(parse_only=bs4.SoupStrainer(
        class_=("post-title", "post-content", "post-header")
    ))
)
```

### Introduction to Research-Based Ingestion

- **[RAG Context]** Data ingestion techniques often rely on foundational research, such as the "Attention is all you need" paper, which introduced the Transformer architecture.
- **[Next Steps]** Exploring different data ingestion methods is essential for building effective RAG systems.

[00:17:09](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Using arXiv as a Data Source

- **[Requirement]** To interact with and load data directly from the arXiv repository, the `arxiv` Python package must be installed.
- **[Installation Process]**
    - Update the `requirements.txt` file to include `arxiv`.
    - Run the installation command in the terminal:

```bash
pip install -r requirements.txt
```

![arXiv paper page showing metadata and abstract](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE16AARBKVBPCT812JK4T9.jpg)
[00:17:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:18:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Using ArxivLoader for Precise Paper Retrieval

- **[Initialization]** To load a specific research paper, use the `ArxivLoader` and provide the unique arXiv ID as the search query.
- **[Example Workflow]**
    - Search for the paper (e.g., "Attention is all you need") to find its ID (e.g., `1605.08386`).
    - Pass this ID into the `query` parameter of the `ArxivLoader`.
    - Use `load_max_docs` to limit the number of documents retrieved.

```python
from langchain_community.document_loaders import ArxivLoader

docs = ArxivLoader(query="1605.08386", load_max_docs=2).load()
```

- **[Parameters]**
    - `query`: The specific arXiv ID or search term.
    - `load_max_docs`: Limits the number of documents returned to prevent overwhelming the context window.

[00:19:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Resolving Dependency Errors

- **[Problem]** An `ImportError` occurs when a required package is missing from the environment.
    - Example error: `ImportError: PyMuPDF package not found, please install it with 'pip install pymupdf'`
- **[Solution]** Install the missing dependency using `pip` in the terminal.

```bash
pip install pymupdf
```

![ImportError for PyMuPDF package](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE2XMM0WFJBJR6HZQVQ0SW.jpg)
[00:19:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Successful Document Loading with ArxivLoader

- After resolving dependencies, the `ArxivLoader` can successfully retrieve and load content from research papers.
- The loaded document contains the full text of the paper, which can then be used for downstream tasks like RAG.

```python
from langchain_community.document_loaders import ArxivLoader

docs = ArxivLoader(query="1706.03762", load_max_docs=2).load()
```

![Successfully loaded Arxiv document content](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE2XMMEN4TZS6858W34QS0.jpg)
[00:20:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

[00:20:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Using Wikipedia as a Data Source

- **[Overview]** LangChain offers specialized document loaders for various sources like Excel, CSV, and Wikipedia.
- **[Installation]** To use the Wikipedia loader, the `wikipedia` package must be installed via terminal.

```bash
pip install wikipedia
```

- **[Implementation]** Use the `WikipediaLoader` from `langchain_community.document_loaders` to search for and load content based on a query.

```python
from langchain_community.document_loaders import WikipediaLoader

docs = WikipediaLoader(query="Generative AI", load_max_docs=2).load()
```

- **[Parameters]**
    - `query`: The topic or search term used to find information (e.g., "Generative AI").
    - `load_max_docs`: Limits the number of Wikipedia articles retrieved.

[00:21:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Inspecting WikipediaLoader Output

- **[Output Structure]** When using the `WikipediaLoader`, the resulting `docs` object contains `Document` objects with two primary components:
    - `page_content`: The actual text retrieved from the Wikipedia article.
    - `metadata`: Additional information, such as the `page_url` where the information was sourced.

![WikipediaLoader output showing page content and metadata](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE50XZYKMGGPQD2FES388J.jpg)
[00:21:28](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

```python
from langchain_community.document_loaders import WikipediaLoader

docs = WikipediaLoader(query="Generative AI", load_max_docs=2).load()
print(docs)
```

### Using APIs for Data Loading

- **[Concept]** While many loaders access public, free data (like Wikipedia), some specialized loaders require an API to access specific services.
- **[Example]** A `WeatherDataLoader` would be used to fetch real-time weather information.
    - **[Requirement]** Such loaders typically require an API key to authenticate and access the weather service data.

---

[00:22:11](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970491#overview)

### Summary of Document Loaders

- **[Overview]** LangChain includes a vast array of document loaders designed to ingest data from many different sources.
- **[Recommendation]** Users should explore the official documentation to find the most suitable loader for their specific data source.

### Next Steps: Document Processing

- Once documents are successfully loaded using the various loaders, the next phase involves processing and explaining the content of those documents.

[00:00:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Data Transformation in LangChain

- **[Concept]** After data ingestion (loading documents), the next step is data transformation.
- **[The Goal]** To convert large documents into smaller, manageable chunks of text.
- **[Why chunking is necessary]**
    - Every Large Language Model (LLM) has a specific limitation regarding its context size.
    - Dividing documents into smaller chunks ensures the content can be processed within the model's constraints.

![RAG workflow showing data ingestion, transformation, and vector storage](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE6DNQF70APHHGVFH66AQ7.jpg)
[00:00:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

[00:01:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Text Splitting from Documents

- **[Loading a PDF]** To begin the transformation process, a PDF file must first be loaded into the application.
    - **[Example]** Using `PyPDFLoader` to ingest a file named `attention.pdf`.

![Loading a PDF file with PyPDFLoader](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE78EQH7PTDWP7N02B2V6N.jpg)
[00:01:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader('attention.pdf')
docs = loader.load()
docs
```

- **[The Transformation Goal]** Once the document is loaded, the next step is to convert the raw PDF content into text and then split that text into smaller chunks.

### How to Recursively Split Text by Characters

- **[Method]** One technique for data transformation is to take all the loaded documents and recursively split the text based on characters.

![Introduction to recursive character splitting technique](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE78ERSRZP6V917ARQD7XT.jpg)
[00:01:45](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

[00:02:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Installing Text Splitters

- **[Requirement]** To use different text splitting techniques, the `langchain-text-splitters` library is required.
- **[Installation Method]** The library can be installed by adding it to the `requirements.txt` file and running the installation command in the terminal.

```text
langchain
python-dotenv
ipykernel
langchain_community
pypdf
bs4
arxiv
pymupdf
wikipedia
```

- **[Terminal Workflow]**
    - The terminal can be opened via the VS Code menu (Terminal > New Terminal).
    - A faster way to toggle the terminal is using the keyboard shortcut `Ctrl + ^` (Control + Backspace/Tilde).

### Importing Text Splitters

- Once the installation is complete, the library can be imported into the notebook to begin the text splitting process.

```python
from langchain_text_splitters import ...
```

[00:03:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Recursive Character Text Splitting

- **[Implementation]** To split text into manageable pieces, use the `RecursiveCharacterTextSplitter` class.

![Importing RecursiveCharacterTextSplitter in a notebook](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE9G58CQWASFNRE2686DW7.jpg)
[00:03:21](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter
```

- **[Configuring the Splitter]** When initializing the splitter, two primary parameters control how the text is divided:
    - `chunk_size`: Defines the maximum number of characters (or tokens, depending on the splitter) in each chunk.
    - `chunk_overlap`: Defines the number of characters that overlap between two adjacent chunks. This helps preserve semantic context that might otherwise be lost at a hard split point.

![Configuring chunk_size and chunk_overlap](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RE9G581ACMR9V5T8ZTMJYM.jpg)
[00:03:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50
)
```

- **[Parameter Details]**
    - `separators`: A list of strings used to split the text (defaults to a set of common characters like newline, space, etc.).
    - `is_separator_regex`: A boolean indicating if the separators should be treated as regular expressions.
    - `**kwargs`: Additional arguments allowed by the underlying splitter.

[00:04:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Configuring Recursive Character Text Splitting

- **[Parameter Tuning]** To control how the text is divided, two key parameters are used within the `RecursiveCharacterTextSplitter`:
    - `chunk_size`: The maximum number of characters allowed in each individual chunk (e.g., 500 characters).
    - `chunk_overlap`: The number of characters that overlap between consecutive chunks (e.g., 50 characters). This helps preserve context that might otherwise be lost at the split point.

![Configuring chunk size and overlap in RecursiveCharacterTextSplitter](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8READK37SVE37XH3XBXA0VT.jpg)
[00:04:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
```

- **[Creating Document Objects]** After defining the splitter, the `create_documents` method is used to perform the actual transformation.
    - This method takes the raw text data (e.g., from the `docs` variable) and returns a list of structured `Document` objects.

![Using create_documents method with the text splitter](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8READK38PH3KAFJ4PG3N4ZB.jpg)
[00:04:40](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```python
text_splitter.create_documents(docs)
```

- **[Resulting Output]** The output of this process is a list of documents, which can then be used in subsequent stages of the RAG pipeline, such as vector storage.

[00:05:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Troubleshooting `create_documents` Error

- **[The Error]** When attempting to use `create_documents` on a list of documents, a `TypeError` is raised.

![TypeError: expected string or bytes-like object](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8REAYYKMSTVDPNJZVB9BY4X.jpg)
[00:05:14](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

```text
TypeError: expected string or bytes-like object
```

- **[Root Cause]** The function `create_documents` expects the input to be a string or a bytes-like object, but it is being passed a list of Document objects.
    - Checking the type of the first element in the list reveals it is a `langchain_core.documents.base.Document` object.

```python

# Checking the type of the documents list
type(docs[0])

# Output: langchain_core.documents.base.Document
```

- **[Key Distinction]**
    - `create_documents`: Use this when you have raw text (strings) that you want to turn into a list of Document objects.
    - `split_documents`: Use this when you already have a list of Document objects (e.g., from a `TextLoader`) and you want to split them into smaller chunks.

[00:06:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Splitting Existing Documents

- **[Using&#32;`split_documents`]** Instead of passing raw text to `create_documents`, you can pass a list of existing `Document` objects directly to `split_documents`.

```python
final_documents = text_splitter.split_documents(docs)
```

- **[Verifying the Output]** The resulting `final_documents` is a list of new `Document` objects, each containing a portion of the original content.

```python
print(final_documents[0])
print(final_documents[1])
```

- **[The Role of&#32;`chunk_overlap`]** The overlap parameter ensures that information at the boundary of a split is repeated in the subsequent chunk.
    - For example, if the text contains "University of Toronto", this phrase might appear at the end of `final_documents[0]` and again at the beginning of `final_documents[1]`.
    - This prevents the loss of context that occurs when a sentence or meaningful phrase is cut in half without any surrounding information.

![Inspecting split document content and overlap](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8REBV8EQE0Q5GHBM2MXXSZD.jpg)
[00:07:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

[00:07:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Mechanism]** The `RecursiveCharacterTextSplitter` works by recursively splitting text based on a hierarchy of characters.
- **[Context Preservation via Overlap]** The `chunk_overlap` parameter is used to repeat a specific number of characters from the end of one chunk at the beginning of the next.
    - For example, with a `chunk_overlap` of 50, the last 50 characters of one chunk will appear again at the start of the subsequent chunk.
    - This ensures that information at the split boundary is not lost and that the context remains intact for the LLM.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
final_documents = text_splitter.split_documents(docs)
```

- **[Workflow Example]** The speaker demonstrates preparing a new dataset by copying a file named `speech.txt` into a new data directory to facilitate the next steps of the ingestion process.

[00:08:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Extracting Content]** Calling the `.load()` method on a loader instance extracts the raw content from the source file and returns it as a list of `Document` objects.

```python
loader = TextLoader('speech.txt')
docs = loader.load()
```

![TextLoader initialization and loading content](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8REDQDZ3QME7BZ89HT3FKGT.jpg)
[00:08:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[The&#32;`Document`&#32;Object]** When a loader is executed, the default return type is a `Document` object. This object encapsulates the text content and associated metadata.
- **[Comparison: LangChain vs. Native Python]** While LangChain uses loaders to create `Document` objects, standard Python can read file content using the `with open()` pattern.

```python

# Standard Python file reading
with open('speech.txt') as f:
    speech = f.read()
```

| Feature | LangChain `TextLoader.load()` | Native Python `open().read()` |
| --- | --- | --- |
| **Return Type** | List of `Document` objects | A single string |
| **Metadata** | Included automatically | Not included |

[00:09:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Splitting Raw Text with `RecursiveCharacterTextSplitter`-

- **[Extracting Raw Text]** Instead of using a LangChain loader that returns `Document` objects, the speaker reads the file content directly into a string variable using native Python.

```python
with open('speech.txt') as f:
    speech = f.read()
```

- **[Configuring the Splitter for Small Elements]** Because the text contains many various elements, the speaker chooses a smaller `chunk_size` to ensure more granular processing.

```python
text_splitter = RecursiveCharacterTextSplitter(chunk_size=100, chunk_overlap=20)
final_documents = text_splitter.split_text(speech)
```

- **[Method Choice:&#32;`split_text`&#32;vs&#32;`split_documents`]**
    - `split_text` is used when the input is a raw string.
    - `split_documents` would be used if the input were a list of LangChain `Document` objects.

[00:10:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Converting Text to LangChain Documents

- **[The Importance of Document Objects]** Before converting text into vectors for a vector database, it is best practice to first transform raw text into LangChain `Document` objects.
    - This ensures the data has the necessary features and metadata support required by LangChain workflows.
- **[Using&#32;`create_documents`]** The `create_documents` method is used to take a list of strings (the split text) and wrap them into `Document` objects.

```python

# Assuming text_splitter is a RecursiveCharacterTextSplitter

# and speech is the raw string from the file
text_documents = text_splitter.create_documents([speech])

print(text_documents)
```

![Converting text to LangChain Document objects](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8REFM4Y9KM5TCY47MDDVZJK.jpg)
[00:11:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Resulting Type]** Executing `create_documents` returns a list of `Document` objects rather than simple strings.

```python

# Output example
[Document(page_content='...')]
```

![Output of create_documents showing Document objects](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8REFM4Z9SCNC6HFC5BV88XR.jpg)
[00:11:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

[00:11:05](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Adjusting Chunk Size for Granularity

- **[The Impact of Small Chunk Sizes]** Setting an extremely low `chunk_size` (e.g., 10) results in highly fragmented text where even single sentences are broken apart, losing all semantic meaning.

```python

# Experimenting with a very small chunk size
text_splitter = RecursiveCharacterTextSplitter(chunk_size=10, chunk_overlap=20)
text_documents = text_splitter.create_documents([speech])

print(text_documents[0].page_content)

# Output might be: "The world"
```

- **[Finding the Right Balance]** Increasing the `chunk_size` allows more continuous text to be captured in a single `Document` object, which is necessary for the LLM to understand the context.

![Comparing small vs larger chunk size outputs in VS Code](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8REGVVWBGZFAMFAA7VGRFS4.jpg)
[00:11:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Observation of Chunk Content]**
    - With a `chunk_size` of 10, the first document might only contain a few words.
    - With a larger `chunk_size` (e.g., 100 or more), the document captures full phrases or sentences, such as: "The world must be made safe for democracy. Its peace must be planted upon the tested foundations of..."

By iterating on the `chunk_size`, one can find the optimal granularity that balances the number of chunks with the amount of context preserved in each.

[00:12:06](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

### Verifying Output Type with `RecursiveCharacterTextSplitter`-

- **[Identifying String Output]** When using `split_text` instead of `create_documents`, the resulting elements are standard Python strings, not `Document` objects.
    - This is verified by checking `type(text[0])`.

```python
type(text[0])

# Output: <class 'str'>
```

![Verifying that split_text returns strings instead of Document objects](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8REHJ1MBD6WJHCB8S54HGS0.jpg)
[00:12:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/48970501#overview)

- **[Distinction Summary]**
        - `split_text` $\rightarrow$ Returns `str` (no metadata support).
        - `create_documents` $\rightarrow$ Returns `Document` objects (includes metadata).

### Upcoming Splitting Techniques

- Beyond the recursive character method, other ways to split data include:
        - Splitting by specific characters
        - Splitting by Markdown headers
        - Other specialized structural splitting methods

---

[← Previous](./Python-Prerequisites-Continued-Part-04.md) · [Index](./Python-Prerequisites-Continued.md) · Next →
