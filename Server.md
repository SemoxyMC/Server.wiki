# Server Resources

## Server Object
A server object represents a minecraft server that can be run using this semoxy instance.

**Server Structure**

| Field | Type | Description |
|-------|------|-------------|
|id|BSON Object ID|the unique server id|
|name|String (/[a-z_-]+/)|a unique string identifier used in permission nodes|
|allocatedRAM|Integer|the RAM that is allocated to this server on start
|dataDir|String|the working directory of the minecraft server|
|jarFile|String|the name of the jar-file in the `dataDir` to be started as the server|
|onlineStatus|Online Status|the current online status of the server|
|software|ServerSoftware|information about the server software|
|displayName|String (/[a-zA-Z0-9_\-\. ]+/)|the display name of the server that can be changed|
|port|Integer|the port this server is listening on once started|
|addons|Array[Addon]|the addons that are currently installed on this server|
|javaVersion|String|the java version that is used to run the server. Possible values can be obtained with `GET /config`|
|supports|SupportedAddons|the types of addons supported by this server|
|consoleOut|Array[String]|all lines that have been printed to the console by now|