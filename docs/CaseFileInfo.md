
# CaseFileInfo


## Properties

Name | Type
------------ | -------------
`filename` | string
`contentType` | string
`guid` | string
`md5` | string
`sha256` | string
`sizeinbytes` | number

## Example

```typescript
import type { CaseFileInfo } from ''

// TODO: Update the object below with actual values
const example = {
  "filename": null,
  "contentType": null,
  "guid": null,
  "md5": null,
  "sha256": null,
  "sizeinbytes": null,
} satisfies CaseFileInfo

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CaseFileInfo
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


