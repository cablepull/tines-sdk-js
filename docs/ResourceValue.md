
# ResourceValue

By default, Tines returns a string representation. With `typed_value=true`, Tines may return boolean, number, array, object, or file-resource objects. 

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { ResourceValue } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies ResourceValue

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ResourceValue
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


