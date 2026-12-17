# `@cleera/nextjs` Public Integration Reference

Minimal, type-safe patterns using `@cleera/nextjs` (`>=0.4.3`, zero runtime dependencies).

## 1. Server Setup (`src/cleera.ts`)

```ts
import { defineCleera } from "@cleera/nextjs/config";
import { defineComponents } from "@cleera/nextjs/components";
import { cleeraServer } from "@cleera/nextjs/server";

export const cleera = defineCleera({
  store: process.env.CLEERA_STORE_ID ?? "",
  api: process.env.CLEERA_API,
  sections: ["home-top", "plp-top", "pdp-top"],
  // List full public path prefixes including locale prefixes (e.g., "/en-us/guides").
  pages: ["/en-us/guides"],
  // Non-default route prefixes (e.g., locale prefixes). Omit for single-locale sites; never pass "/".
  routes: ["/en-us"],
  assets: ["/_next/static/", "/images/"],
  // Set `region: true` ONLY if your layout renders `<main data-cleera-region>`.
  region: true,
  disabled: () => process.env.CLEERA_DISABLED === "1",
});

// Optional: register non-throwing design-system adapters for structured builds.
export const components = defineComponents({});

export const {
  CleeraSection,
  CleeraPage,
  resolvePage,
  cleeraPageMetadata,
  cleeraRoute,
  preview: previewCleera,
} = cleeraServer(cleera, { components });
```

## 2. API Route (`app/api/cleera/[route]/route.ts`)

```ts
import { cleeraRoute } from "@/cleera";
export const { GET, POST } = cleeraRoute;
```

## 3. Sections, Full Pages & DOM Markers

Canonical `page.kind` / `pageKind` values are `"home" | "listing" | "product" | "page"`:

```tsx
import { CleeraSection } from "@/cleera";

// In your root layout, mark <main data-cleera-region> if `region: true` in defineCleera.
// On PLP grids, add `data-cleera-grid=""` on the direct parent of product tiles.
// On native product cards, add `data-product-handle={product.handle}`.
<CleeraSection
  name="pdp-top"
  page={{ kind: "product", path, product: handle }}
  market={locale}
>
  <NativeProductTop product={product} />
</CleeraSection>
```

For full-page builds, keep routes statically cacheable (`generateStaticParams`), gate metadata with the same props, and render either a native fallback or `notFound()` when no build is live (never leave an unpublished URL as a blank indexable `200`):

```tsx
// app/[locale]/guides/[...slug]/page.tsx
import { notFound } from "next/navigation";
import { cleeraPageMetadata, resolvePage } from "@/cleera";

export const revalidate = 3600;
export function generateStaticParams() {
  return [];
}

export async function generateMetadata({
  params,
}: {
  params: Promise<{ locale: string; slug: string[] }>;
}) {
  const { locale, slug } = await params;
  return cleeraPageMetadata({ path: `/${locale}/guides/${slug.join("/")}`, market: locale });
}

export default async function GuidePage({
  params,
}: {
  params: Promise<{ locale: string; slug: string[] }>;
}) {
  const { locale, slug } = await params;
  const result = await resolvePage({
    path: `/${locale}/guides/${slug.join("/")}`,
    market: locale,
    // Or omit the status check below if you supply a native `fallback={<NativeGuide />}` (no extra wrapper div).
  });
  if (result.status !== "page") notFound();
  return result.element;
}
```

## 4. Isolated Preview (`?cleera_preview=<token>`)

`withCleeraPreview` runs your existing middleware handler **first** (so auth gates, locale redirects, consent cookies, and CSP headers are never bypassed), blocks direct hits to `/cleera-preview/*` with `404`, and rewrites requests carrying `?cleera_preview=<token>` to your dynamic preview route while keeping normal traffic 100% static/ISR:

```ts
// Next 16: proxy.ts (export `proxy`). Next 15: middleware.ts (export `middleware`).
import { withCleeraPreview } from "@cleera/nextjs/proxy";

export const proxy = withCleeraPreview(
  {
    store: process.env.CLEERA_STORE_ID ?? "",
    previewBase: "/cleera-preview",
  },
  // Optional: existingHandler,
);

export const config = {
  matcher: ["/((?!_next/|api/|images/|media/|robots\\.txt|favicon\\.ico).*)"],
};
```

Create the dedicated dynamic preview route (`app/cleera-preview/[[...path]]/page.tsx`) and pass `previewCleera` (`previewCleera.CleeraSection`, `previewCleera.CleeraPage`, `previewCleera.cleeraPageMetadata`) into your shared page template:

```tsx
// app/cleera-preview/[[...path]]/page.tsx
import type { Metadata } from "next";
import { previewCleera } from "@/cleera";

export const dynamic = "force-dynamic";

export async function generateMetadata(props: {
  params: Promise<{ path?: string[] }>;
}): Promise<Metadata> {
  const { path = [] } = await props.params;
  const meta = await resolveStoreMetadata(path, { cleera: previewCleera });
  return { ...meta, robots: { index: false, follow: false } };
}

export default async function CleeraPreviewPage(props: {
  params: Promise<{ path?: string[] }>;
}) {
  const { path = [] } = await props.params;
  return renderStorePage(path, { cleera: previewCleera });
}
```

Do **not** build a custom preview banner: `<CleeraRuntime>` automatically detects server-verified drafts, mounts Cleera's floating preview bar + View-as widget, and preserves `?cleera_preview=<token>` across `<Link>` clicks.

## 5. Client Runtime & Cart Bridge (`src/components/cleera-client.tsx`)

Keep the host object stable for the lifetime of the layout via `useRef` + `createCleeraHost(adapterRef)`:

```tsx
"use client";

import { useRef, useState } from "react";
import { useRouter } from "next/navigation";
import {
  CleeraRuntime,
  createCleeraHost,
  useCleeraOneTrust,
  type CleeraAdapter,
} from "@cleera/nextjs/client";
import type { CleeraPageKind } from "@cleera/nextjs/config";

export function CleeraClient({
  store, api, sdkUrl, market, pageKind, productHandle, disabled,
}: {
  store: string; api?: string; sdkUrl?: string; market?: string;
  pageKind?: CleeraPageKind; productHandle?: string; disabled?: boolean;
}) {
  const router = useRouter();
  const consent = useCleeraOneTrust({ analyticsGroup: "C0002", targetingGroup: "C0004" });
  const adapterRef = useRef<CleeraAdapter>({
    product: (handle) => fetchProduct(handle, market),
    addToCart: (lines) => addLinesToCart(lines),
    readCart: (signal) => readCurrentCart(signal),
    onCartChange: (fn) => subscribeCart(fn),
    openCartDrawer: () => openCartDrawer(),
    selectSwatch: (handle, option, value) => selectSwatch(handle, option, value),
    catalog: () => fetchCatalog(market),
    navigate: (path) => router.push(path),
  });
  adapterRef.current = {
    product: (handle) => fetchProduct(handle, market),
    addToCart: (lines) => addLinesToCart(lines),
    readCart: (signal) => readCurrentCart(signal),
    onCartChange: (fn) => subscribeCart(fn),
    openCartDrawer: () => openCartDrawer(),
    selectSwatch: (handle, option, value) => selectSwatch(handle, option, value),
    catalog: () => fetchCatalog(market),
    navigate: (path) => router.push(path),
  };
  const [host] = useState(() => createCleeraHost(adapterRef));

  return (
    <CleeraRuntime
      store={store}
      api={api}
      sdkUrl={sdkUrl}
      consent={consent}
      host={host}
      market={market}
      pageKind={pageKind}
      productHandle={productHandle}
      placements="auto"
      disabled={disabled}
    />
  );
}
```

Report confirmed native add-to-cart actions only after your cart API returns success:

```ts
import { reportCleeraCartAdd } from "@cleera/nextjs/client";

const button = event.currentTarget;
const result = await addToCartApi({ handle, variant, quantity });
if (result.ok) {
  reportCleeraCartAdd(button, { ok: true, handle, variant, quantity });
}
```

## 6. Experiment Arm Resolution (Optional)

```ts
import { resolveCleeraDecision } from "@cleera/nextjs/config";

const decision = resolveCleeraDecision({ printed, assigned, preview, disabled });
```

Pass `variant={decision.variant}` and `show={decision.show}` to `<CleeraSection>`, `<CleeraPage>`, and `cleeraPageMetadata`, and `arm={decision.variant}` / `disabled={decision.disabled}` to `<CleeraRuntime>` (`resolveCleeraDecision` keeps preview active unless hard `disabled: true` is set). When SSR-splitting arms on static pages, route each assigned arm to its own cached path segment in middleware so `router.refresh()` never returns another arm's cached HTML.

## 7. Content Security Policy & Enterprise Checklist

```ts
import { cleeraCspManifest } from "@cleera/nextjs/config";
import { cleera } from "@/cleera";

// Pass `nonce` if your site enforces a nonce-based style-src policy,
// and forward that same `nonce` prop to <CleeraSection> / <CleeraPage>.
const csp = cleeraCspManifest({ api: cleera.api, nonce });
```

- **CSS selectors:** `<CleeraSection>` wraps control and held states in a `<div>`; avoid brittle `main > section` or `:first-child` rules across `<CleeraSection>` boundaries, and do not add extra wrapper `<div>`s around `<CleeraPage fallback={...}>`.
- **WAF / Bot Management:** Allow Cleera's signed requests (`X-Cleera-Store`, `X-Cleera-Signature`) on `/api/cleera/declaration` and `/api/cleera/refresh`, and allow Cleera preview reads on staging/production routes.
- **Separate non-React cart/checkout app:** Do not install `@cleera/nextjs` on checkout/payment pages. If cart or confirmation pages live on a separate host/app and you need order attribution, coordinate with Cleera on server-side or tag-manager order reporting.
