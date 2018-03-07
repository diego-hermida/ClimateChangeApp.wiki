The Data Conversion Subsystem allows the developer to **configure** some parameters, either by **customising** the installation, or by **editing** the configuration files. 

## Installation
All the configurable parameters at installation can be found in [this page.](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Conversion-Subsystem%5D-Installation-(standalone))
<br><br>

## Configuration files
The Subsystem allows the developer to configure not only the parameters contained in the `.config` files, but also any implementation aspect, since it's open-source. <br>
However, **indiscriminately changing** configuration may lead into buggy code. The next sections cover which aspects are **safe to modify**.
> :point_right: Next sections assume that `/` points to the location of the Data Conversion Subsystem base package.

### Base configuration file
These files can be found at `/config`. The reason why there are 3 different `.config` files is explained [here](https://github.com/diego-hermida/DataGatheringSubsystem/wiki/Subsystem-Overview#structure). Their configurable aspects are:

|                Key                 | Explanation |
| :--------------------------------: | :---------- |
| `DATA_CONVERSION_SUBSYSTEM_VERSION` | The current Subsystem version. It should be a short, self-descriptive string (e.g. `v2.0.1-beta`). This field must have the same value as the Subsystem's *docker image* version (in `docker-compose.yml`).<br> :page_facing_up: `config.config` |
| `MAX_RECOMMENDED_DATA_CONVERTERS`  | The faster DataConverters are, the more they can be executed. If the number of data modules (i.e. number of packages under `/data_converters`) is higher than this value, the Subsystem will emit a warn message. <br>:point_right: The default value is `12`.<br> :page_facing_up: `config.config` |
| `MAX_DATA_CALLS_PER_MODULE_AND` `_EXECUTION`  | DataConverters use the Data Gathering Subsystem's API to convert data. Within a single execution, multiple API requests can be made. Note that the bigger MongoDB documents are, the lower this value should be. <br>:point_right: The default value is `25`.<br> :page_facing_up: `config.config` |
| `SUBSYSTEM_TIMEOUT`                | By default, the Subsystem should be executed **every 5 minutes** (CRON job). If the execution period is modified, this parameter also should.<br>:point_right: The default value is `270` (4 min 30 s).<br> :page_facing_up: `config.config` |
| :warning: `SUBSYSTEM_INSTANCE_ID` :warning:          | This is the ID of the Subsystem instance. If you are planning to deal with multiple Subsystem instances, please remember that this value **MUST** be **unique**. <br>:point_right: The default value is `1`.<br> :page_facing_up: `config.config` |
| `DATA_CONVERTERS_PATH`                | Absolute path to `/data_converters`.<br> :page_facing_up: `dev_config.config` |
| `ROOT_DATA_CONVERSION_SUBSYSTEM_` `FOLDER`                | Absolute path to `/`.<br> :page_facing_up: `dev_config.config` |
| `DATA_CONVERSION_SUBSYSTEM_STATE_` `FILES_ROOT_FOLDER`    | Absolute path to the **state files'** root directory. <br>:point_right: The default value is `~/ClimateCangeApp/state/data_conversion_subsystem/`.<br> :page_facing_up: `dev_config.config` |
> :point_right: The `docker_config.config` should remain untouched, unless you are planning to edit the `Dockerfile` and `docker-compose.yml` files.

### Related configuration files
Even though these files **are not** part of the Subsystem, changes in them will also affect its behaviour. These files are:
- `global_config.config` (and `dev_global_config.config` & `docker_global_config.config`).
- `log_util.config`.