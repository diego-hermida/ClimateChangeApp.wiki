## Introduction
The system allows adding new modules on the fly. However, a few naming conventions must be followed in order to integrate a new module with the existing system. A full explanation will be provided in the following sections of this page.

## What is a DataCollector?
A DataCollector is an object which is able to:
* Collect data from the Internet or local files.
* Store collected data in a persistent storage system.
* Validate whether or not data has been successfully collected and saved.
* Establish a data collection policy, which allows the module to know if the previous operations must be performed or not.
* Handle errors and recover from them.
* Log operations, easing module debugging.


## How do I implement a DataCollector?
In order to implement a DataCollector, the following steps must be followed:

### Base class
All DataCollectors **must** inherit from the base <code>DataCollector</code> class, as shown below:
```python
class MyDataCollector(DataCollector):
    pass
```
### Overriding operations
Any overriden operation **must** call <code>super().{operation}()</code>. Depending on the method, the <code>super()</code> call will be made **before** or **after** performing any action:
```python
def __init__(self):
    super().__init__()  # super() call on __init__ method must be made before any extra action.
```


## Do I have to implement all operations?
Short answer is "Yes". However, by inheriting from the <code>DataCollector</code> class, a 

