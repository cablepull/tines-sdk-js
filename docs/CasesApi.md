# CasesApi

All URIs are relative to *https://adjective-noun-1234.tines.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createCase**](CasesApi.md#createcase) | **POST** /api/v2/cases | Create case |
| [**getCase**](CasesApi.md#getcase) | **GET** /api/v2/cases/{case_id} | Get case |
| [**listCases**](CasesApi.md#listcasesoperation) | **GET** /api/v2/cases | List cases |
| [**updateCase**](CasesApi.md#updatecase) | **PUT** /api/v2/cases/{case_id} | Update case |



## createCase

> Case createCase(caseCreateRequest)

Create case

Create a case.

### Example

```ts
import {
  Configuration,
  CasesApi,
} from '';
import type { CreateCaseRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CasesApi(config);

  const body = {
    // CaseCreateRequest
    caseCreateRequest: ...,
  } satisfies CreateCaseRequest;

  try {
    const data = await api.createCase(body);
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
| **caseCreateRequest** | [CaseCreateRequest](CaseCreateRequest.md) |  | |

### Return type

[**Case**](Case.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Case created successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCase

> Case getCase(caseId)

Get case

Retrieve a single case.

### Example

```ts
import {
  Configuration,
  CasesApi,
} from '';
import type { GetCaseRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CasesApi(config);

  const body = {
    // number
    caseId: 56,
  } satisfies GetCaseRequest;

  try {
    const data = await api.getCase(body);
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

### Return type

[**Case**](Case.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Case returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listCases

> CaseListResponse listCases(teamId, filters, order, perPage, page, listCasesRequest)

List cases

Retrieve a list of cases.

### Example

```ts
import {
  Configuration,
  CasesApi,
} from '';
import type { ListCasesOperationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CasesApi(config);

  const body = {
    // number (optional)
    teamId: 56,
    // CaseFilters | Object specifying case filters. The public docs enumerate a large filter surface including assignee, author, tag, status, priority, date, SLA, search, and record-related filters. This schema is intentionally permissive.  (optional)
    filters: ...,
    // 'RECENTLY_EDITED' | 'LEAST_RECENTLY_EDITED' | 'PRIORITY_ASC' | 'PRIORITY_DESC' | 'OPENED_ASC' | 'OPENED_DESC' | 'CREATED_ASC' | 'CREATED_DESC' (optional)
    order: order_example,
    // number (optional)
    perPage: 56,
    // number (optional)
    page: 56,
    // ListCasesRequest (optional)
    listCasesRequest: ...,
  } satisfies ListCasesOperationRequest;

  try {
    const data = await api.listCases(body);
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
| **filters** | `CaseFilters` | Object specifying case filters. The public docs enumerate a large filter surface including assignee, author, tag, status, priority, date, SLA, search, and record-related filters. This schema is intentionally permissive.  | [Optional] |
| **order** | `RECENTLY_EDITED`, `LEAST_RECENTLY_EDITED`, `PRIORITY_ASC`, `PRIORITY_DESC`, `OPENED_ASC`, `OPENED_DESC`, `CREATED_ASC`, `CREATED_DESC` |  | [Optional] [Defaults to `undefined`] [Enum: RECENTLY_EDITED, LEAST_RECENTLY_EDITED, PRIORITY_ASC, PRIORITY_DESC, OPENED_ASC, OPENED_DESC, CREATED_ASC, CREATED_DESC] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **listCasesRequest** | [ListCasesRequest](ListCasesRequest.md) |  | [Optional] |

### Return type

[**CaseListResponse**](CaseListResponse.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Cases returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateCase

> Case updateCase(caseId, caseUpdateRequest)

Update case

Update a case.

### Example

```ts
import {
  Configuration,
  CasesApi,
} from '';
import type { UpdateCaseRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new CasesApi(config);

  const body = {
    // number
    caseId: 56,
    // CaseUpdateRequest
    caseUpdateRequest: ...,
  } satisfies UpdateCaseRequest;

  try {
    const data = await api.updateCase(body);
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
| **caseUpdateRequest** | [CaseUpdateRequest](CaseUpdateRequest.md) |  | |

### Return type

[**Case**](Case.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Case updated successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

