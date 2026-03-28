
# Case


## Properties

Name | Type
------------ | -------------
`caseId` | number
`name` | string
`description` | string
`status` | string
`subStatus` | { [key: string]: any; }
`priority` | string
`url` | string
`metadata` | { [key: string]: any; }
`author` | [UserSummary](UserSummary.md)
`openedBy` | [UserSummary](UserSummary.md)
`resolvedBy` | [UserSummary](UserSummary.md)
`assignees` | [Array&lt;UserSummary&gt;](UserSummary.md)
`tags` | [Array&lt;Tag&gt;](Tag.md)
`fields` | Array&lt;{ [key: string]: any; }&gt;
`activities` | Array&lt;{ [key: string]: any; }&gt;
`activitiesMeta` | { [key: string]: any; }
`team` | { [key: string]: any; }
`actions` | Array&lt;{ [key: string]: any; }&gt;
`linkedCases` | Array&lt;{ [key: string]: any; }&gt;
`sla` | { [key: string]: any; }
`slas` | Array&lt;{ [key: string]: any; }&gt;
`openedAt` | Date
`resolvedAt` | Date
`createdAt` | Date
`updatedAt` | Date
`records` | Array&lt;{ [key: string]: any; }&gt;
`recordsMeta` | { [key: string]: any; }
`closureConditions` | Array&lt;{ [key: string]: any; }&gt;
`blocks` | Array&lt;{ [key: string]: any; }&gt;
`tasks` | Array&lt;{ [key: string]: any; }&gt;

## Example

```typescript
import type { Case } from ''

// TODO: Update the object below with actual values
const example = {
  "caseId": null,
  "name": null,
  "description": null,
  "status": null,
  "subStatus": null,
  "priority": null,
  "url": null,
  "metadata": null,
  "author": null,
  "openedBy": null,
  "resolvedBy": null,
  "assignees": null,
  "tags": null,
  "fields": null,
  "activities": null,
  "activitiesMeta": null,
  "team": null,
  "actions": null,
  "linkedCases": null,
  "sla": null,
  "slas": null,
  "openedAt": null,
  "resolvedAt": null,
  "createdAt": null,
  "updatedAt": null,
  "records": null,
  "recordsMeta": null,
  "closureConditions": null,
  "blocks": null,
  "tasks": null,
} satisfies Case

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Case
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


