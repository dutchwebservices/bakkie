---
name: bakkie-typescript-integration
description: Integrate an existing TypeScript, React, Next.js, Node.js, or BFF application with Bakkie using the bakkie package. Use when adding typed entity CRUD, runtime authentication/users, connected own-runtime user, service-account, application-cache, schema, object-storage, function, cron, webhook, event-stream, or application-log adapters, OpenAPI-derived types, or server telemetry to a Bakkie project.
---

# Bakkie TypeScript Integration

Turn an existing TypeScript application into a working Bakkie client in one focused pass. Read [the runtime API reference](references/runtime-api.md) before making integration decisions.

## Agency portal connection journey

For an existing TypeScript Vite + React or Next.js frontend targeting the Agency Client Portal template, use the guided CLI flow first:

```sh
bakkie frontend inspect .
bakkie frontend connect . --project PROJECT_ID
bakkie frontend diff .
bakkie frontend apply .
```

Read `.bakkie/INTEGRATE.md` and connect the existing screens to the generated SDK adapter. Preserve the current design, inspect existing authentication, replace mock success paths, and keep document access on the portal APIs. Apply is only scaffolding; it is not a completed integration.

Use three persistent staging accounts in a private credentials JSON outside the repository. Allow the local preview origin in runtime CORS, install Chromium, and run `bakkie frontend verify . --credentials-file /absolute/private/accounts.json`. The CLI builds and starts the real frontend, signs in through its screens, uploads and downloads files, checks both customer-isolation directions and anonymous denial, and verifies sign-out. Inspect `.bakkie/verification.json`; never substitute mocked success or skipped checks.

After reviewing application edits and passing results, deploy with `bakkie frontend ship . --repo owner/repository`. This requires fresh evidence for unchanged source and uses a new branch. Deployment submission is not completion: inspect hosting status and rerun verification with `--app-url LIVE_FRONTEND_URL` after hosting succeeds. Keep the lower-level flow below for other application types.

## Workflow

1. Inspect the target repository: framework, package manager, existing auth state, API boundary, tests, and `.env.example`.
2. Obtain the project's generated runtime URL. Prefer `bakkie apps get APP_ID --output json`; otherwise use the supplied runtime URL. Fetch `GET /openapi.json` to derive entity names and fields.
3. Install the SDK from the public source release:

   ```bash
   npm install bakkie
   ```

4. Add one small client module, such as `src/lib/bakkie.ts`. Use `createBakkieClient` and one public runtime URL env variable:

   ```ts
   import { createBakkieClient } from "bakkie";

   export const bakkie = createBakkieClient({
     url: import.meta.env.VITE_BAKKIE_URL,
     persistSession: true,
   });
   ```

   For Next.js browser code use `NEXT_PUBLIC_BAKKIE_URL`. For a server/BFF use `BAKKIE_APP_URL`.

5. Define TypeScript entity types from the project's OpenAPI schema, then use `bakkie.entities.collection<T>(name)`. Keep data access in the existing app service layer rather than scattering raw fetch calls through UI components.
6. Implement the requested user flow end to end: sign-in/session handling, entity read/write, storage upload when needed, and a visible success/error state. Use runtime errors directly; do not invent local permission checks.
7. Add a real test for the flow. Use unit tests for client/service behavior and Playwright for sign-in plus the relevant create/read/update/delete or upload workflow.
8. Run the repository's formatter, type check, test suite, and production build. Fix failures before reporting completion.

When the application has its own server, user store, service-account store, or object store, also follow the Own Server or BFF section. Adapt the existing services; do not create parallel storage merely to make dashboard management work.

## Security Boundary

- Browser code may use only the generated runtime URL and an end-user access token.
- Never place `BAKKIE_RUNTIME_TOKEN`, machine-client secrets, database credentials, or other server secrets in browser environment variables.
- `createBakkieRuntime` is server-only connection plumbing. Its optional user, service-account, schema, storage, cache, function, cron, webhook, event-stream, and log-history adapters execute bounded control-plane commands through the application's own services; the connection credential itself never authorizes public application API access.
- Keep `auth.users`, webhook administration, event history, and scheduled-run controls in authenticated staff/admin surfaces. The runtime independently enforces these permissions.
- Do not bypass owner-scoped data rules with client-side filtering.

## Own Server or BFF

For a server the customer operates, first run:

```bash
bakkie runtime connect --project PROJECT_ID
```

This creates a project-only connection and writes server-only values to `.env.local`. Use both helpers on the server. If users or objects must be manageable from the dashboard or CLI, inspect the existing user, auth, and storage services first, then adapt those services directly:

```ts
import { createBakkieClient, createBakkieRuntime } from "bakkie";

const runtime = createBakkieRuntime({
  service: "api",
  users: {
    async list() {
      return userRepository.list().then((users) => users.map(toBakkieUser));
    },
    async listRoles() {
      return roleRepository.listAssignable().then((roles) =>
        roles.map((role) => ({
          key: role.key,
          label: role.name,
          description: role.description,
        })),
      );
    },
    async create({ username, password, email, name, roles }) {
      const user = await userService.create({ username, password, email, name, roles });
      return toBakkieUser(user);
    },
    async remove(userRef) {
      await userService.remove(userRef);
    },
  },
  serviceAccounts: {
    async list() {
      return serviceAccountRepository.listPublic();
    },
    async create({ name, clientId, clientSecret, scopes }) {
      // The existing credential service must hash clientSecret and persist
      // only the hash. Make this idempotent by clientId because commands can
      // be retried. Never include a secret or hash in this result.
      return toBakkieServiceAccount(
        await serviceAccountService.create({
          name,
          clientId,
          secret: clientSecret,
          scopes,
        }),
      );
    },
    async remove(accountRef) {
      await serviceAccountService.revoke(accountRef);
    },
  },
  storage: {
    async list(input) {
      return objectStore.list(input);
    },
    async write({ key, data, contentType }) {
      return objectStore.write({ key, body: data, contentType });
    },
    async read(key) {
      const object = await objectStore.read(key);
      return { ...object.metadata, data: object.body };
    },
    async remove(key) {
      await objectStore.remove(key);
    },
  },
  cache: {
    async list({ prefix, limit, cursor }) {
      return cacheService.listLogicalKeys({ prefix, limit, cursor });
    },
    async get(key) {
      return cacheService.getJson(key);
    },
    async set({ key, value, ttlSeconds }) {
      return cacheService.setJson({ key, value, ttlSeconds });
    },
    async remove(key) {
      await cacheService.remove(key);
    },
    async clear({ prefix, all }) {
      return cacheService.clear({ prefix, all });
    },
  },
  schema: {
    async read() {
      const current = await schemaService.describe();
      return {
        revision: current.revision,
        schema: { entities: current.collections.map(toBakkieSchemaCollection) },
      };
    },
    async apply({ schema, expectedRevision }) {
      // This must validate and apply migrations inside the application's
      // normal migration/authorization boundary, not through raw DB access.
      const applied = await schemaService.applyDeclarativeModel({
        schema,
        expectedRevision,
      });
      return {
        revision: applied.revision,
        schema: { entities: applied.collections.map(toBakkieSchemaCollection) },
      };
    },
  },
  functions: {
    async list() {
      return functionRegistry.listPublic().then((functions) =>
        functions.map(toBakkieFunction),
      );
    },
    async invoke(functionRef, { payload }) {
      const startedAt = Date.now();
      const result = await functionRegistry.invokeAuthorized(functionRef, payload);
      return { result, duration_ms: Date.now() - startedAt };
    },
    async update(functionRef, changes) {
      return toBakkieFunction(
        await functionRegistry.updateAdminSettings(functionRef, changes),
      );
    },
  },
  cron: {
    async listTargets() {
      return scheduler.listSchedulableTargets();
    },
    async list() {
      return scheduler.listSchedules();
    },
    async create(input) {
      return scheduler.createSchedule(input);
    },
    async update(scheduleRef, changes) {
      return scheduler.updateSchedule(scheduleRef, changes);
    },
    async remove(scheduleRef) {
      await scheduler.removeSchedule(scheduleRef);
    },
    async run(scheduleRef) {
      return scheduler.runNow(scheduleRef);
    },
  },
  webhooks: {
    listEventTypes: () => webhookService.listAllowedEventTypes(),
    list: () => webhookService.listSubscriptions(),
    create: (input) => webhookService.createSubscription(input),
    update: (subscriptionRef, changes) =>
      webhookService.updateSubscription(subscriptionRef, changes),
    async remove(subscriptionRef) {
      await webhookService.removeSubscription(subscriptionRef);
    },
    rotateSecret: (subscriptionRef) =>
      webhookService.rotateSigningSecret(subscriptionRef),
    retry: (subscriptionRef) =>
      webhookService.retryLatestFailedDelivery(subscriptionRef),
  },
  eventStream: {
    listChannels: () => eventService.listChannels(),
    list: (input) => eventService.listHistory(input),
    publish: (input) => eventService.publishAuthorized(input),
    connection: async () => ({
      streamUrl: "https://events.example.com/v1/stream",
      historyUrl: "https://events.example.com/v1/history",
      authMode: "bearer",
    }),
  },
  logsAdapter: {
    listSources: () => logService.listSources(),
    query: (input) => logService.queryProjectHistory(input),
  },
  integrations: {
    redis: () => cache.healthCheck(),
    "object-file-api": () => objectRoutes.healthCheck(),
  },
});
await runtime.start();

const client = createBakkieClient({
  url: process.env.BAKKIE_APP_URL,
  accessToken: () => currentRequestAccessToken(),
});
```

Forward the current caller's token to `createBakkieClient`; do not replace it with the telemetry credential.

The adapter is the security boundary for an own runtime:

- Keep password policy, hashing, duplicate checks, role validation, and audit logging in the existing `userService`.
- Implement `listRoles` whenever dashboard or CLI administrators may assign roles. Publish only roles the application explicitly permits, use stable application-owned keys, and validate the selected key again in `create`; Bakkie never grants permissions by itself.
- Map only safe user fields from `list` and `create`; never expose a password or password hash.
- Treat `userRef` as an id, username, or email only when the existing service supports that lookup safely.
- Start the runtime once per long-running server process, never in a browser or per request.
- Call `await runtime.users.sync()` after user mutations that happen outside the adapter.
- Add unit tests proving create uses the normal password-hashing path and list results contain no credential fields.
- Verify the live bridge with `bakkie users list PROJECT_ID`, create a disposable user, delete it, and confirm both the application and dashboard update.
- Keep service-account scope validation, secret hashing, duplicate-client checks, token issuance, revocation, and audit logging in the existing application service.
- Return only public service-account fields: `id`, `name`, `client_id`, `scopes`, `token_url`, `created_at`, and `updated_at`. The token URL must be relative or HTTPS and owned by the application.
- Never return, log, or synchronize a one-time client secret or stored secret hash. Bakkie delivers the generated secret once and removes it from command storage immediately after claim.
- Verify service accounts with `bakkie service-accounts list PROJECT_ID`, create a disposable credential, exchange it at the application's returned token endpoint, revoke it, and confirm exchange then fails.
- Keep object-store credentials inside the application. Return only safe object metadata (`key`, `size`, content type, etag, and timestamps).
- Enforce the application's normal key validation, authorization, retention, and audit path inside the storage adapter.
- Dashboard and CLI transfers are capped at 4 MiB. Use the public application storage API or a signed upload flow for larger objects.
- Verify object storage with `bakkie storage status PROJECT_ID`, then list, upload, download, and delete one disposable object.
- Treat the `cache` adapter as an administration boundary, not as a generic store client. Implement only logical-key list/get/set/delete/clear operations and JSON values; never accept arbitrary cache commands or expose connection details.
- Namespace physical cache keys by both organization and project, for example `org:{orgId}:app:{appId}:cache:{logicalKey}`. Strip that prefix from every result and prove with tests that a second project cannot list, read, overwrite, delete, or clear those keys.
- Preserve the SDK bounds: keys/cursors at most 512 characters, list pages at most 200 entries, JSON values at most 64 KiB, and TTL at most 30 days. Require a non-empty prefix or explicit `all: true` for clear.
- Verify Application Cache with `bakkie cache status PROJECT_ID`; then set, get, list, delete, and prefix-clear disposable `smoke/` keys. Do not claim cache management is integrated from a health probe alone.
- Keep the Functions registry static and application-owned. `list()` may expose only safe metadata; `invoke()` must use the application's normal authorization and business-logic path; `update()` may change only enabled state, auth mode, and bounded rate-limit settings. Never accept source code, module paths, URLs, shell commands, or arbitrary configuration through this adapter.
- Make function invocations idempotent where the handler performs durable work because a connected command can be retried. Preserve the SDK's 64 KiB invocation payload and 256 KiB result bounds, return safe JSON only, and mask internal errors. Verify with `bakkie functions status PROJECT_ID`, `bakkie functions list PROJECT_ID`, a disposable `bakkie functions invoke`, and `bakkie functions configure` followed by cleanup.
- The Cron adapter is schedule administration, not a remote code executor. Persist schedules in the application's durable store and expose only stable, explicitly schedulable function/action references from `listTargets()`. Never accept source code, callback URLs, module paths, or shell commands as targets.
- Use exactly five cron fields and a UTC or IANA timezone. Preserve the SDK bounds of 500 schedules, 200 targets, 64 KiB payloads, and 256 KiB manual-run results. Return `next_run_at`, `last_run_at`, and `last_run_status` from the application's scheduler so the dashboard reflects actual execution state.
- Execute scheduled and manual runs through the same authorization and target-dispatch path. Acquire a distributed lock or lease per schedule occurrence, attach an idempotency key, define an overlap policy, retry transient failures with bounded backoff, and write an audit record for create, update, pause, run, failure, and delete. Multiple server replicas must not execute the same occurrence twice.
- Verify Cron with `bakkie cron status PROJECT_ID` and `bakkie cron targets PROJECT_ID`; create a disposable disabled schedule, list it, update and enable it, run it manually, inspect the result and schedule metadata, delete it, and confirm the final list no longer contains it.
- Keep webhook subscriptions and delivery records in the application's durable store. `listEventTypes()` may expose only stable event keys the application really publishes; validate those keys and optional entity filters again when creating or updating a subscription.
- Accept only public HTTPS destinations. Resolve DNS before every delivery, reject private, loopback, link-local, multicast, documentation, and reserved addresses, and revalidate redirects or disable them. This application-side validation is required to prevent DNS rebinding and SSRF.
- Store webhook signing secrets encrypted at rest. Return plaintext only from `create()` or `rotateSecret()` so Bakkie can reveal it once; never return a secret from `list()`, telemetry, logs, or errors. Sign a timestamp, stable event id, and raw body with HMAC-SHA256 and enforce replay protection at the receiver.
- Use durable delivery ids, explicit timeouts, bounded exponential backoff with jitter, idempotency keys, and safe audit records. Return only a short sanitized `last_error`; never expose response bodies, stack traces, credentials, or internal URLs.
- Verify Webhooks with `bakkie webhooks status PROJECT_ID`, `event-types`, and `list`; create a disabled disposable subscription against a disposable receiver, enable it, deliver and verify one signed event, exercise one retry and secret rotation, delete it, and confirm the final list and receiver data are clean.
- Keep event persistence, channel authorization, retention, cursor pagination, replay behavior, and live fan-out inside the application. The Event Stream adapter is an administration bridge, not a generic message-broker client.
- `listChannels()` may expose at most 200 stable application-owned channels. `list()` must enforce project scope and all filters again, return at most 200 events, and use opaque cursors. `publish()` must call the application's normal validated, authorized, idempotent, and audited dispatch path.
- Return only public HTTPS `streamUrl` and optional `historyUrl` metadata with `authMode` set to `bearer` or `cookie`. Never return a token, cookie, credential, internal broker URL, provider detail, or unrestricted publish endpoint.
- Preserve the SDK bounds of 50 event-type filters and 64 KiB JSON object payloads. Bakkie scrubs payloads from durable command history, but the application must also keep payloads and errors out of telemetry and logs when they may contain personal or secret data.
- Verify Event Stream with `bakkie events status PROJECT_ID`, `channels`, `list`, `publish`, and `connection`. Publish only to a dedicated smoke channel with short retention, then remove the disposable event through the application's retention or administration path because the bridge intentionally has no arbitrary delete operation.
- Keep connected application log history read-only and application-owned. `listSources()` may expose only stable safe source keys; `query()` must re-enforce project scope and administrator authorization for every request, apply all supplied filters, return at most 200 entries, and use opaque cursors.
- Return stable entry ids, ISO-8601 timestamps, bounded messages, and JSON-safe attributes only. Redact credentials, authorization headers, cookies, personal data, internal addresses, provider details, stack traces, and raw exception objects before they cross the adapter. Never expose a log-store credential or accept raw SQL, pipeline expressions, shell commands, or another arbitrary query language.
- Preserve the SDK's level, source, service, environment, text, logger, request-id, trace-id, time-range, cursor, and limit validation. Bakkie scrubs query text and returned entries from durable command history, but application-side redaction and retention remain mandatory.
- Verify Application Logs with `bakkie runtime-logs status PROJECT_ID`, `sources`, and a bounded `list` query against a synthetic request id. Generate that entry through the application's normal logging path and clean it through normal retention; the bridge intentionally has no arbitrary delete operation.

SDK 0.6.8 reports a versioned integration manifest on every heartbeat. `users` verifies `runtime-users`; when its adapter implements `listRoles`, the heartbeat also carries the safe, assignable role catalog used by the Bakkie selector. `serviceAccounts` verifies `service-accounts` and unlocks dashboard and CLI credential management. `storage` verifies `blob-storage`. `cache` verifies Application Cache and is the only integration that unlocks dashboard and CLI cache writes. A `schema` adapter verifies `schema-builder` and is the only integration that unlocks the dashboard schema editor. Its `read()` must return a stable revision and canonical declarative model. Its `apply()` must require that revision, authorize the change, validate it, run any migration atomically through the application's own migration layer, and return the new canonical snapshot. `functions` verifies `bakkie-functions`; `cron` verifies Cron when all six scheduler operations are present; `webhooks` verifies webhook management only when all seven subscription operations are present; `eventStream` verifies Event Stream management only when all four operations are present; `logsAdapter` verifies Application Logs only when both source discovery and bounded query operations are present. Bakkie never receives database credentials, scheduler credentials, executable source, stored webhook secrets, event-stream credentials, or log-store credentials.

Do not add a schema adapter merely because an application has a database. If the application cannot safely translate a declarative model into a migration with revision conflict protection, leave Schema Builder as not integrated. Schema, service-account, cache, function, Cron, Webhooks, Event Stream, and Application Logs probes may report diagnostics, but deliberately never unlock management. Add bounded, side-effect-free probes only for `redis`, `event-stream`, and `object-file-api`. A probe returns `true` only after checking the real service boundary in the current process. Never hardcode success, perform mutations from a probe, or include raw errors, URLs, or credentials in its result. Functions, Cron, Webhooks, Event Stream, and Application Logs require their explicit adapters; a readiness probe alone must remain degraded.

The dashboard distinguishes enabled, degraded, missing, and offline capabilities. A missing adapter or stale connection must remain unavailable; do not work around the resulting 409 by copying users, object credentials, or application secrets into control-plane storage. Use the project overview's integration matrix as the completion checklist and fix every non-enabled capability requested by the user.

## Completion Standard

Report the changed client module, supplied public env variable, entities integrated, connected adapters, test commands/results, and any capability that needs dashboard-side configuration. Do not claim that runtime users, service accounts, object storage, Application Cache, Functions, Cron, Webhooks, Event Stream, or Application Logs are manageable until a live CLI round trip has used the application's real service. Do not claim that an integration is complete until the application actually performs the requested runtime operation and every disposable verification resource has been removed or covered by a verified short retention policy.
