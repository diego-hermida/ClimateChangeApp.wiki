
# Prerequisites
The only requirement to install the Subsystem are: 
- The **Docker Engine**, release `17.09.0` or higher, which can be installed from [here](https://docs.docker.com/engine/installation/).
- **docker-compose**, latest version. It is available [here](https://github.com/docker/compose/releases).

# Deploying the Subsystem

In order to deploy the application, follow these steps: <br>
1. Get the latest release of the Subsystem, which is available from [here](https://github.com/diego-hermida/DataGatheringSubsystem/archive/v1.0-beta.zip) (as a `.zip` file), and from [here](https://github.com/diego-hermida/DataGatheringSubsystem/archive/v1.0-beta.tar.gz) (as a `.tar.gz` file).

2. Unpack it, with `unzip` or `tar`.

3. Get into the project root directory:
```bash
$ cd DataGatheringSubsystem-{VERSION}
``` 
4. Initialize and start the **MongoDB** service (the `-d` argument will run the service in the background):
```bash
$ docker-compose up -d mongodb
```
5.


***
:point_right: The Subsystem will be installed to the `~/DataGatheringSubsystem` directory by default. The installation destination cannot be changed in the current version.
***