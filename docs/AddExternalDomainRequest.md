# AddExternalDomainRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** | The registered domain, without a subdomain. | [default to undefined]
**ip** | **string** | IPv4 address for the zone\&#39;s default records. Leave it out to start with an empty zone. | [optional] [default to undefined]

## Example

```typescript
import { AddExternalDomainRequest } from '@pidginhost/sdk';

const instance: AddExternalDomainRequest = {
    domain,
    ip,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
