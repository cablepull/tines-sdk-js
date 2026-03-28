# CaseFilesApi

All URIs are relative to *https://adjective-noun-1234.tines.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getCaseFileInfo**](CaseFilesApi.md#getcasefileinfo) | **GET** /api/v2/cases/{case_id}/files/{file_id}/info | Get case file metadata |



## getCaseFileInfo

> CaseFileInfo getCaseFileInfo(caseId, fileId)

Get case file metadata

Retrieve metadata for a case file attachment without downloading the file contents.

### Example

```ts
import {
  Configuration,
  CaseFilesApi,
} from '';
import type { GetCaseFileInfoRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CaseFilesApi(config);

  const body = {
    // number
    caseId: 56,
    // number
    fileId: 56,
  } satisfies GetCaseFileInfoRequest;

  try {
    const data = await api.getCaseFileInfo(body);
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
| **caseId** | `number` |  | [Defaults to `undefined`] |
| **fileId** | `number` |  | [Defaults to `undefined`] |

### Return type

[**CaseFileInfo**](CaseFileInfo.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Case file metadata returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

