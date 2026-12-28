# StaticRelease


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**size** | **number** |  | [default to undefined]
**note** | **string** |  | [default to undefined]
**live** | **boolean** |  | [default to undefined]
**stored_bytes** | **number** | Space an earlier version takes by itself. Null when the panel does not report it. | [default to undefined]
**incomplete** | **boolean** |  | [default to undefined]

## Example

```typescript
import { StaticRelease } from '@pidginhost/sdk';

const instance: StaticRelease = {
    id,
    created_at,
    size,
    note,
    live,
    stored_bytes,
    incomplete,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
