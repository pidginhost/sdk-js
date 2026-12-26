# HTTPRoute

New routes use HTTP by default. Omit enable_tls on updates to keep the current listener.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** |  | [readonly] [default to undefined]
**name** | **string** |  | [default to undefined]
**namespace** | **string** |  | [optional] [default to undefined]
**hostnames** | **Array&lt;string&gt;** | List of hostnames to route (e.g., [\&quot;example.com\&quot;, \&quot;www.example.com\&quot;]) | [default to undefined]
**backend_service_name** | **string** | Name of the backend Kubernetes Service | [default to undefined]
**backend_service_port** | **number** | Port of the backend Service | [default to undefined]
**backend_namespace** | **string** | Namespace of the backend Service | [optional] [default to 'default']
**path_prefix** | **string** | Path prefix to match (default: /) | [optional] [default to '/']
**enable_tls** | **boolean** | Attach the route to the Gateway listener named https. New clusters do not have one: add it with your own certificate first, as the cluster documentation shows. | [optional] [default to undefined]
**status_ready** | **boolean** |  | [readonly] [default to undefined]
**status_message** | **string** |  | [readonly] [default to undefined]
**created** | **string** |  | [readonly] [default to undefined]
**updated** | **string** |  | [readonly] [default to undefined]

## Example

```typescript
import { HTTPRoute } from '@pidginhost/sdk';

const instance: HTTPRoute = {
    id,
    name,
    namespace,
    hostnames,
    backend_service_name,
    backend_service_port,
    backend_namespace,
    path_prefix,
    enable_tls,
    status_ready,
    status_message,
    created,
    updated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
