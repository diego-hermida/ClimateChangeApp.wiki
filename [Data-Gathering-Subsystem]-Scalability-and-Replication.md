# Motivation

> Each DataCollector is executed in its own thread. When these lines were being written, the deployed Subsystem (v1.1.1) had 11 DataCollectors. Now, imagine having dozens of them: The Subsystem would be clearly overloaded and, since executions are finite, they would be timed out before all DataCollectors have ended → data loss. <br>
> To solve this issue, it is necessary to **scale** the Subsystem.

# Steps
> :point_right: This section assumes that `/` points to the location of the Data Gathering Subsystem base package.

<br>

#### 1. Ensure that all data modules (packages under `/data_modules`) have an **unique** name.
> :point_right: The Subsystem saves the data in a MongoDB collection with the **same name** as the module name. This is the reason why the module names must be **unique**, in order to avoid collisions and unexpected errors.
#### 2. :warning: **IMPORTANT**: Establish a new, **unique** `SUBSYSTEM_INSTANCE_ID`. This property can be set at the `/config/config.config` file.
> The Subsystem saves execution reports for all its instances in the same MongoDB collection (see [this section](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-Subsystem-Overview#statistics) for more info about statistics). The `_id` field on every saved document needs the `SUBSYSTEM_INSTANCE_ID` so as to ensure that each Subsystem instance only modifies its **own** data.
#### 3. [Optional]: Fine-tune the Subsystem. To do so, check it out [this page](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-Configurable-aspects). 
#### 4. **Test** the modules properly, and check that Subsystem executions are successful (or, at least, that finish gracefully).
> :point_right: Do this in the development environment, never on production!
#### 5. Follow the Subsystem installation steps (available [here](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-Installation-(standalone))), but with a few connotations:
- **Step 5**: Do **NOT** use `SKIP_DEPLOY=false`. We want to add a Subsystem instance to the existing ones, not to perform a clean-install.
- **Step 6.5**: When setting up the **CRON job**: 
    - Ensure that the container name (i.e. the `--name` argument) is **unique**.
    > :point_right: The simple way to achieve this is to append the `SUBSYSTEM_INSTANCE_ID` to the default value: `--name data_gathering_subsystem_SUBSYSTEM_INSTANCE_ID`. <br>
    > **NOTE**: This is necessary since Docker *container names* must be **unique**.
    - Append the line at the end of the current `crontab` file, rather than replacing the content with the new instance.
    - Ensure that the `crontab` file ends with a **blank line**.
#### 6. Check that the Subsystem instance is working. After the execution period, you should be seeing log files under `~/ClimateChangeApp/log/data_gathering_subsystem_<SUBSYSTEM_INSTANCE_ID>`.