
# Requirements
The only requirements to install the API are:
- The **Docker Engine**, release `17.09.0` or higher, which can be installed from [here](https://docs.docker.com/engine/installation/).
- **docker-compose**, latest version. It is available [here](https://github.com/docker/compose/releases).
<br>


# Deploying the API (standalone)

Deploying the API is easy if the requirements are satisfied. Please read carefully these steps, since minor errors can bring down all the installation process.

### 1. Get the latest release of the API.
The latest release of the API is available from [here](https://github.com/diego-hermida/ClimateChangeApp/releases/latest).

### 2. Unpack the release content.
- If downloaded as a `.tar.gz` file:
    ```
    $ tar -xzvf ClimateChangeApp-{VERSION}.tar.gz
    ```
- If dowloaded as a `.zip` file:
    ```
    $ unzip ClimateChangeApp-{VERSION}.zip
    ```

### 3. Get into the API root directory.
```
$ cd ClimateChangeApp-{VERSION}/api/
``` 


### 4. Make the install script runnable.
```
$ chmod +x install.sh
```

### 5. Run the installation script.
```
$ ./install.sh MONGODB_IP=xxx.xxx.xxx.xxx [EXTERNAL_MONGODB_SERVER=true] [SKIP_DEPLOY=false] [RUN_API=true] [API_DEPLOY_ARGS=<args>] 
```
#### Common installations
- Clean install:
```
$ ./install.sh MONGODB_IP=xxx.xxx.xxx.xxx SKIP_DEPLOY=false
```
- Clean install + launch API:
```
$ ./install.sh MONGODB_IP=xxx.xxx.xxx.xxx SKIP_DEPLOY=false RUN_API=true
```
- Just switch code:
```
$ ./install.sh MONGODB_IP=xxx.xxx.xxx.xxx RUN_API=true
```
> This installation is useful for **bugfixes**.

The `install.sh` script provides the *sysadmin* with another build configurations, such as **adapting legacy data**, **external** MongoDB server and more. <br>
Read the upcoming section for more info.

#### Custom installations
This section is only recommended if the [Common installations](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-API---Installation-%28standalone%29/#common-installations) do not fit your deployment schema. <br>
In order to customise the installation, the API `install.sh` script has the following parameters:
- `LOCALHOST_IP`: Due to `[BUG-015]`, it is necessary to pass the host's IPv4 address as an argument to the install command.
- `EXTERNAL_MONGODB_SERVER`: If `true`, does not create a Docker MongoDB container, and binds the API to the IP of an external MongoDB server, which must be reachable. Defaults to `false`.
- `SKIP_DEPLOY`: If `false`, installation will perform **deploy actions**. Defaults to `true`.
> **NOTE**: Unlike in the [Data Gathering Subsystem](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-Installation-(standalone)#5-run-the-installation-script), using `SKIP_DEPLOY=false` won't erase anything but the API log files.
- `API_DEPLOY_ARGS`. **Expert mode**: Allows passing custom args to the `deploy.py` script. Valid ones are:
    - `--with-tests`: Executes the API tests.
    - `--all`: Executes anything but `--with-tests` and `--adapt-legacy-data`.
    - `--db-user`: Creates the API MongoDB user.
    - `--add-users`: Adds the authorized users contained in the `ClimateChangeApp/api/config/authorized_users.config` file.
    - `--remove-files`: Removes `.log` and `.state` files, and its directories.
    - `--skip-all`: Omits deploy actions. A shortcut to this action is to only specify the `MONGODB_IP` parameter to the `install.sh` script.
    - :warning: `--adapt-legacy-data`: Inserts a field in every MongoDB document to ensure that the API will serve data in a correct way. <br> **Requirements/considerations**:
        1. This actions must be invoked **only** when exists data collected by a Data Gathering Subsystem instance whose **version** is < `v2.0`.
       > :point_right: The Data Gathering Subsystem version is defined in `/data_gathering_subsystem/config/config.config` (`DATA_GATHERING_SUBSYSTEM_VERSION` key).
        2. Only the data collected by the modules under `/data_gathering_subsystem/data_modules/` will be adapted.
        3. :warning: The Data Gathering Subsystem instance with the ID defined in `/data_gathering_subsystem/config/config.config` (`SUBSYSTEM_INSTANCE_ID` key) **MUST** be stopped.
        4. After the operation succeeds, a newer version of the Data Gathering Subsystem (version >= `v2.0`) should be installed.
        5. The output should be similar to:
        ```
        [INFO] 20-02-2018 11:43:24.823 {deploy.py:124 (deploy) @ MainThread}: Adapting legacy data by inserting an "execution_id" field in all collected documents.
        [INFO] 20-02-2018 11:43:24.823 {deploy.py:133 (deploy) @ MainThread}: Adapted data will have the execution ID: 4249
        [INFO] 20-02-2018 11:43:24.824 {deploy.py:156 (deploy) @ MainThread}: Operation results:
	        - Collections with 0 elements: []
	        - Collections with all documents updated: ['module1', 'module2', 'module3']
	        - Collections with missing updated data: []
	        - Total elements: 60
	        - Updated elements: 60
	        - Success: True
        ```
        6. A **complete** install with the `--adapt-legacy-data` parameter can be performed by invoking:
        ```
        $ ./install.sh MONGODB_IP=xxx.xxx.xxx.xxx SKIP_DEPLOY=false API_DEPLOY_ARGS="--all --with-tests --adapt-legacy-data"
        ```
> :point_right: The default value of `API_DEPLOY_ARGS` is `--all --with-tests`, which is the expected behaviour in almost scenarios (i.e. complete install).

At this point, the Subsystem will:
- Initialise the MongoDB service (if .
- Perform deploy actions (if the `SKIP_DEPLOY` is `false`):
    - Erase the application database in MongoDB (if exists).
    - Create the application database user IN MongoDB (if does not exist).
    - Verify that all DataCollectors are both instantiable and runnable.
    - Remove the Subsystem log files and `.state` files, if exist.
    - Run all the tests.
- Generate a Docker image of the Subsystem.
> :point_right: If any of these actions fail, the build process will exit with a non-zero code (and fail).

After all the generated output, we should see something similar to:
```bash
...

[SUCCESS] Installation results:
- MongoDB: up
- API: built & up

```

<br>
This completes the installation process.
<br><br><br>


# Installation results

- There should be a directory `ClimateChangeApp` inside your **home** directory `~/`.
- There should be two directories inside `~/ClimateChangeApp`:
    - `data/db`
    - `log/api/`

- The Subsystem should be running inside a docker container. This can be checked in 2 ways:
    1. By invoking the following **command**:
    ```
    $ docker container ls
    CONTAINER ID        IMAGE                                             COMMAND                  CREATED              STATUS              PORTS                      NAMES
    5be6162b4d61        diegohermida/data_gathering_subsystem_api:1.0.0   "pypy3 main.py"          53 seconds ago       Up About a minute   0.0.0.0:5000->5000/tcp     data_gathering_subsystem_api
    bec993455733        mongo:latest                                      "docker-entrypoint.s…"   About a minute ago   Up About a minute   0.0.0.0:27017->27017/tcp   mongodb
    ``` 
    2. By consulting the **API logs**:
    ```
    $ cat ~/ClimateChangeApp/log/api/main.log 
    [INFO] 20-02-2018 11:55:47.032 {main.py:371 (main) @ MainThread}: Environment variable MONGODB_IP found, with value: "docker.for.mac.localhost". To override it, use --env MONGODB_IP=<IP> when invoking "docker run".
    [INFO] 20-02-2018 11:55:47.058 {main.py:380 (main) @ MainThread}: Current API version is: v1.0.0
    [INFO] 20-02-2018 11:55:47.060 {main.py:381 (main) @ MainThread}: API docs are available at: https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-API
    [INFO] 20-02-2018 11:55:47.061 {main.py:382 (main) @ MainThread}: Awaiting for incoming connections from any host on port 5000.
    ```

