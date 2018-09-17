## Definition

## Main concepts

* **Tenant**: Tenants are the users of `BlackWhole`. They add data to it via specific mechanisms or query the system for a specific set of data. Each tenant might have more than one application interacting with `BlackWhole`.

* **Event**: The message with which tenants store their data in `BlackWhole`. The stored data is accompanied with a unique identifier which other systems could use for further queries or correlation specification actions.

* **Payload (Data)**: The actual data getting stored in `BlackWhole`. The data is immutable and has some optional arbitrary attributes (TTL, ACL, tag, etc.) 

* **Tag**: Additional user-specific attribute[s]. Systems could add multiple tags to an input event for further queries. Events with similiar tags are also considered loosly correlated.

* **Correlation**: The system defines two types of correlation between stored events:
        
    * **Tight** correlation: Correlation between a new event being stored and an old event through it's unique identitfier. 
    
    * **Loose** correlation: Correlation between multiple events sharing one or more tags

* **[A]Sync Queries**:

    * **Sync** queries are refered to the type of queries that result in immediate response dataset from `BlackWhole`.
    
    * **Async** queries are refered to the type of queries that result in a callback notification containing the result dataset from `BlackWhole`.
    
    In either case the returned data could be in various forms including but not limited to `Stream`, `SocketIO`, `JSON`, etc.

* **Data Immutability**: The data logged in `BlackWhole` is not updatable although it could be appended to. The data could also accept multiple tags if neccessary.