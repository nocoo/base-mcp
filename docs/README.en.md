<p align="center"><img src="../assets/brand/icon-rounded.png" width="128" alt="base-mcp logo" /></p>
<h1 align="center">base-mcp</h1>
<p align="center">Entity CRUD, OAuth and HTTP integration utilities for MCP servers.</p>
<p align="center"><a href="https://hexly.ai/projects/base-mcp">Hexly project archive</a> · <a href="../README.md">简体中文</a></p>

## What it does

`@nocoo/base-mcp` is an MCP server library for entity tool registration, OAuth 2.1 helpers and Streamable HTTP integration in existing applications. Consumers own HTTP hosting, user authentication, data access and credential storage; this package is not a standalone deployment.

## Features

- Register list, get, create, update and delete tools from entity definitions and schemas.
- Use field projection, ID/slug resolution, lifecycle hooks and consistent tool responses.
- Integrate PKCE, OAuth metadata, loopback redirect checks, Origin validation and Bearer token checks.
- Test with mock contexts, result parsers and a mock token store.

## Usage

The package declares Node.js 26+. Consumers supply the SDK and Zod:

```sh
pnpm add @nocoo/base-mcp
pnpm add @modelcontextprotocol/sdk zod
```

```typescript
import { createMcpServer } from "@nocoo/base-mcp";
import { getOAuthMetadata } from "@nocoo/base-mcp/auth";

const server = createMcpServer({ name: "my-app", version: "1.0.0" });
const metadata = getOAuthMetadata("https://my-app.example");
```

Register entity data adapters and connect the MCP SDK Streamable HTTP transport. Keep OAuth discovery under `/.well-known/` public while validating Origin and tokens on business MCP routes. The [integration guide](integration.md) covers routes, CRUD and authorization; application data-layer functions in those examples must be implemented by the consumer.

## Development

Use Bun 1.5.0 and `bun.lock`; runtime and publish target is Node.js >=26.

```sh
bun install --frozen-lockfile
bun run check
bun run build
```

`src/auth/` owns auth, `src/framework/` entity tools, `src/server/` server creation, and `src/testing/` test helpers. Builds emit `dist/` and declarations; `prepublishOnly` builds before publication.

## Tests

```sh
bun run test
bun run test:coverage
```

`bun test` checks authentication helpers, entity CRUD, projection and server creation with fake credentials and in-memory stores. The repository does not yet provide complete real-HTTP transport acceptance tests.

## Stack

| Technology   | Role                                       |
| ------------ | ------------------------------------------ |
| TypeScript   | Public API, declarations and type checks   |
| MCP SDK, Zod | Protocol integration and input schemas     |
| Bun 1.5      | Dependencies, lint/format, builds & tests  |

## Documentation

- [OAuth, HTTP and entity integration](integration.md).
- [Public exports](../src/index.ts) and [auth entry](../src/auth/index.ts).
- [Maintenance and publication](../AGENTS.md).
- [Brand assets and usage](../assets/brand/README.md).

## License

`package.json` declares MIT. The repository currently has no separate LICENSE text.
