# DomainCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** | Domain with tld, ex: example.com | [default to undefined]
**nameservers** | **string** | List of 2-5 name-servers separated by comma. | [default to undefined]
**years** | **number** |  | [optional] [default to 1]
**contact** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | [default to undefined]
**technical** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | [default to undefined]
**admin** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | [default to undefined]
**billing** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | [default to undefined]

## Example

```typescript
import { DomainCreateRequest } from '@pidginhost/sdk';

const instance: DomainCreateRequest = {
    domain,
    nameservers,
    years,
    contact,
    technical,
    admin,
    billing,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
