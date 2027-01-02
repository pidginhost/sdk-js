# EmailMessageSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_id** | **string** |  | [default to undefined]
**recipient** | **string** |  | [default to undefined]
**status** | [**EmailMessageStatusEnum**](EmailMessageStatusEnum.md) |  | [default to undefined]
**reason** | **string** | Why the message is delayed or was not delivered. Empty otherwise. | [default to undefined]
**last_event_at** | **string** |  | [default to undefined]

## Example

```typescript
import { EmailMessageSummary } from '@pidginhost/sdk';

const instance: EmailMessageSummary = {
    message_id,
    recipient,
    status,
    reason,
    last_event_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
