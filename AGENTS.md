# base-mcp

MCP server framework (`@nocoo/base-mcp`) with OAuth 2.1 helpers, entity-driven CRUD tools, Streamable HTTP support, and testing utilities for Node >=26 (library only).
Docs: [README](README.md) · [Integration Guide](docs/integration.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- Toolchain: use `pnpm` and committed `pnpm-lock.yaml`; never use Bun or create a synthetic `bun.lock`. Tests need no external services or secrets.
- Build: `pnpm run build` emits `dist/` and `.d.ts` (tests excluded); `prepublishOnly` runs `pnpm build`, and `typecheck` alone is insufficient for publication.
- Publish branch: pnpm defaults to `master`, so authorized releases must run `pnpm publish --publish-branch main` (never `--no-git-checks`).

## Invariants

- Peer dependencies: keep `@modelcontextprotocol/sdk` and `zod` in `peerDependencies`, never duplicated in `dependencies`.
- Packaging: `package.json` owns version (`v` prefix); publish only `dist/` + `README.md` (`.`, `./auth`, `./framework`, `./testing`); keep `dist/` gitignored.
- Auth boundaries: consumers host HTTP and own credentials (`AUTH_URL`); `/.well-known/` stays public, and callback redirects must validate loopback-only hosts.
- API & tests: preserve entity projection, ID/slug resolution, and response conventions; library tests must use fake credentials and local in-memory stores.
- Release: no release script, changelog generator, or CD; push `main`, wait for CI, run `pnpm publish --publish-branch main`, verify via `npm view`.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml); `quality / Z1: Gate` required on `main`; local `pnpm publish` only).

- `L2 Runtime`: `N/A` (Node library, not a Worker); `L4 E2E`: `N/A` (no UI); `L3 Integration`: `planned` (HTTP transport); `P1 Package`: `planned` (pack gate).
- `L1 Unit`: >=90% stmts/funcs/lines, >=85% branches on `src/**/*.ts` (excluding `*.test.ts`, `**/types.ts`, `**/index.ts`); Biome errors on `.skip`/`.only`.
- Local hooks (`.husky/`, via `prepare`): `pre-push` inspects the working tree instead of stdin push refs and omits `L3` (`planned` gap).
