
# CaseRecordsResponseRecordsInner


## Properties

Name | Type
------------ | -------------
`recordTypeId` | number
`recordTypeName` | string
`recordTypeRecordResults` | [Array&lt;CaseRecordResult&gt;](CaseRecordResult.md)
`id` | number
`recordType` | { [key: string]: any; }
`records` | [Array&lt;CaseRecordFieldValue&gt;](CaseRecordFieldValue.md)
`createdAt` | Date

## Example

```typescript
import type { CaseRecordsResponseRecordsInner } from ''

// TODO: Update the object below with actual values
const example = {
  "recordTypeId": null,
  "recordTypeName": null,
  "recordTypeRecordResults": null,
  "id": null,
  "recordType": null,
  "records": null,
  "createdAt": null,
} satisfies CaseRecordsResponseRecordsInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CaseRecordsResponseRecordsInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


