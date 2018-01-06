
# Prerequisites
The only requirement to install the Subsystem are: 
- The **Docker Engine**, release `17.09.0` or higher, which can be installed from [here](https://docs.docker.com/engine/installation/).
- **docker-compose**, latest version. It is available [here](https://github.com/docker/compose/releases).

# Deploying the Subsystem

In order to deploy the Subsystem, follow these steps: <br><br>

**1.** Get the latest release of the Subsystem, which is available from:
  - [here](https://github.com/diego-hermida/DataGatheringSubsystem/archive/v1.0-beta.zip) (as a `.zip` file) 
  - [here](https://github.com/diego-hermida/DataGatheringSubsystem/archive/v1.0-beta.tar.gz) (as a `.tar.gz` file).

 **2.** Unpack it, with `unzip` or `tar`.

 **3.** Get into the project root directory:
```bash
$ cd DataGatheringSubsystem-{VERSION}
``` 
 **4.** Initialize and start the **MongoDB** service (the `-d` argument will run the service in the background):
```bash
$ docker-compose up -d mongodb
```
We can verify that the MongoDB service is available by entering:
```bash
$ docker container list
CONTAINER ID    IMAGE           COMMAND                   CREATED       STATUS       PORTS                       NAMES
05b8e0bf3e36    mongo:latest    "docker-entrypoint..."    3 secs ago    Up 5 secs    0.0.0.0:27017->27017/tcp    mongodb
```
 **5.** Build the Subsystem service. It is necessary to :
> :warning: Due to `[BUG-015]`, it is necessary to pass the host's IPv4 as an argument (`LOCALHOST_IP`) to the build command.
```bash
$ docker-compose build --build-arg LOCALHOST_IP={IP} subsystem
```
At this point, the Subsystem will:
- Generate a Docker image of the Subsystem.
- Perform deploy actions:
    - Erase the application database in MongoDB (if exists).
    - Create the application database user IN MongoDB (if does not exist).
    - Verify that all DataCollectors are both instantiable and runnable.
    - Remove the Subsystem log files and `.state` files, if exist.
- Run all the tests.
> :point_right: If any of these actions fail, the build process will exit with a non-zero code (and fail).

After all the generated output, we should see something similar to:
```bash
...

Successfully built 435beb387756
Successfully tagged diegohermida/data_gathering_subsystem:{VERSION}
```
The previous image is runnable itself via `docker run ...`. However, this would only execute the Subsystem **once**. In order to get periodical executions, we will use [cron](https://en.wikipedia.org/wiki/Cron).

**6.** Create the cron job, which will execute the Subsystem periodically:


***
:point_right: The Subsystem will be installed to the `~/DataGatheringSubsystem` directory by default. The installation destination cannot be changed in the current version.
***

