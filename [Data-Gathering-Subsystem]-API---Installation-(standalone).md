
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
$ ./install.sh MONGODB_IP=xxx.xxx.xxx.xxx [SKIP_DEPLOY=false] [API_DEPLOY_ARGS=<args>]
```
Parameters:
- `LOCALHOST_IP`: Due to `[BUG-015]`, it is necessary to pass the host's IPv4 address as an argument to the install command.
- `SKIP_DEPLOY`: If `false`, installation will perform **deploy actions**.
> :point_right: The default value is `true`, meaning that the deploy operations will be skipped. <br>
> **NOTE**: Unlike in the [Data Gathering Subsystem](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-Installation-(standalone)#5-run-the-installation-script), using `SKIP_DEPLOY=false` won't erase anything but the API log files.
- `API_DEPLOY_ARGS`. **Expert mode**: Allows passing custom args to the `deploy.py` script. Valid ones are:
    - `--with-tests`: Executes the API tests.
    - `--all`: Executes anything but `--with-tests` and `--adapt-legacy-data`.
    - `--db-user`: Creates the API MongoDB user.
    - `--add-users`: Adds the authorized users contained in the `ClimateChangeApp/api/config/authorized_users.config` file.
    - :warning: `--adapt-legacy-data`: Inserts a field in every MongoDB document to ensure that the API will serve data in a correct way. <br> **Requirements/considerations**:
        1. This actions must be invoked **only** when exists data collected by a Data Gathering Subsystem instance whose **version** is < `v2.0`.
       > :point_right: The Data Gathering Subsystem version is defined in `/data_gathering_subsystem/config/config.config` (`DATA_GATHERING_SUBSYSTEM_VERSION` key).
        2. Only the data collected by the modules under `/data_gathering_subsystem/data_modules/` will be adapted.
        3. :warning: The Data Gathering Subsystem instance with ID defined in `/data_gathering_subsystem/config/config.config` (`SUBSYSTEM_INSTANCE_ID` key) **MUST** be stopped.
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
    - `--remove-files`: Removes `.log` and `.state` files, and its directories.
    - `--skip-all`: Omits deploy actions. A shortcut to this action is to only specify the `MONGODB_IP` parameter to the `install.sh` script.
> :point_right: The default value of `API_DEPLOY_ARGS` is `--all --with-tests`, which is the expected behaviour in almost scenarios (i.e. complete install).

At this point, the Subsystem will:
- Initialise the MongoDB service.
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
- Data Gathering Subsystem: built

```
The previous image is runnable itself via `docker run`. However, this would only execute the Subsystem **once**. In order to get periodical executions, we will use [cron](https://en.wikipedia.org/wiki/Cron). <br>

### 6. Create the cron job, which will execute the Subsystem periodically.

> :warning: This step requires `sudo` privileges. 
   
**6.1.** Install the `cron` package (if not installed):
```
$ apt-get install cron
```

**6.2.** Start the `cron` service: 
```
$ service cron start
```
**6.3.** Verify that the cron service is active:
```
$ service cron status
● cron.service - Regular background program processing daemon
   Loaded: loaded (/lib/systemd/system/cron.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2018-01-05 19:10:21 CET; 16h ago
     Docs: man:cron(8)
 Main PID: 6451 (cron)
    Tasks: 1
   Memory: 292.0K
      CPU: 7.626s
   CGroup: /system.slice/cron.service
           └─6451 /usr/sbin/cron -f
```
**6.4.** Edit the user `crontab` file:
```
$ crontab -e
```
**6.5.** Paste this content at the end of the file (and confirm changes once done):
```
*/5 * * * * /usr/bin/docker run --rm --name data_gathering_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state/data_gathering_subsystem:/ClimateChangeApp/state/data_gathering_subsystem diegohermida/data_gathering_subsystem:2.0
```
> :warning: It's vital that a **new, empty line** is the last content of the `crontab` file. If you're not sure, you'd better check it out: <br><br>
> **"Although cron requires that each entry in a crontab end  in  a  newline
   character,  neither the crontab command nor the cron daemon will detect
   this error. Instead, the crontab will appear to load normally. However,
   the  command  will  never  run.  The best choice is to ensure that your
   crontab has a blank line at the end."** (from `man crontab`).

**6.6.** Verify that the new job appears in the `crontab`:
```
$ crontab -l
# m h  dom mon dow   command
*/5 * * * * /usr/bin/docker run --rm --name data_gathering_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state/data_gathering_subsystem:/ClimateChangeApp/state/data_gathering_subsystem diegohermida/data_gathering_subsystem:2.0
```
**6.7.** **Optional**: Install a mail client, to see the execution output (even though this can be achieved by reading the contents of the log and `.state` files, inside `~/ClimateChangeApp/log` and `~/ClimateChangeApp/state/data_gathering_subsystem`, respectively).
```
$ apt-get install postfix
``` 
> :point_right: Select "**Local only**", and then, the defaults suggested until the installation has been completed. <br>
> This configuration can be changed later with the command: `sudo dpkg-reconfigure postfix`

<br>
This completes the installation process.
<br><br><br>


# Installation results

- There should be a directory `ClimateChangeApp` inside your **home** directory `~/`.
- There should be three directories inside `~/ClimateChangeApp`:
    - `data/db`
    - `log/data_gathering_subsystem/`
    - `state/data_gathering_subsystem/`

- The Subsystem should be running inside a docker container. This can be checked in 2 ways:
    1. By invoking:
    ```
    
    ``` 

