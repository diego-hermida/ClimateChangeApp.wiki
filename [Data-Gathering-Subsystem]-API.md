# Motivation
The Data Gathering Subsystem API was created to allow **internal** Application components to establish communications with the Subsystem. <br>
So, keeping this in mind, this API is **not**:
- Available for external users (except the `/alive` endpoint, which has high-availability purposes).
- Multithreaded: If the API is slow, it can be replicated, but it is not intended to serve dozens of components per second.
- Ciphered: API calls require **authorization** (Bearer tokens), but not secured (SSL/TLS).

# Features

### Scalable
Since the API is *stateless* and only *reads* from the database, it can be replicated on demand.

### Well-documented
The API documentation has been made using [Swagger](https://swagger.io/), and can be accessed from [here](https://app.swaggerhub.com/apis/TFG_DiegoHermida/DataGatheringSubsystem_API/1.0.0-oas3). 

### Clear
API endpoints are descriptive and so are HTTP error codes sent in responses. <br>
Response content is lightweight: `application-json`.

### Scope-based
The API tokens have two functions:
- Ensure that each call is **authorized**.
- Ensure that a component only sees data in its **scope**.

API tokens are granted to the **Data Conversion** Subsystem instances. Each instance would have a **single** token. Thus, API tokens have a **1:1** correspondence with the Data Gathering Subsystem instance IDs. <br>
As a result, a Data Conversion Subsystem instance would only have access to data collected by a single Data Gathering Subsystem instance (the one whose `SUBSYSTEM_INSTANCE_ID` is the same as the **token scope**). This approach:
- Divides the whole data conversion work in smaller units.
- Is suitable from an architectural point of view: A Data Conversion Subsystem instance per Data Gathering Subsystem instance.
- Allows Data Conversion executions to last less, keeping a transaction open less time: **less error-prone**.


# Tokens
Tokens must be manually added into a [YAML](https://pyyaml.org/wiki/PyYAMLDocumentation) configuration file: `ClimateChangeApp/api/config/authorized_users.config`.
> :point_right: This is only relevant if you are planning to [scale](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BData-Gathering-Subsystem%5D-Scalability-and-Replication) the Data Gathering Subsystem.

### Adding a token
In order to add a token, follow these steps:
1. Add a **new user** (or multiple ones) to the `authorized_users.config` file, using the proper YAML syntax:
    ```yaml
    authorized_users:
        data_conversion_subsystem:
            token: yRQYnWzskCZUxPwaQupWkiUzKELZ49eM7oWxAQK_ZXw
            scope: 1
        <user name>:
            token: <token>
            scope: <scope>
    ```
    - `token` must be a `string`.
    - `scope` must be the value of `SUBSYSTEM_INSTANCE_ID` (available at `ClimateChangeApp/data_gathering_subsystem/config.config`) of an existing Data Gathering Subsystem instance.
2. Execute the `ClimateChangeApp/api/install.sh` script. The arguments will vary depending on the current scenario:

    a) The API service is **currently** running in another service:

        api$ ./install.sh MONGODB_IP={IP} MONGODB_EXTERNAL_SERVER=true SKIP_DEPLOY=false API_DEPLOY_ARGS="--add-users" RUN_API=true        

    - `MONGODB_IP` must be the IP of the existing MongoDB server.
    - `MONGODB_EXTERNAL_SERVER` must be `true`, so as to skip creating a MongoDB Docker container (the server is external).
    - `SKIP_DEPLOY` must be `false`, in order to allow adding custom `API_DEPLOY_ARGS`.
    - `API_DEPLOY_ARGS` must be `--all`, since adding the authorized users to MongoDB is the only deploy action. Tests will be omitted.
    - `RUN_API` must be `true`, in order to launch the API service after building the component.

    b) The API service is **stopped**, or **hasn't been created**:

        api$ ./install.sh MONGODB_IP={IP} SKIP_DEPLOY=false RUN_API={true|false}

    - `MONGODB_IP` must be the IP of the local machine.
    - `SKIP_DEPLOY` must be `false`. All deploy actions will be executed.
    - `RUN_API` can be `true` or `false`, depending on if you want the API service active or not.

> :point_right: Regardless of the current scenario, if an user already was authorized and the `install.sh` script is executed again (i.e. the same user is added), its token will **not** be modified (doing this would become a vulnerability, since every admin would be able to update the token of another users, causing **DoS**). <br><br>
> :warning: Token **revokation** feature is currently **not** implemented.
