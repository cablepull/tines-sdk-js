
# Story


## Properties

Name | Type
------------ | -------------
`id` | number
`name` | string
`userId` | number
`description` | string
`keepEventsFor` | number
`disabled` | boolean
`priority` | boolean
`sendToStoryEnabled` | boolean
`sendToStoryAccessSource` | string
`sendToStoryAccess` | string
`sendToStoryReferringStoryIds` | Array&lt;number&gt;
`sharedTeamSlugs` | Array&lt;string&gt;
`sendToStorySkillUseRequiresConfirmation` | boolean
`entryAgentId` | number
`exitAgents` | Array&lt;{ [key: string]: any; }&gt;
`teamId` | number
`tags` | [Array&lt;StoryTagsInner&gt;](StoryTagsInner.md)
`guid` | string
`slug` | string
`createdAt` | Date
`updatedAt` | Date
`editedAt` | Date
`mode` | string
`folderId` | number
`published` | boolean
`changeControlEnabled` | boolean
`locked` | boolean
`owners` | Array&lt;number&gt;
`draftId` | number
`draftName` | string

## Example

```typescript
import type { Story } from ''

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "userId": null,
  "description": null,
  "keepEventsFor": null,
  "disabled": null,
  "priority": null,
  "sendToStoryEnabled": null,
  "sendToStoryAccessSource": null,
  "sendToStoryAccess": null,
  "sendToStoryReferringStoryIds": null,
  "sharedTeamSlugs": null,
  "sendToStorySkillUseRequiresConfirmation": null,
  "entryAgentId": null,
  "exitAgents": null,
  "teamId": null,
  "tags": null,
  "guid": null,
  "slug": null,
  "createdAt": null,
  "updatedAt": null,
  "editedAt": null,
  "mode": null,
  "folderId": null,
  "published": null,
  "changeControlEnabled": null,
  "locked": null,
  "owners": null,
  "draftId": null,
  "draftName": null,
} satisfies Story

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Story
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


