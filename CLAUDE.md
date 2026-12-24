# @defindex/sdk

Public npm package: a thin TypeScript client for the DeFindex API (`defindex-api`, api.defindex.io). It holds no
keys, contract addresses or business logic. Methods that build a transaction return unsigned XDR; the caller signs
it and submits it with `sendTransaction()`.

## Commands

- `pnpm install` also builds `dist/`. The tracked lockfile is `package-lock.json`; `pnpm-lock.yaml` is gitignored.
- `pnpm exec tsc --noEmit`, `pnpm lint` (two `any` warnings on `healthCheck` are expected)
- `pnpm test`: unit tests, offline. One file: `pnpm test tests/http-client.test.ts`
- `pnpm test:integration`, `pnpm test:all` and `pnpm example` call the live API with the key in `.env`. The
  integration tests pass without a key, and most catch their own failures, so a green run proves little.

There is no CI. The unit tests mock axios and `HttpClient`, so no test checks a URL, a body or the error
interceptor: compare those with the controller in `defindex-api` by hand.

## Release

By hand, from `main`: bump `version`, add a `CHANGELOG.md` entry, `npm publish` (it runs the tests, lint and build
first), then a `vX.Y.Z` tag and GitHub release. A prerelease goes out with `--tag alpha`.
Merging to `main` publishes nothing.

## Who breaks

- **`defindex-api` depends on this package.** Its DTOs implement our request types and its services return our
  response types, so a renamed or retyped field breaks its build when it upgrades. For a contract change, publish
  an alpha, move the API to it, and publish the stable version once that API is in production.
- `soroswap/v2-frontend` and the DeFindex `landing` use it on their servers. Each pins its own version.
- Renaming or removing any export is a breaking change: everything in `src/types/` and `HttpClient` is public.
- `defindex-sdk-skill.md`, `README.md` and `EXAMPLES.md` repeat signatures and are not compiled. The docs site has
  its own copy in `advanced-documentation/sdks/02-defindex-sdk.mdx`. Update them with the API surface.

## Misleading code

- **The types promise more than the API sends.** `getVaultBalance` returns `dfTokens` and `underlyingBalance` as
  integer strings, though they are typed `number`. `sendTransaction` always answers `result.type: 'unknown'`; the
  `vault_deposit`, `vault_withdraw` and `vault_create` variants never arrive. `soroswapRouter` is ignored.
- **A failed call rejects with the API's response body, not an `Error`.** Consumers branch on that body, so
  wrapping it is a breaking change.
- Each method maps to one API route, but the API has many routes with no method (history, migration, strategies,
  Stable APY). A missing method is not a bug.

## Adding a method

Call `this.getNetwork(network)` first, export new types from `src/types/index.ts`, and keep `any` out of `src/`
(`http-client.ts` is the one exception).

## Module docs

`docs/modules/README.md` routes each source path to one doc. Read only the doc of the module you change.
They hold what the code can't tell you: quirks, invariants, contracts with other modules. When your
change alters one of those, rewrite that line in the same change. No file maps, changelogs or dates,
150 lines max per doc, and never business or private information (partner terms, prices, people, deals).
