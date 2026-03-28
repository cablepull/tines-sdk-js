
# StoryUpdateRequest


## Properties

Name | Type
------------ | -------------
`name` | string
`description` | string
`addTagNames` | Array&lt;string&gt;
`removeTagNames` | Array&lt;string&gt;
`keepEventsFor` | number
`disabled` | boolean
`locked` | boolean
`priority` | boolean
`webhookApiEnabled` | boolean
`apiEntryActionId` | number
`apiExitActionIds` | Array&lt;number&gt;
`sendToStoryEnabled` | boolean
`entryActionId` | number
`exitActionIds` | Array&lt;number&gt;
`sendToStoryAccessSource` | string
`sendToStoryAccess` | string
`sharedTeamSlugs` | Array&lt;string&gt;
`sendToStorySkillUseRequiresConfirmation` | boolean
`teamId` | number
`folderId` | number
`changeControlEnabled` | boolean
`draftId` | number
`monitorFailures` | boolean

## Example

```typescript
import type { StoryUpdateRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "description": null,
  "addTagNames": null,
  "removeTagNames": null,
  "keepEventsFor": null,
  "disabled": null,
  "locked": null,
  "priority": null,
  "webhookApiEnabled": null,
  "apiEntryActionId": null,
  "apiExitActionIds": null,
  "sendToStoryEnabled": null,
  "entryActionId": null,
  "exitActionIds": null,
  "sendToStoryAccessSource": null,
  "sendToStoryAccess": null,
  "sharedTeamSlugs": null,
  "sendToStorySkillUseRequiresConfirmation": null,
  "teamId": null,
  "folderId": null,
  "changeControlEnabled": null,
  "draftId": null,
  "monitorFailures": null,
} satisfies StoryUpdateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StoryUpdateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


