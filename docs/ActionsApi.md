# ActionsApi

All URIs are relative to *https://adjective-noun-1234.tines.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createAction**](ActionsApi.md#createaction) | **POST** /api/v1/actions | Create action |
| [**getAction**](ActionsApi.md#getaction) | **GET** /api/v1/actions/{action_id} | Get action |
| [**listActions**](ActionsApi.md#listactions) | **GET** /api/v1/actions | List actions |
| [**updateAction**](ActionsApi.md#updateaction) | **PUT** /api/v1/actions/{action_id} | Update action |



## createAction

> Action createAction(actionCreateRequest)

Create action

Create an action.  Tines documents that a Story ID or Group ID must be provided. If change control is enabled on the target story and no &#x60;draft_id&#x60; is supplied, the action is added to a draft called &#x60;test&#x60;. 

### Example

```ts
import {
  Configuration,
  ActionsApi,
} from '';
import type { CreateActionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ActionsApi(config);

  const body = {
    // ActionCreateRequest
    actionCreateRequest: ...,
  } satisfies CreateActionRequest;

  try {
    const data = await api.createAction(body);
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
| **actionCreateRequest** | [ActionCreateRequest](ActionCreateRequest.md) |  | |

### Return type

[**Action**](Action.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Action created successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getAction

> Action getAction(actionId, includeLiveActivity)

Get action

Retrieve details of a specific action.

### Example

```ts
import {
  Configuration,
  ActionsApi,
} from '';
import type { GetActionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ActionsApi(config);

  const body = {
    // number
    actionId: 56,
    // boolean (optional)
    includeLiveActivity: true,
  } satisfies GetActionRequest;

  try {
    const data = await api.getAction(body);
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
| **actionId** | `number` |  | [Defaults to `undefined`] |
| **includeLiveActivity** | `boolean` |  | [Optional] [Defaults to `false`] |

### Return type

[**Action**](Action.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Action returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listActions

> ListActions200Response listActions(storyId, storyMode, teamId, groupId, actionType, perPage, page, draftId, includeLiveActivity)

List actions

Retrieve a list of actions available in the Tines tenant.

### Example

```ts
import {
  Configuration,
  ActionsApi,
} from '';
import type { ListActionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ActionsApi(config);

  const body = {
    // number (optional)
    storyId: 56,
    // 'TEST' | 'LIVE' | Must be used with `story_id`. (optional)
    storyMode: storyMode_example,
    // number (optional)
    teamId: 56,
    // number (optional)
    groupId: 56,
    // ActionType | Filter actions by type. (optional)
    actionType: ...,
    // number (optional)
    perPage: 56,
    // number (optional)
    page: 56,
    // number (optional)
    draftId: 56,
    // boolean (optional)
    includeLiveActivity: true,
  } satisfies ListActionsRequest;

  try {
    const data = await api.listActions(body);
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
| **storyId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **storyMode** | `TEST`, `LIVE` | Must be used with &#x60;story_id&#x60;. | [Optional] [Defaults to `undefined`] [Enum: TEST, LIVE] |
| **teamId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **groupId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **actionType** | `ActionType` | Filter actions by type. | [Optional] [Defaults to `undefined`] [Enum: Agents::EmailAgent, Agents::EventTransformationAgent, Agents::HTTPRequestAgent, Agents::IMAPAgent, Agents::LLMAgent, Agents::TriggerAgent, Agents::WebhookAgent, Agents::SendToStoryAgent, Agents::GroupAgent] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **draftId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **includeLiveActivity** | `boolean` |  | [Optional] [Defaults to `false`] |

### Return type

[**ListActions200Response**](ListActions200Response.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Actions returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateAction

> Action updateAction(actionId, actionUpdateRequest)

Update action

Update an action.

### Example

```ts
import {
  Configuration,
  ActionsApi,
} from '';
import type { UpdateActionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ActionsApi(config);

  const body = {
    // number
    actionId: 56,
    // ActionUpdateRequest
    actionUpdateRequest: ...,
  } satisfies UpdateActionRequest;

  try {
    const data = await api.updateAction(body);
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
| **actionId** | `number` |  | [Defaults to `undefined`] |
| **actionUpdateRequest** | [ActionUpdateRequest](ActionUpdateRequest.md) |  | |

### Return type

[**Action**](Action.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Action updated successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

