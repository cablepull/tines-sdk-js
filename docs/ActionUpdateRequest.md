
# ActionUpdateRequest


## Properties

Name | Type
------------ | -------------
`name` | string
`description` | string
`options` | { [key: string]: any; }
`position` | [Position](Position.md)
`sourceIds` | Array&lt;number&gt;
`linksToSources` | [Array&lt;LinkToSource&gt;](LinkToSource.md)
`receiverIds` | Array&lt;number&gt;
`linksToReceivers` | [Array&lt;LinkToReceiver&gt;](LinkToReceiver.md)
`schedule` | { [key: string]: any; }
`disabled` | boolean
`monitorFailures` | boolean
`monitorAllEvents` | boolean
`monitorNoEventsEmitted` | number

## Example

```typescript
import type { ActionUpdateRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "description": null,
  "options": null,
  "position": null,
  "sourceIds": null,
  "linksToSources": null,
  "receiverIds": null,
  "linksToReceivers": null,
  "schedule": null,
  "disabled": null,
  "monitorFailures": null,
  "monitorAllEvents": null,
  "monitorNoEventsEmitted": null,
} satisfies ActionUpdateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ActionUpdateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


