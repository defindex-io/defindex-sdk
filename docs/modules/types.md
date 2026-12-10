# Types

**Source:** `src/types/`

## Purpose

Every request and response shape of the DeFindex API as TypeScript interfaces and enums. The folder is re-exported from the package root, so every name is public API and renaming one is a breaking change. No runtime logic beyond enum values.

## Gotchas & invariants

- **Three role vocabularies, not interchangeable.** `VaultRoles` is kebab-case and goes in the URL path. `VaultRolesConfig` uses camelCase keys and goes in create-vault bodies. `VaultGetRoleMethods` holds snake_case contract method names and comes back in `VaultRoleResponse.function_called`. Using the wrong one yields a 404 or a rejected body.
- **`Instruction` is not the rebalance type.** `RebalanceParams.instructions` is `InstructionParam[]`. They differ for swaps: `Instruction` has `amount_in`/`amount_out_min` (or `amount_out`/`amount_in_max`) plus a required `deadline`; `InstructionParam` has a single `amount` plus optional `slippageToleranceBps` and `deadline`. Nothing in `src/` uses `Instruction`.
- **Amount types are deliberately mixed.** Request params use `number[]` amounts, while managed-funds responses and the parsed `sendTransaction` results (`sharesMinted`, `amountsOut`, `feeCharged`) are strings so large values keep precision. `HttpClient` serializes `bigint` on the way out.
- `simulationResponse` and `VaultTransactionResponse.params` are `unknown` on purpose; narrow with a type guard rather than reintroducing `any`.
- `TransactionResponse.xdr` is `string | null`: `null` for smart-wallet callers, who use `operationXDR`.
- Create-vault fees are basis points on both endpoints but named differently: `vaultFeeBps` on `CreateVaultParams`, `vaultFee` on `CreateVaultAutoInvestParams`. Match the endpoint.
- `DepositToVaultParams` is a deprecated alias of `DepositParams`. Keep it; don't add new aliases.
- Exported but unused in `src/` (consumer-facing only): `SendXdrDto` (`sendTransaction` builds `{ xdr }` inline), `VaultMethods`, `VaultInfoInvocationMethods`, `VaultSetRoleMethods`.

## Contracts with other modules

- New types must be exported from `src/types/index.ts`, or consumers can't import them.
- `VaultRoles` values are URL path segments built by `DefindexSDK`; changing one changes the route.

## Testing

- No dedicated tests. `tsc` is the real check (`pnpm run build`, `strict: true`); `tests/defindex-sdk.test.ts` imports most param types and is compiled by `ts-jest`.
- Tests are excluded from the build, so a type error in `tests/` only surfaces when jest runs.
