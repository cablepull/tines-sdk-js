
# User


## Properties

Name | Type
------------ | -------------
`id` | number
`scimUid` | string
`email` | string
`admin` | boolean
`tenantPermissions` | Array&lt;string&gt;
`isActive` | boolean
`createdAt` | Date
`updatedAt` | Date
`firstName` | string
`lastName` | string
`lastSeen` | Date

## Example

```typescript
import type { User } from ''

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "scimUid": null,
  "email": null,
  "admin": null,
  "tenantPermissions": null,
  "isActive": null,
  "createdAt": null,
  "updatedAt": null,
  "firstName": null,
  "lastName": null,
  "lastSeen": null,
} satisfies User

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as User
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


