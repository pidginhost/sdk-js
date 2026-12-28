# HostingApi

All URIs are relative to *https://www.pidginhost.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**hostingHostingChangePasswordCreate**](#hostinghostingchangepasswordcreate) | **POST** /api/hosting/hosting/{id}/change-password/ | |
|[**hostingHostingList**](#hostinghostinglist) | **GET** /api/hosting/hosting/ | |
|[**hostingHostingRetrieve**](#hostinghostingretrieve) | **GET** /api/hosting/hosting/{id}/ | |
|[**hostingHostingRevisionsRetrieve**](#hostinghostingrevisionsretrieve) | **GET** /api/hosting/hosting/{id}/revisions/ | |
|[**hostingHostingRevisionsUpdate**](#hostinghostingrevisionsupdate) | **PUT** /api/hosting/hosting/{id}/revisions/ | |
|[**hostingHostingSitesCreate**](#hostinghostingsitescreate) | **POST** /api/hosting/hosting/{id}/sites/ | |
|[**hostingHostingSitesDeploysCreate**](#hostinghostingsitesdeployscreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/deploys/ | |
|[**hostingHostingSitesDeploysRetrieve**](#hostinghostingsitesdeploysretrieve) | **GET** /api/hosting/hosting/{id}/sites/{domain}/deploys/{deploy_id}/ | |
|[**hostingHostingSitesDestroy**](#hostinghostingsitesdestroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/ | |
|[**hostingHostingSitesInventoryCreate**](#hostinghostingsitesinventorycreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/inventory/ | |
|[**hostingHostingSitesList**](#hostinghostingsiteslist) | **GET** /api/hosting/hosting/{id}/sites/ | |
|[**hostingHostingSitesNamesCreate**](#hostinghostingsitesnamescreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/names/ | |
|[**hostingHostingSitesNamesDestroy**](#hostinghostingsitesnamesdestroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/ | |
|[**hostingHostingSitesNamesList**](#hostinghostingsitesnameslist) | **GET** /api/hosting/hosting/{id}/sites/{domain}/names/ | |
|[**hostingHostingSitesNamesProveCreate**](#hostinghostingsitesnamesprovecreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/prove/ | |
|[**hostingHostingSitesPartialUpdate**](#hostinghostingsitespartialupdate) | **PATCH** /api/hosting/hosting/{id}/sites/{domain}/ | |
|[**hostingHostingSitesReleasesActivateCreate**](#hostinghostingsitesreleasesactivatecreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/activate/ | |
|[**hostingHostingSitesReleasesDestroy**](#hostinghostingsitesreleasesdestroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/ | |
|[**hostingHostingSitesReleasesList**](#hostinghostingsitesreleaseslist) | **GET** /api/hosting/hosting/{id}/sites/{domain}/releases/ | |
|[**hostingHostingSitesRetrieve**](#hostinghostingsitesretrieve) | **GET** /api/hosting/hosting/{id}/sites/{domain}/ | |
|[**hostingHostingSitesTokensCreate**](#hostinghostingsitestokenscreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | |
|[**hostingHostingSitesTokensDestroy**](#hostinghostingsitestokensdestroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/tokens/{token_id}/ | |
|[**hostingHostingSitesTokensList**](#hostinghostingsitestokenslist) | **GET** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | |
|[**hostingHostingUpgradeOptionsRetrieve**](#hostinghostingupgradeoptionsretrieve) | **GET** /api/hosting/hosting/{id}/upgrade-options/ | |
|[**hostingHostingUsageRetrieve**](#hostinghostingusageretrieve) | **GET** /api/hosting/hosting/{id}/usage/ | |

# **hostingHostingChangePasswordCreate**
> HostingChangePasswordResponse hostingHostingChangePasswordCreate(changePasswordRequest)

Change the cPanel password for this hosting service.

### Example

```typescript
import {
    HostingApi,
    Configuration,
    ChangePasswordRequest
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let id: number; //A unique integer value identifying this service. (default to undefined)
let changePasswordRequest: ChangePasswordRequest; //

const { status, data } = await apiInstance.hostingHostingChangePasswordCreate(
    id,
    changePasswordRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **changePasswordRequest** | **ChangePasswordRequest**|  | |
| **id** | [**number**] | A unique integer value identifying this service. | defaults to undefined|


### Return type

**HostingChangePasswordResponse**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingList**
> PaginatedHostingServiceList hostingHostingList()

List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let page: number; //A page number within the paginated result set. (optional) (default to undefined)
let type: 'all' | 'static' | 'web'; // (optional) (default to 'web')

const { status, data } = await apiInstance.hostingHostingList(
    page,
    type
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **page** | [**number**] | A page number within the paginated result set. | (optional) defaults to undefined|
| **type** | [**&#39;all&#39; | &#39;static&#39; | &#39;web&#39;**]**Array<&#39;all&#39; &#124; &#39;static&#39; &#124; &#39;web&#39;>** |  | (optional) defaults to 'web'|


### Return type

**PaginatedHostingServiceList**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingRetrieve**
> HostingService hostingHostingRetrieve()

List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let id: number; //A unique integer value identifying this service. (default to undefined)

const { status, data } = await apiInstance.hostingHostingRetrieve(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**number**] | A unique integer value identifying this service. | defaults to undefined|


### Return type

**HostingService**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingRevisionsRetrieve**
> StaticRevisions hostingHostingRevisionsRetrieve()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let id: number; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingRevisionsRetrieve(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticRevisions**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingRevisionsUpdate**
> StaticRevisions hostingHostingRevisionsUpdate(changeStaticRevisionsRequest)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration,
    ChangeStaticRevisionsRequest
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let id: number; // (default to undefined)
let changeStaticRevisionsRequest: ChangeStaticRevisionsRequest; //

const { status, data } = await apiInstance.hostingHostingRevisionsUpdate(
    id,
    changeStaticRevisionsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **changeStaticRevisionsRequest** | **ChangeStaticRevisionsRequest**|  | |
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticRevisions**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |
|**400** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesCreate**
> StaticSite hostingHostingSitesCreate(addStaticSiteRequest)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration,
    AddStaticSiteRequest
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let id: number; // (default to undefined)
let addStaticSiteRequest: AddStaticSiteRequest; //

const { status, data } = await apiInstance.hostingHostingSitesCreate(
    id,
    addStaticSiteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **addStaticSiteRequest** | **AddStaticSiteRequest**|  | |
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticSite**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesDeploysCreate**
> StaticTicket hostingHostingSitesDeploysCreate(openStaticDeployRequest)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration,
    OpenStaticDeployRequest
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)
let openStaticDeployRequest: OpenStaticDeployRequest; //

const { status, data } = await apiInstance.hostingHostingSitesDeploysCreate(
    domain,
    id,
    openStaticDeployRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **openStaticDeployRequest** | **OpenStaticDeployRequest**|  | |
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticTicket**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** |  |  * Cache-Control -  <br>  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesDeploysRetrieve**
> StaticDeploy hostingHostingSitesDeploysRetrieve()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let deployId: string; // (default to undefined)
let domain: string; // (default to undefined)
let id: number; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesDeploysRetrieve(
    deployId,
    domain,
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **deployId** | [**string**] |  | defaults to undefined|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticDeploy**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesDestroy**
> hostingHostingSitesDestroy()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesDestroy(
    domain,
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No response body |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesInventoryCreate**
> StaticInventory hostingHostingSitesInventoryCreate()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesInventoryCreate(
    domain,
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticInventory**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  * Cache-Control -  <br>  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesList**
> StaticSiteList hostingHostingSitesList()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let id: number; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesList(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticSiteList**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesNamesCreate**
> StaticName hostingHostingSitesNamesCreate(addStaticNameRequest)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration,
    AddStaticNameRequest
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)
let addStaticNameRequest: AddStaticNameRequest; //

const { status, data } = await apiInstance.hostingHostingSitesNamesCreate(
    domain,
    id,
    addStaticNameRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **addStaticNameRequest** | **AddStaticNameRequest**|  | |
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticName**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesNamesDestroy**
> hostingHostingSitesNamesDestroy()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)
let name: string; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesNamesDestroy(
    domain,
    id,
    name
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|
| **name** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No response body |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesNamesList**
> StaticNameList hostingHostingSitesNamesList()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesNamesList(
    domain,
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticNameList**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesNamesProveCreate**
> StaticName hostingHostingSitesNamesProveCreate()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)
let name: string; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesNamesProveCreate(
    domain,
    id,
    name
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|
| **name** | [**string**] |  | defaults to undefined|


### Return type

**StaticName**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesPartialUpdate**
> StaticSite hostingHostingSitesPartialUpdate()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration,
    PatchedUpdateStaticSiteRequest
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)
let patchedUpdateStaticSiteRequest: PatchedUpdateStaticSiteRequest; // (optional)

const { status, data } = await apiInstance.hostingHostingSitesPartialUpdate(
    domain,
    id,
    patchedUpdateStaticSiteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **patchedUpdateStaticSiteRequest** | **PatchedUpdateStaticSiteRequest**|  | |
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticSite**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesReleasesActivateCreate**
> hostingHostingSitesReleasesActivateCreate()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration,
    ActivateStaticReleaseRequest
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)
let releaseId: string; // (default to undefined)
let activateStaticReleaseRequest: ActivateStaticReleaseRequest; // (optional)

const { status, data } = await apiInstance.hostingHostingSitesReleasesActivateCreate(
    domain,
    id,
    releaseId,
    activateStaticReleaseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **activateStaticReleaseRequest** | **ActivateStaticReleaseRequest**|  | |
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|
| **releaseId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No response body |  -  |
|**409** |  |  -  |
|**503** |  |  -  |
|**400** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesReleasesDestroy**
> hostingHostingSitesReleasesDestroy()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)
let releaseId: string; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesReleasesDestroy(
    domain,
    id,
    releaseId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|
| **releaseId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No response body |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesReleasesList**
> StaticReleaseList hostingHostingSitesReleasesList()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesReleasesList(
    domain,
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticReleaseList**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesRetrieve**
> StaticSite hostingHostingSitesRetrieve()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesRetrieve(
    domain,
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticSite**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesTokensCreate**
> CreatedStaticToken hostingHostingSitesTokensCreate(createStaticTokenRequest)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration,
    CreateStaticTokenRequest
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)
let createStaticTokenRequest: CreateStaticTokenRequest; //

const { status, data } = await apiInstance.hostingHostingSitesTokensCreate(
    domain,
    id,
    createStaticTokenRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createStaticTokenRequest** | **CreateStaticTokenRequest**|  | |
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**CreatedStaticToken**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** |  |  * Cache-Control -  <br>  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesTokensDestroy**
> hostingHostingSitesTokensDestroy()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)
let tokenId: string; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesTokensDestroy(
    domain,
    id,
    tokenId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|
| **tokenId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | No response body |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingSitesTokensList**
> StaticTokenList hostingHostingSitesTokensList()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an intersection with the route\'s existing permission classes (spec §6).  Detail routes (``self.detail``) defer the role/scope check to ``has_object_permission`` so the account-scoped ``get_object`` answers 404 for foreign IDs before any role denial; every other route enforces in ``has_permission``. A detail action that never calls ``get_object`` would skip enforcement — the route probes pin the denial for each route.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let domain: string; // (default to undefined)
let id: number; // (default to undefined)

const { status, data } = await apiInstance.hostingHostingSitesTokensList(
    domain,
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] |  | defaults to undefined|
| **id** | [**number**] |  | defaults to undefined|


### Return type

**StaticTokenList**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |
|**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingUpgradeOptionsRetrieve**
> HostingUpgradeOptions hostingHostingUpgradeOptionsRetrieve()

List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let id: number; //A unique integer value identifying this service. (default to undefined)

const { status, data } = await apiInstance.hostingHostingUpgradeOptionsRetrieve(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**number**] | A unique integer value identifying this service. | defaults to undefined|


### Return type

**HostingUpgradeOptions**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |
|**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hostingHostingUsageRetrieve**
> HostingUsage hostingHostingUsageRetrieve()

List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Example

```typescript
import {
    HostingApi,
    Configuration
} from '@pidginhost/sdk';

const configuration = new Configuration();
const apiInstance = new HostingApi(configuration);

let id: number; //A unique integer value identifying this service. (default to undefined)

const { status, data } = await apiInstance.hostingHostingUsageRetrieve(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**number**] | A unique integer value identifying this service. | defaults to undefined|


### Return type

**HostingUsage**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

