# AdminUsersApi

All URIs are relative to *https://adjective-noun-1234.tines.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**listAdminUsers**](AdminUsersApi.md#listadminusers) | **GET** /api/v1/admin/users | List admin users |



## listAdminUsers

> ListAdminUsers200Response listAdminUsers(perPage, page, filter)

List admin users

Retrieve a list of users from the Tines tenant.

### Example

```ts
import {
  Configuration,
  AdminUsersApi,
} from '';
import type { ListAdminUsersRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AdminUsersApi(config);

  const body = {
    // number (optional)
    perPage: 56,
    // number (optional)
    page: 56,
    // 'TENANT_OWNER' (optional)
    filter: filter_example,
  } satisfies ListAdminUsersRequest;

  try {
    const data = await api.listAdminUsers(body);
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
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **filter** | `TENANT_OWNER` |  | [Optional] [Defaults to `undefined`] [Enum: TENANT_OWNER] |

### Return type

[**ListAdminUsers200Response**](ListAdminUsers200Response.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Users returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

