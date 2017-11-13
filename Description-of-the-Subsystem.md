## Introduction
As it was said in the repository's main page:
> The main purpose of this subsystem is to gather data from heterogeneous third-party data sources and convert them to JSON documents, and then store this information in a database.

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
***
:point_right: Note that data modules and the rest of the components are **totally decoupled**: Data modules are only concerned about collecting and saving data; delegating the launch, supervision and unexpected error handling tasks to the rest of the Subsystem.
***