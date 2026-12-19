# base-mcp

MCP server framework (`@nocoo/base-mcp`) with OAuth 2.1 helpers, entity-driven CRUD tools, Streamable HTTP support, and testing utilities for Node >=26 (library only).
Docs: [README](README.md) · [Integration Guide](docs/integration.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- Toolchain: use Bun 1.5 (`bun.lock`, `bunfig.toml`); run `bun run check` (`bun fmt --check --no-script` + `bun lint --no-script --max-warnings=0` + `bun check --no-script`), `bun run test:coverage`, and `bun run build`. Tests need no external services or secrets.
- Build: `bun run build` runs `rm -rf dist && bun build --library src/index.ts src/auth/index.ts src/framework/index.ts src/testing/index.ts --outdir dist` and emits Node-compatible ESM `.js` + `.d.ts` (plus `.aot.ts`). `prepublishOnly` runs `bun run build`; `typecheck` alone is insufficient for publication.
- Runtime boundary: never introduce `Bun.*` globals inside published `src/` or `dist/` runtime code; verify Node ESM `import(...)` export parity across `.`, `./auth`, `./framework`, and `./testing` before release.
- Local hooks: run `git config core.hooksPath .githooks` once per clone (no `prepare` script).

## Invariants

- Peer dependencies: keep `@modelcontextprotocol/sdk` and `zod` in `peerDependencies`, never duplicated in `dependencies`.
- Overrides: top-level `package.json` `overrides` pin `@modelcontextprotocol/sdk` transitive security floors; keep `bun.lock` free of mirror URLs (`rg -c '", "https://' bun.lock` must be `0`).
- Packaging: `package.json` owns version (`v` prefix); publish only `dist/` + `README.md` (`.`, `./auth`, `./framework`, `./testing`); keep `dist/` gitignored.
- Auth boundaries: consumers host HTTP and own credentials (`AUTH_URL`); `/.well-known/` stays public, and callback redirects must validate loopback-only hosts.
- API & tests: preserve entity projection, ID/slug resolution, and response conventions; library tests must use fake credentials and local in-memory stores.
- Release: no release script, changelog generator, or CD; push `main`, wait for CI, run `npm publish` (preserving `.npmrc` supply-chain defaults), verify via `npm view`.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml), `base-ci v2026.29`; `quality / Z1: Gate` required on `main`; local `npm publish` only).

- `L2 Runtime`: `N/A` (Node library, not a Worker); `L4 E2E`: `N/A` (no UI); `L3 Integration`: `planned` (HTTP transport); `P1 Package`: `planned` (pack gate).
- `L1 Unit`: aggregate LCOV >=90% lines/functions via `bun-test` `lcov_gate.ts` (`source-globs: src/**/*.ts`, excluding `*.test.ts`, `*.d.ts`, `src/**/types.ts`, `src/**/index.ts`); Bun LCOV emits no `BRF/BRH` branch records. `bun:test/no-focused-tests` and `bun:test/no-disabled-tests` error in `bun lint`.
- `S2 Lint` gap vs Biome: `bun lint` has no `security/noSecrets` (covered by G1 `gitleaks`); `bunfig.toml` omits `coverageDir` so CLI `--coverage-dir` works.
- Local hooks (`.githooks/`): `pre-commit` enforces staged `bun fmt`/`bun lint`, `gitleaks git --staged`, and index-snapshot `bun check` + `bun test --coverage`; `pre-push` inspects the working tree instead of stdin push refs and omits `L3` (`planned` gap).
