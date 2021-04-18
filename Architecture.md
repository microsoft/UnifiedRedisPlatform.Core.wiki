![URP System Design](https://github.com/microsoft/UnifiedRedisPlatform.Core/blob/main/docs/System%20Design.jpg)

## Components
1. URP SDK

It’s an SDK that needs to be installed on the Client’s Application. The SDK is based on .NET Standard 2.0 so is complaint on most of the frameworks. For details about .NET Standard compatibility check this link - https://docs.microsoft.com/en-us/dotnet/standard/net-standard.
The SDK wraps all methods of StackExchange.Redis, hence all operations that teams could perform using StackExchange.Redis can be performed using the URP SDK.
When application is booted, the SDK calls the URP Service and passes the application ID, Cluster ID, and the secret App Key. In return the service sends the connection details of the Redis Caches that the SDK needs to connect for Read and Write operations. The SDK is then responsible for carrying out all the operations on the Redis database. 
In addition to the general operations, the SDK is also responsible for Automatic reties, sending usage and performance telemetry and throwing exceptions when time limit is exceeded. The configuration value for all these extra operations can be configured by the Client Application. SDK is also responsible for maintaining Geo-Replication.

2. URP Service

This is an API which maintains the list of all registered applications and connection details (Redis cache connection string) for the clusters. Calls made from URP SDK are authenticated against the App ID, Cluster ID, and the App Secret key. Based on geo-replication settings the Service either returns the lowest latency Redis Cache details or all the cache details in the Cluster.
The service is also responsible for connecting to the caches in the Cluster and collate the telemetry reports and send them to Application Insights.
The services are hosted behind an Azure Front Door which is responsible for load balancing and detecting the geographical location of the calls made from the client. This location is used for detecting the geographically closest Redis Cache in the Cluster.

3. Azure Redis Cluster

This is a group of Azure Cache for Redis where the actual cached data is stored

4. Management Console

Currently the management console is a Console App built on .NET Core which can be used by operations/administrator from each team to manage the cached keys from backend.
