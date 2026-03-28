
# CaseCreateRequest


## Properties

Name | Type
------------ | -------------
`teamId` | number
`name` | string
`description` | string
`priority` | string
`status` | string
`subStatusId` | number
`authorEmail` | string
`assigneeEmails` | Array&lt;string&gt;
`tagNames` | Array&lt;string&gt;
`openedAt` | Date
`resolvedAt` | Date
`metadata` | { [key: string]: any; }
`closureConditions` | Array&lt;{ [key: string]: any; }&gt;
`fieldValues` | { [key: string]: any; }
`tasks` | Array&lt;{ [key: string]: any; }&gt;

## Example

```typescript
import type { CaseCreateRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "teamId": null,
  "name": null,
  "description": null,
  "priority": null,
  "status": null,
  "subStatusId": null,
  "authorEmail": null,
  "assigneeEmails": null,
  "tagNames": null,
  "openedAt": null,
  "resolvedAt": null,
  "metadata": null,
  "closureConditions": null,
  "fieldValues": null,
  "tasks": null,
} satisfies CaseCreateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CaseCreateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


