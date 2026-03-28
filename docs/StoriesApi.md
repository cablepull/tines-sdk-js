# StoriesApi

All URIs are relative to *https://adjective-noun-1234.tines.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createStory**](StoriesApi.md#createstory) | **POST** /api/v1/stories | Create story |
| [**getStory**](StoriesApi.md#getstory) | **GET** /api/v1/stories/{story_id} | Get story |
| [**listStories**](StoriesApi.md#liststories) | **GET** /api/v1/stories | List stories |
| [**updateStory**](StoriesApi.md#updatestory) | **PUT** /api/v1/stories/{story_id} | Update story |



## createStory

> Story createStory(storyCreateRequest)

Create story

Create a story in Tines.

### Example

```ts
import {
  Configuration,
  StoriesApi,
} from '';
import type { CreateStoryRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StoriesApi(config);

  const body = {
    // StoryCreateRequest
    storyCreateRequest: ...,
  } satisfies CreateStoryRequest;

  try {
    const data = await api.createStory(body);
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
| **storyCreateRequest** | [StoryCreateRequest](StoryCreateRequest.md) |  | |

### Return type

[**Story**](Story.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Story created successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getStory

> Story getStory(storyId, storyMode, draftId, includeLiveActivity)

Get story

Retrieve a single story.

### Example

```ts
import {
  Configuration,
  StoriesApi,
} from '';
import type { GetStoryRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StoriesApi(config);

  const body = {
    // number
    storyId: 56,
    // 'TEST' | 'LIVE' | Mode of the story to retrieve. (optional)
    storyMode: storyMode_example,
    // number (optional)
    draftId: 56,
    // boolean | Include live activity metrics such as pending action runs, concurrent runs, and token utilization. (optional)
    includeLiveActivity: true,
  } satisfies GetStoryRequest;

  try {
    const data = await api.getStory(body);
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
| **storyId** | `number` |  | [Defaults to `undefined`] |
| **storyMode** | `TEST`, `LIVE` | Mode of the story to retrieve. | [Optional] [Defaults to `undefined`] [Enum: TEST, LIVE] |
| **draftId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **includeLiveActivity** | `boolean` | Include live activity metrics such as pending action runs, concurrent runs, and token utilization. | [Optional] [Defaults to `false`] |

### Return type

[**Story**](Story.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Story returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listStories

> ListStories200Response listStories(teamId, folderId, perPage, page, tags, search, includeLiveActivity)

List stories

Retrieve a list of stories.

### Example

```ts
import {
  Configuration,
  StoriesApi,
} from '';
import type { ListStoriesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StoriesApi(config);

  const body = {
    // number
    teamId: 56,
    // number (optional)
    folderId: 56,
    // number (optional)
    perPage: 56,
    // number (optional)
    page: 56,
    // Array<string> | Array of tag names to filter by. (optional)
    tags: ...,
    // string | String searched against story name. (optional)
    search: search_example,
    // boolean | Include live activity metrics such as pending action runs, concurrent runs, and token utilization. (optional)
    includeLiveActivity: true,
  } satisfies ListStoriesRequest;

  try {
    const data = await api.listStories(body);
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
| **teamId** | `number` |  | [Defaults to `undefined`] |
| **folderId** | `number` |  | [Optional] [Defaults to `undefined`] |
| **perPage** | `number` |  | [Optional] [Defaults to `20`] |
| **page** | `number` |  | [Optional] [Defaults to `1`] |
| **tags** | `Array<string>` | Array of tag names to filter by. | [Optional] |
| **search** | `string` | String searched against story name. | [Optional] [Defaults to `undefined`] |
| **includeLiveActivity** | `boolean` | Include live activity metrics such as pending action runs, concurrent runs, and token utilization. | [Optional] [Defaults to `false`] |

### Return type

[**ListStories200Response**](ListStories200Response.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Stories returned successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateStory

> Story updateStory(storyId, storyUpdateRequest)

Update story

Update a story.  Tines documents that if change control is enabled and no &#x60;draft_id&#x60; is provided, the update defaults to a draft called &#x60;test&#x60;. 

### Example

```ts
import {
  Configuration,
  StoriesApi,
} from '';
import type { UpdateStoryRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: xUserToken
    apiKey: "YOUR API KEY",
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StoriesApi(config);

  const body = {
    // number
    storyId: 56,
    // StoryUpdateRequest
    storyUpdateRequest: ...,
  } satisfies UpdateStoryRequest;

  try {
    const data = await api.updateStory(body);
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
| **storyId** | `number` |  | [Defaults to `undefined`] |
| **storyUpdateRequest** | [StoryUpdateRequest](StoryUpdateRequest.md) |  | |

### Return type

[**Story**](Story.md)

### Authorization

[xUserToken](../README.md#xUserToken), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Story updated successfully. |  -  |
| **0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

