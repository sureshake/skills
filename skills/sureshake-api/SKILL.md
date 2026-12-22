---
name: sureshake-api
description: Call the Sureshake REST API correctly with an API key, including which routes accept a key, the response and error formats, pagination, rate limits and idempotency. Use when writing a script, integration or agent that talks to api.sureshake.com.
---

# Calling the Sureshake API

The base URL is `https://api.sureshake.com` and every route is under `/v2`.

- Reference: https://docs.sureshake.com/reference/
- OpenAPI document: https://docs.sureshake.com/reference/openapi.json
- Guide: https://docs.sureshake.com/developers/authentication/
- Company lookup and contacts: https://docs.sureshake.com/developers/company-lookup/
- Firm tokens (`api_at_`), a separate credential for one firm: https://docs.sureshake.com/developers/firm-credentials/

Never call `/api/v1`, `/api/trpc`, `/v2/trpc` or `/v2/admin-control-plane/rpc`. They are not part of the public API.

## Authentication

Send an API key as `X-API-Key: sk_...`, or as `Authorization: Bearer sk_...`. Keep keys on the server, because CORS blocks `X-API-Key` in browsers.

There are two kinds of `sk_...` API keys:

- **Company API keys**: Created in a claimed company's **Workspace settings** under **Company API Keys**. Bound to that company, billed against its membership plan for `POST /v2/companies/lookup`, and active while the creator remains an owner or active admin.
- **Personal API keys**: Created under **Settings > Security > API Keys** (session-only). Act as the user across what they can reach at Read or Write permission, using the Free lookup tier on `POST /v2/companies/lookup`.

## Check the operation before calling it

Look up the exact HTTP method and path in the [public OpenAPI document](https://docs.sureshake.com/reference/openapi.json). Check the operation's security alternatives and required permissions. Use an API key only where `ApiKeyAuth` is listed. An empty security alternative allows anonymous access. A successful public read cannot prove that a key works. If the operation is missing or its authentication is unclear, check the [authentication guide](https://docs.sureshake.com/developers/authentication/) before proceeding. Never extract a browser session or ask someone to paste credentials in chat.

- To check a configured key, use `GET /v2/organizations/me`. Report the status without disclosing membership details.
- For a company lookup, `POST /v2/companies/lookup` accepts a Read key or a firm token with `companies:lookup`. The lookup consumes quota.
- For a person's first sign-in, use [account setup](https://docs.sureshake.com/start/create-your-account/). An organization, OAuth client or API key cannot substitute for a personal account.

On `401`, check credential type and expiry locally. On `403`, check scope, ownership and resource access. Never silently escalate permissions or retry as a different identity.

## Responses

- Item: `{ "data": {...}, "meta": { "timestamp": "..." } }`.
- List: `{ "data": [...], "meta": { "total", "limit", "offset", "hasMore" } }`.
- Some routes differ. `GET /v2/directory` returns `data`, `pagination`, `resultCount` and `facets`. Check the route's schema in the reference.
- Error: `{ "error": { "code", "message", "details?", "traceId?" } }`. Branch on status and `code`, not `message`. Every response has an `x-trace-id` header. Include it when you report a failure.
- Schema validation failures are `400` with code `FST_ERR_VALIDATION`, `message` is plain text, and `details.issues` lists each problem with its `code`, `path` and `message`. Validation runs before authentication, so `400` can come before `401`.

## Paging, limits, retries

- Offset lists: `limit` (usually 1 to 100, default 20) and `offset`. Continue while `meta.hasMore` is true.
- Cursor lists: `GET /v2/directory` returns `pagination.nextCursor`. Pass it back as `cursor`.
- On `429`, inspect the error reason, quota headers and `Retry-After`. Stop if the quota is exhausted.
- For transient failures on safe reads, use bounded backoff. After a timeout or ambiguous write, check the resulting state before retrying. Use idempotency only where the operation supports it.
- Organization writes accept `X-Idempotency-Key: <uuid>`. Reuse the same value on retry. A replay returns the stored response with `x-idempotency-replayed: true`. The same value with a different request returns `422`, and `409` means the first request is still running.

## Check a configured key

Run on a trusted server with shell tracing disabled. Keep the key out of command arguments.

```sh
: "${SURESHAKE_API_KEY:?Set the key locally}"
printf 'X-API-Key: %s\n' "$SURESHAKE_API_KEY" |
  curl -sS -H @- -o /dev/null -w '%{http_code}\n' https://api.sureshake.com/v2/organizations/me
```

## Safety

- Ask the user before making a write. These are live records.
- Never print, log or commit an API key.
