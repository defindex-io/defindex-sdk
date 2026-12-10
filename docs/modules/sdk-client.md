# SDK Client

**Source:** `src/defindex-sdk.ts`, `src/index.ts`

## Purpose

`DefindexSDK` is the package's single entry point: a thin facade where each public method maps to one DeFindex API route, resolves the network, and delegates to `HttpClient`. No signing, no Stellar RPC, no local business logic. Every method signature is public API for consumers of the published package.

## Gotchas & invariants

- **Every method must call `this.getNetwork(network)` first.** It resolves `network ?? defaultNetwork` and throws a plain `Error` when both are missing, so a missing network fails locally before any request. The resolved value is sent as `?network=` on every route except `healthCheck()` (`/health`).
- **Transaction-building methods return unsigned XDR, never a submitted transaction.** The flow is build, sign externally (e.g. `@stellar/stellar-sdk`, not a dependency), then `sendTransaction()`. For smart-wallet callers (C-addresses) `xdr` is `null`; use `operationXDR` instead.
- `sendTransaction(xdr, network?)` wraps the signed XDR as `{ xdr }` and nothing else. The API no longer accepts the old `launchtube` flag (see `CHANGELOG.md`); don't add relay options back.
- Defaults live only in the constructor: `baseUrl` falls back to `https://api.defindex.io`, `timeout` to `30000`, and a missing `apiKey` becomes `''`, which drops the auth header. An unauthenticated SDK constructs fine and only fails at request time.
- `getVaultRole` / `setVaultRole` put the `VaultRoles` value straight into the path (`/vault/{address}/get/{role}`, `/set/{role}`). Those values are kebab-case (`emergency-manager`), not the camelCase keys of `VaultRolesConfig`.
- **Possible route drift:** the SDK calls `/vault/{address}/set/{role}`, while `CHANGELOG.md` lists the endpoint as `set-role/:role`. Unconfirmed which one the deployed API accepts; check before changing either.
- `healthCheck()` returns `Promise<any>`, the only untyped method. Typing it is a breaking change for consumers.
- `this.config` is assigned in the constructor and never read again; it is not a live config store. Use `setDefaultNetwork()` to change the network.
- No contract addresses are hardcoded: the API resolves factory, vault and strategy contracts. `src/` reads no env vars.

## Contracts with other modules

- **HttpClient:** the SDK adds no error wrapping, so a rejected call yields the raw API body (see `http-client.md`).
- **Types:** request/response types come from `src/types`; a new method's types must be exported from `src/types/index.ts`.
- **Package exports:** `src/index.ts` exports `DefindexSDK` both named and as default, plus `HttpClient` and every type. Removing any of these breaks consumers.

## Testing

- Unit: `tests/defindex-sdk.test.ts`, run with `pnpm test`. It mocks `HttpClient` wholesale, so it checks wiring and types, not the request paths actually built; no test asserts an exact path.
- That mock also stubs `setAuthorizationHeader` and `setApiKey`, which the real `HttpClient` does not have. Don't treat the mock as the client's contract.
- Integration: `pnpm run test:integration`, against the live API. The suite self-skips when `DEFINDEX_API_KEY` is unset, so a green run is not proof it executed.
