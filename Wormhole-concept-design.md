## Definition
You can find details about `Wormhole` service definition and scope in [this](https://github.com/clay-one/nursery/wiki/Wormhole-Service-Scope-Definition) document.

## Main concepts
`Wormhole` has some entities and concepts that understanding them would be a great help in order to use the service.

1. Publisher: Software that sends messages to `Wormhole`
2. Consumer: Software that receives messages from `Wormhole`
1. Route: Mapping of message publisher's input channel and consumer's output channel.
2. Message (Event??)
3. Input channel: Channel that a message publisher would use to send its messages
4. Output channel: Channel that a message consumer would use to receive its messages
5. Category: Something like message types (DeliveryNotifications, RegisterationNotification and ...)
5. Tag: When you need to deliver a message to different consumers listening in one category you can assign tags to messages and filter tags on consumers to get specific tagged messages.
The following figure is demonstrating the concepts.

![Main image](https://raw.githubusercontent.com/clay-one/nursery/master/worm-hole/docs/MainDiagram.png "Main image")

## Notes
1. Publisher doesn't need to know consumer's AppId to be able to publish message
2. Tags for an output channel may be inserted automatically after registering the channel by end user

## Tenant, Category truth matrix

Tenant value | Category Value | Meaning
:-----:| :---: | :---:
0 | 0 | Broadcast to all tenants
0 | 1 | Publish to a category in all accessible tenants
**1** | **0** | **INVALID**
1 | 1 | Publish to category in a tenant

## Main actions on routing table
1. Define
2. Update state (Suspend, Up, Down, ...)
3. Shotdown/Delete

## Authorization rules
Authorization rules are applied on the following levels:

### Send messages
1. Tenant level
2. Category level
### Receive messages
1. Tenant level
2. Category level

## Api

https://github.com/clay-one/nursery/wiki/Wormhole-API-Scheme