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
2. **Routes, locales & exclusions:** Map locale prefixes (e.g., `/en-us`, `/en-gb`), PLP/PDP/catch-all routes, and static/ISR exports (`revalidate`, `generateStaticParams`). List routes that must stay untouched (`/checkout`, `/payment`, `/account`, `/login`, `/admin`), and note if cart or checkout is served by a separate non-React app.
3. **CSS selectors around target slots:** Search stylesheets for direct-child selectors (`main >`, `:first-child`) around sections you plan to wrap in `<CleeraSection>` or `<CleeraPage>`.
4. **CMS preview:** Check for headless CMS SDKs or existing `draftMode()` usage. Never modify existing CMS draft-mode behavior.
5. **Consent & CSP:** Detect the store's consent manager (e.g., OneTrust, Cookiebot, Didomi, custom context), analytics vs targeting categories, and whether the site enforces a strict Content Security Policy (with or without nonces).
6. **Commerce & experiments:** Locate cart/product/swatch hooks or APIs and any experimentation layer (e.g., Optimizely, LaunchDarkly, Statsig) — note whether experiment arms are resolved at the edge or client-only.
7. **Cleera MCP (optional):** If the `cleera` MCP server is connected, call `storefront_status` once to check the store ID and current sync state.

## Step 2 — Confirm Scope Once

Ask the engineer once to confirm:
- Which sections or localized page prefixes to wire first.
- Whether to include the client runtime (`<CleeraRuntime>` + cart/catalog adapter) and optional experiment arm forwarding.
- Target `CLEERA_STORE_ID` and environment (verify with Cleera that the store's host origin is registered).

## Step 3 — Wire With `@cleera/nextjs`

Install with exact pinning (`npm install --save-exact @cleera/nextjs`, or matching package manager) and keep storefront changes minimal by using the public helpers in [references/nextjs.md](./references/nextjs.md):

- **Server config & routes:** `defineCleera` (`@cleera/nextjs/config`), `cleeraServer` (`@cleera/nextjs/server`), and `app/api/cleera/[route]/route.ts`.
- **Sections & pages:** `<CleeraSection>`, `<CleeraPage>`, `resolvePage`, and gated `cleeraPageMetadata`.
- **Isolated preview (`?cleera_preview=<token>`):** `withCleeraPreview` (`@cleera/nextjs/proxy`) + `cleeraServer(...).preview` (`previewCleera`) on `app/cleera-preview/[[...path]]/page.tsx`. Normal shopper requests remain 100% static/ISR; preview links work directly with `?cleera_preview=<token>` and mount Cleera's floating preview bar + View-as widget automatically (do **not** build a custom preview banner).
- **Client runtime (when interactive):** `<CleeraRuntime>`, `createCleeraHost` (using a stable ref), `useCleeraOneTrust` (or custom consent hook), and `reportCleeraCartAdd` (`@cleera/nextjs/client`).
- **Experiment arms (when A/B testing):** `resolveCleeraDecision` (`@cleera/nextjs/config`), ensuring each assigned arm maps to its own cached route when SSR-splitting.
- **CSP:** Compute minimal required origins with `cleeraCspManifest` (`@cleera/nextjs/config`), passing a `nonce` when enforcing a nonce-based style policy.

### Guardrails

1. **Preserve static/ISR caching:** Never call `cookies()`, `headers()`, or `draftMode()` in public layouts; isolate preview rendering on the dedicated `force-dynamic` preview route.
2. **Exclude sensitive routes:** Never mount Cleera on checkout, payment, login, or account pages.
3. **Consent-first:** Pass denied consent until the store's consent manager grants analytics; keep targeting disabled when denied or when `navigator.globalPrivacyControl` is enabled.
4. **Confirmed cart attribution:** Call `reportCleeraCartAdd` only after the storefront's cart API confirms success while the triggering element is still mounted, and mark native cards with `data-product-handle`.
5. **Non-throwing component adapters:** Wrap design-system components passed to `defineComponents` so missing props fall back cleanly to native UI.
6. **Direct-child CSS safety:** Do not wrap `<CleeraPage fallback={...}>` in extra `<div>` elements (which break `main > section` selectors), and audit `main >` rules around `<CleeraSection>` wrappers.
7. **Fail-open:** Ensure `CLEERA_DISABLED=1` or an unreachable Cleera API renders the native storefront with HTTP `200`.

## Step 4 — Verify & Sync

Always verify against a real production build (`npm run build && npm run start`), not `next dev`. When testing locally with `--mock`, point the build and server at the doctor's local mock API **before** building:

```bash
CLEERA_STORE_ID=demo-store CLEERA_API=http://127.0.0.1:8479 npm run build
CLEERA_STORE_ID=demo-store CLEERA_API=http://127.0.0.1:8479 npm run start
# In a second terminal:
npx @cleera/nextjs doctor --base-url http://127.0.0.1:3000 --routes /en-us/home --mock
```

*(Pass non-redirecting routes that match your store's locales, e.g., `--routes /en-gb/home,/en-gb/shop`; set `CHROMIUM_PATH` if Playwright's bundled browser is not installed. Omit `--mock` and pass `CLEERA_PREVIEW_TOKEN` for live integration verification against a deployed origin.)*

Once deployed to a registered origin (with WAF allow-rules permitting Cleera's signed requests on `/api/cleera/declaration` and `/api/cleera/refresh`), sync the storefront declaration:

```bash
npx @cleera/nextjs sync --api https://api.cleera.app --store "$CLEERA_STORE_ID"
```

*(Or call the `storefront_sync` MCP tool. For firewalled or CI-only environments, request a store sync token from Cleera, set `CLEERA_SYNC_TOKEN`, and pass `--declaration-url` with `--token "$CLEERA_SYNC_TOKEN"`.)*

In the PR summary, list the wired sections/pages, the exact CSP directives from `cleeraCspManifest`, any WAF allow-rules required, the `CLEERA_DISABLED=1` kill switch, and the `doctor` verification result.
