# ExternalDomain


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  | [readonly] [default to undefined]
**status** | [**ExternalDomainStatusEnum**](ExternalDomainStatusEnum.md) |  | [readonly] [default to undefined]
**nameservers** | **Array&lt;string&gt;** | Set exactly these at the domain\&#39;s registrar. | [readonly] [default to undefined]
**txt_name** | **string** | Name of the TXT record that also proves control. | [readonly] [default to undefined]
**txt_value** | **string** | Value of that TXT record. | [readonly] [default to undefined]
**ends_at** | **string** | When the domain is dropped if nothing changes. Null when it is in use. | [readonly] [default to undefined]

## Example

```typescript
import { ExternalDomain } from '@pidginhost/sdk';

const instance: ExternalDomain = {
    domain,
    status,
    nameservers,
    txt_name,
    txt_value,
    ends_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
