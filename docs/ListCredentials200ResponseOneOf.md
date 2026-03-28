
# ListCredentials200ResponseOneOf


## Properties

Name | Type
------------ | -------------
`userCredentials` | [Array&lt;Credential&gt;](Credential.md)
`meta` | [PaginationMeta](PaginationMeta.md)

## Example

```typescript
import type { ListCredentials200ResponseOneOf } from ''

// TODO: Update the object below with actual values
const example = {
  "userCredentials": null,
  "meta": null,
} satisfies ListCredentials200ResponseOneOf

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListCredentials200ResponseOneOf
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


