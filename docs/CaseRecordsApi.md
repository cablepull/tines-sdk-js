# CaseRecordsApi

All URIs are relative to *https://adjective-noun-1234.tines.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createCaseRecordLink**](CaseRecordsApi.md#createcaserecordlinkoperation) | **POST** /api/v2/cases/{case_id}/records | Attach record to case |
| [**listCaseRecords**](CaseRecordsApi.md#listcaserecords) | **GET** /api/v2/cases/{case_id}/records | List case records |



## createCaseRecordLink

> CaseRecordLinkResponse createCaseRecordLink(caseId, createCaseRecordLinkRequest)

Attach record to case

Add an existing record to a case.

### Example

```ts
import {
  Configuration,
  CaseRecordsApi,
} from '';
import type { CreateCaseRecordLinkOperationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CaseRecordsApi(config);

  const body = {
    // number
    caseId: 56,
    // CreateCaseRecordLinkRequest
    createCaseRecordLinkRequest: ...,
  } satisfies CreateCaseRecordLinkOperationRequest;

  try {
    const data = await api.createCaseRecordLink(body);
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
| **createCaseRecordLinkRequest** | [CreateCaseRecordLinkRequest](CreateCaseRecordLinkRequest.md) |  | |

### Return type

[**CaseRecordLinkResponse**](CaseRecordLinkResponse.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Record attached to case successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listCaseRecords

> CaseRecordsResponse listCaseRecords(caseId, perPage, page)

List case records

Retrieve a list of records attached to a case.

### Example

```ts
import {
  Configuration,
  CaseRecordsApi,
} from '';
import type { ListCaseRecordsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CaseRecordsApi(config);

  const body = {
    // number
    caseId: 56,
    // number (optional)
    perPage: 56,
    // number (optional)
    page: 56,
  } satisfies ListCaseRecordsRequest;

  try {
    const data = await api.listCaseRecords(body);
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
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |

### Return type

[**CaseRecordsResponse**](CaseRecordsResponse.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Case records returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

