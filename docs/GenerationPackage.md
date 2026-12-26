# GenerationPackage

A server package priced for one hardware generation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** |  | [default to undefined]
**slug** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**cpu** | **number** |  | [default to undefined]
**ram** | **number** | Memory, in GB. | [default to undefined]
**disk_size** | **number** | Disk size, in GB. | [default to undefined]
**traffic** | **number** | Included monthly traffic, in TB. | [default to undefined]
**price** | **string** |  | [default to undefined]
**price_per_hour** | **string** |  | [default to undefined]

## Example

```typescript
import { GenerationPackage } from '@pidginhost/sdk';

const instance: GenerationPackage = {
    id,
    slug,
    name,
    cpu,
    ram,
    disk_size,
    traffic,
    price,
    price_per_hour,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
