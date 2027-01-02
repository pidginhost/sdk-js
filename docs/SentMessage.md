# SentMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **string** |  | [default to undefined]
**message_id** | **string** | Id of the message to this recipient in the message history. | [default to undefined]
**status** | [**SentMessageStatusEnum**](SentMessageStatusEnum.md) | An unknown message may have been sent. Check the history before you send it again.  * &#x60;queued&#x60; - queued * &#x60;failed&#x60; - failed * &#x60;unknown&#x60; - unknown | [default to undefined]

## Example

```typescript
import { SentMessage } from '@pidginhost/sdk';

const instance: SentMessage = {
    address,
    message_id,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
