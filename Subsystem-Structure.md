## Structure
The Data Gathering Subsystem is structured as described below:
``` python
DataGatheringSubsystem  # root directory
└─── data_modules
│   └─── first_module   # module package
│       │   first_module.config  # module configuration
│       │   first_module.py      # module implementation
│       │   first_module.state   # persistent conditions
│      ...
│   └─── last_module
│       │   last_module.config
│       │   last_module.py
│       │   last_module.state
│
└─── ...  # other components
```
All data modules **MUST** be placed under the `data_modules` directory, since the Subsystem use an "on the fly" mechanism that recursively scans all directories under this directory, importing existing `.py` files (excluding `__init__.py`). As a result, if a new package is added under the root directory, a new module is automatically imported and executed each time the Subsystem is launched. 
***
:point_right: Note that data modules and the remaining components are **totally decoupled**: Data modules should only be concerned about collecting and saving data, since the Subsystem handles errors and automates executions.
***


## DataCollectors
DataCollectors are the "living" components of the Subsystem: they interact with external data sources, perform actions if certain conditions are met... <br>
As it was said before, the Subsystem handles errors and invokes the DataCollector methods in proper order. To do so, the following mechanisms are implemented.

### The State Machine
DataCollectors are more than just an object with a bunch of attributes and methods. They are internally implemented as a **State Machine**, which governs the DataCollector execution. The Subsystem considers two types of executions:
- **Expected**: No exceptions are raised.
- **Unexpected**: An exception is raised in some method.
The first type of executions always reach the `FINISHED` transition state, while the second ones reach the `ABORTED` state. Specifically, the transition states (and the methods that allow transitions) are:
<img src="https://trello-attachments.s3.amazonaws.com/5a42b226be0a4d309f6c2d43/5a4ca975d690e5f027aeefbc/3d0a28faf91bb4dd296ad40504cb6561/StateMachine.png" style="max-width: 200px; align:center"/>

### Persisting errors
If the faulty DataCollector has reached the `STATE_RESTORED` state, any error occurred will be recorded to the `state` instance attribute, to be subsequently persisted to the `.state` file. The following section will explain how it is done.

#### The exponential backoff mechanism
DataCollectors save in their `state` the type raised errors and the number of occurrences for all of them. Besides, if an error is repeatedly raised, an **exponential backoff waiting mechanism** is implemented. Therefore, the time lapse between two consecutive errors will be increased each time the error appears (reducing the overhead of the Subsystem). Let's see an example:
<br><br>
<img src="https://trello-attachments.s3.amazonaws.com/59f8416b0b14bb9b15fc392c/59fe1b9ab01475d5f5a69840/e68e8eb7fe6a01ffec263690b9eb5e9b/Backoff_example.png" style="max-width: 200px; align:center"/>
***
:point_right: The backoff time doesn't grow indefinitely. The maximum value is established as `MAX_BACKOFF_SECONDS = 86400` (a day). 
***
