# StaticAPIError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **string** |  | [default to undefined]
**message** | **string** |  | [default to undefined]
**extra** | **{ [key: string]: any; }** |  | [default to undefined]
**line** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { StaticAPIError } from '@pidginhost/sdk';

const instance: StaticAPIError = {
    code,
    message,
    extra,
    line,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
