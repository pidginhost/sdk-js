# HostingService

Read-only serializer for web and static hosting services.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**billing** | [**ResourceBilling**](ResourceBilling.md) |  | [readonly] [default to undefined]
**type** | **string** |  | [readonly] [default to undefined]
**panel** | **string** |  | [readonly] [default to undefined]
**operations** | **Array&lt;string&gt;** |  | [readonly] [default to undefined]
**hosting** | [**ServiceHostingStatus**](ServiceHostingStatus.md) |  | [optional] [default to undefined]
**id** | **number** |  | [readonly] [default to undefined]
**hostname** | **string** |  | [readonly] [default to undefined]
**status** | [**ServiceStatusEnum**](ServiceStatusEnum.md) |  | [readonly] [default to undefined]
**price** | **string** | Euro without TVA | [readonly] [default to undefined]
**next_invoice** | **string** |  | [readonly] [default to undefined]
**created** | **string** |  | [readonly] [default to undefined]
**billing_cycle** | **string** |  | [readonly] [default to undefined]
**package_name** | **string** |  | [readonly] [default to undefined]
**node_url** | **string** |  | [readonly] [default to undefined]
**username** | **string** |  | [readonly] [default to undefined]

## Example

```typescript
import { HostingService } from '@pidginhost/sdk';

const instance: HostingService = {
    billing,
    type,
    panel,
    operations,
    hosting,
    id,
    hostname,
    status,
    price,
    next_invoice,
    created,
    billing_cycle,
    package_name,
    node_url,
    username,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
