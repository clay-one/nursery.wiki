## Definition
You can find details about `Wormhole` service definition and scope in [this](https://github.com/clay-one/nursery/wiki/Wormhole-Service-Scope-Definition) document.

## Main concepts
`Wormhole` has some entities and concepts that understanding them will be greate help in order to use the service.

1. Publisher: Software that send messages to `Wormhole`
2. Consumer: Software that recieving messages from `Wormhole`
1. Route: Mapping of input and output channels of some message publisher to consumers
2. Message (Event??)
3. Input channel: Channel that a message publishe will be using to send its messages.
4. Output channel
5. Category: Something like message types (DeliveryNotifications, RegisterationNotification and ...)

The following figure is demonstrating the concepts.

![Main image](https://raw.githubusercontent.com/clay-one/nursery/master/worm-hole/docs/MainDiagram.png "Main image")

