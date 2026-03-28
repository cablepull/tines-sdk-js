
# PaginationMeta


## Properties

Name | Type
------------ | -------------
`currentPage` | string
`previousPage` | string
`nextPage` | string
`nextPageNumber` | number
`perPage` | number
`pages` | number
`count` | number

## Example

```typescript
import type { PaginationMeta } from ''

// TODO: Update the object below with actual values
const example = {
  "currentPage": null,
  "previousPage": null,
  "nextPage": null,
  "nextPageNumber": null,
  "perPage": null,
  "pages": null,
  "count": null,
} satisfies PaginationMeta

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PaginationMeta
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


