
# ActionCreateRequest


## Properties

Name | Type
------------ | -------------
`type` | [ActionType](ActionType.md)
`name` | string
`options` | { [key: string]: any; }
`position` | [Position](Position.md)
`storyId` | number
`groupId` | number
`description` | string
`disabled` | boolean
`sourceIds` | Array&lt;number&gt;
`linksToSources` | [Array&lt;LinkToSource&gt;](LinkToSource.md)
`receiverIds` | Array&lt;number&gt;
`linksToReceivers` | [Array&lt;LinkToReceiver&gt;](LinkToReceiver.md)
`schedule` | { [key: string]: any; }
`monitorFailures` | boolean
`monitorAllEvents` | boolean
`monitorNoEventsEmitted` | number
`draftId` | number

## Example

```typescript
import type { ActionCreateRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "name": null,
  "options": null,
  "position": null,
  "storyId": null,
  "groupId": null,
  "description": null,
  "disabled": null,
  "sourceIds": null,
  "linksToSources": null,
  "receiverIds": null,
  "linksToReceivers": null,
  "schedule": null,
  "monitorFailures": null,
  "monitorAllEvents": null,
  "monitorNoEventsEmitted": null,
  "draftId": null,
} satisfies ActionCreateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ActionCreateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


