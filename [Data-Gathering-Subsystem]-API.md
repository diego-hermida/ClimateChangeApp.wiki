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