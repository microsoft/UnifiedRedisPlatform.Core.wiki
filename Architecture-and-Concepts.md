# Architecture and Concepts
## Key Isolation
The major problem in using a unified Redis cache cluster for multiple applications is ensuring that the keys operated by numerous applications don't interfere with each other.
URP tackles Key isolation by introducing prefix-styled name-spacing for each key stored in the cluster. Each onboarded application is registered with a unique moniker (generally 3 or 4 letters long). For every Key added by the application in the cluster, it gets prefixed with this unique moniker.
Individual applications do not need to change their application code to add the prefix; URP SDK will automatically add them for all operations.

## Cluster Hierarchy
The concept of Cluster refers to a virtual group of Azure Cache for Redis, which may be spread across multiple regions for disaster recovery and reducing regional latency. Generally, a central team at the organization level manages the Cluster.
An organization may choose to maintain multiple clusters in extreme scenarios (massive data or extreme client load) or getting higher throughput. We recommend keeping at least 2 Clusters in an organization – one for Production and the other for Pre-Production (with a significant lower tier).

## Geo-Replication
When multiple Azure Cache for Redis is present in a single cluster, the URP service will decide the Read region based on the Cache geographically closest to the Client Application's Location. The client application can also choose to configure the Location while configuring the SDK. In case the client application doesn't provide the prefered Location, the URP service can auto-detect the closes Location.
For write/update/delete operations, the client applications can either operate in the primary region or configure the SDK to geo-replicate the changes. If geo-replication is enabled, the SDK will perform the changes in all the Redis Caches present in the Cluster.
A downside of this is that the operation won't be completed until all the regions are updated. Hence, there is be performance penalty associated with Geo-Replication for Update and Delete operations.
