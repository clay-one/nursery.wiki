
We didn’t manage to find an exact wormhole-alike message broker.
The nearest alternatives to Wormhole are as follows:
- RabbitMQ
- Kafka
- NATS

Wormhole means to have a variety of input/output channels. On each channel there must be a defined category and as we designed the wormhole concept, authorization rules have to be applied to category level. 

At this level of R&D, we didn’t find a message broker which totally covers our input/output channel needs.

## A closer look at aforementioned message brokers’ features

### RabbitMQ
- Reliability: persistence, delivery acknowledgements
- Flexible routing: custom exchange type can be written as a plugin
- Clustering
- Multi-protocol
- HTTP API and browser-based UI for management and monitoring 
- Tracing
- Pluggable authentication, authorization

### Kafka
- Scalability
- Reliability: distributed, partitioned, replicated and fault tolerant
- Message guarantee (no chance of losing records committed to the log.)
- Clustering
- Producer/Consumer APIs
- Authentication: SSL or SASL
- ACL

### NATS

- Pub-Sub
- Scalability
- Clustering
- Text-based protocol
- Event streaming service
- Last/Initial value caching

#### What NATS does not provide:
- Persistence
- Transactions
- Enhanced delivery modes
- Enterprise queueing

### Redis
Redis was in mind at first, but a deeper look into what exactly it does, leads not to consider it. Despite supporting basic operations as a message broker, it lacks of powerful message routing. 
High latency in dealing with large messages is another reason to forget Redis as a message broker.



