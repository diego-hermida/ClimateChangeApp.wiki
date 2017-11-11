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

