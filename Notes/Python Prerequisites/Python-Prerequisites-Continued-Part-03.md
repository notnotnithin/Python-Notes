# Python Prerequisites Continued: Part 3 of 5

[← Previous](./Python-Prerequisites-Continued-Part-02.md) · [Index](./Python-Prerequisites-Continued.md) · [Next →](./Python-Prerequisites-Continued-Part-04.md)

### Python Pickle Files

- **[Definition]** A pickle file is used for the process of converting a Python object into a byte stream.
    - **[Purpose]** This allows for:
            - Storing objects in a file or database
            - Maintaining state across different sessions
            - Transporting data over a network

![Google search result defining pickle in Python](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RANEX51GWB7Z7K8GN75K8P.jpg)
[00:13:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Serialization Process]** Converting a DataFrame into a pickle format allows for quick saving and loading of complex data structures.

```python

# Converting a DataFrame to a pickle file
df_excel.to_pickle('df_excel.pkl')
```

![Code demonstrating DataFrame conversion to pickle](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RANEX5FHHSXXYC9BPX0374.jpg)
[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Characteristics]** Because the data is serialized into a byte stream, the resulting file is not human-readable (it cannot be opened and viewed like a standard text or Excel file).

[00:14:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

### Reading Pickle Files

- **[Usage]** A previously saved pickle file can be loaded back into a DataFrame using `pd.read_pickle()`.

```python

# Reading a pickle file
pd.read_pickle('df_excel.pkl')
```

![Parameters and usage of pd.read_pickle](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAPKWCY597MP81RYEFC4SY.jpg)
[00:14:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065771#overview)

- **[Machine Learning Application]** Pickle files are particularly useful in machine learning projects for saving trained models to disk so they can be reused later without retraining.

### Exploring Other Pandas Reading Methods

- Pandas provides a wide array of specialized functions to read data from various sources. Examples include:
    - `pd.read_csv()`
    - `pd.read_sql()`
    - `pd.read_sql_query()`
    - `pd.read_xml()`
    - `pd.read_html()`
    - `pd.read_json()`

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

## Python Logging

![Introduction to Python Logging](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAQ72ZSZFDY7H7622WV7JR.jpg)
[00:00:10](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **[Definition]** Logging is a crucial aspect of any application, providing a way to track events, errors, and operational information.
- **[Purpose]** It is necessary for end-to-end projects to log everything happening during execution, such as:
    - Warnings
    - Errors
- **[Benefit]** Logging allows developers to understand and debug applications by reviewing the recorded errors when they occur.

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Configuring Python Logging

- Python provides a built-in `logging` module that offers a flexible framework for emitting log messages.
- **[Configuration]** To set up the initial logging behavior, use the `basicConfig` function.
- **[Logging Levels]** Different levels of severity can be assigned to logs to control the granularity of information captured:
    - `DEBUG`: Used for detailed information, typically of interest only when diagnosing problems (useful during development).
    - `ERROR`: Used to indicate that a more serious problem has occurred.

```python
import logging

# Configure the basic logging settings
logging.basicConfig(level=logging.DEBUG)
```

![Code for configuring logging level to DEBUG](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RARB3H9KQDGJVM02XTWTZ9.jpg)
[00:01:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

[00:02:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Emitting Log Messages

- Once the basic configuration is set, you can emit messages at different severity levels using specific functions within the `logging` module.
- **[Common Logging Methods]**
    - `logging.debug()`: Used for detailed diagnostic information.
    - `logging.info()`: Used for general confirmation that things are working as expected.
    - `logging.warning()`: Used to indicate that something unexpected happened, or a problem might occur in the near future (e.g., 'disk space low').
    - `logging.error()`: Used to indicate that a more serious problem has occurred, and the software may not be able to perform some functions.

![Code demonstrating different logging levels](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAS93E41QHZFQPKH2KYTTF.jpg)
[00:02:26](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```python
import logging

# Configure the basic logging settings
logging.basicConfig(level=logging.DEBUG)

# Log messages
logging.debug("This is a debug message")
logging.info("This is an info message")
logging.warning("This is a warning message")
logging.error("This is an error message")
```

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Additional Logging Levels

- **[New Level]** `CRITICAL` is a higher severity level than `ERROR`, used for extremely serious issues that may cause the program to stop functioning.

```python
import logging

# Configure the basic logging settings
logging.basicConfig(level=logging.DEBUG)

# Log messages with different severity levels
logging.debug("This is a debug message")
logging.info("This is an info message")
logging.warning("This is a warning message")
logging.error("This is an error message")
logging.critical("This is a critical message")
```

![Code demonstrating all logging severity levels](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAT5TWXWHDFXB0852X363K.jpg)
[00:03:32](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **[Default Log Structure]** When logs are emitted, the default output includes several key pieces of metadata:
    - Date and Time
    - Logger name (e.g., `root`)
    - Severity level (e.g., `DEBUG`, `INFO`, `CRITICAL`)
    - The actual log message

![Default log output structure in terminal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAT5TWEZFCFMG0ZEE60ZJZ.jpg)
[00:03:55](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```text
2024-06-19 12:14:39 - root - DEBUG - This is a debug message
2024-06-19 12:14:39 - root - INFO - This is an info message
2024-06-19 12:14:39 - root - WARNING - This is a warning message
2024-06-19 12:14:39 - root - ERROR - This is an error message
2024-06-19 12:14:39 - root - CRITICAL - This is a critical message
```

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Python Logging Severity Overview

Python's logging module utilizes several levels to categorize the severity of events:

![Summary of Python logging levels](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAVGQJGB228H033XKAB4JE.jpg)
[00:04:13](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **DEBUG**: Detailed information, typically only of interest when diagnosing problems.
- **INFO**: Confirmation that things are working as expected.
- **WARNING**: An indication that something unexpected happened or indicative of a potential problem in the near future (e.g., 'disk space low'). The software remains operational.
- **ERROR**: A serious problem where the software is unable to perform certain functions.
- **CRITICAL**: A very serious error, indicating that the program itself may be unable to continue running.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Configuring Logging Behavior

- **[Customizing Output]** The default log display can be modified to control how information is presented.
- **`logging.basicConfig()`** is used to define the initial configuration for the logging system.
    - **`level`**: Specifies the minimum severity level to be captured (e.g., `logging.DEBUG`).
    - **`format`**: Defines the structure of the log message, such as including specific date and time patterns.

```python
import logging

# Configuring the logging system
logging.basicConfig(level=logging.DEBUG, format='...')
```

#### `basicConfig` Parameters

- The function accepts several keyword arguments to define the logger's behavior:
    - `filename`: The file to which log messages are sent.
    - `filemode`: The mode in which the file is opened (e.g., 'a' for append).
    - `format`: A string defining the structure of the log message.
    - `datefmt`: The format used for the date and time in the log.
    - `level`: The threshold for the logging level.
    - `stream`: The stream to which log messages are sent (e.g., `sys.stdout`).
    - `handlers`: A list of handler objects to be used.
    - `force`: A boolean that, if set to `True`, allows reconfiguring the root logger even if it already has handlers.

> `logging.basicConfig` is a convenience method intended for use by simple scripts to perform a one-shot configuration of the logging package.

[00:06:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Customizing Log Message Formats

- **[Formatting Logs]** The structure of a log message can be customized to include specific metadata, making logs more informative.
- **`format`&#32;parameter**: Uses placeholders (format specifiers) to define what information is included in each log entry.

```python

# Example of a custom log format
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s-%(name)s-%(levelname)s-%(message)s'
)
```

![Custom log format using placeholders](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAWVHVAX73X2382E8PJQSA.jpg)
[00:06:31](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

#### Common Format Placeholders

- `%(asctime)s`: The human-readable time when the log entry was created.
- `%(name)s`: The name of the logger used to log the call.
- `%(levelname)s`: The text logging level for the message (e.g., DEBUG, INFO).
- `%(message)s`: The actual log message provided by the user.

#### Date Formatting with `datefmt`

- **`datefmt`&#32;parameter**: Allows for granular control over how the `%(asctime)s` timestamp is displayed.
- It uses standard `strftime` directives.
    - `%%Y`: Represents the year in four-digit format.
    - `%%m`: Represents the month.
    - `%%d`: Represents the day.

[00:07:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Fixing Logging Level Errors

- **[Common Error]** Attempting to use lowercase method names as arguments for `level` in `basicConfig` results in an `AttributeError`.
    - Error: `AttributeError: module 'logging' has no attribute 'debug'`
    - **[Solution]** Use the uppercase constant `logging.DEBUG` instead of `logging.debug`.

```python

# Incorrect
logging.basicConfig(level=logging.debug)

# Correct
logging.basicConfig(level=logging.DEBUG)
```

### Applying Configuration

- When `basicConfig` is executed with a defined `level`, `format`, and `datefmt`, the subsequent log calls will follow that specific structure.
- **Example Configuration**:
    - `level`: Sets the threshold (e.g., `logging.DEBUG`).
    - `format`: Defines the message structure using placeholders like `%(asctime)s`, `%(name)s`, `%(levelname)s`, and `%(message)s`.
    - `datefmt`: Defines the timestamp appearance (e.g., `'%Y-%m-%d %H:%M:%S'`).

![Code demonstrating full logging configuration and message emission](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAXSNTSKKCZP8PC7914T2Q.jpg)
[00:08:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

[00:08:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Logging to a File

- To save log details in a separate file rather than just the terminal, use the `filename` parameter in `logging.basicConfig()`.
- **`filemode`&#32;parameter**: Determines how the file is opened.
    - Using `'w'` (write mode) will overwrite the file each time the program runs.

```python

# Redirecting logs to a file
logging.basicConfig(
    filename='app.log',
    filemode='w',
    level=logging.DEBUG,
    format='%(asctime)s-%(name)s-%(levelname)s-%(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)
```

![Logging configuration with filename and filemode](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAYPBHDFA7R10BFV2XBQKQ.jpg)
[00:08:27](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

#### Configuration Persistence

- `logging.basicConfig()` only works the first time it is called in a session.
- If you attempt to re-configure logging with a new `basicConfig` call, the changes will be ignored because the root logger already has handlers attached.
- **[Workaround]** To apply a new configuration during development, you must restart the Python kernel.

[00:09:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Verifying File-Based Logging

- When `filename='app.log'` is specified, the logging system creates the file if it does not exist.
- All log messages emitted through various severity levels are appended to this file.

![Code configuring logging to write to app.log](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RAZKTBGFX7NM8WHPYWZJ90.jpg)
[00:09:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```python
import logging

logging.basicConfig(
    filename='app.log',
    filemode='w',
    level=logging.DEBUG,
    format='%(asctime)s-%(name)s-%(levelname)s-%(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)

# log messages with different severity levels
logging.debug("This is a debug message")
logging.info("This is an info message")
logging.warning("This is a warning message")
logging.error("This is an error message")
logging.critical("This is a critical message")
```

- **[Observation]** After execution, the `app.log` file appears in the file explorer and contains the formatted log entries.
- **[Behavior]** Subsequent calls to `logging.debug()`, `logging.info()`, etc., will continue to write into the same `app.log` file as the program runs.

[00:10:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Managing Logging Configurations

- **[Critical]** Once `logging.basicConfig()` is called, subsequent calls will be ignored in the same session.
    - To apply a new configuration, you must **restart the Python kernel**.

#### Modularizing Logging

- Instead of configuring logging within every script, it is better practice to create a dedicated module for it.
- This can be done by creating a `logs` directory and a `logger.py` file to centralize the configuration.

```text
logs/
└── logger.py
```

![Project explorer showing logs directory and logger.py file](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB0HJ5PCP1A4SDDZMVDYM0.jpg)
[00:10:53](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

[00:11:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Reusing Logging Configurations via Modules

- To avoid re-configuring logging in every new file, you can import the configured logger from a central module.
- **[Implementation]** Create a utility file (e.g., `logger.py`) that contains the `logging.basicConfig()` setup, then import it into your main application scripts.

![Importing custom logger in a new script](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB1ED3SJ0DS0EY8XNKP1ZN.jpg)
[00:11:35](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```python

# test.py
from logger import logging

def add(a, b):
    logging.debug(f"The addition result is {a + b}")
    return a + b
```

- By using `from logger import logging`, the `test.py` script inherits the file-based logging and formatting rules defined in `logger.py`.
- **[Benefit]** This ensures that all logs from different parts of the project are directed to the same file (e.g., `app.log`) and follow a uniform structure.

[00:12:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Verifying Modular Logging Execution

- **[Implementation]** To test the centralized logging, call the function within the script and add an additional log message to track the execution flow.

```python

# test.py
from logger import logging

def add(a, b):
    logging.debug(f"The addition operation is taking place")
    logging.debug("The addition function is called")
    return a + b

add(10, 50)
```

![Executing test.py to verify logging](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB2C5WZF01XA61R9RH0KYP.jpg)
[00:12:04](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **[Execution]** When running the script via the terminal, ensure you are in the correct directory where the script and the `logs` folder reside.

```bash
cd logs
python test.py
```

- **[Observation]** After running the command, the terminal shows the script executing, and the `app.log` file will be updated with the debug messages, confirming the module is working as intended.

[00:13:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

- **[Execution]** To run a specific script, navigate to the directory containing the file using the `cd` command in the terminal.

```bash
cd logs
python test.py
```

- **[Observation]** Even if the terminal does not display immediate output from the function calls, the logging configuration directs the messages to the log file.
- **[Verification]** Open the `app.log` file to confirm that the debug messages were recorded correctly.

![Contents of app.log showing debug messages](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB3E1ADNW35DE2QSWG12F0.jpg)
[00:13:51](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

```text
19 12:29:57 - root - DEBUG - The addition function is called
2 19 12:29:57 - root - DEBUG - The addition operation is taking place
```

- The log entries include a timestamp, the logger name (`root`), the severity level (`DEBUG`), and the actual message, confirming the modular setup is functioning as intended.

[00:14:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

### Summary of Python Logging

- **[Key Takeaway]** Always ensure `logging.basicConfig()` is called to define how logs are handled (file destination, format, etc.).
- Once configured in a central module, the logging setup can be reused anywhere in the project by importing the configured `logging` object.
- **[Severity Levels]** You can use various levels to categorize the importance of messages:
    - `DEBUG`: Detailed information, typically of interest only when diagnosing problems.
    - `INFO`: Confirmation that things are working as expected.
    - `WARNING`: An indication that something unexpected happened, or indicative of some problem in the near future (e.g. ‘disk space low’). The software is still working as expected.
    - `ERROR`: Due to a more serious problem, the software has not been able to perform some function.
    - `CRITICAL`: A very serious error, indicating that the program itself may be unable to continue running.

![Final log file content with debug messages](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB460QY6E1G134AP2JJVWT.jpg)
[00:14:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50065873#overview)

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

## Logging with Multiple Loggers

![Logging with Multiple Loggers overview](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB4WYN4Q6SN5EV31D1DGZP.jpg)
[00:00:12](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

- **[Concept]** Instead of using a single global logger, you can create multiple logger instances for different parts or modules of your application.
- This isolation helps in managing logs more effectively by distinguishing which module produced a specific log message.

### Creating a Module-Specific Logger

- To create a logger for a specific module, use the `logging.getLogger()` method.
- **[Example]** To create a logger specifically for a module named `module1`:

```python
import logging

## create a logger for module1
logger1 = logging.getLogger("module1")
```

![Code creating a logger for module1](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB4WYNZXH762WVD74HV2JZ.jpg)
[00:00:42](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

[00:01:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Configuring Multiple Loggers with Different Levels

- **[Example]** Setting up distinct loggers for different modules to control their specific verbosity levels:

```python
import logging

## create a logger for module1
logger1 = logging.getLogger("module1")
logger1.setLevel(logging.Debug)

## create a logger for module 2
logger2 = logging.getLogger("module2")
logger2.setLevel(logging.WARNING)
```

![Code configuring separate loggers for module1 and module2](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB5TXF1JZJRZKPJ1JH54SM.jpg)
[00:01:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Global Logging Configuration with `basicConfig`

- `logging.basicConfig()` can be used to define a global configuration for all loggers in an application.
- It allows you to specify the severity level, the message format, and the date format.
- **[Example]** Configuring the global logger with a specific format and date format:

```python
import logging

# create a logger for module1
logger1 = logging.getLogger("module1")
logger1.setLevel(logging.DEBUG)

# create a logger for module 2
logger2 = logging.getLogger("module2")
logger2.setLevel(logging.WARNING)

# Configure logging settings
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)
```

![Code configuring global logging settings with basicConfig](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB6SC72FB7N68TFK46FP2P.jpg)
[00:02:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Common Error: Case Sensitivity in Logging Levels

- Logging levels must be written in **uppercase** constants (e.g., `logging.DEBUG`, `logging.INFO`, `logging.WARNING`, `logging.ERROR`, `logging.CRITICAL`).
- Using lowercase (e.g., `logging.debug`) will result in an `AttributeError` because `debug` is a method used to emit a message, not a level constant.

```python

# This will cause an AttributeError
logger1.setLevel(logging.debug)

# Correct way:
logger1.setLevel(logging.DEBUG)
```

![AttributeError caused by using lowercase logging level](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB6SC7A1Q9EQK2FJ4XHZJA.jpg)
[00:02:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Emitting Log Messages

- Once configured, you can use the specific logger instances to emit messages at different severity levels.
- **[Example]** Using `logger1.debug()` to emit a message:

```python
logger1.debug("debug message")
```

![Emitting a debug message with logger1](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB6SC7A39X9PFH81MJ57P1.jpg)
[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Emitting Messages with Specific Loggers

- Individual logger instances can be used to categorize messages by severity.
- **[Example]** Using `logger1.debug()`, `logger2.warning()`, and `logger2.error()`:

```python

# log message with different loggers
logger1.debug("This is a debug message for module1")
logger2.warning("This is a warning message for module 2")
logger2.error("This is an error message")
```

![Code emitting messages with different loggers](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB7TPP73QD72AWVV19SQ4J.jpg)
[00:03:54](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

- When using specific loggers, the output includes the logger's name (e.g., `module1`, `module2`) rather than the default `root` logger.
- This makes it much easier to trace which module generated a specific event or error.

![Terminal output showing logs from specific modules](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB7TPQ67BF3XZHA7WF4FVC.jpg)
[00:03:52](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

| Timestamp | Logger Name | Level | Message |
| --- | --- | --- | --- |
| 2024-06-19 13:21:55 | module1 | DEBUG | This is a debug message for module1 |
| 2024-06-19 13:21:55 | module2 | WARNING | This is a warning message for module 2 |
| 2024-06-19 13:21:55 | module2 | ERROR | This is an error message |

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

### Summary of Multiple Loggers

- Instead of treating an entire application as a single module, you can define distinct loggers based on specific functionality or implementation details.
- **[Benefit]** This approach allows you to see messages more clearly and easily by identifying exactly which part of the system produced the log.
- **[Example]** Defining and using separate loggers for different modules:

```python
import logging

## create a logger for module1
logger1=logging.getLogger("module1")
logger1.setLevel(logging.DEBUG)

## create a logger for module 2
logger2=logging.getLogger("module2")
logger2.setLevel(logging.WARNING)

# Configure logging settings
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)

# log message with different loggers
logger1.debug("This is debug message for module1")
logger2.warning("This is a warning message for module 2")
logger2.error("This is an error message")
```

![Code implementing multiple loggers for different modules](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB8JWT8VTP41VRAWJ9WRPN.jpg)
[00:04:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114489#overview)

- **[Result]** The terminal output will clearly indicate the source module for each message:

| Timestamp | Logger Name | Level | Message |
| --- | --- | --- | --- |
| 2024-06-19 13:21:55 | module1 | DEBUG | This is debug message for module1 |
| 2024-06-19 13:21:55 | module2 | WARNING | This is a warning message for module 2 |
| 2024-06-19 13:21:55 | module2 | ERROR | This is an error message |

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Implementing Logging in an Application

- Setting up a central `app.py` to manage logging for the entire application
- Using `logging.basicConfig` to define global logging behavior

```python
import logging

# logging setting
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)
```

![Code implementing basic logging configuration in app.py](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RB9CN2T8QRJAWBC3HSHD8B.jpg)
[00:00:39](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Key Parameters]**
    - `level`: Sets the threshold for which log messages are processed (e.g., `logging.DEBUG`)
    - `format`: Defines the structure of the log message using placeholders like `%(asctime)s`, `%(name)s`, `%(levelname)s`, and `%(message)s`
    - `datefmt`: Specifies the format for the timestamp
    - `file`: Can be used to direct log output to a specific file instead of the console

[00:01:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Advanced Logging Configuration with Handlers

- To direct log output to specific destinations, use the `handlers` parameter within `logging.basicConfig`
- **[Handlers]** A list of handler objects that determine where log messages are sent
    - `logging.FileHandler("app1.log")`: Sends log messages to a specified file
    - `logging.StreamHandler()`: Sends log messages to a stream, such as the console/terminal

```python
import logging

# logging setting
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S',
    handlers=[
        logging.FileHandler("app1.log"),
        logging.StreamHandler()
    ]
)
```

![Using FileHandler and StreamHandler in basicConfig](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBA8771Q0PDS6ZY2ER3XQX.jpg)
[00:01:22](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

[00:02:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Creating an Application-Specific Logger

- Instead of using the root logger, use `logging.getLogger("name")` to create a logger tied to a specific application or module
    - This allows for more precise control over log messages from different parts of the system

```python
import logging

# logging setting
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S',
    handlers=[
        logging.FileHandler("app1.log"),
        logging.StreamHandler()
    ]
)

# Create a specific logger for the application
logger = logging.getLogger("ArithmethicApp")

def add(a, b):
    result = a + b
    logger.debug(f"Adding {a} and {b}")
    return result
```

![Code creating an application-specific logger](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBB5YZMYS9A4GZHTN6A11Z.jpg)
[00:02:36](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Implementation Details]**
        - `logger = logging.getLogger("ArithmethicApp")`: Initializes a new logger instance named "ArithmethicApp"
        - Within functions, use the named `logger` (e.g., `logger.debug(...)`) to ensure the log message is attributed to the correct module/app name in the output

[00:03:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Implementing Arithmetic Operations with Logging

To build a more robust application, various arithmetic functions are implemented, each utilizing the application-specific logger to record its progress and results.

- **[Subtraction]** Logs the result of $a - b$
- **[Multiplication]** Logs the result of $a * b$
- **[Division]** Includes error handling to manage division by zero

```python
def subtract(a, b):
    result = a - b
    logger.debug(f"Subtracting {a} - {b}")
    return result

def multiply(a, b):
    result = a * b
    logger.debug(f"Multiplying {a} * {b} = {result}")
    return result

def divide(a, b):
    try:
        result = a / b
        logger.debug(f"Dividing {a} / {b} = {result}")
        return result
    except ZeroDivisionError:
        logger.error("Division by zero error")
        return None
```

![Implementation of arithmetic functions with debug and error logging](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBC51F8C6C8PAT22275WHN.jpg)
[00:03:50](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Error Handling]** In the `divide` function, a `try...except` block is used to catch `ZeroDivisionError`. If caught, the logger emits an `error` level message, which is critical for identifying runtime issues in the application logs.

[00:04:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Executing the Arithmetic Application

To verify the implementation of the arithmetic functions and the logging configuration, the functions are called sequentially with sample values.

```python

# Calling the arithmetic functions
add(10, 15)
subtract(15, 10)
multiply(10, 20)
divide(20, 10)
```

![Executing arithmetic functions in app.py](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBDAWPQKZYFAV8MZD1G2FV.jpg)
[00:04:03](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Execution Process]**
    - Navigate to the project directory in the terminal using `cd` (e.g., `cd docs`).
    - Run the application script (e.g., `python app.py`) to trigger the function calls and generate log output in both the console and the specified log file.
- **[Logger Usage]**
    - Inside the functions, the application-specific logger (e.g., `logger.debug(...)`) is used to ensure that even when functions are called from a main execution block, the logs correctly identify the source as `ArithmethicApp`.

[00:05:01](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Troubleshooting Logging Errors

While executing the arithmetic application, a `TypeError` is encountered during the logging process.

- **[Error Encountered]** `TypeError: not all arguments converted during string formatting`
    - This error occurs within the `add` function when attempting to log the result.
    - Although the log file (`app1.log`) is being created and some entries (like `subtracting` and `multiplying`) are appearing, the `add` function fails to complete its logging step.

```python

# The problematic code in app.py
def add(a, b):
    result = a + b
    logger.debug(f"Adding {a} + {b}, {result}") # Potential source of error
    return result
```

![Terminal error message showing TypeError during logging](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBE0P0NZW8QXSJ2M0D18MJ.jpg)
[00:05:08](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Root Cause Analysis]** The error message suggests a mismatch between the string being formatted and the arguments provided to the logger.
    - In Python's `logging` module, if a format string is used incorrectly with arguments, it can trigger this specific `TypeError` during the string interpolation phase.

[00:06:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Resolving the Logging Syntax Error

- The `TypeError` and `SyntaxError` encountered earlier were due to improper f-string usage within the `logger.debug` call.
- **[The Fix]** Ensure the f-string is properly formatted with curly braces `{}` inside the parentheses of the logging method.

```python

# Corrected code in app.py
def add(a, b):
    result = a + b
    logger.debug(f"Adding {a} + {b} = {result}")
    return result
```

![Terminal showing SyntaxError: unterminated f-string literal](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBF9F5N7Y8MD06PWQBQ4BQ.jpg)
[00:06:33](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Debugging Tip]** Don't hesitate when encountering debug errors; resolving them is a critical part of the development process.

### Successful Execution and Log Verification

After correcting the syntax, running the application via `python app.py` produces the expected output in both the terminal and the log file.

![Terminal showing successful execution of arithmetic functions](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBF9F652XHKWNFCRHNVKMM.jpg)
[00:06:37](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Terminal Output]** The console displays the log messages with timestamps, the logger name (`ArithmethicApp`), the severity level (`DEBUG`), and the message.
- **[Log File Content]** Checking `app1.log` confirms that all messages, including those from the `add` function, were correctly recorded.
- **[Verification]** The log file entries match the terminal output, proving that the `FileHandler` is working alongside the `StreamHandler`.

| Timestamp | Logger Name | Level | Message |
| --- | --- | --- | --- |
| 2024-06-19 13:35:26 | ArithmethicApp | DEBUG | Adding 10 + 15 = 25 |
| 2024-06-19 13:35:26 | ArithmethicApp | DEBUG | Subtracting 15 - 10 = 5 |
| 2024-06-19 13:35:26 | ArithmethicApp | DEBUG | Multiplying 10 \* 20 = 200 |
| 2024-06-19 13:35:26 | ArithmethicApp | DEBUG | Dividing 20 / 10 = 2.0 |

[00:07:02](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

### Verifying Error Logging in the Application

By intentionally triggering a runtime error, such as dividing by zero, the application's ability to capture and record critical failures can be verified.

- **[Triggering an Error]** Passing `0` as a divisor in the `divide` function:

```python
divide(20, 0)
```

- **[Result]** The application catches the `ZeroDivisionError` and uses the logger to record the event.

![Log file showing captured Division by zero error](https://raw.githubusercontent.com/notnotnithin/Python-Notes/main/Notes/Python%20Prerequisites/hover-notes-images/screenshot-01M8RBFF2RT214VGXAXMXGFNDR.jpg)
[00:07:24](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50114499#overview)

- **[Log Output]** The error is successfully written to `app1.log` with the `ERROR` severity level:

| Timestamp | Logger Name | Level | Message |
| --- | --- | --- | --- |
| 2024-06-19 13:36:12 | ArithmethicApp | ERROR | Division by zero error |

- **[Conclusion]** This demonstrates that logging is a vital practice for real-world applications to ensure that errors are not just lost in the terminal but are documented for later inspection.

[00:00:00](https://www.udemy.com/course/complete-agentic-ai-bootcamp-with-langgraph-and-langchain/learn/lecture/50046549#overview)

---

[← Previous](./Python-Prerequisites-Continued-Part-02.md) · [Index](./Python-Prerequisites-Continued.md) · [Next →](./Python-Prerequisites-Continued-Part-04.md)
