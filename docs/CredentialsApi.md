# CredentialsApi

All URIs are relative to *https://adjective-noun-1234.tines.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getCredential**](CredentialsApi.md#getcredential) | **GET** /api/v1/user_credentials/{credential_id} | Get credential |
| [**listCredentials**](CredentialsApi.md#listcredentials) | **GET** /api/v1/user_credentials | List credentials |



## getCredential

> Credential getCredential(credentialId)

Get credential

Retrieve a credential.

### Example

```ts
import {
  Configuration,
  CredentialsApi,
} from '';
import type { GetCredentialRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CredentialsApi(config);

  const body = {
    // number
    credentialId: 56,
  } satisfies GetCredentialRequest;

  try {
    const data = await api.getCredential(body);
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
| **credentialId** | `number` |  | [Defaults to `undefined`] |

### Return type

[**Credential**](Credential.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Credential returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listCredentials

> ListCredentials200Response listCredentials(teamId, folderId, perPage, page, filter)

List credentials

Retrieve a list of credentials.

### Example

```ts
import {
  Configuration,
  CredentialsApi,
} from '';
import type { ListCredentialsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CredentialsApi(config);

  const body = {
    // number (optional)
    teamId: 56,
    // number (optional)
    folderId: 56,
    // number (optional)
    perPage: 56,
    // number (optional)
    page: 56,
    // 'UNUSED_IN_ACTIONS' | 'UNRESTRICTED' | 'RESTRICTED' (optional)
    filter: filter_example,
  } satisfies ListCredentialsRequest;

  try {
    const data = await api.listCredentials(body);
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
| **filter** | `UNUSED_IN_ACTIONS`, `UNRESTRICTED`, `RESTRICTED` |  | [Optional] [Defaults to `undefined`] [Enum: UNUSED_IN_ACTIONS, UNRESTRICTED, RESTRICTED] |

### Return type

[**ListCredentials200Response**](ListCredentials200Response.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Credentials returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

