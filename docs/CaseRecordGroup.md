
# CaseRecordGroup


## Properties

Name | Type
------------ | -------------
`recordTypeId` | number
`recordTypeName` | string
`recordTypeRecordResults` | [Array&lt;CaseRecordResult&gt;](CaseRecordResult.md)

## Example

```typescript
import type { CaseRecordGroup } from ''

// TODO: Update the object below with actual values
const example = {
  "recordTypeId": null,
  "recordTypeName": null,
  "recordTypeRecordResults": null,
} satisfies CaseRecordGroup

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CaseRecordGroup
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


