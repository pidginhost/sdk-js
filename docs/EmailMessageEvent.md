# EmailMessageEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**EmailMessageStatusEnum**](EmailMessageStatusEnum.md) |  | [default to undefined]
**time** | **string** |  | [default to undefined]
**bounce_type** | **string** |  | [readonly] [default to undefined]
**classification** | **string** |  | [readonly] [default to undefined]
**response_code** | **number** |  | [readonly] [default to undefined]
**response_text** | **string** |  | [readonly] [default to undefined]

## Example

```typescript
import { EmailMessageEvent } from '@pidginhost/sdk';

const instance: EmailMessageEvent = {
    status,
    time,
    bounce_type,
    classification,
    response_code,
    response_text,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
