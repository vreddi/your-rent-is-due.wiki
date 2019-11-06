Represents the item that needs to be tracked by the user. This could be a subscription or any bill that occurs at a fixed frequency.

# Schema
| Property               | Type              | Description                                                                        |
|------------------------|-------------------|------------------------------------------------------------------------------------|
| _id                    | GUID              | Unique identifier for the tracking item.                                           |
| title                  | String            | Name of the tracking item.                                                         |
| amount                 | Number            | Bill/Fee amount related to the tracking item's recurring payment.                  |
| link                   | String            | Link that redirects to the tracking item's related page.                           |
| autoPaySet             | Boolean           | Identifies if auto-pay is set for the tracking item.                               |
| image                  | Image             | Base64 encoding of the tracking item image.                                        |
| reccuringDate          | DateTime          | Date indicating the recurring payment due date.                                    |
| userId                 | GUID              | Unique identifier of the user associated with this tracking item.                  |
| subscriptionTemplateId | GUID              | Unique identifier of the subscription template associated with this tracking item. |
| frequency              | [FrequencyEnumType](https://github.com/vreddi/your-rent-is-due/wiki/FrequencyEnumType) | Value indicating the frequency of the payment due date.                            |
| type                   | [TypeEnumType](https://github.com/vreddi/your-rent-is-due/wiki/TypeEnumType)      | Value indicating the type of the tracking item.                                    |