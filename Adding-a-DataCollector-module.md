## Introduction
The system allows adding new modules on the fly. However, a few things must be considered in order to integrate a new module with the existing Subsystem. This page covers all of them.

## What is a DataCollector?
A DataCollector consists of a group of files, stored in a package, which together are able to:
* Collect data from the Internet or local files.
* Store collected data in a persistent storage system.
* Validate whether or not data has been successfully collected and saved.
* Establish a data collection policy, which allows the module to know if the previous operations must be performed or not.
* Handle errors and recover from them.
* Log operations, easing module debugging.

## How does a DataCollector look like?
A DataCollector has the following structure:
```python
data_collector
├── data_collector.config  # module configuration
├── data_collector.py      # module implementation
└── data_collector.state   # persistent conditions
```
Some considerations about `.config` and `.state` files will be [discussed later](#markdown-header-considerations-about-the-.config-file).
Note that the package and all files **must** have the same name (e.g. `data_collector`). In addition, the persistent storage system will store the collected data in a structure with the same name as the module (i.e. a Collection called `data_collector` within a MongoDB instance).


## How do I implement a DataCollector?
In order to implement a DataCollector, the following steps must be followed:

### Base class
All DataCollectors **must** inherit from the base `DataCollector` class, as shown below:
```python
class MyDataCollector(DataCollector):
    pass
```
### Overriding operations
Any overriden operation **must** invoke `super().{operation}`. Depending on the method, the `super()` call will be made **before** or **after** performing any action (this aspect will be clarified in [the following section](###method-signatures)). For example, overriding the `__init__` method should be like this:
```python
def __init__(self):
    super().__init__()  # super() call on __init__ method must be made before any extra action.
    # Extra actions
```
### Method signatures
The `DataCollector` base class inherits from ABC, which means that methods decorated with `@abstractmethod` must be overriden. Even though some methods are not decorated (since a default implementation is provided), it is recommended to revise if the default implementation covers all the requirements for the module and, otherwise, override them. <br>
The `DataCollector` base class exposes the following methods:
```python
class DataCollector(ABC):
    """
    Base class for all DataCollectors. This class provides:
        - Default implementation in some methods.
        - Automatic flow control (by invoking the 'run' method, all operations will 
          also be invoked, in proper order).
        - Error handling: Any raised error is automatically handled, either by
                          aborting the module execution, or invoking a "cleaning"
                          method (depending on the method it's currently being
                          executed).
    """

    run():
        """
        This method must NOT be overriden. Once a DataCollector instance is created, 
        simply invoke this method to perform all operations. By inheriting from 
        DataCollector, flow control and unexpected error handling are automatically 
        provided.
        """

    __init__(file_path):
        """
        This method can be overriden, and must invoke super().__init__ before 
        performing further actions.
        Any DataCollector which inherits from this class has the following (public) 
        attributes:
            - collection: An abstraction to a MongoDB Collection, with a valid connection
                          to the database, which will be initialized the first time it's
                          used.
            - config: Stores the module configuration (deserializes the '.config' file).
            - data: Stores the collected data (in-memory).
            - logger: A custom logging.logger instance.
            - module_name: The name of the current module (got from 'file_path').
            - pending_work: True if module needs to download data, False otherwise. This
                            attribute will be initialized later, in '_has_pending_work'.
            - state: Stores the module conditions (deserializes the '.state' file).
                     This attribute will be initialized later, in '_restore_state'.
       :param file_path: File path to '.py' file. '__file__' should always be passed as
                         the 'file_path' parameter. Example:
                             # Previous actions
                             data_collector = MyDataCollector(file_path=__file__)
                             # Following actions
        """   

    _restore_state():
        """
        This method can be overriden, and must invoke super()._restore_state before 
        performing further actions.
        Deserializes the '.state' file into a Python dict object. It also deserializes
        inner objects, such as datetime.datetime and others. 
        """

    _has_pending_work():
        """
        This method can be overriden, and must invoke super()._has_pending_work before 
        performing further actions.
        Checks whether module has to collect data or not. The result must be saved
        in the 'pending_work' instance attribute.
        """

    @abstractmethod
    _collect_data():
        """
        This method MUST be overriden, and must invoke super()._collect_data before 
        performing further actions.
        Collects data from a data source, either from the Internet or from a
        local file. As a postcondition, collected data must be JSON serializable, 
        and saved in the 'data' instance attribute.
        """

    @abstractmethod
    _save_data():
        """
        This method MUST be overriden, and must invoke super()._save_data before 
        performing further actions.
        Stores data into the persistent storage system. If wasn't done before, the
        'collection' instance attribute is initialized at this point to be used. 
        """

    _save_state():
        """
        This method can be overriden, and must invoke super()._save_state AFTER 
        performing further actions.
        Serializes all fields in the 'state' instance attribute to the '.state'
        file. All inner fields must be serialized before invoking super().
        """

    @abstractmethod
    _check_execution()
        """
        This method MUST be overriden, and must invoke super()._check_execution before 
        performing further actions.
        Allows the data module to ensure all operations have successfully been 
        executed, and determine if there is a need to relaunch the module, or not.
        """

    @CatchAndRaise(exception=CleanActionsError())
    @abstractmethod
    _clean_actions_on_collect_data()
        """
        This method MUST be overriden, and must invoke 
        super()._clean_actions_on_collect_data before performing further actions.
        If overriden, allows the data module to establish cleaning actions if an
        error occurs during the execution of '_collect_data'.
        If an error occurs during the execution of this method, it will be
        encapsulated and re-raised as a CleanActionsError, and automatically handled.
        """

    @CatchAndRaise(exception=CleanActionsError())
    @abstractmethod
    _clean_actions_on_save_data()
        """
        This method MUST be overriden, and must invoke 
        super()._clean_actions_on_save_data before performing further actions.
        If overriden, allows the data module to establish cleaning actions if an
        error occurs during the execution of '_save_data'.
        If an error occurs during the execution of this method, it will be
        encapsulated and re-raised as a CleanActionsError, and automatically handled.
        """

    @CatchAndRaise(exception=CleanActionsError())
    @abstractmethod
    _clean_actions_on_save_state()
        """
        This method MUST be overriden, and must invoke 
        super()._clean_actions_on_save_state before performing further actions.
        If overriden, allows the data module to establish cleaning actions if an
        error occurs during the execution of '_save_state'.
        If an error occurs during the execution of this method, it will be
        encapsulated and re-raised as a CleanActionsError, and automatically handled.
        """

    @CatchAndRaise(exception=CleanActionsError())
    @abstractmethod
    _clean_actions_on_check_execution()
        """
        This method MUST be overriden, and must invoke 
        super()._clean_actions_on_check_execution before performing further actions.
        If overriden, allows the data module to establish cleaning actions if an
        error occurs during the execution of '_check_execution'.
        If an error occurs during the execution of this method, it will be
        encapsulated and re-raised as a CleanActionsError, and automatically handled.
        """

    __str__()
        """
        This method must NOT be overriden.
        Provides a simple String representation, the class name.
        """

    __repr__()
        """
        This method must NOT be overriden.
        Provides a detailed String representation, with most of its attributes.
        """
```
***
:warning: Please: **READ the documentation before coding.** <br>
The previous section is vital in order to create stable DataCollectors and integrate them within the Subsystem.
***

### Considerations about the `.config` file
Module configuration should be placed in this file, to avoid hardcoding properties and constants. The configuration is loaded when the `__init__` method is invoked, and it's accessible via the `config` instance attribute. A full example is provided below:
***
:warning: The `.config` file must have [YAML syntax](https://pyyaml.org/wiki/PyYAMLDocumentation), since PyYAML is used in order to deserialize the file into a Python object.
***
*  `.config` file (note YAML syntax is used): 
```yaml
URL: https://api.foo.com/token={TOKEN}

# Tokens used for accessing the API.
TOKENS:
    - 1234567890abcdefg
    - 0987654321hijklmn

MAX_REQUESTS_PER_TOKEN_AND_MINUTE: 50
```
***
:warning: The `.config` file should be read-only. To store persistent conditions, the `.state` file should be used instead.
***
* Using `.config` file's contents within the code:
```python
class MyDataCollector(DataCollector):
    def __init__(self):
        super().__init__(file_path=__file__)

    # ...

    def _collect_data(self):
        # .config file contents are accesible via self.config as a 'dict' object.
        for token in self.config['TOKENS']:
            url = self.config['URL'].replace('{TOKEN}', token)
            r = requests.get(url)
            # Do something with collected data
```
### Considerations about the `.state` file


### Checking (has_to_work)

### The `CatchAndRaise` decorator

## Singleton DataCollector instances
Avoid overwriting same file by multiple threads at the same time...