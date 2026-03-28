
# UserSummary


## Properties

Name | Type
------------ | -------------
`userId` | [UserSummaryUserId](UserSummaryUserId.md)
`firstName` | string
`lastName` | string
`email` | string
`avatarUrl` | string
`isServiceAccount` | boolean

## Example

```typescript
import type { UserSummary } from ''

// TODO: Update the object below with actual values
const example = {
  "userId": null,
  "firstName": null,
  "lastName": null,
  "email": null,
  "avatarUrl": null,
  "isServiceAccount": null,
} satisfies UserSummary

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UserSummary
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


