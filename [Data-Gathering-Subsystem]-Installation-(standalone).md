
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
$ cd ClimateChangeApp-{VERSION}/data_gathering_subsystem/
``` 


### 4. Make the install script runnable.
```
$ chmod +x install.sh
```

### 5. Run the installation script.
```
$ ./install.sh LOCALHOST_IP=xxx.xxx.xxx.xxx [SKIP_DEPLOY=false] [DATA_GATHERING_SUBSYSTEM_DEPLOY_ARGS=<args>]
```
Parameters:
- `LOCALHOST_IP`: Due to `[BUG-015]`, it is necessary to pass the host's IPv4 address as an argument to the install command.
- `SKIP_DEPLOY`: If `false`, installation will perform **deploy actions**.
> :point_right: The default value is `true`, meaning that the deploy operations will be skipped. <br>
> **NOTE**: Use this feature only for hot-swapping the Subsystem with a later release. Thus, the existing data, logs and `.state` files won`t be erased. Please, **ensure backward compatibility with the existing system**.
- `DATA_GATHERING_SUBSYSTEM_DEPLOY_ARGS`. **Expert mode**: Allows passing custom args to the `deploy.py` script. Valid ones are:
    - `-t`, `--with-tests`: Executes the Subsystem tests.
    - `-a`, `--all`: Executes all of the actions below.
    - `-u`, `--db-user`: Creates the application MongoDB user.
    - `-d`, `--drop-database`: Erases all contents in the Subsystem database.
    - `-v`, `--verify-modules`: Verifies all modules are instantiable and runnable.
    - `-r`, `--remove-files`: Removes `.log` and `.state` files, and its directories.
    - `s`, `--skip-all`: Omits deploy actions. A shortcut to this action is to only specify the `LOCALHOST_IP` parameter to the `install.sh` script.
> :point_right: The default value of the DEPLOY_ARGS is `--all --with-tests`, which is the expected behaviour in almost scenarios (i.e. clean install).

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

- The Subsystem should be running every **5 minutes**. This can be checked in 3 ways:
    * By consulting the `syslog` file (requires `sudo` privileges): <br><br>
    ```
    $ sudo cat /var/log/syslog | grep CRON
    Jan  6 12:40:01 gac2 CRON[14367]: (diego) CMD (/usr/bin/docker run --rm --name data_gathering_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state/data_gathering_subsystem:/ClimateChangeApp/state/data_gathering_subsystem diegohermida/data_gathering_subsystem:2.0)
    Jan  6 12:45:01 gac2 CRON[14529]: (diego) CMD (/usr/bin/docker run --rm --name data_gathering_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state/data_gathering_subsystem:/ClimateChangeApp/state/data_gathering_subsystem diegohermida/data_gathering_subsystem:2.0)
    Jan  6 12:50:01 gac2 CRON[15375]: (diego) CMD (/usr/bin/docker run --rm --name data_gathering_subsystem -v ~/ClimateChangeApp/log:/ClimateChangeApp/log -v ~/ClimateChangeApp/state/data_gathering_subsystem:/ClimateChangeApp/state/data_gathering_subsystem diegohermida/data_gathering_subsystem:2.0)
    ```

     * By consulting the Subsystem logs: <br><br>

    ```
    $ cd ~/ClimateChangeApp/log/data_gathering_subsystem/
    $ tail main.log
    [INFO] 06-01-2018 11:40:02.461 {main.py:30 (main) @ MainThread}: Starting Data Gathering Subsystem.
    [INFO] 06-01-2018 11:40:02.856 {main.py:81 (main) @ MainThread}: Data Gathering Subsystem has finished its execution. Total elapsed time is 0 h, 0 min and 0 s.
    [INFO] 06-01-2018 11:45:02.102 {main.py:30 (main) @ MainThread}: Starting Data Gathering Subsystem.
    [INFO] 06-01-2018 11:45:02.499 {main.py:81 (main) @ MainThread}: Data Gathering Subsystem has finished its execution. Total elapsed time is 0 h, 0 min and 0 s.
    [INFO] 06-01-2018 11:50:01.884 {main.py:30 (main) @ MainThread}: Starting Data Gathering Subsystem.
    ```

    * By the emails the user should be receiving each **5 minutes** (if the *mail client installation* step was taken): <br><br>

    ```
    You have new mail in /var/mail/diego
    $ tail -n 30 /var/mail/diego
    [INFO] 06-01-2018 11:55:03.086 {supervisor.py:76 (supervise) @ SupervisorThread}: Generating execution report.
    [INFO] 06-01-2018 11:55:03.087 {supervisor.py:151 (generate_report) @ SupervisorThread}: An execution report has been saved to "/DataGatheringSubsystem/state/supervisor.state".
    [DEBUG] 06-01-2018 11:55:03.087 {supervisor.py:152 (generate_report) @ SupervisorThread}: Execution results:
    {
        "last_execution": {
            "collected_elements": 0,
            "duration": 0.38848648499697447,
            "execution_succeeded": true,
            "inserted_elements": 0,
            "modules_executed": 10,
            "modules_failed": 0,
            "modules_succeeded": 10,
            "timestamp": "2018-01-06T11:55:03.086728Z"
        },
        "aggregated": {
            "max_duration": 165.23630770482123,
            "mean_duration": 29.638805018690455,
            "min_duration": 0.376770431175828,
            "total_collected_elements": 135778,
            "total_execution_time": 6105.593833850231,
            "total_executions": 206,
            "total_failed_executions": 0,
            "total_inserted_elements": 135778,
            "total_succeeded_executions": 206
        }
    }
    [INFO] 06-01-2018 11:55:03.087 {supervisor.py:84 (supervise) @ SupervisorThread}: Supervisor has received EXIT signal. Exiting now.
    [INFO] 06-01-2018 11:55:03.088 {main.py:81 (main) @ MainThread}: Data Gathering Subsystem has finished its execution. Total elapsed time is 0 h, 0 min and 0 s.
    ```

