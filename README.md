# Tines REST API - TypeScript SDK for Electron

This SDK provides a fully-typed TypeScript interface for the Tines REST API, derived from the `tines-openapi-derived.yaml` specification. It was generated using `@openapitools/openapi-generator-cli` with the `typescript-fetch` generator to ensure native compatibility with built-in networking APIs (like `fetch` in Node.js >= 18 and Electron).

## Setup & Installation

Since this folder acts as its own npm package, you can include it directly into your Electron project via a local file reference or package it.

1. Build the library (if not already built):
   ```bash
   npm install
   npm run build
   ```
2. Reference it in your Electron project's `package.json`:
   ```json
   "dependencies": {
     "tines-sdk": "file:../path/to/tines-sdk-js"
   }
   ```

## Usage Example

Since this client was generated for `typescript-fetch`, it assumes `fetch` is available globally (which is true in Electron). 

```ts
import { Configuration, StoriesApi, ActionsApi } from 'tines-sdk';

// 1. Initialize the configuration with your Tenant domain and authentication details
// You can use bearerAuth (OAuth) or xUserToken (API Key).
const config = new Configuration({
    basePath: 'https://<your-tenant>.tines.com', // Replace with your Tines tenant
    apiKey: 'your_tines_api_key_here',           // This maps to X-User-Token header
    // OR if using Bearer token:
    // accessToken: 'your_bearer_token_here'
});

// 2. Instantiate the API class you need
const storiesApi = new StoriesApi(config);

async function fetchStories() {
    try {
        // 3. Make the API call
        const response = await storiesApi.listStories({
            teamId: 1, // Optional: team filter
            perPage: 20
        });
        
        console.log("Stories:", response.stories);
        return response;
    } catch (error) {
        console.error("Error fetching stories:", error);
    }
}

fetchStories();
```

## Available APIs
This SDK contains clients for various Tines entities:
- **StoriesApi**
- **ActionsApi**
- **CasesApi**
- **CaseRecordsApi**
- **CaseFilesApi**
- **CredentialsApi**
- **ResourcesApi**
- **TeamsApi**
- **AdminUsersApi**

For individual method documentation and parameter requirements, see the auto-generated `.md` docs within the `docs/` directory of this SDK.
