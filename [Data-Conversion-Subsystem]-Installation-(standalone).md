
# Requirements
The only requirements to install the Subsystem are:
- The **Docker Engine**, release `17.09.0` or higher, which can be installed from [here](https://docs.docker.com/engine/installation/).
- **docker-compose**, latest version. It is available [here](https://github.com/docker/compose/releases).
- An OS compatible with [cron](https://en.wikipedia.org/wiki/Cron) jobs (or another mechanism that allows scheduling repetitive tasks).
<br>


# Deploying the Subsystem (standalone)

Deploying the Subsystem is easy if the requirements are satisfied. Please read carefully these steps, since minor errors can bring down all the installation process.

### 1. Get the latest release of the Subsystem.
The latest release of the Subsystem is available from [here](https://github.com/diego-hermida/ClimateChangeApp/releases/latest).

### 2. Unpack the release content.
- If downloaded as a `.tar.gz` file:
    ```
    $ tar -xzvf ClimateChangeApp-{VERSION}.tar.gz
    ```
- If dowloaded as a `.zip` file:
    ```
    $ unzip ClimateChangeApp-{VERSION}.zip
    ```

### 3. Get into the Subsystem root directory.
```
$ cd ClimateChangeApp-{VERSION}/data_conversion_subsystem/
``` 


### 4. Make the install script runnable.
```
$ chmod +x install.sh
```

### 5. Run the installation script.
```
$ install.sh API_IP=xxx.xxx.xxx.xxx POSTGRES_IP=xxx.xxx.xxx.xxx [EXTERNAL_POSTGRES_SERVER=true]
             [SKIP_DEPLOY=false]
```
#### Common installations
- Clean install:
```
$ ./install.sh API_IP=xxx.xxx.xxx.xxx POSTGRES_IP=xxx.xxx.xxx.xxx SKIP_DEPLOY=false
```
- Just switch code:
```
$ ./install.sh API_IP=xxx.xxx.xxx.xxx POSTGRES_IP=xxx.xxx.xxx.xxx
```
> :point_right: This installation is useful for switching the Subsystem's code due to (minor) **bugfixes**.

#### Custom installations
This section is only recommended if the [Common installations](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Conversion-Subsystem%5D-Installation-%28standalone%29/#common-installations) do not fit your deployment schema. <br>
In order to customise the installation, the Data Conversion Subsystem `install.sh` script has the following parameters:
- `API_IP`: IP address of the machine containing the Data Gathering Subsystem's API service.
- `POSTGRES_IP`: IP address of the machine containing the PostgreSQL service.
- `EXTERNAL_POSTGRES_SERVER`: Indicates that the PostgreSQL server is externally provided, and does not create a Docker container. <br> :point_right: Defaults to `false`.
- `SKIP_DEPLOY`: Omits all deploy steps. <br> :point_right: Defaults to `true`.
> **NOTE**: Use this feature only for hot-swapping the Subsystem with a later release. Thus, the existing data, logs and `.state` files won`t be erased. Please, **ensure backward compatibility with the existing system**.
- `DATA_CONVERSION_SUBSYSTEM_DEPLOY_ARGS`. **Expert mode**: Allows passing custom args to the `deploy.py` script. Valid ones are:
    - `--all`: Executes all of the actions below.
    - `--make_migrations`: Creates database tables from Django models.
    - `--prepare-db`: Creates the PostgreSQL user and database.
    - `--remove-files`: Removes `.log` and `.state` files, and its directories.
    - `--skip-all`: Omits deploy actions. 
    - `--verify-modules`: Verifies all modules are instantiable and runnable.
    - `--with-tests`: Executes the Subsystem tests.
<br> :point_right: Defaults to `--all --with-tests`.

At this point, the Subsystem will:
- Initialise the PostgreSQL service.
- Perform deploy actions (if `SKIP_DEPLOY` is `false`):
    - Erase the Subsystem's database in PostgreSQL (if exists) and recreate it.
    - Create the Subsystem's database user in PostgreSQL (if does not exist).
    - Create database tables for all DataConverters.
    - Verify that all DataConverters are both instantiable and runnable.
    - Remove the Subsystem log files and `.state` files, if exist.
    - Run all the tests.
- Generate a Docker image of the Subsystem.
> :point_right: If any of these actions fail, the build process will exit with a non-zero code (and fail).

After all the generated output, we should see something similar to:
```bash
...

[SUCCESS] Installation results:
- PostgreSQL: up
- Data Conversion Subsystem: built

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
*/5 * * * * /usr/bin/docker run --rm --name data_conversion_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state:/ClimateChangeApp/state diegohermida/data_conversion_subsystem:1.0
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
*/5 * * * * /usr/bin/docker run --rm --name data_conversion_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state:/ClimateChangeApp/state diegohermida/data_conversion_subsystem:1.0
```
**6.7.** **Optional**: Install a mail client, to see the execution output (even though this can be achieved by reading the contents of the log and `.state` files, inside `~/ClimateChangeApp/log/data_conversion_subsystem` and `~/ClimateChangeApp/state/data_conversion_subsystem`, respectively).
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
    - `log/data_conversion_subsystem/`
    - `state/data_conversion_subsystem/`

- The Subsystem should be running every **5 minutes**. This can be checked in 3 ways:
    * By consulting the `syslog` file (requires `sudo` privileges): <br><br>
    ```
    $ sudo cat /var/log/syslog | grep CRON
    Jan  6 12:40:01 gac2 CRON[14367]: (diego) CMD (/usr/bin/docker run --rm --name data_conversion_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state:/ClimateChangeApp/state diegohermida/data_conversion_subsystem:1.0)
    Jan  6 12:45:01 gac2 CRON[14529]: (diego) CMD (/usr/bin/docker run --rm --name data_conversion_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state:/ClimateChangeApp/state diegohermida/data_conversion_subsystem:1.0)
    Jan  6 12:50:01 gac2 CRON[15375]: (diego) CMD (/usr/bin/docker run --rm --name data_conversion_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state:/ClimateChangeApp/state diegohermida/data_conversion_subsystem:1.0)
    ```

     * By consulting the Subsystem logs: <br><br>

    ```
    $ cd ~/ClimateChangeApp/log/data_gathering_subsystem/
    $ tail -n 20 main.log
    [INFO] [DCS] [ID:1] [EXEC:N/A] 05-03-2018 10:45:02.681 {main.py:74 (main) @ MainThread}: Determining if the PostgreSQL server is up.
    [INFO] [DCS] [ID:1] [EXEC:61] 05-03-2018 10:45:02.711 {main.py:81 (main) @ MainThread}: PostgreSQL server is up and reachable.
    [INFO] [DCS] [ID:1] [EXEC:61] 05-03-2018 10:45:02.711 {main.py:88 (main) @ MainThread}: Determining if the Data Gathering Subsystem API is up.
    [DEBUG] [DCS] [ID:1] [EXEC:61] 05-03-2018 10:45:02.731 {main.py:101 (main) @ MainThread}: Data Gathering Subsystem's API is alive.
    [INFO] [DCS] [ID:1] [EXEC:61] 05-03-2018 10:45:02.732 {main.py:110 (main) @ MainThread}: Starting Data Conversion Subsystem. Execution ID is: 61
    ```

    * By the emails the user should be receiving each **5 minutes** (if the *mail client installation* step was taken): <br><br>

    ```
    You have new mail in /var/mail/diego
    $ tail -n 30 /var/mail/diego
                "current_conditions": {
                    "failure_details": {},
                    "total_executions": 61,
                    "failed_executions": 0,
                    "succeeded_executions": 61,
                    "executions_with_pending_work": 10
                },
                "historical_weather": {
                    "failure_details": {},
                    "total_executions": 61,
                    "failed_executions": 0,
                    "succeeded_executions": 61,
                    "executions_with_pending_work": 10
                }
            },
            "max_duration": 0.3620528138708323,
            "min_duration": 0.2252923189662397,
            "mean_duration": 0.2487875988943594,
            "execution_time": 15.176043532555923,
            "failed_executions": 0,
            "inserted_elements": 0,
            "converted_elements": 0,
            "elements_to_convert": 0,
            "succeeded_executions": 61,
            "subsystem_id": 1
        }
    }
    [INFO] [DCS] [ID:1] [EXEC:61] 05-03-2018 10:45:02.966 {supervisor.py:95 (supervise) @ SupervisorThread}: Supervisor has received EXIT signal. Exiting now.

    [INFO] [DCS] [ID:1] [EXEC:61] 05-03-2018 10:45:02.966 {main.py:156 (main) @ MainThread}: Data Conversion Subsystem has finished its execution. Total elapsed time is 0 h, 0 min and 0 s.
    ```

