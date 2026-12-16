# `@cleera/nextjs` Public Integration Reference

Minimal patterns using the public `@cleera/nextjs` package exports.

## 1. Server Setup (`src/cleera.ts`)

```ts
import { defineCleera } from "@cleera/nextjs/config";
import { defineComponents } from "@cleera/nextjs/components";
import { cleeraServer } from "@cleera/nextjs/server";

export const cleera = defineCleera({
  store: process.env.CLEERA_STORE_ID ?? "",
  api: process.env.CLEERA_API,
  sections: ["home-top", "plp-top", "pdp-top"],
  pages: ["/guides"],
  routes: ["/"],
  assets: ["/_next/static/", "/images/"],
  region: true,
  disabled: () => process.env.CLEERA_DISABLED === "1",
});

// Optional: register non-throwing design-system adapters for structured builds.
export const components = defineComponents({});

export const {
  CleeraSection,
  CleeraPage,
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

## 3. Sections & Full Pages

```tsx
import { CleeraSection } from "@/cleera";

<CleeraSection name="pdp-top" page={{ kind: "pdp", path, product: handle }} market={locale}>
  <NativeProductTop product={product} />
</CleeraSection>
```

```tsx
// app/[locale]/guides/[...slug]/page.tsx
import { CleeraPage, cleeraPageMetadata } from "@/cleera";

export async function generateMetadata({ params }: { params: Promise<{ locale: string; slug: string[] }> }) {
  const { locale, slug } = await params;
  return cleeraPageMetadata(`/${locale}/guides/${slug.join("/")}`, locale);
}

export default async function GuidePage({ params }: { params: Promise<{ locale: string; slug: string[] }> }) {
  const { locale, slug } = await params;
  return <CleeraPage path={`/${locale}/guides/${slug.join("/")}`} market={locale} />;
}
```

## 4. Isolated Preview (`proxy.ts` / `middleware.ts`)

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
```

Render your page template under `app/cleera-preview/[[...path]]/page.tsx` using `previewCleera.CleeraSection` / `previewCleera.CleeraPage` with the original pathname, and pass `preview={true}` to `<CleeraRuntime>` on preview routes (so `window.__cleeraHost` and draft scripts/styles hydrate without loading live placements or emitting analytics).

## 5. Client Runtime & Cart Bridge (`src/components/cleera-client.tsx`)

```tsx
"use client";

import { useMemo } from "react";
import { useRouter } from "next/navigation";
import { CleeraRuntime, createCleeraHost, useCleeraOneTrust } from "@cleera/nextjs/client";

export function CleeraClient({
  store, api, sdkUrl, market, pageKind, productHandle, disabled,
}: {
  store: string; api?: string; sdkUrl?: string; market?: string;
  pageKind?: string; productHandle?: string; disabled?: boolean;
}) {
  const router = useRouter();
  const consent = useCleeraOneTrust({ analyticsGroup: "C0002", targetingGroup: "C0004" });
  const host = useMemo(() => createCleeraHost({
    product: (handle) => fetchProduct(handle, market),
    addToCart: (lines) => addLinesToCart(lines),
    readCart: (signal) => readCurrentCart(signal),
    onCartChange: (fn) => subscribeCart(fn),
    catalog: () => fetchCatalog(market),
    navigate: (path) => router.push(path),
  }), [market, router]);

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

Pass `variant={decision.variant}` and `show={decision.show}` to `<CleeraSection>` / `<CleeraPage>`, and `arm={decision.variant}` / `disabled={decision.disabled}` to `<CleeraRuntime>`.

## 7. Content Security Policy

```ts
import { cleeraCspManifest } from "@cleera/nextjs/config";
import { cleera } from "@/cleera";

const csp = cleeraCspManifest({ api: cleera.api });
```
