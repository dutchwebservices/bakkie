# Runtime API Reference

Use this reference while integrating the TypeScript SDK. The SDK surface mirrors these generated runtime endpoints.

| Capability | SDK entry point | Runtime path | Caller |
| --- | --- | --- | --- |
| Entity CRUD | `entities.collection<T>(name)` | `/api/entity/{entity}` | End user or machine token |
| Sign-in/current user | `auth.signIn`, `auth.me` | `/api/auth/login`, `/api/auth/me` | Public sign-in, then user token |
| Generated-runtime users | `auth.users` | `/api/auth/users` | Runtime admin only |
| Own-runtime users | `createBakkieRuntime({ users })` | Connected command/sync protocol | Existing server user service |
| Own-runtime service accounts | `createBakkieRuntime({ serviceAccounts })` | Connected command protocol | Existing server credential service |
| Machine token exchange | `auth.machineToken` | `/api/auth/m2m/token` | Server only; never browser secrets |
| Object storage | `storage` | `/api/storage/objects/{key}` | End user or machine token |
| Own-runtime object storage | `createBakkieRuntime({ storage })` | Connected command protocol | Existing server object store |
| Own-runtime functions | `createBakkieRuntime({ functions })` | Connected command protocol | Existing function registry |
| Own-runtime cron | `createBakkieRuntime({ cron })` | Connected command protocol | Existing scheduler |
| Own-runtime webhooks | `createBakkieRuntime({ webhooks })` | Connected command protocol | Existing subscription and delivery service |
| Own-runtime event stream | `createBakkieRuntime({ eventStream })` | Connected command protocol | Existing event store and live stream |
| Own-runtime application logs | `createBakkieRuntime({ logsAdapter })` | Connected command protocol | Existing structured log service |
| Realtime event stream | `events.subscribe` | `/api/events/stream` | Runtime admin only |
| Managed-runtime webhooks | `events.webhooks` | `/api/events/webhooks` | Runtime admin only |
| Function call | `functions.invoke` | Function route | Function's configured auth mode |
| Scheduled runs | `functions.cron` | `/api/functions/.../cron/...` | Runtime admin only |
| Health/schema | `health.check`, `health.openapi` | `/health`, `/openapi.json` | Public |

## Type Pattern

Use the `components.schemas` section in `/openapi.json` as the source of truth. Example:

```ts
type Product = {
  title: string;
  price: number;
  imageKey?: string;
};

const products = bakkie.entities.collection<Product>("products");
```

The SDK automatically returns `id`, `created_at`, `updated_at`, and (when applicable) `owner_id` alongside the declared entity fields.

## React Pattern

Keep Bakkie calls in a service/hook rather than rendering them inline:

```ts
export async function createProduct(input: Product) {
  return bakkie.entities.collection<Product>("products").create(input);
}
```

After sign-in, call `bakkie.auth.setAccessToken(session.access_token)`. Set `persistSession: true` only when the product deliberately keeps a browser session across reloads.

## Connected Own-Runtime Users

Use `createBakkieClient().auth.users` only when calling a generated runtime's
admin user endpoints. For an application that owns its server and user store,
configure `createBakkieRuntime({ users })` instead. The adapter must wrap the
existing repository/service rather than introducing a second user database.

```ts
const runtime = createBakkieRuntime({
  service: "api",
  users: {
    list: async () => (await userRepository.list()).map(toBakkieUser),
    create: async (input) => toBakkieUser(await userService.create(input)),
    remove: async (userRef) => userService.remove(userRef),
  },
});

await runtime.start();
```

The control plane stores only a synchronized safe profile index. Passwords are
delivered only to the connected server for a create command and must be hashed
by the application's normal auth service. Passwords and hashes must never
appear in adapter results, telemetry, logs, or sync output.

A proper connection requires all of the following:

1. `bakkie runtime connect --project PROJECT_ID` has configured the server.
2. SDK 0.4.0 or newer is running in a long-lived server process.
3. A `users` adapter is configured and advertises the `runtime-users` capability.
4. The runtime heartbeat is current.

After an out-of-band user mutation, call `await runtime.users.sync()`. Verify
the bridge with `bakkie users list PROJECT_ID`, followed by disposable
create/delete commands.

## Connected Own-Runtime Service Accounts

For an application that owns its machine-credential store and token issuer,
configure `createBakkieRuntime({ serviceAccounts })`. The adapter wraps the
existing credential service; Bakkie does not create a second credential store.

```ts
const runtime = createBakkieRuntime({
  service: "api",
  serviceAccounts: {
    list: async () =>
      (await credentialRepository.list()).map(toBakkieServiceAccount),
    async create({ name, clientId, clientSecret, scopes }) {
      const account = await credentialService.create({
        name,
        clientId,
        secret: clientSecret,
        scopes,
      });
      return toBakkieServiceAccount(account);
    },
    remove: async (accountRef) => credentialService.revoke(accountRef),
  },
});

await runtime.start();
```

Bakkie generates the client id and one-time secret. The create command delivers
the secret to one authenticated runtime connection and scrubs it from command
storage as soon as it is claimed. The application must validate the requested
scopes and use its normal secret-hashing, duplicate-check, audit, and revocation
paths. Store only a secure hash.

`create()` must be idempotent by `clientId`. If the application commits the
credential but the result cannot reach Bakkie, a retried command must return the
existing public account metadata rather than creating another credential.

`list()` and `create()` return only `id`, `name`, `client_id`, `scopes`,
`token_url`, `created_at`, and `updated_at`. `token_url` must be relative or an
HTTPS endpoint owned by the application. The SDK discards secret and hash
fields from adapter results, but the adapter must not return or log them.

Token exchange stays in the application at `token_url`; the Bakkie control plane
cannot mint an external runtime token. A proper connection requires SDK 0.6.8
or newer, the explicit `serviceAccounts` adapter, and a current authenticated
heartbeat. A `service-accounts` health probe is diagnostic-only and never
enables management.

Verify with a disposable credential:

```bash
bakkie service-accounts list PROJECT_ID
bakkie service-accounts create PROJECT_ID --name reporting --scope 'reports:read'
bakkie service-accounts delete PROJECT_ID CLIENT_ID
```

Securely retain the create response's one-time secret, verify it exchanges at
the returned application endpoint, then confirm the exchange fails after
deletion.

## Connected Own-Runtime Object Storage

Use `createBakkieClient().storage` for the generated runtime storage API. For an
application that owns its server and object store, configure
`createBakkieRuntime({ storage })` so project admins can manage that store from
the dashboard and CLI without exposing provider credentials.

```ts
const runtime = createBakkieRuntime({
  service: "api",
  storage: {
    list: (input) => objectStore.list(input),
    write: async ({ key, data, contentType }) =>
      objectStore.write({ key, body: data, contentType }),
    read: async (key) => {
      const object = await objectStore.read(key);
      return { ...object.metadata, data: object.body };
    },
    remove: (key) => objectStore.remove(key),
  },
});

await runtime.start();
```

A proper storage connection requires all of the following:

1. `bakkie runtime connect --project PROJECT_ID` has configured the server.
2. SDK 0.6.8 or newer is running in a long-lived server process.
3. A `storage` adapter verifies the `blob-storage` capability.
4. The authenticated runtime heartbeat is current.

The control plane stores only safe capability and object metadata. Storage
credentials remain in the application. Dashboard and CLI file transfers are
limited to 4 MiB; use the application's public storage API or signed URLs for
larger files. Verify with `bakkie storage status PROJECT_ID`, then perform a
disposable list/upload/download/delete round trip.

## Connected Own-Runtime Application Cache

Configure `createBakkieRuntime({ cache })` when project administrators need to
manage project-scoped cached JSON values from the dashboard or CLI. Adapt the
application's existing cache service; do not expose its connection credential
or a generic command endpoint.

```ts
const runtime = createBakkieRuntime({
  service: "api",
  cache: {
    list: (input) => cacheService.listLogicalKeys(input),
    get: (key) => cacheService.getJson(key),
    set: (input) => cacheService.setJson(input),
    remove: (key) => cacheService.remove(key),
    clear: (input) => cacheService.clear(input),
  },
});

await runtime.start();
```

The adapter receives project-relative keys only. Prefix every physical key by
organization and project, for example
`org:{orgId}:app:{appId}:cache:{logicalKey}`, and strip that prefix from all
returned metadata. Enforce isolation again in the application service so one
project cannot list, read, overwrite, delete, or clear another project's
values.

The protocol permits only list/get/set/delete/clear. Keys and cursors are
limited to 512 characters, pages to 200 entries, JSON values to 64 KiB, and
TTL to 30 days. Clearing requires a non-empty prefix or explicit `all: true`.
Returned values are scrubbed from control-plane command history after the
active request completes.

Verify with disposable `smoke/` keys using `bakkie cache status`, `list`,
`get`, `set`, `delete`, and `clear`. A `redis` readiness probe is diagnostics
only and cannot unlock cache management.

## Connected Own-Runtime Schema Builder

For an application that owns its own datastore, configure
`createBakkieRuntime({ schema })` only when it can safely expose its declarative
data model and apply compatible changes through its existing migration layer.
The Bakkie dashboard and CLI can then read and update the model without direct
database access or database credentials.

```ts
const runtime = createBakkieRuntime({
  service: "api",
  schema: {
    async read() {
      const current = await schemaService.describe();
      return {
        revision: current.revision,
        schema: { entities: current.collections.map(toBakkieSchemaCollection) },
      };
    },
    async apply({ schema, expectedRevision }) {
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
});

await runtime.start();
```

`read()` returns the application's canonical model plus an opaque revision.
`apply()` must verify that revision before making any changes, authorize the
request, validate the complete model, run migrations atomically through the
application's normal mechanism, and return the new canonical snapshot. Reject
conflicts rather than overwriting a newer schema. The adapter must never expose
database credentials or execute a raw query supplied by Bakkie.

The portable model uses collections and fields. Supported field types are
`string`, `number`, `integer`, `boolean`, `date`, `datetime`, `object`,
`array`, and `relation`; relations target another collection by name. It is a
bounded interchange format, not a requirement that the application uses a
specific database or ORM.

Verify the bridge with `bakkie runtime schema get --project PROJECT_ID`, then
save the returned `revision`, apply a disposable change with
`bakkie runtime schema apply --project PROJECT_ID --file schema.json
--expected-revision REVISION`, and revert it as part of the test cleanup.

## Connected Own-Runtime Functions

Configure `createBakkieRuntime({ functions })` when the application already owns
a static registry of server-side handlers. Bakkie can list and test-invoke those
handlers and may change only their enabled state, auth mode, and bounded rate
limit. It cannot upload or evaluate source code in the connected application.

```ts
const runtime = createBakkieRuntime({
  service: "api",
  functions: {
    list: async () =>
      (await functionRegistry.listPublic()).map(toBakkieFunction),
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
});

await runtime.start();
```

Expose only stable function ids and safe public metadata. Invocation must pass
through the application's normal authorization, validation, rate limiting,
audit, and business-logic boundary. Never accept source code, module paths,
URLs, shell commands, or arbitrary settings. Payloads are capped at 64 KiB and
results at 256 KiB. Make handlers with durable side effects idempotent because
connected commands can be retried.

Verify with `bakkie functions status PROJECT_ID`, `list`, a disposable
`invoke`, and `configure`. Revert any disposable configuration after the test.

## Connected Own-Runtime Cron

Configure `createBakkieRuntime({ cron })` when the application owns a durable
scheduler. Bakkie manages declarative schedules and requests manual runs; the
application owns persistence, target dispatch, execution, locking, retries,
and audit history.

```ts
const runtime = createBakkieRuntime({
  service: "api",
  cron: {
    listTargets: () => scheduler.listSchedulableTargets(),
    list: () => scheduler.listSchedules(),
    create: (input) => scheduler.createSchedule(input),
    update: (scheduleRef, changes) =>
      scheduler.updateSchedule(scheduleRef, changes),
    async remove(scheduleRef) {
      await scheduler.removeSchedule(scheduleRef);
    },
    run: (scheduleRef) => scheduler.runNow(scheduleRef),
  },
});

await runtime.start();
```

`listTargets()` returns only stable, explicitly schedulable function/action
references. Cron accepts exactly five fields and a UTC or IANA timezone. The
protocol caps a project at 500 schedules and 200 targets, schedule payloads at
64 KiB, and manual-run results at 256 KiB. Return actual `next_run_at`,
`last_run_at`, and `last_run_status` metadata from the scheduler.

Manual and scheduled runs must use the same dispatch path. Acquire a
distributed lock or lease for each schedule occurrence, use an idempotency key,
define an overlap policy, retry transient failures with bounded backoff, and
audit schedule mutations and runs. This prevents two application replicas from
executing one occurrence twice. Cron targets never contain executable source,
callback URLs, module paths, shell commands, or scheduler credentials.

Verify with `bakkie cron status PROJECT_ID`, `targets`, and `list`. Create a
disposable disabled schedule, update and enable it, run it manually, inspect the
result and schedule metadata, delete it, and confirm the final list is clean.

## Connected Own-Runtime Webhooks

Configure `createBakkieRuntime({ webhooks })` when the application already owns a
durable webhook subscription and delivery service. Bakkie manages subscription
settings and requests a retry; the application owns event dispatch, signing,
delivery attempts, backoff, secret storage, and audit records.

```ts
const runtime = createBakkieRuntime({
  service: "api",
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
});

await runtime.start();
```

The adapter exposes safe subscription metadata only. `create()` returns
`{ subscription, signingSecret }`; `rotateSecret()` returns the new secret as a
string or `{ signing_secret }`. Those plaintext secrets are one-time values and
are removed from control-plane command state after the active request. Keep the
application's stored copy encrypted and never return it from `list()`.

Allow only public HTTPS destinations. Resolve the hostname immediately before
every delivery and reject private, loopback, link-local, multicast,
documentation, and reserved addresses. Disable redirects or revalidate every
target to prevent DNS rebinding and SSRF. Sign the raw request body together
with a stable event id and timestamp using HMAC-SHA256; require the receiver to
enforce a replay window. Use durable delivery ids, explicit timeouts, bounded
exponential backoff with jitter, and idempotency keys.

Verify with `bakkie webhooks status PROJECT_ID`, `event-types`, and `list`.
Create a disabled disposable subscription against a disposable receiver,
enable it, verify one signed event, exercise one retry and secret rotation,
delete it, and confirm the final list and receiver data are clean.

## Connected Own-Runtime Event Stream

Configure `createBakkieRuntime({ eventStream })` when the application already
owns a durable event history and authenticated live stream. Bakkie can inspect
bounded history, publish an authorized test event, and show direct connection
metadata; the application remains responsible for persistence, tenant
isolation, authorization, retention, replay, cursors, and live fan-out.

```ts
const runtime = createBakkieRuntime({
  service: "api",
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
});

await runtime.start();
```

`listChannels()` returns at most 200 unique, stable channel keys with labels
and whether an administrator may publish to each channel. `list()` receives
validated channel, event-type, entity, text, time, limit, and opaque cursor
filters and returns at most 200 uniquely identified events. Enforce the
project boundary and caller authorization again inside both methods.

`publish()` accepts a stable event type, channel, and JSON object payload of at
most 64 KiB. Dispatch it through the application's normal validation,
authorization, idempotency, audit, and event-delivery path. Do not expose an
arbitrary broker command or unrestricted callback URL.

`connection()` may return only public HTTPS stream/history URLs and an auth
mode of `bearer` or `cookie`. Never include tokens, cookies, signed URLs,
credentials, internal broker addresses, provider details, or private network
locations. Event payloads are removed from durable control-plane command
history after the active request, but the application must independently keep
sensitive payloads and errors out of telemetry and logs.

Verify with a dedicated smoke channel and bounded retention:

```bash
bakkie events status PROJECT_ID
bakkie events channels PROJECT_ID
bakkie events list PROJECT_ID --channel smoke --limit 25
bakkie events publish PROJECT_ID --channel smoke \
  --event-type smoke.event --payload '{"source":"bakkie-smoke"}'
bakkie events connection PROJECT_ID
```

The bridge intentionally has no arbitrary event deletion operation. Remove the
disposable record through the application's own administration path or verify
that its short retention policy expires it.

## Connected Own-Runtime Application Logs

Configure `createBakkieRuntime({ logsAdapter })` when the application already
owns a structured log store and project administrators need to inspect that
history from Bakkie. This adapter is read-only: Bakkie can discover safe logical
sources and issue bounded structured queries, while the application retains
ownership of ingestion, redaction, storage, retention, and deletion.

```ts
const runtime = createBakkieRuntime({
  service: "api",
  logsAdapter: {
    listSources: () => logService.listSources(),
    query: (input) => logService.queryProjectHistory(input),
  },
});

await runtime.start();
```

`listSources()` returns stable logical source keys and optional safe service
and environment labels. `query()` receives validated level, source, service,
environment, text, logger, request-id, trace-id, time-range, cursor, and limit
filters. It returns at most 200 uniquely identified entries plus an opaque next
cursor. Timestamps must be ISO-8601 values and levels are limited to `DEBUG`,
`INFO`, `WARNING`, and `ERROR`.

Enforce the organization and project boundary inside both adapter methods.
Never accept a raw query language, executable expression, collection name, or
storage address from the control plane. Redact passwords, access tokens,
cookies, authorization headers, personal data, and infrastructure details
before entries reach the adapter. Keep attributes as a bounded JSON object and
return only public logical source names. Query text, correlation identifiers,
and returned entries are removed from durable command state after the active
request completes, but the application must independently keep secrets out of
its own logs.

This historical-query adapter is separate from `bakkie.logs`, which pushes
application telemetry to the central project log sink. Applications can use
either or both paths. A heartbeat or generic health probe without an explicit
`logsAdapter` is diagnostic-only and cannot enable connected log browsing.

Verify the bridge with bounded, non-mutating commands:

```bash
bakkie runtime-logs status PROJECT_ID
bakkie runtime-logs sources PROJECT_ID
bakkie runtime-logs list PROJECT_ID --level ERROR --limit 25
bakkie runtime-logs list PROJECT_ID --request-id REQUEST_ID --limit 25
```

No Bakkie cleanup command is required because the adapter is read-only. Remove
any disposable smoke entries through the application's normal retention or
administration path.

## Verified Integration Manifest

SDK 0.6.8 reports a project-scoped, versioned integration manifest with every
authenticated heartbeat. The dashboard uses this manifest instead of guessing
from environment variables or deployment metadata.

The `users` adapter automatically verifies `runtime-users`. The
`serviceAccounts` adapter automatically verifies `service-accounts`. The
`storage` adapter automatically verifies `blob-storage`. The `cache` adapter
automatically verifies Application Cache. The `schema` adapter
automatically verifies `schema-builder` with `adapter` verification. The
`functions` adapter verifies `bakkie-functions`, the `cron` adapter verifies
schedule management, the `webhooks` adapter verifies webhook management, and
the `eventStream` adapter verifies Event Stream management. The `logsAdapter`
verifies read-only Application Logs browsing. Configure explicit probes only
for the remaining diagnostic capabilities:

```ts
const runtime = createBakkieRuntime({
  users: userAdapter,
  serviceAccounts: serviceAccountAdapter,
  storage: storageAdapter,
  cache: cacheAdapter,
  schema: schemaAdapter,
  functions: functionAdapter,
  cron: cronAdapter,
  webhooks: webhookAdapter,
  eventStream: eventStreamAdapter,
  logsAdapter: applicationLogAdapter,
  integrations: {
    redis: () => cache.healthCheck(),
    "object-file-api": () => objectRoutes.healthCheck(),
  },
});
```

Each probe must be bounded, side-effect-free, and specific to the actual
runtime boundary. Return `true` only when the feature can serve requests in
the current process. A false result or exception becomes `degraded`; exception
content is reported only to the local `onError` callback and is never included
in the heartbeat. Schema Builder, Service Accounts, Application Cache,
Functions, Cron, Webhooks, Event Stream, and Application Logs are intentionally
different: their probes are diagnostic-only and never unlock dashboard access.
Only their explicit adapters enable management or read-only browsing.
Capabilities without an adapter or probe remain `not_integrated`, and all
capabilities become `offline` when no authenticated heartbeat is current.
