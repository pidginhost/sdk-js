# EmailSendResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_id** | **string** | Id of the message to the first recipient. | [default to undefined]
**queued_at** | **string** |  | [default to undefined]
**status** | [**EmailSendResponseStatusEnum**](EmailSendResponseStatusEnum.md) | Partial means that some recipients were refused. See messages.  * &#x60;queued&#x60; - queued * &#x60;partial&#x60; - partial | [default to undefined]
**messages** | [**Array&lt;SentMessage&gt;**](SentMessage.md) |  | [default to undefined]

## Example

```typescript
import { EmailSendResponse } from '@pidginhost/sdk';

const instance: EmailSendResponse = {
    message_id,
    queued_at,
    status,
    messages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
