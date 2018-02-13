# Structure
The Data Gathering Subsystem is structured as described below:
``` python
data_gathering_subsystem  # root directory
└─── config
      │ config.config
      │ dev_config.config
      └ docker_config.config
└─── data_collector
└─── data_modules
│   └─── first_module   # module package
│         │ first_module.config  # module configuration
│         └ first_module.py      # module implementation
│      ...
│   └─── last_module
│         │ last_module.config
│         └ last_module.py
└─── doc
└─── supervisor
└─── test
│ deploy.py
│ Dockerfile
│ install.sh
└ main.py
```
- **/config**: Contains the Subsystem configuration.
    - `dev_config.config`: Configuration for the development environment (typically, local filepaths).
    - `docker_config.config`: Configuration for the docker environment (typically, container filepaths).
    - `config.config`: Configuration that is environment-independent.
> :point_right: The `dev_config.config` and `docker_config.config` files should contain the same keys with different values. Configuration which can be used in all environments should be placed in the `config.config` file.
- **/data_collector**: Contains the implementation of the base DataCollector class.
- **/data_modules**: All data modules **MUST** be placed under this directory, since the Subsystem uses an "on the fly" mechanism that recursively scans all directories under this directory, importing their DataCollectors. As a result, if a new package is added under the `data_modules` directory, a new module will be automatically imported and executed each time the Subsystem is launched. 
> :point_right: Note that data modules and the remaining components are **totally decoupled**: Data modules should only be concerned about collecting and saving data, since the Subsystem handles errors and automates executions.
- **/doc**: Contains the DataCollector package template, among others.
- **/supervisor**: Contains the implementation of the Supervisor class.
- **/test**: Contains all the Subsystem tests.
> :point_right: DataCollector tests should be placed under `/test/data_modules/<module name>`.
- **/deploy.py**: Defines the deployment actions, which will be executed when building the *docker image*.
- **/Dockerfile**: Establishes the actions to build the *docker image*.
- **/install.sh**: Shell script which eases the installation process. For more info about the installation process, click [here](https://github.com/diego-hermida/DataGatheringSubsystem/wiki/Installation).
- **/main.py**: Entrypoint of the Subsystem.

# Features
Once the Subsystem structure has been explained, this section will cover its features, ordered by relevance:

## API
The Data Gathering Subsystem **internal** API is designed to provide an unified interface to external components. <br>
To avoid lengthening this section too much, all the aspects related to the API have been detailed [here]().



## Automatic execution flow and error handling
DataCollectors are the "living" components of the Subsystem: they interact with external data sources, perform actions if certain conditions are met... <br>
As it was said before, the Subsystem handles errors and invokes the DataCollector methods in proper order. To do so, the following mechanisms are implemented:
- The State Machine mechanism.
- The exponential backoff mechanism.

### The State Machine mechanism
DataCollectors are more than just an object with a bunch of attributes and methods. They are internally implemented as a **State Machine**, which governs the DataCollector execution. The Subsystem considers two types of executions:
- **Expected**: No exceptions are raised.
- **Unexpected**: An exception is raised in some method.
The first type of executions always reach the `FINISHED` transition state, while the second ones reach the `ABORTED` state. Specifically, the transition states (and the methods that allow transitions) are:
<img src="https://trello-attachments.s3.amazonaws.com/5a42b226be0a4d309f6c2d43/5a4ca975d690e5f027aeefbc/3d0a28faf91bb4dd296ad40504cb6561/StateMachine.png" style="max-width: 200px; align:center"/>

### The exponential backoff mechanism
If the faulty DataCollector has reached the `STATE_RESTORED` state, any error occurred will be recorded to the `state` instance attribute, to be subsequently persisted to the `.state` file. <br>
DataCollectors save in their `state` the type of raised errors and the number of occurrences for all of them. Besides, if an error is repeatedly raised, an **exponential backoff waiting mechanism** is implemented. Therefore, the time lapse between two consecutive errors will be increased each time the error appears (reducing the overhead of the Subsystem). Let's see an example:
<br><br>
<img src="https://trello-attachments.s3.amazonaws.com/59f8416b0b14bb9b15fc392c/59fe1b9ab01475d5f5a69840/e68e8eb7fe6a01ffec263690b9eb5e9b/Backoff_example.png" style="max-width: 200px; align:center"/>
> :point_right: The backoff time doesn't grow indefinitely. The maximum value is established as `MAX_BACKOFF_SECONDS = 86400` (a day). 

## Logs by email
The Subsystem generates a log file per DataCollector. In addiction, other components also generate logs: Main and Supervisor. <br>
The log utility uses the `logging.handlers.RotatingFileHandler` to write records to log files. Each file has a maximum size, and a maximum number of log files per module are allowed. When the oldest file is overridden, its contents are lost (and we don't want that, since log records may contain useful debug info). To avoid this situation, the oldest log file is sent by email before being overridden.