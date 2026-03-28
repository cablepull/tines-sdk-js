
# Resource


## Properties

Name | Type
------------ | -------------
`id` | number
`name` | string
`value` | [ResourceValue](ResourceValue.md)
`teamId` | number
`folderId` | number
`userId` | number
`readAccess` | string
`sharedTeamSlugs` | Array&lt;string&gt;
`slug` | string
`createdAt` | Date
`updatedAt` | Date
`description` | string
`testResourceEnabled` | boolean
`referencingActionIds` | Array&lt;number&gt;

## Example

```typescript
import type { Resource } from ''

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "value": null,
  "teamId": null,
  "folderId": null,
  "userId": null,
  "readAccess": null,
  "sharedTeamSlugs": null,
  "slug": null,
  "createdAt": null,
  "updatedAt": null,
  "description": null,
  "testResourceEnabled": null,
  "referencingActionIds": null,
} satisfies Resource

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Resource
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


