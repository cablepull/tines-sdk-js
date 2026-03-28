
# Action


## Properties

Name | Type
------------ | -------------
`id` | number
`type` | [ActionType](ActionType.md)
`userId` | number
`options` | { [key: string]: any; }
`name` | string
`description` | string
`schedule` | { [key: string]: any; }
`blendedEventsCount` | number
`logsCount` | number
`lastCheckAt` | Date
`lastReceiveAt` | Date
`createdAt` | Date
`updatedAt` | Date
`lastEventAt` | Date
`lastErrorLogAt` | Date
`disabled` | boolean
`guid` | string
`groupId` | number
`position` | [Position](Position.md)
`storyId` | number
`storyMode` | string
`nestedGroupId` | number
`teamId` | number
`sources` | Array&lt;number&gt;
`receivers` | Array&lt;number&gt;
`monitorFailures` | boolean
`monitorAllEvents` | boolean
`monitorNoEventsEmitted` | number
`timeSavedUnit` | string
`timeSavedValue` | number
`page` | { [key: string]: any; }
`actionMemoryContents` | { [key: string]: any; }
`slug` | string
`linksToSources` | [Array&lt;LinkToSource&gt;](LinkToSource.md)
`linksToReceivers` | [Array&lt;LinkToReceiver&gt;](LinkToReceiver.md)
`draftId` | number
`draftName` | string
`storyRunSaveSetting` | { [key: string]: any; }

## Example

```typescript
import type { Action } from ''

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "type": null,
  "userId": null,
  "options": null,
  "name": null,
  "description": null,
  "schedule": null,
  "blendedEventsCount": null,
  "logsCount": null,
  "lastCheckAt": null,
  "lastReceiveAt": null,
  "createdAt": null,
  "updatedAt": null,
  "lastEventAt": null,
  "lastErrorLogAt": null,
  "disabled": null,
  "guid": null,
  "groupId": null,
  "position": null,
  "storyId": null,
  "storyMode": null,
  "nestedGroupId": null,
  "teamId": null,
  "sources": null,
  "receivers": null,
  "monitorFailures": null,
  "monitorAllEvents": null,
  "monitorNoEventsEmitted": null,
  "timeSavedUnit": null,
  "timeSavedValue": null,
  "page": null,
  "actionMemoryContents": null,
  "slug": null,
  "linksToSources": null,
  "linksToReceivers": null,
  "draftId": null,
  "draftName": null,
  "storyRunSaveSetting": null,
} satisfies Action

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Action
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


