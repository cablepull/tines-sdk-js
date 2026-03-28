
# Credential


## Properties

Name | Type
------------ | -------------
`id` | number
`name` | string
`mode` | string
`teamId` | number
`folderId` | number
`readAccess` | string
`sharedTeamSlugs` | Array&lt;string&gt;
`description` | string
`slug` | string
`createdAt` | Date
`updatedAt` | Date
`awsAssumedRoleExternalId` | string
`testCredentialEnabled` | boolean
`testCredential` | { [key: string]: any; }
`owner` | { [key: string]: any; }

## Example

```typescript
import type { Credential } from ''

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "mode": null,
  "teamId": null,
  "folderId": null,
  "readAccess": null,
  "sharedTeamSlugs": null,
  "description": null,
  "slug": null,
  "createdAt": null,
  "updatedAt": null,
  "awsAssumedRoleExternalId": null,
  "testCredentialEnabled": null,
  "testCredential": null,
  "owner": null,
} satisfies Credential

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Credential
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


