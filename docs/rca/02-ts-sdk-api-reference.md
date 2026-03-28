# RCA 02: Tines TypeScript SDK Parameter Wrappers

## Problem Statement
While engineering the `Dashboard.tsx` and `StoryView.tsx` components to dynamically generate Tines Workspaces, we encountered TypeScript compilation failures referencing missing mapping properties:
```
Object literal may only specify known properties, and 'storyId' does not exist in type 'CreateActionRequest'.
```
This signaled a structural mismatch between traditional Rest API `cURL` payloads and the rigorously wrapped Models output by the OpenAPI SDK Generator.

## Root Cause
When the SDK was built (via Phase 1 execution mapping `tines-openapi-derived.yaml`), the generator fundamentally segregated top-level parameters from Body payloads to enforce stricter Object-Orientated interfaces. 

Specifically, native `cURL` requests combine `{ "name": "Action", "story_id": 5 }` directly into the body.
However, because the `CreateActionRequest` interface in TS is generated hierarchically, it strictly maps exactly to:
```typescript
interface CreateActionRequest {
    // Note: It is strictly camelCased and deeply nested
    actionCreateRequest: ActionCreateRequest; 
}
```

## Internal API Documentation & Mappings
As we interact further with the API, it becomes apparent that *all* Write (`POST/PUT`) endpoints encapsulate their body parameters under a strictly named parent node matching the endpoint operation type.

### 1. Generating Stories (`StoriesApi.createStory`)
Instead of passing `{ name: "test", teamId: 1 }` directly, you MUST enclose it within a strictly-named wrapper: `storyCreateRequest`.
```typescript
storiesApi.createStory({
  storyCreateRequest: {
    name: "Automated Incident Workflow",
    teamId: 1, // Required
    folderId: undefined
  }
})
```

### 2. Generating Actions (`ActionsApi.createAction`)
Similarly, creating an action strictly requires `actionCreateRequest`.
If your action exists visually in the Tines UI, it strictly requires a `position` parameter with `x` and `y` axes mapped.
```typescript
actionsApi.createAction({
  actionCreateRequest: {
    name: "Analyze File Webhook",
    type: "Agents::WebhookAgent",
    storyId: 99,
    position: { x: 0, y: 0 }, // Mandatory structural schema to not break Canvas
    options: {}
  }
})
```

## Resolution
Mapped all components within the application tree to adhere strictly to `*CreateRequest:*` and `position` wrappers, preventing any Typescript Object-binding failures during application runtime.
