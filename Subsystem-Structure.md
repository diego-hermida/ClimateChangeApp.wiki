## Introduction
This page covers how the Subsystem works, which components does it contain, and how are they related.


## Structure
In order to ease adding modules on the fly, the Subsystem is structured as described below:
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
The "on the fly" mechanism recursively scans all directories under `data_modules`, importing existing `.py` files. As a result, by adding a package under the root directory, a new module is automatically imported and executed each time the Subsystem is launched. 

<img src="https://trello-attachments.s3.amazonaws.com/59ddd5921691105c2bb9abaa/59ddd9d764dae3547963fdf6/4b6415a69d6f9aba1324b33e33ec21ff/Import_Sequence.png" style="max-width: 200px; center"/>

***
:point_right: Note that data modules and the remaining components are **totally decoupled**: Data modules are only concerned about collecting and saving data; delegating the launch, supervision and unexpected error handling tasks to the rest of the Subsystem.
***


## DataCollectors
DataCollectors are more than just an object with a bunch of attributes and methods. They are internally implemented as a **State Machine**, which governs method executions depending on the presence of errors.

### Expected execution
A normal execution, where no method fails, goes through the following transition states:
<img src="https://trello-attachments.s3.amazonaws.com/59f8416b0b14bb9b15fc392c/59fe1b9ab01475d5f5a69840/70dfeb31fba211176f3c3c9bdf313431/State_Machine_(Normal_execution).png" style="max-width: 200px; center"/>

### Abnormal execution
If an error occurs during the execution of a method, the State Machine's behaviour will depend on the current state:
<br><br>
<img src="https://trello-attachments.s3.amazonaws.com/59f8416b0b14bb9b15fc392c/59fe1b9ab01475d5f5a69840/b378582aa926bf3d4aed3aa1cc249458/State_Machine_(Abnormal_execution).png" style="max-width: 200px; center"/>
***
:point_right: Clean actions are functions that allow data modules to execute code before reaching a consistent state on failure. Note that, regardless of the current state, if clean actions fail, the `ABORTED` state is reached. <br>
To see which actions should be implemented, see [this](https://github.com/diego-hermida/DataGatheringSubsystem/wiki/Adding-a-DataCollector-module#clean-actions) section.
***
