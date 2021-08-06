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
|onlineStatus|OnlineStatus|the current online status of the server|
|software|ServerSoftware|information about the server software|
|displayName|String (/[a-zA-Z0-9_\-\. ]+/)|the display name of the server that can be changed|
|port|Integer|the port this server is listening on once started|
|addons|Array[Addon]|the addons that are currently installed on this server|
|javaVersion|String|the java version that is used to run the server. Possible values can be obtained with `GET /config`|
|supports|SupportedAddons|the types of addons supported by this server|
|consoleOut|Array[String]|all lines that have been printed to the console by now|
|description|Optional[String]|a short description of this server|

**OnlineStatus Enum**

|Value|Description|
|-|-|
|0|Offline|
|1|Starting|
|2|Online|
|3|Stopping|

**ServerVersion Structure**

|Field|Type|Description|
|-|-|-|
|server|String|the server software the server is running|
|majorVersion|String|the software-specific major version|
|minorVersion|String|the software-specific minor version|
|minecraftVersion|String|the minecraft version that clients can connect with|

**Addon Structure**

The addon system is currently getting refactored.

**SupportedAddons Structure**

|Field|Type|Description|
|-|-|-|
|mods|Boolean|whether this server supports mods|
|plugins|Boolean|whether this server supports plugins|

**Example Server Object**
```json
{
  "to": "do"
}
```