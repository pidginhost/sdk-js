# MonitoringEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** |  | [readonly] [default to undefined]
**kind** | [**MonitoringEventKindEnum**](MonitoringEventKindEnum.md) |  | [default to undefined]
**state** | [**MonitoringEventStateEnum**](MonitoringEventStateEnum.md) |  | [default to undefined]
**created** | **string** |  | [readonly] [default to undefined]
**message** | **string** |  | [readonly] [default to undefined]

## Example

```typescript
import { MonitoringEvent } from '@pidginhost/sdk';

const instance: MonitoringEvent = {
    id,
    kind,
    state,
    created,
    message,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
