# ServerMonitoringRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **boolean** | Email the account when this server stops unexpectedly or its host stops responding. Free. | [default to undefined]
**cpu_percent** | **number** | Email when CPU usage stays above this percent for 10 minutes. Null turns it off. | [optional] [default to undefined]
**ram_percent** | **number** | Email when memory usage stays above this percent for 10 minutes. Null turns it off. | [optional] [default to undefined]
**net_out_mbps** | **number** | Email when outbound traffic stays above this many Mbps for 10 minutes. Null turns it off. | [optional] [default to undefined]

## Example

```typescript
import { ServerMonitoringRequest } from '@pidginhost/sdk';

const instance: ServerMonitoringRequest = {
    enabled,
    cpu_percent,
    ram_percent,
    net_out_mbps,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
