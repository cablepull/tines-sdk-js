# User Story: Generate Tines TypeScript SDK for Electron

## Description
**As a** software engineer building an Electron application  
**I want to** automatically generate a fully-typed TypeScript SDK from the Tines OpenAPI spec  
**So that** I can seamlessly and safely interact with the Tines REST API within my desktop client without writing boiler-plate HTTP requests.

## Acceptance Criteria
- [x] Use the provided `tines-openapi-derived.yaml` specification file.
- [x] The SDK must be written in TypeScript.
- [x] The generated client must use the native `fetch` API (`typescript-fetch`) to ensure out-of-the-box compatibility with the Electron browser/node environment.
- [x] Standard packaging (`package.json`, `tsconfig.json`) must be included so the SDK can be compiled and referenced locally via npm.
- [x] The SDK must successfully compile without any TypeScript errors, handling any edge-cases caused by generator translation bugs (such as incorrectly modeled `oneOf` discriminator types).
- [x] Basic documentation and a `README.md` must be provided to illustrate how to initialize the API classes securely.
