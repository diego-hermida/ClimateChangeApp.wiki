## Introduction
The system allows adding new modules on the fly. However, a few thing must be considered in order to integrate a new module with the existing system. A full explanation will be provided in the following sections of this page.

## What is a DataCollector?
A DataCollector is a group of objects, stored in a package, which together are able to:
* Collect data from the Internet or local files.
* Store collected data in a persistent storage system.
* Validate whether or not data has been successfully collected and saved.
* Establish a data collection policy, which allows the module to know if the previous operations must be performed or not.
* Handle errors and recover from them.
* Log operations, easing module debugging.

## How does a DataCollector look like?
Any DataCollector is under a package, and consists of the following files:
```python
data_module   # package
│   data_module.config  # module configuration
│   data_module.py      # module implementation
│   data_module.state   # persistent conditions
```


## How do I implement a DataCollector?
In order to implement a DataCollector, the following steps must be followed:

### Base class
All DataCollectors **must** inherit from the base `DataCollector` class, as shown below:
```python
class MyDataCollector(DataCollector):
    pass
```
### Overriding operations
Any overriden operation **must** call `super().{operation}()`. Depending on the method, the `super()` call will be made **before** or **after** performing any action:
```python
def __init__(self):
    super().__init__()  # super() call on __init__ method must be made before any extra action.
    # Extra actions
```
### Method signatures
The `DataCollector` base class inherits from ABC, which means that methods decorated with `@abstractmethod` must be overriden. Even though some methods are not decorated (since a default implementation is provided), it is recommended to 

