## Definition

## Main concepts

* **Event**: The message with which systems store their data in `BlackWhole`. The stored data is accompanied with a unique identifier which other systems could use for further queries or correlation specification actions.

* **Payload (Data)**: The actual data getting stored in `BlackWhole`. The data is immutable and has some arbitrary attributes (TTL, ACL, etc.) 

* **Correlation**: The system defines two types of correlation between stored events:
        
    * **Tight** correlation: Correlation between a new event being stored and an old event through it's unique identitfier. 
    
    * **Loose** correlation: Correlation between multiple events sharing one or more tags

* **[A]Sync Queries**:

    * **Sync** queries are refered to the type of queries that result in immediate response of the queried data from `BlackWhole`.
    
    * **Async** queries are refered to the type of queries that result in a callback notification from `BlackWhole`.
    
    In either case the returned data could be in various forms including but not limited to `Stream`, `SocketIO`, `JSON`, etc.

* **Data Immutability**: The data logged in `BlackWhole` is not updated although it could be appended to. The data could also accept multiple tags if neccessary.