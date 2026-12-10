# HTTP Client

**Source:** `src/clients/http-client.ts`

## Purpose

`HttpClient` owns transport for the whole SDK: base URL, timeout, Bearer auth, BigInt-safe request bodies and error shaping. `DefindexSDK` routes every call through one instance, so a change here affects every SDK method. The class is re-exported from the package root, so its constructor and methods are public API.

## Gotchas & invariants

- **Rejected values are not `Error` instances.** The response interceptor rejects with `error.response.data` (the raw API body) whenever the server responded, discarding the `AxiosError`. Only network-level failures reject with the original error. In a `catch`, `e.message` is often `undefined`; never assume `instanceof Error` downstream.
- **The custom `transformRequest` replaces axios's default transform.** Object bodies are `JSON.stringify`ed with a replacer that turns `bigint` into its decimal string (plain `JSON.stringify` throws on BigInt). Because the default is gone, axios no longer special-cases `FormData`, `URLSearchParams`, streams or buffers; non-object bodies pass through untouched. Keep the BigInt replacer if you edit it.
- The `Authorization: Bearer <apiKey>` header is added only when `apiKey` is truthy. An empty key yields a client with no auth header, which is how `DefindexSDK` builds an unauthenticated client; it fails only at request time.
- The constructor takes three positional args `(baseURL, apiKey, timeout = 30000)`, not an options object.
- `get` and `post` return `response.data`; callers never see an `AxiosResponse`.
- `buildUrlWithQuery` is not called anywhere in `src/` (`DefindexSDK` builds URLs with template literals) but it is public API, so removing it is a breaking change. It drops only `undefined`/`null`: an empty string still yields `key=`.
- The file disables `@typescript-eslint/no-explicit-any`. This is the one sanctioned `any` island; the rest of `src/` stays `unknown`-typed.

## Contracts with other modules

- `DefindexSDK` relies on the error passthrough: it does no error wrapping of its own, so consumers see exactly what the API returned.
- `axios` is the package's only runtime dependency.

## Testing

- `tests/http-client.test.ts`, run with `pnpm test`.
- axios is mocked globally in `tests/setup.ts`, so `axios.create` never applies the real config. The BigInt test only checks that `post` received the raw object, and the error tests never run the interceptor (`interceptors.response.use` is a bare `jest.fn()`). Only the constructor header shape and `buildUrlWithQuery` are genuinely covered.
- If you change the interceptor or the transform, add a test that does not rely on the global axios mock.
