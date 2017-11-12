## Introduction
As it was said in the repository's main page:
> The main purpose of this subsystem is to gather data from heterogeneous third-party data sources and convert them to JSON documents, and then store this information in a database.

This page covers how the Subsystem works, which components does it contain, and how are they related.


## Structure
In order to ease adding modules on the fly, the Subsystem is structured as described below:
``` python
DataGatheringSubsystem  # root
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
└─── ...  # other components
```
The "on the fly" mechanism recursively scans any directory under `data_modules`, importing all modules (`.py` files).