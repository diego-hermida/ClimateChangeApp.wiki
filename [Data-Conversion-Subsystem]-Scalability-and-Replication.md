# Motivation

> Each DataConverter is executed in its own thread. When these lines were being written, the deployed Subsystem (v1.0.1) had 11 DataConverters. Now, imagine having dozens of them: The Subsystem would be clearly overloaded and, since executions are finite, they would be timed out before all DataConverters have ended → no data conversion. <br>
> To solve this issue, it is necessary to **scale** the Subsystem.

# Steps
> :point_right: This section assumes that `/` points to the location of the Data Conversion Subsystem base package.

<br>

#### 1. Ensure that all DataConverters (packages under `/data_converters`) have its own Django model class in `/data/models.py`.
> :point_right: When deploying the Subsystem, Django models will generate database tables.
#### 2. :warning: **IMPORTANT**: Establish a new, **unique** `SUBSYSTEM_INSTANCE_ID`. This property can be set at the `/config/config.config` file.
> The Subsystem saves execution reports for all its instances in the same PostgreSQL table. The `SUBSYSTEM_INSTANCE_ID` acts as the **primary key** for each row, and every Subsystem instance does only modify its own row.
#### 3. [Optional]: Fine-tune the Subsystem. To do so, check it out [this page](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Conversion-Subsystem%5D-Configurable-aspects). 
#### 4. **Test** the modules properly, and check that Subsystem executions are successful (or, at least, that finish gracefully).
> :point_right: Do this in the development environment, never on production!
#### 5. Follow the Subsystem installation steps (available [here](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Conversion-Subsystem%5D-Installation-(standalone))), but with a few connotations:
- Invoke the `install.sh` script as follows:
``` bash
$ install.sh API_IP=<IP> POSTGRES_IP=<IP> EXTERNAL_POSTGRES_SERVER=true SKIP_DEPLOY=false DATA_CONVERSION_SUBSYSTEM_DEPLOY_ARGS="--make-migrations --verify-modules"
```
> :warning: Using a distinct deploy configuration may affect the other Subsystem instances.
- **Step 6.5**: When setting up the **CRON job**: 
    - Ensure that the container name (i.e. the `--name` argument) is **unique**.
    > :point_right: The simplest way to achieve this is to append the `SUBSYSTEM_INSTANCE_ID` to the default value: `--name data_conversion_subsystem_SUBSYSTEM_INSTANCE_ID`. <br>
    > **NOTE**: This is necessary since Docker *container names* must be **unique**.
    - Append the line at the end of the current `crontab` file, rather than replacing the content with the new instance.
    - Ensure that the `crontab` file ends with a **blank line**.
#### 6. Check that the Subsystem instance is working. After the execution period, you should be seeing log files under `~/ClimateChangeApp/log/data_conversion_subsystem_<SUBSYSTEM_INSTANCE_ID>`.