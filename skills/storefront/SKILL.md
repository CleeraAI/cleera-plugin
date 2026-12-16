---
name: storefront
description: >-
  Integrate, verify, and maintain Cleera on e-commerce storefronts. Use when installing
  Cleera (e.g., @cleera/nextjs), wiring sections or pages, connecting cart/catalog hooks,
  configuring consent or preview routing, or running storefront verification and sync.
---

# Cleera Storefront Integration

Inspect the storefront first, then follow the matching framework guide:
- **Next.js App Router (`>=15`, React `>=19`):** Read [references/nextjs.md](./references/nextjs.md) and use **`@cleera/nextjs`** (zero runtime dependencies).
- **Shopify themes:** Install via the Cleera Shopify App and theme app embed — no npm package is required.
- **Other frameworks:** If the repo is not Next.js App Router or Shopify, explain which stack you detected and stop before editing so the engineer can confirm the right integration path.

## Step 1 — Inspect the Repository (Read-Only)

Before changing any file, inspect the storefront (**never read `.env*` files or secrets**) and summarize what you found:

1. **Framework & routing:** Detect the storefront framework, package manager, and TypeScript setup. For Next.js, verify `next` (`>=15`), `react` (`>=19`), App Router (`app/` or `src/app/`), and `proxy.ts` (Next 16) vs `middleware.ts` (Next 15).
2. **Routes & exclusions:** Map locale prefixes, PLP/PDP/catch-all routes, and static/ISR exports (`revalidate`, `generateStaticParams`). List routes that must stay untouched (`/checkout`, `/payment`, `/account`, `/login`, `/admin`).
3. **CMS preview:** Check for headless CMS SDKs or existing `draftMode()` usage. Never modify existing CMS draft-mode behavior.
4. **Consent:** Detect the store's consent manager (e.g., OneTrust, Cookiebot, Didomi, custom context) and map analytics vs targeting consent categories.
5. **Commerce & experiments:** Locate the existing cart/product hooks or APIs and any existing experimentation layer (e.g., Optimizely, LaunchDarkly, Statsig).
6. **Cleera MCP (optional):** If the `cleera` MCP server is connected, call `storefront_status` once to check the store ID and current sync state.

## Step 2 — Confirm Scope Once

Ask the engineer once to confirm:
- Which sections or page prefixes to wire first.
- Whether to include the client runtime (`<CleeraRuntime>` + cart/catalog adapter) and optional experiment arm forwarding.
- Target `CLEERA_STORE_ID` (staging/sandbox first).

## Step 3 — Wire With `@cleera/nextjs`

Install with exact pinning (`npm install --save-exact @cleera/nextjs`, or matching package manager) and keep storefront changes minimal by using the public helpers in [references/nextjs.md](./references/nextjs.md):

- **Server config & routes:** `defineCleera` (`@cleera/nextjs/config`), `cleeraServer` (`@cleera/nextjs/server`), and `app/api/cleera/[route]/route.ts`.
- **Sections & pages:** `<CleeraSection>`, `<CleeraPage>`, and `cleeraPageMetadata`.
- **Isolated preview:** `withCleeraPreview` (`@cleera/nextjs/proxy`) + `cleeraServer(...).preview` on a dedicated dynamic preview route so public pages remain static/ISR-cacheable and existing CMS `draftMode()` is untouched.
- **Client runtime (when interactive):** `<CleeraRuntime>`, `createCleeraHost`, `useCleeraOneTrust` (or custom consent hook), and `reportCleeraCartAdd` (`@cleera/nextjs/client`).
- **Experiment arms (when A/B testing):** `resolveCleeraDecision` (`@cleera/nextjs/config`).
- **CSP:** Compute minimal required origins with `cleeraCspManifest` (`@cleera/nextjs/config`).

### Guardrails

1. **Preserve static/ISR caching:** Never call `cookies()`, `headers()`, or `draftMode()` in public layouts; isolate preview rendering on the dedicated preview route.
2. **Exclude sensitive routes:** Never mount Cleera on checkout, payment, login, or account pages.
3. **Consent-first:** Pass denied consent until the store's consent manager grants analytics; keep targeting disabled when denied or when `navigator.globalPrivacyControl` is enabled.
4. **Confirmed cart attribution:** Call `reportCleeraCartAdd` only after the storefront's cart API confirms success while the triggering element is still mounted.
5. **Non-throwing component adapters:** Wrap any design-system components passed to `defineComponents` so missing props fall back cleanly to native UI.
6. **Fail-open:** Ensure `CLEERA_DISABLED=1` or an unreachable Cleera API renders the native storefront with HTTP `200`.

## Step 4 — Verify & Sync

Always verify against a real production build (`npm run build && npm run start`), not `next dev`:

```bash
npx @cleera/nextjs doctor --base-url http://127.0.0.1:3000 --routes /
```

*(Pass `--mock` when testing locally before connecting a live store. For localized stores where `/` redirects or defaults to opt-out consent, pass non-redirecting opt-in routes such as `--routes /en-gb/home,/en-gb/shop`; set `CHROMIUM_PATH` if Playwright's bundled browser is not installed. Run `npx @cleera/nextjs doctor --help` for all options.)*

Once deployed, sync the storefront declaration:

```bash
npx @cleera/nextjs sync --api https://api.cleera.app --store "$CLEERA_STORE_ID"
```

*(Or call the `storefront_sync` MCP tool. For firewalled or CI-only environments, pass `--declaration-url` with a store sync token.)*

In the PR summary, list the wired sections/pages, the exact CSP origins from `cleeraCspManifest`, the `CLEERA_DISABLED=1` kill switch, and the `doctor` verification result.
