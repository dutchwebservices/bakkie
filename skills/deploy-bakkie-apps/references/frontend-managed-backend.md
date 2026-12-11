# Existing Frontend With Generated Backend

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


Use this flow when an existing TypeScript frontend needs a generated Bakkie backend. Make the integration in the local repository rather than relying on an opaque dashboard action.

## Create And Inspect The Backend

```bash
bakkie login

bakkie apps create \
  --name "Store Backend" \
  --slug store-backend \
  --entities entities.json \
  --access-mode jwt

bakkie apps get PROJECT_ID
bakkie schema get PROJECT_ID
```

## Integrate In The Local Repository

Read the framework, package manager, and existing auth state first:

```bash
git status --short
ls
cat package.json
```

Install the public TypeScript client and use the generated runtime URL through the framework's public environment convention:

```bash
npm install bakkie
```

Example client module:

```ts
import { createBakkieClient } from "bakkie";

export const bakkie = createBakkieClient({
  url: import.meta.env.VITE_BAKKIE_URL,
  persistSession: true,
});
```

Use `NEXT_PUBLIC_BAKKIE_URL` for Next.js browser code or `VITE_BAKKIE_URL` for Vite. Keep tokens and service credentials out of browser environment variables.

Define entity types from the generated OpenAPI schema and centralize data access in the application's existing service layer.

## Deploy And Verify

Choose commands from the actual repository, then deploy:

```bash
bakkie frontend deploy PROJECT_ID \
  --repo owner/frontend-repo \
  --branch main \
  --kind static \
  --build-command "npm run build" \
  --output-dir dist \
  --source-dir / \
  --deploy-on-push

bakkie frontend get PROJECT_ID
bakkie apps get PROJECT_ID
```

Run the application's test suite, type check, and production build before deploying. Confirm the deployed UI performs the integrated sign-in and data flow.
