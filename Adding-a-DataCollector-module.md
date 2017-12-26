## Introduction
The system allows adding new modules on the fly. However, a few things must be considered in order to integrate a new module with the existing Subsystem. This page covers all of them.
***
:point_right: If you have **already read** this information, click [here](https://github.com/diego-hermida/DataGatheringSubsystem/raw/master/doc/my_data_collector.zip) to download a **template** which makes it easier to implement a `DataCollector` module!
***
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
Some considerations about `.config` and `.state` files will be discussed later.
Note that the package and all files **must** have the same name (e.g. `data_collector`). In addition, the persistent storage system will store the collected data in a structure with the same name as the module (i.e. a Collection called `data_collector` within a MongoDB instance).

<img src="https://trello-attachments.s3.amazonaws.com/59ddd5921691105c2bb9abaa/59ddd9d764dae3547963fdf6/61d133857a0b75476c61f8590fc7d76a/Module_Structure.png" style="max-width: 200px; center"/>

## How do I implement a DataCollector?
In order to implement a DataCollector, the following steps must be followed:

### Base class
All DataCollectors **must** inherit from the base `DataCollector` class, as shown below:
```python
class MyDataCollector(DataCollector):
    pass
```

### Overriding operations
Any overridden operation **must** invoke `super().{operation}`. Depending on the method, the `super()` call will be made **before** or **after** performing any action (this aspect will be clarified in the following section). For example, overriding the `__init__` method should be like this:
```python
def __init__(self):
   # super() call on __init__ method must be made before any extra action.
    super().__init__()
    # Extra actions
```

### Method signatures
The `DataCollector` base class inherits from `ABC`, which means that methods decorated with `@abstractmethod` must be overridden. Even though some methods are not decorated (since a default implementation is provided), it is recommended to revise if the default implementation covers all the **module requirements** and override them, if not. <br>
The `DataCollector` base class exposes the following methods:
```python
class DataCollector(ABC):
    """
       Base class for all DataCollectors. This class provides:
           - Default implementation in some methods.
           - Automatic flow control (by calling the 'run' method, all operations 
             will also be invoked, in proper order).
           - Error handling: Any raised error is automatically handled, either by
                             aborting the module execution, or invoking a "cleaning"
                             method (depending on the method it's currently being 
                             executed, and whether clean actions are defined or not).
    """
    def run():
        """
        This method must NOT be overridden. Once a DataCollector instance is created, 
        simply invoke this method to perform all operations. By inheriting from 
        DataCollector, flow control and unexpected error handling are automatically 
        provided.
        """

    def __init__(file_path):
        """
        This method can be overridden, and must invoke super().__init__ before 
        performing further actions.
        Any DataCollector which inherits from this class has the following (public) 
        attributes:
            - advisedly_no_data_collected: Used to omit an error message when checking 
                                           execution. This value must be set to True if
                                           the DataCollector deliberately omits data 
                                           collection.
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
                         the 'file_path' parameter. 
        """
   
    def _restore_state():
        """
        This method can be overridden, and must invoke super()._restore_state before 
        performing further actions.
        Deserializes the '.state' file into a Python dict object. It also deserializes
        inner objects, such as datetime.datetime and others (these actions must be 
        explicitly defined by the developer). 
        """

    def _has_pending_work():
        """
        This method can be overridden, and must invoke super()._has_pending_work before 
        performing further actions.
        Determines whether module has to collect data or not. The check result must be
        saved into the 'pending_work' instance attribute.
        """

    @Before(action=__decide_on_pending_work)
    @abstractmethod
    def _collect_data():
        """
        This method MUST be overridden, and must invoke super()._collect_data before 
        performing further actions.
        Collects data from a data source, either from the Internet or from a
        local file. If the '_has_pending_work' operations sets 'self.pending_work'
        to False, neither this method nor '_save_data' will be executed.
        """

    @abstractmethod
    def _save_data():
        """
        This method MUST be overridden, and must invoke super()._save_data before 
        performing further actions.
        Stores data into the persistent storage system. If wasn't done before, the
        'collection' instance attribute is initialized at this point to be used. 
        Precondition: Collected data must be JSON serializable, and saved in the 
        'data' instance attribute.
        """

    def _save_state():
        """
        This method can be overridden, and must invoke super()._save_state AFTER 
        performing further actions.
        Serializes all fields in the 'state' instance attribute to the '.state'
        file. All inner fields must be serialized before invoking super().
        Errors are also serialized, and current error's counter incremented, if
        there was an error and it's the same as the last error.
        """

    def _check_execution()
        """
        This method can be overridden, and must invoke super()._check_execution before 
        performing further actions.
        Allows the data module to ensure all operations have successfully been 
        executed, and determine if there is a need to relaunch the module, or not.
        """

    def _clean_actions_on_collect_data()
        """
        This method can be overridden, and must NOT invoke the super() call.
        If overridden, allows the data module to establish cleaning actions if an
        error occurs during the execution of '_collect_data'. If an error occurs 
        during the execution of this method, it will be automatically handled.
        """

    def _clean_actions_on_save_data()
        """
        This method can be overridden, and must NOT invoke the super() call.
        If overridden, allows the data module to establish cleaning actions if an
        error occurs during the execution of '_save_data'. If an error occurs 
        during the execution of this method, it will be automatically handled.
        """

    def _clean_actions_on_save_state()
        """
        This method can be overridden, and must NOT invoke the super() call.
        If overridden, allows the data module to establish cleaning actions if an
        error occurs during the execution of '_save_state'. If an error occurs 
        during the execution of this method, it will be automatically handled.
        """

    def _clean_actions_on_check_execution()
        """
        This method can be overridden, and must NOT invoke the super() call.
        If overridden, allows the data module to establish cleaning actions if an
        error occurs during the execution of '_check_execution'. If an error occurs 
        during the execution of this method, it will be automatically handled.
        """

    def __str__()
        """
        This method must NOT be overridden.
        Provides a simple String representation: the class' name.
        """

    def __repr__()
        """
        This method must NOT be overridden.
        Provides a detailed String representation, with most of its attributes.
        """
```
***
:warning: Please: **READ the documentation before coding.** <br>
The previous section is **VITAL** in order to create stable DataCollectors and integrate them within the Subsystem.
***

### Considerations about the `.config` file
Module configuration should be placed in this file, to avoid hardcoding properties and constants. The configuration is loaded when the `__init__` method is invoked, and it's accessible via the `config` instance attribute.
***
:warning: The `.config` file must have [YAML syntax](https://pyyaml.org/wiki/PyYAMLDocumentation), since PyYAML is used in order to deserialize the file into a Python object.
***

#### An example of `.config` file (note YAML syntax is used): 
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

#### Using `.config` file's contents within the code:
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
The `.state` file is writable. It might store conditions that might vary between module executions, flags which indicate conditions for the next execution, etc.
***
:warning: This file must be JSON serializable, since the standard JSON library is used to deserialize it to a Python `dict` object.
***

#### What happens if the `.state` file cannot be deserialized? 
It is unlikely to happen, but a recover mechanism is provided just in case it does. One more field **must** be added to the `.config` file, called `STATE_STRUCT`. This attribute should be a serialized Python `dict` object, which ought to have the same keys (with default values) as the `.state` file's deserialized object. <br>
* This is how a `.state` file looks like (less fields than the required ones are shown here, for simplicity):
```JSON
{"last_request": "2017-11-11T21:05:45.323287", "update_frequency": {"value": 1, "units": "h"}}
```
If this file cannot be deserialized, the DataCollector will use the `STATE_STRUCT` to reach a consistent state. To do so, the `.config ` file should include a field such like this:
```yaml
# Previous fields

STATE_STRUCT: {last_request: null, update_frequency: {value: 1, units: 'h'}}

# Following fields
````
The `_restore_state` operation automatically uses the `STATE_STRUCT` to reach a consistent state if deserialization fails.

#### Using `.state` file's contents within the code: 
```python
class MyDataCollector(DataCollector):
    def __init__(self):
        super().__init__(file_path=__file__)

    # ...

    def _has_pending_work():
        # 'last_request' it's updated everytime '_collect_data' is executed.
        future_time = datetime_plus_timedelta(self.state['last_request'], 
                                          self.state['update_frequency'])
        self.pending_work = future_time > datetime.datetime.now()
```
***
:point_right: The `DataCollector` class performs a similar operation in order to determine `pending_work`'s value.
***

#### Mandatory fields
The `.state` file must contain, at least, the following fields:
* Fields which **must** be managed by the developer:
    * `last_request`: A `datetime.datetime` object with last request's timestamp.
    * `update_frequency`: A `dict` with two values; `value` (of type `int`), and `units` (which must be one of the following values: `s`, `min`, `h`, `day`, `week`, `month`, `year`, `NEVER`; of type `str`)
    * `data_elements`: An `int`, which stores the number of collected elements by the `_collect_data` operation.
    * `inserted_elements`: An `int`, which stores the number of inserted elements into database by the `_collect_data` operation.
* Fields that are **automatically** managed, but can be modified:
    * `restart_required`: A `bool`, which stores the need for the module to be restarted (if an error occurs).
* Fields that are **automatically** managed, and **CANNOT** be modified:
    * `last_error`: A `dict`, which stores the last error's class and message.
    * `errors`: A `dict`, which stores all errors raised by the DataCollector. Each error has a counter, that stores the times the error has appeared.
    * `backoff_time`: A `dict`, which stores the next backoff time to wait before the next execution, if the same error is repeatedly raised. For further information about the **exponential backoff mechanism**, see [this section](https://github.com/diego-hermida/DataGatheringSubsystem/wiki/Subsystem-Structure#the-exponential-backoff-mechanism).
<br>
The following code is the translation of the previous fields to YAML syntax:

```yaml
STATE_STRUCT: {update_frequency: {value: null, units: null}, last_request: null, 
               data_elements: null, inserted_elements: null, restart_required: false, 
               last_error: null, error: null, errors: {}, 
               backoff_time: {value: 1, units: s}}
```
***
:warning: The `DataCollector` class checks at runtime that the `STATE_STRUCT` contains all the required fields. If not, the module instantiation **will fail**, reaching the `ABORTED` transition state.
***

#### Adding new fields
When adding an extra field to the `.state` file, there are two options:
* The extra field is *JSON serializable* (no extra steps, the native JSON library serializes and deserializes it).
* The extra field is **not** JSON serializable: The `_restore_state` and `_save_state` operations must be overridden, and a way to serialize and deserialize the extra field must be implemented. <br>
For example, in order to deserialize a `datetime.datetime` object:
```python
# Defining custom serialization function
def serialize_date(date: datetime) -> str:
    return None if date is None else datetime.datetime.isoformat(date)

# Defining custom deserialization function
def deserialize_date(date: str, date_format='%Y-%m-%dT%H:%M:%S.%f') -> datetime.datetime:
    return None if date is None else datetime.datetime.fromtimestamp(
        datetime.datetime.strptime(date, date_format).timestamp())

# Overriding operations in DataCollector
class MyDataCollector(DataCollector):
    # Previous operations

    def _restore_state(self):
        super()._restore_state()
        self.state['last_request'] = deserialize_date(self.state['last_request'])

    def _save_state(self):
        self.state['last_request'] = serialize_date(self.state['last_request'])
         # In this method, super() is invoked AFTER custom actions.
        super()._save_state()
````
***
:warning: Since the `.state` file is writable, a concurrent access mechanism should be implemented if the module works with multiple threads. However, by default, the Subsystem only creates a **single instance** per DataCollector and execution, so there is no need to use locks or semaphores.
***

### Checking whether the module has to collect data or not
The Subsystem expects that each module defines its own *data update* policy. As it was said in the previous section, the `.state` file persist this policy into the mandatory fields `last_request` and `update_frequency`. <br>
Modules must provide a default value for `update_frequency` in the `STATE_STRUCT` field within the `.config` file (this value can be subsequently updated by the DataCollector into the `state` instance attribute, to be lately serialized into the `.state` file by the `_save_state` operation).

#### Default implementation
By default, these values (`last_request` and `update_frequency`) are used by the `_has_pending_work` operation, in which the current time instant (`datetime.datetime.now()`) and the value of `last_request` having added `update_frequency` are compared. If the time lapse between last request and the update frequency is sufficiently large, the `pending_work` instance attribute will be evaluated to `True`. <br>
This is automatically provided by `super()._has_pending_work` when overriding the method. To perform further checks, simply override the method as follows:
```python
def _has_pending_work(self):
    super()._has_pending_work()
    check_1 = # result of comparison_1
     ...
    check_n = # result of comparison_n
    
    # This attribute must contain the result of all the checks, since this is the only
    # value that allows the execution of the '_collect_data' and '_save_data' operations.
    self.pending_work = self.pending_work and check_1 and ... and check_n  
```
***
:point_right: In case no further checks are necessary, there is no need to override the `_has_pending_work` method.
***

### Clean actions
Clean actions are functions that allow DataCollectors to perform *things* before aborting a module that has failed.
***
:no_entry: Even though this actions allow the module to execute any code, it is **STRICTLY FORBIDDEN** to invoke DataCollector's methods. Due to the `DataCollector` class' internal implementation, an inconsistent state could be reached. <br>. See [this section](https://github.com/diego-hermida/DataGatheringSubsystem/wiki/Subsystem-Structure#datacollectors) to go deeper into the internal implementation of the `DataCollector` class.

***
To be precise, only certain actions are recommended:
* Persist the error to the `state` instance attribute in a **JSON serializable** way (this is done by default).
* Save collected data into a local file (as a cache) to be inserted later (if a database error occurred and don't want to lose collected data). Note that the module should manage the cache itself.
* Remove inserted data from database if a *bulk insert* was made and some data was not inserted (if necessary).
#### Default clean actions
By default, the `DataCollector` class *implements* clean actions as follows:
```python
def _clean_actions_on_operation(self):
    raise NotImplementedError('Clean actions have not been implemented.')
```
Since the `DataCollector` class automatically handles the `NotImplementedError` exception, it is not mandatory to override these operations. By default, any raised error causes the DataCollector execution to be **aborted**.
***
:point_right: Any error occurred while executing clean actions will be subsequently logged (with the exception that made clean actions to be executed as its `__cause__`).
***

## Singleton DataCollector instances
The last convention that must be met is that each data collector module should expose a `instance` method that allows external modules to use the DataCollector class. It can be done as follows:
```python

def instance() -> DataCollector:
    global __singleton
    if __singleton is None:
        __singleton = __FutureEmissionsDataCollector()
    return __singleton

def __MyDataCollector(DataCollector):
    # Override all required methods
```
***
:point_right: As it can be seen, there is no need to expose the DataCollector implementation, but only the `instance` method, which provides a global access point to a single DataCollector instance (within a single Subsystem execution).
***

## Extra help
By inheriting from the base `DataCollector` class, a developer who wants to create a data collector module only needs to focus on **collecting** and **saving** data. All the other existing concerns: error management, logging, state transitions, persistence of conditions... are automatically managed. <br>
To make it even easier to implement a data module, a **template** is available [here](https://github.com/diego-hermida/DataGatheringSubsystem/raw/master/doc/my_data_collector.zip). <br>
***
:point_right: If this link is unavailable, the same **template** can be found under the `doc` folder at the `master` branch of this repository.
***
