### Input channels
Method |  Url | Title | Model
:--- | :--- | :--- | ----
POST | api/channels/input |  Register input channel | [INPUT CHANNEL MODEL](#input-channel-model)
PUT  | api/channels/input/{channel-id} | Edit input channel |
DELETE | api/channels/input/{channel-id} | Delete input channel |
PUT | api/channels/input/{channel-id}/deactivate | Deactivate input channel |

### Output channels
Method |  Url | Title | Model
:--- | :--- | :--- | ----
POST | api/channels/output |  Register output channel | [OUTPUT CHANNEL MODEL](#output-channel-model)
PUT  | api/channels/output/{channel-id} | Edit output channel |
DELETE | api/channels/output/{channel-id} | Delete output channel |
PUT | api/channels/output/{channel-id}/deactivate | Deactivate output channel |

### Consumer management

Method |  Url | Title | Model
:--- | :--- | :---  | ---
PUT | api/consumer/{tenant-id}/deactivate | Deactivate consumer's tenant |
PUT | api/consumer/publisher-tenant/{tenant-id}/block | Block publisher's tenant |
PUT | api/consumer/publisher-app/{app-id}/block | Block publisher's app |
GET | api/consumer/publishers | Get all sources list | 


### Publish/Send messages

Method |  Url | Title | Model
:--- | :--- | :---  | ----
POST | api/message/       |  Publish message | [PUBLISH MESSAGE MODEL](#publish-message-model)


### Authorization

Method |  Url | Title | Model
:--- | :--- | :---  | ---
POST | api/authorization/rule |  Register rule | [REGISTER ACL RULE MODEL](#register-acl-rule-model)
PUT | api/authorization/rule |  Edit rule | [EDIT ACL RULE MODEL](#edit-acl-rule-model)
DELETE | api/authorization/rule/{id} |  Delete rule 

### Administrative

Method |  Url | Title | Model
:--- | :--- | :---  | ---
GET | api/publishers | Get all publishers | [GET ALL PUBLISHERS RESPONSE MODEL](#get-all-publishers-response-model)
GET | api/consumers | Get all consumers | [GET ALL CONSUMERS RESPONSE MODEL](#get-all-consumers-response-model)
GET | api/tenant/{tenant-id}/publishers | Get all tenant's publishers | 
GET | api/tenant/{tenant-id}/consumers | Get all tenant's consumers | 


### MODELS

##### INPUT CHANNEL MODEL
    {
        channelType: (i.e. push, pull, internal kafka, queue, ... ),
        url?: '', 
        topic?: '', 
        filter: {
            categories?: [ ]
        }
        
    } 

##### PUBLISH MESSAGE MODEL
    { 
        message: { }, 
        target: { tenant?, category} 
    }

##### OUTPUT CHANNEL MODEL
    {
        channelType: (i.e. push, pull, internal kafka… ),
        url?: '', 
        topic?: '', 
        filter: {
             categories: [ ], 
             tags?: [],
             sourceApps?: [ ],
             inputChannels?: []
        }
        
    } 

##### GET ALL PUBLISHERS RESPONSE MODEL
    ]
        publisher1: {
            name: "",
            channels: [ ]
        }      
    ] 
##### GET ALL CONSUMERS RESPONSE MODEL
    ]
        consumer1: {
            name: "",
            channels: [ ],
            isActive: bool
        }      
    ] 