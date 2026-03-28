
# CaseFilters


## Properties

Name | Type
------------ | -------------
`search` | string
`status` | [CaseFiltersStatus](CaseFiltersStatus.md)
`priority` | [CaseFiltersStatus](CaseFiltersStatus.md)
`assignees` | [CaseFiltersAssignees](CaseFiltersAssignees.md)
`assignedToMe` | boolean
`tags` | [CaseFiltersStatus](CaseFiltersStatus.md)
`fields` | Array&lt;{ [key: string]: any; }&gt;
`caseIds` | [CaseFiltersCaseIds](CaseFiltersCaseIds.md)
`subscribed` | boolean
`myOpenTasks` | boolean

## Example

```typescript
import type { CaseFilters } from ''

// TODO: Update the object below with actual values
const example = {
  "search": null,
  "status": null,
  "priority": null,
  "assignees": null,
  "assignedToMe": null,
  "tags": null,
  "fields": null,
  "caseIds": null,
  "subscribed": null,
  "myOpenTasks": null,
} satisfies CaseFilters

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CaseFilters
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


