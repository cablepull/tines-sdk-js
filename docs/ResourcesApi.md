# ResourcesApi

All URIs are relative to *https://adjective-noun-1234.tines.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getResource**](ResourcesApi.md#getresource) | **GET** /api/v1/global_resources/{resource_id} | Get resource |
| [**listResources**](ResourcesApi.md#listresources) | **GET** /api/v1/global_resources | List resources |



## getResource

> Resource getResource(resourceId, typedValue)

Get resource

Retrieve a resource.

### Example

```ts
import {
  Configuration,
  ResourcesApi,
} from '';
import type { GetResourceRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ResourcesApi(config);

  const body = {
    // number
    resourceId: 56,
    // boolean | Return properly typed JSON values instead of strings where applicable. (optional)
    typedValue: true,
  } satisfies GetResourceRequest;

  try {
    const data = await api.getResource(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **resourceId** | `number` |  | [Defaults to `undefined`] |
| **typedValue** | `boolean` | Return properly typed JSON values instead of strings where applicable. | [Optional] [Defaults to `false`] |

### Return type

[**Resource**](Resource.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Resource returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listResources

> ListResources200Response listResources(teamId, folderId, perPage, page, filter, includeReferencingActionIds, typedValue)

List resources

Retrieve a list of resources.

### Example

```ts
import {
  Configuration,
  ResourcesApi,
} from '';
import type { ListResourcesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ResourcesApi(config);

  const body = {
    // number (optional)
    teamId: 56,
    // number (optional)
    folderId: 56,
    // number (optional)
    perPage: 56,
    // number (optional)
    page: 56,
    // 'UNUSED_IN_ACTIONS' (optional)
    filter: filter_example,
    // boolean (optional)
    includeReferencingActionIds: true,
    // boolean | Return properly typed JSON values instead of strings where applicable. (optional)
    typedValue: true,
  } satisfies ListResourcesRequest;

  try {
    const data = await api.listResources(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **teamId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **folderId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **filter** | `UNUSED_IN_ACTIONS` |  | [Optional] [Defaults to `undefined`] [Enum: UNUSED_IN_ACTIONS] |
| **includeReferencingActionIds** | `boolean` |  | [Optional] [Defaults to `true`] |
| **typedValue** | `boolean` | Return properly typed JSON values instead of strings where applicable. | [Optional] [Defaults to `false`] |

### Return type

[**ListResources200Response**](ListResources200Response.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Resources returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

