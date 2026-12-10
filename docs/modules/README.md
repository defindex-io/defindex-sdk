# Module docs

One doc per module, read only the one you are about to change. Rules: the "Module docs" section of `CLAUDE.md`.

| Doc | Source | One line |
|---|---|---|
| [sdk-client.md](sdk-client.md) | `src/defindex-sdk.ts`, `src/index.ts` | `DefindexSDK` facade: one method per API route, network resolution, package exports |
| [http-client.md](http-client.md) | `src/clients/http-client.ts` | Axios wrapper: Bearer auth, BigInt-safe bodies, raw API error passthrough |
| [types.md](types.md) | `src/types/` | Exported request/response interfaces and enums for the DeFindex API |
