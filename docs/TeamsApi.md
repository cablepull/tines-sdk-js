# TeamsApi

All URIs are relative to *https://adjective-noun-1234.tines.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getTeam**](TeamsApi.md#getteam) | **GET** /api/v1/teams/{team_id} | Get team |
| [**listTeams**](TeamsApi.md#listteams) | **GET** /api/v1/teams | List teams |



## getTeam

> Team getTeam(teamId)

Get team

Retrieve a single team or case group.

### Example

```ts
import {
  Configuration,
  TeamsApi,
} from '';
import type { GetTeamRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new TeamsApi(config);

  const body = {
    // number (optional)
    teamId: 56,
  } satisfies GetTeamRequest;

  try {
    const data = await api.getTeam(body);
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

### Return type

[**Team**](Team.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Team returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listTeams

> ListTeams200Response listTeams(includePersonalTeams, perPage, page)

List teams

Retrieve a list of teams.

### Example

```ts
import {
  Configuration,
  TeamsApi,
} from '';
import type { ListTeamsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new TeamsApi(config);

  const body = {
    // boolean (optional)
    includePersonalTeams: true,
    // number (optional)
    perPage: 56,
    // number (optional)
    page: 56,
  } satisfies ListTeamsRequest;

  try {
    const data = await api.listTeams(body);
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
| **includePersonalTeams** | `boolean` |  | [Optional] [Defaults to `false`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |

### Return type

[**ListTeams200Response**](ListTeams200Response.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Teams returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

