
# CaseUpdateRequest


## Properties

Name | Type
------------ | -------------
`name` | string
`teamId` | number
`description` | string
`priority` | string
`status` | string
`subStatusId` | number
`assigneeEmails` | Array&lt;string&gt;
`tagNames` | Array&lt;string&gt;
`metadata` | { [key: string]: any; }
`closureConditions` | Array&lt;{ [key: string]: any; }&gt;
`fieldValues` | { [key: string]: any; }
`openedAt` | Date
`resolvedAt` | Date

## Example

```typescript
import type { CaseUpdateRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "teamId": null,
  "description": null,
  "priority": null,
  "status": null,
  "subStatusId": null,
  "assigneeEmails": null,
  "tagNames": null,
  "metadata": null,
  "closureConditions": null,
  "fieldValues": null,
  "openedAt": null,
  "resolvedAt": null,
} satisfies CaseUpdateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CaseUpdateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


