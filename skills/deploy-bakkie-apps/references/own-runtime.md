# Application-Owned Runtime

Use this flow when the application owns its TypeScript runtime: a Next.js BFF, API service, or full-stack server. Bakkie manages the project connection, storage, telemetry, and other enabled resources while the application retains its own request handling.

## Deploy A Local Project

```bash
bakkie login

bakkie deploy /absolute/path/to/app \
  --name "POS Menu" \
  --branch main \
  --build-command "bun run build" \
  --run-command "bun run start" \
  --deploy-on-push
```

Choose `bun`, `npm`, `pnpm`, or `yarn` from the repository lockfiles and scripts. Always provide a run command for an application that starts a server.

## Connect The Runtime

Create the project-only connection from the local repository:

```bash
bakkie runtime connect --project PROJECT_ID
```

This writes server-only configuration locally. Do not copy generated values into browser code, source control, or public deployment configuration. Use the TypeScript package for authenticated Bakkie calls and server telemetry:

```ts
import { createBakkieClient, createBakkieRuntime } from "bakkie";

const runtime = createBakkieRuntime({ service: "api" });
await runtime.start();

const client = createBakkieClient({
  url: process.env.BAKKIE_APP_URL,
  accessToken: () => currentRequestAccessToken(),
});
```

Forward the actual caller's access token to `createBakkieClient`; do not replace it with the telemetry connection credential.

## Required Application Shape

The running service must listen on the supplied port:

```ts
const port = Number(process.env.PORT || 8080);
```

Keep business secrets in `bakkie secrets set`. Use the generated resource configuration only on the server and preserve project-level isolation when caching, storing objects, or processing jobs.

## Verify

```bash
bakkie apps get PROJECT_ID
bakkie frontend get PROJECT_ID
bakkie logs --app-id PROJECT_ID
```

If a deployment fails, inspect its logs first. Correct the build/run commands or missing application secret, redeploy, and verify the application responds successfully before completing the task.
