The Data Gathering Subsystem allows the developer to **configure** some parameters, either by **customising** the installation, or by **editing** the configuration files. 

## Installation
All the configurable parameters at installation can be found in [this page.](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-Installation-(standalone))
<br><br>

## Configuration files
The Subsystem allows the developer to configure not only the parameters contained in the `.config` files, but also any implementation aspect, since it's open-source. <br>
However, **indiscriminately changing** configuration may lead into buggy code. The next sections cover which aspects are **safe to modify**.
> :point_right: Next sections assume that `/` points to the location of the Data Gathering Subsystem base package.

### Base configuration file
These files can be found at `/config`. The reason why there are 3 different `.config` files is explained [here](https://github.com/diego-hermida/DataGatheringSubsystem/wiki/Subsystem-Overview#structure). Their configurable aspects are:

|                Key                 | Explanation |
| :--------------------------------: | :---------- |
| `DATA_GATHERING_SUBSYSTEM_VERSION` | The current Subsystem version. It should be a short, self-descriptive string (e.g. `v2.0.1-beta`). This field must have the same value as the Subsystem's *docker image* version (in `docker-compose.yml`).<br> :page_facing_up: `config.config` |
| `MAX_RECOMMENDED_DATA_COLLECTORS`  | The faster DataCollectors are, the more they can be executed. If the number of data modules (i.e. number of packages under `/data_modules`) is higher than this value, the Subsystem will emit a warn message. <br>:point_right: The default value is `12`.<br> :page_facing_up: `config.config` |
| `SUBSYSTEM_TIMEOUT`                | By default, the Subsystem should be executed **every 5 minutes** (CRON job). If the execution period is modified, this parameter also should.<br>:point_right: The default value is `270` (4 min 30 s).<br> :page_facing_up: `config.config` |
| :warning: `SUBSYSTEM_INSTANCE_ID` :warning:          | This is the ID of the Subsystem instance. If you are planning to deal with multiple Subsystem instances, please remember that this value **MUST** be **unique**. <br>:point_right: The default value is `1`.<br> :page_facing_up: `config.config` |
| `DATA_MODULES_PATH`                | Absolute path to `/data_modules`.<br> :page_facing_up: `dev_config.config` |
| `ROOT_DATA_GATHERING_SUBSYSTEM_` `FOLDER`                | Absolute path to `/`.<br> :page_facing_up: `dev_config.config` |
| `DATA_GATHERING_SUBSYSTEM_STATE_` `FILES_ROOT_FOLDER`    | Absolute path to the **state files'** root directory. <br>:point_right: The default value is `~/ClimateChangeApp/state/data_gathering_subsystem/`.<br> :page_facing_up: `dev_config.config` |
> :point_right: The `docker_config.config` should remain untouched, unless you are planning to edit the `Dockerfile` and `docker-compose.yml` files.

### Deploy configuration file
This file configures **MongoDB indexes**. <br>
The Data Conversion Subsystem uses the `/data/<module>` API endpoint with **paged queries** in order to access data gathered by the Data Gathering Subsystem. In order to ensure that recent data has a greater `_id` field than previous data, the standard [`bson.ObjectId`](https://docs.mongodb.com/manual/reference/method/ObjectId/) is used. <br>
However, many modules update their data making comparisons against some document fields (distinct to the `_id` field). Database indexes **optimise** search and insertion operations. <br>

#### File structure
The `/deploy.config` file is a YAML file, with a single field `MONGODB_INDEXES`:
```yaml
MONGODB_INDEXES:
    air_pollution:
        keys:
          - time_utc: -1
          - station_id: 1
        unique: true
    country_indicators:
        keys:
          - year: -1
          - country_id: 1
          - indicator: 1
        unique: true
    ...
```
Features:
- Allows making indexes on **multiple fields**.
- Allows making indexes with `unique` restrictions.
- Index names are automatically generated, but can also be specified by the key `name`.

In order to add a new index, use the following structure:
```yaml
MONGODB_INDEXES:
   <module_name>:
      keys:
        - <key1>: <order>
        ...
        - <keyN>: <order>
     [unique: true]
     [name: <index_name>]
```
Where:
- `module_name` is the name of the DataCollector module (`/data_modules/<module_name>`).
- `keys` contains the index fields.
    - Each **key** has an `order` value, which must be one of the values recognised by the [`pymongo`](https://api.mongodb.com/python/current/api/pymongo/collection.html#pymongo.collection.Collection.create_index) driver. For more info about index types, check the [MongoDB documentation](https://docs.mongodb.com/manual/indexes/#index-types).
- `unique: true` will add an uniqueness restriction on the index.
- The `name` key allows to specify an index name. If this field is not set, the Data Gathering Subsystem will **automatically provide** an index name, with the following structure: `<module_name>__index_on__<key1>__...__<keyN>`.

> :point_right: Database indexes will be generated at deployment time, when executing the [`install.sh`](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-Installation-(standalone)#custom-installations) script. 

### Related configuration files
Even though these files **are not** part of the Subsystem, changes in them will also affect its behaviour. These files are:
- `global_config.config` (and `dev_global_config.config` & `docker_global_config.config`).
- `log_util.config`.