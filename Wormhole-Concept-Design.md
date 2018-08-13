## Definition
You can find details about `Wormhole` service definition and scope in [this](https://github.com/clay-one/nursery/wiki/Wormhole-Service-Scope-Definition) document.

## Main concepts
`Wormhole` has some entities and concepts that understanding them will be greate help in order to use the service.

1. Publisher: Software that send messages to `Wormhole`
2. Consumer: Software that recieving messages from `Wormhole`
1. Route: Mapping of input and output channels of some message publisher to consumers
2. Message (Event??)
3. Input channel: Channel that a message publisher will be using to send its messages
4. Output channel: Channel that a message consumer will be using to receive its messages
5. Category: Something like message types (DeliveryNotifications, RegisterationNotification and ...)

The following figure is demonstrating the concepts.

![Main image](https://raw.githubusercontent.com/clay-one/nursery/master/worm-hole/docs/MainDiagram.png "Main image")

## Notes
1. Publisher does not need to know consumer AppId in order to being able to publish messsage

## Tenant, Category truth matrix

Tenant value | Category Value | Meaning
:-----:| :---: | :---:
0 | 0 | Broadcast to all tenants
0 | 1 | Publish to a category in all accessable tenants
**1** | **0** | **INVALID**
1 | 1 | Publish to category in a tenant

## Main actions on routing table
1. Define
2. Update state (Suspend, Up, Down, ...)
3. Shotdown/Delete

## Api

### Input channels
Method |  Url | Title | Model
:---: | :---: | :---: | ----
POST | api/channels/output |  Register output channel | [INPUT CHANNEL MODEL](#INPUT-CHANNEL-MODEL)

#### INPUT CHANNEL MODEL
    {
        channelType: (i.e.  push, internal kafka… ),
        url?: ‘  ‘, 
        topic?: ‘  ‘, 
        category: [ ], 
        sourceApps: [ ] 
    } 
### Output channels
### Publish/Send messages

Method |  Url | Title | Model
:---: | :---: | :---:  | ---
POST | api/message/ |  Publish message | [PUBLISH MESSAGE MODEL](#PUBLISH-MESSAGE-MODEL)

#### PUBLISH MESSAGE MODEL
    { 
        message: { }, 
        target: { tenant?, category} 
    }