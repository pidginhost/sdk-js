# StaticSite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hosting** | [**StaticHostingStatus**](StaticHostingStatus.md) |  | [default to undefined]
**domain** | **string** |  | [default to undefined]
**names** | **Array&lt;string&gt;** |  | [default to undefined]
**state** | **string** |  | [default to undefined]
**spa** | **string** |  | [default to undefined]
**spa_from_file** | **boolean** |  | [default to undefined]
**canonical** | **string** |  | [default to undefined]
**live_release** | **string** |  | [default to undefined]
**certificate_expires_at** | **string** |  | [default to undefined]

## Example

```typescript
import { StaticSite } from '@pidginhost/sdk';

const instance: StaticSite = {
    hosting,
    domain,
    names,
    state,
    spa,
    spa_from_file,
    canonical,
    live_release,
    certificate_expires_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
