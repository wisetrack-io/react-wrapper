# wisetrack-react

React wrapper for the [WiseTrack Web SDK](https://www.npmjs.com/package/wisetrack). It provides a provider component to initialize the SDK, hooks for tracking events and screens, and re-exports the full WiseTrack TypeScript API so you can import everything from one package.

![npm version](https://img.shields.io/npm/v/wisetrack-react)
![npm downloads](https://img.shields.io/npm/dm/wisetrack-react)
![bundle size](https://img.shields.io/bundlephobia/minzip/wisetrack-react)
![license](https://img.shields.io/npm/l/wisetrack-react)

## Features

- `WiseTrackProvider` — initializes the SDK once and exposes its status via context
- `useWiseTrack` — access the SDK instance and initialization state
- `useTracker` — all tracking callbacks bundled into one object
- `useTrackEvent` / `useTrackRevenue` / `useTrackScreen` — individual stable callbacks
- `useTrackOnMount` / `useTrackOnUnmount` — one-shot mount and unmount tracking, StrictMode-safe
- `useTrackOnChange` — declarative tracking when `deps` change; sends immediately (the SDK queues pre-init calls) and avoids duplicate fires
- Full TypeScript types, one ESM build
- Re-exports the entire `wisetrack` SDK surface (`WTEvent`, `RevenueCurrency`, `WTUserEnvironment`, `WTLogLevel`, …)

## Installation

```bash
npm install wisetrack-react wisetrack
# or
pnpm add wisetrack-react wisetrack
# or
yarn add wisetrack-react wisetrack
```

`react` and `wisetrack` are peer dependencies, so install them alongside the wrapper. This version requires `wisetrack@2.3.0` and above. Minor and patch releases are wrapper changes.

## Quick start

Wrap your app with `WiseTrackProvider`:

```tsx
import { createRoot } from "react-dom/client";
import { WiseTrackProvider, WTUserEnvironment } from "wisetrack-react";
import App from "./App";

createRoot(document.getElementById("root")!).render(
  <WiseTrackProvider
    config={{
      appToken: "YOUR_APP_TOKEN",
      clientSecret: "YOUR_CLIENT_SECRET",
      appVersion: "1.0.0",
      userEnvironment: WTUserEnvironment.PRODUCTION,
    }}
  >
    <App />
  </WiseTrackProvider>
);
```

The SDK is a singleton and is initialized exactly once when the provider mounts. URL-based screen views are tracked automatically by default. `appFrameWork` defaults to `"react"` — pass it explicitly to override.

Pass `getDefaultParams` on the provider to attach key-value pairs to tracking calls. It's called at track-time with the scope (`"event"`, `"revenue"`, or `"screen"`) and the hook callback's arguments, so you can tailor defaults per call. Return params common to every scope yourself if you need them. It may be `async`, so you can fetch params from storage or the network; tracking awaits it before sending. Per-call params override provider defaults:

```tsx
<WiseTrackProvider
  config={{ appToken: "...", clientSecret: "...", appVersion: "1.0.0" }}
  getDefaultParams={(scope, data) => {
    const shared = { locale: "en-US" };
    switch (scope) {
      case "event":
        return { ...shared, app_section: "checkout", event_name: data.name };
      case "revenue":
        return { ...shared, store: "web", amount: data.amount };
      case "screen":
        return { ...shared, theme: "dark", screen_name: data.name };
    }
  }}
>
  <App />
</WiseTrackProvider>
```

Concurrent calls with async `getDefaultParams` can be sent out of order if their resolvers finish in a different order. Await each tracking call when ordering matters.

## Tracking events

Default (interactive) and revenue events have separate methods. Each builds the underlying `WTEvent` for you, so you only pass the data. Grab them all from `useTracker()` (or import the individual hooks if you prefer):

```tsx
import { useTracker, RevenueCurrency } from "wisetrack-react";

function CheckoutButton() {
  const { trackEvent, trackRevenue } = useTracker();

  return (
    <button
      onClick={async () => {
        // Default event → WTEvent.defaultEvent(name, params)
        await trackEvent("checkout_started", { cart_size: 3 });

        // Revenue event → WTEvent.revenueEvent(name, amount, currency, params)
        await trackRevenue("order_completed", 99.99, RevenueCurrency.USD, {
          item_id: "SKU-123",
        });
      }}
    >
      Checkout
    </button>
  );
}
```

> Need full control over the `WTEvent` object? Build it yourself with the re-exported `WTEvent` and call `useWiseTrack().wiseTrack.trackEvent(event)`.

## Tracking screens

URL-based screen views are handled automatically by the SDK. Pass `screenDataProviders` so the first page gets a stable name. The provider registers them before `init()`. A provider registered after `isInitialized` misses that first view. Do not also call `trackScreen` for the same route, or the view is counted twice.

```tsx
import { WiseTrackProvider } from "wisetrack-react";

<WiseTrackProvider
  config={config}
  screenDataProviders={[
    [
      /^\/products\/([^/]+)/,
      (_url, match) => ({
        name: "product_detail",
        displayName: "Product",
        params: { product_id: match[1] },
      }),
    ],
  ]}
>
  <App />
</WiseTrackProvider>;
```

Patterns are tested in insertion order and the first match wins. Anything you add with `wiseTrack.addScreenDataProvider` inside `onBeforeInit` is registered first, so it takes priority over this list when both match. Keep each `RegExp` stable across renders.

For everything else — modals, tabs, wizard steps, or any view identified by props/state rather than the URL — use the lifecycle hooks instead of wiring `useTrackScreen` inside a raw `useEffect`.

A plain `useEffect` is easy to get wrong in React: it double-fires under Strict Mode's dev-time effect replay, and it misses updates when the component stays mounted but its identity changes (e.g. switching products on the same page). These hooks de-duplicate Strict Mode replays where applicable and always call your latest callback (no stale closures). They send immediately. The SDK queues calls made before initialization finishes, so a view that opens and closes before init is still recorded. Pass `waitForInit: true` to delay until `isInitialized` instead — if init fails, or the view is gone before then, that effect does not run.

**Mount once** — first paint of a view that is not a URL change:

```tsx
import { useTrackOnMount } from "wisetrack-react";

function CheckoutModal() {
  useTrackOnMount((t) =>
    t.trackScreen({
      name: "checkout_modal",
      type: "dialog",
      displayName: "Checkout",
    })
  );
}
```

**Unmount** — when React removes this component inside the app (a modal closes, a route changes). It does not run when the tab closes, the page refreshes, or the user leaves the site. The SDK already records session time. Strict Mode's dev-time cleanup replay is skipped the same way as the other lifecycle hooks:

```tsx
import { useTrackOnUnmount } from "wisetrack-react";

function TimerSession({ sessionId }: { sessionId: string }) {
  useTrackOnUnmount((t) =>
    t.trackEvent("session_ended", { session_id: sessionId })
  );
}
```

**Modal or conditional view** — track when the view becomes visible:

```tsx
import { useTrackOnChange } from "wisetrack-react";

function UpsellModal({ open }: { open: boolean }) {
  // Fire on each transition, including the first open. Skip the closed state
  // inside the effect. `enabled: open` would record the first open as a
  // baseline and then miss later reopens.
  useTrackOnChange(
    (t) => {
      if (!open) return;
      t.trackScreen({
        name: "upsell_modal",
        type: "dialog",
        displayName: "Upsell",
      });
    },
    [open],
    { fireOnMount: true }
  );

  return open ? <div role="dialog">…</div> : null;
}
```

**Same component, different content** — the route's screen name comes from `screenDataProviders`. Use a hook for something that is not a URL change:

```tsx
function ProductPage({ productId }: { productId: string }) {
  useTrackOnChange(
    (t) => t.trackEvent("product_switched", { product_id: productId }),
    [productId]
  );
}
```

Or combine mount + every change in one `useTrackOnChange` call with `{ fireOnMount: true }`.

The effect receives the full `Tracker`, so you can raise a screen view and events in one place. `useTrackOnChange` options: `fireOnMount` (default `false`) also fires on the initial mount; `enabled` (default `true`) skips that hook while it is `false` (this does not change SDK consent — see below); `waitForInit` (default `false`) delays the effect until `isInitialized`. `useTrackOnMount` and `useTrackOnUnmount` accept `enabled` and `waitForInit` as well. Pass a `deps` array whose length stays the same on every render.

## React Router

With automatic screen tracking enabled, the SDK tracks URL changes made by React Router. Use `screenDataProviders` to name those screens; also calling `trackScreen` on route changes counts the same view twice. Reserve manual screen tracking for views without a URL change.

## Deeplinks

Use `onDeeplink` on the provider or `useDeeplink` in a component. Do not call `setOnDeeplinkListener` yourself, including at module scope: the SDK keeps a single listener and the provider replaces it.

Each link is delivered once per page load. The provider attaches its listener before `init()`, so the URL that opened this page is included. A link that arrives before `useDeeplink` is mounted is held in memory for the first subscriber, then forgotten. Remounting that component does not run the handler again. If `init()` already finished before the provider mounted, the SDK holds that link in memory and delivers it once when the provider attaches its listener. With `deeplinkEnabled: false` the SDK does not emit links. `getLastDeeplink()` still returns a URL kept from an earlier visit, so it does not mean the current page was opened by a deeplink.

```tsx
import { useNavigate } from "react-router";
import { useDeeplink } from "wisetrack-react";

function CampaignRedirect() {
  const navigate = useNavigate();

  useDeeplink((uri, isDeferred) => {
    if (!isDeferred) return;
    const url = new URL(uri, window.location.origin);
    navigate(`${url.pathname}${url.search}`);
  });

  return null;
}
```

## Accessing the SDK and status

```tsx
import { useWiseTrack } from "wisetrack-react";

function DebugBanner() {
  const { wiseTrack, isInitialized, error, retry } = useWiseTrack();

  if (error) return <button onClick={retry}>Retry</button>;
  if (!isInitialized) return <p>Initializing analytics…</p>;

  // Call any SDK method directly, e.g. wiseTrack.setLogLevel("debug")
  return null;
}
```

`isInitialized` means `init()` finished and the credentials were accepted. It does not mean the tracker is already running. With `startTrackerAutomatically: false`, or while `trackingWaitingTime` is still counting down, init succeeds first and tracking starts later. Events and screens sent in that gap are queued by the SDK and flushed when tracking starts. Call `wiseTrack.startTracking()` yourself when automatic start is off.

`retry()` runs `onBeforeInit` and `init()` again after a failure. It does nothing once initialization has succeeded.

## Next.js

Follow the [Next.js client provider pattern](https://nextjs.org/docs/app/getting-started/server-and-client-components#context-providers).

The published build starts with `"use client"`. In the App Router, define SDK configuration, callbacks, and screen providers inside your own Client Component. Functions and `RegExp` values cannot be passed from a Server Component across that boundary. Runtime exports such as `WTUserEnvironment`, `RevenueCurrency`, and `WTEvent` must also be used on the client.

`app/providers.tsx`:

```tsx
"use client";

import type { ReactNode } from "react";
import {
  WiseTrackProvider,
  WTUserEnvironment,
  type ScreenDataProvider,
} from "wisetrack-react";

const screenDataProviders = [
  [
    /^\/products\/([^/]+)/,
    (_url, match) => ({
      name: "product_detail",
      params: { product_id: match[1] },
    }),
  ],
] satisfies readonly ScreenDataProvider[];

export default function Providers({ children }: { children: ReactNode }) {
  return (
    <WiseTrackProvider
      config={{
        appToken: "YOUR_APP_TOKEN",
        clientSecret: "YOUR_CLIENT_SECRET",
        appVersion: "1.0.0",
        userEnvironment: WTUserEnvironment.PRODUCTION,
      }}
      screenDataProviders={screenDataProviders}
      getDefaultParams={() => ({ locale: "en-US" })}
      onError={(error) => console.error(error)}
    >
      {children}
    </WiseTrackProvider>
  );
}
```

`app/layout.tsx` remains a Server Component:

```tsx
import type { ReactNode } from "react";
import Providers from "./providers";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

For the Pages Router, render the provider in `pages/_app.tsx`.

`appToken` and `clientSecret` are client SDK credentials and are visible in the browser bundle. Import the SDK through `wisetrack-react` so the app and wrapper share its singleton.

## Consent

`enabled` on a hook skips that hook. It does not turn the SDK off.

Global consent is `wiseTrack.setEnabled(false)` and `wiseTrack.setEnabled(true)`. Call them after initialization. Before the SDK has stored its config, `setEnabled` throws `Config is not set!`. It also throws when the server has disabled the app. `wiseTrack.isEnabled()` reads the current flag.

## Param limits

The SDK drops an event or screen that fails validation, logs the reason, and still resolves the tracking promise. Limits in SDK 2.2:

| Field       | Max length |
| ----------- | ---------- |
| Event name  | 50         |
| Screen name | 150        |
| Param key   | 50         |
| Param value | 100        |

Quotes and other characters the SDK treats as unsafe are rejected the same way: nothing is sent, and the promise still resolves.

## Typed event and screen names

Augment `WiseTrackEventMap`, `WiseTrackRevenueMap`, and `WiseTrackScreenMap` via module augmentation to get autocompleted names and compile-time-checked params. Unmapped names still work with optional params, so you can adopt this incrementally:

```ts
// wisetrack.d.ts
import "wisetrack-react";

declare module "wisetrack-react" {
  interface WiseTrackEventMap {
    signup: { method: "google" | "email" };
    logout: void;
  }
  interface WiseTrackRevenueMap {
    order_completed: { item_id: string; coupon?: string };
  }
  interface WiseTrackScreenMap {
    product_detail: { product_id: string };
  }
}
```

Mapped params are checked for literal names. A name widened to `string` accepts arbitrary tracking params; preserve literals (for example with `as const`) when you want the map enforced.

## Testing and troubleshooting

- This package is ESM-only. Use Vitest or configure Jest for ESM. A CommonJS Jest setup needs a transformer that converts this package and its ESM dependencies, with matching `transformIgnorePatterns`; changing that option alone does not transform ESM.
- Empty credentials leave `isInitialized` false and populate `useWiseTrack().error`. Config is captured on mount; correct it and remount the provider. Use `retry()` for transient initialization failures.
- StrictMode replays effects in development. The wrapper suppresses duplicate lifecycle tracking and `onInitialized` calls; keep a single provider near the app root.
- Call `setEnabled` after initialization: before the SDK stores config it throws `Config is not set!`.

## SDK configuration and PWA

See the SDK README for [configuration options](https://github.com/wisetrack-io/web-sdk#%EF%B8%8F-configuration-options) and [PWA / Service Worker integration](https://github.com/wisetrack-io/web-sdk#using-in-progressive-web-apps-pwa). These settings belong to the SDK and are accepted through the provider’s `config`.

## API

### `<WiseTrackProvider>`

| Prop                  | Type                                                                                 | Description                                                                                                                                                                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `config`              | `WiseTrackProviderConfig`                                                            | SDK init config (`appFrameWork` optional, defaults to `"react"`). Read once on mount.                                                                                                                                                                                           |
| `onBeforeInit`        | `(config: WTInitialConfig) => void \| Promise<void>`                                 | Called right before init, with the resolved config. Init waits for a returned promise. A throw or rejection skips init and calls `onError`.                                                                                                                                     |
| `screenDataProviders` | `readonly [RegExp, WTScreenDataProviderCallback][]`                                  | Names automatic URL screens. Registered after `onBeforeInit` and before `init()`. First match wins.                                                                                                                                                                             |
| `onDeeplink`          | `(uri: string, isDeferred: boolean) => void`                                         | Deeplink listener attached before `init()`. One delivery per page load. A link from an `init()` that finished before mount is delivered once when the listener attaches. A URL left in storage is not replayed. Replaces any listener set in `onBeforeInit` or at module scope. |
| `onInitialized`       | `() => void`                                                                         | Called once when initialization succeeds. StrictMode does not call it again.                                                                                                                                                                                                    |
| `onError`             | `(error: Error) => void`                                                             | Called when initialization fails.                                                                                                                                                                                                                                               |
| `getDefaultParams`    | `(scope, data) => Record<string, WTParam \| undefined> \| undefined \| Promise<...>` | Resolves default params per tracking scope at track-time. `undefined` values are stripped. If this throws, the event is still sent without those defaults. May be async. Per-call params override these.                                                                        |
| `children`            | `ReactNode`                                                                          | Your app.                                                                                                                                                                                                                                                                       |

### Hooks

- `useWiseTrack()` → `{ wiseTrack, isInitialized, error, retry }`
- `useDeeplink(handler)` → each deeplink once per page load, including one that fired before this component mounted or during an `init()` that finished before the provider mounted.
- `useTracker()` → `{ trackEvent, trackRevenue, trackScreen }` (memoized)
- `useTrackEvent()` → `(name: string, params?: Record<string, WTParam \| undefined>) => Promise<void>`
- `useTrackRevenue()` → `(name: string, amount: number, currency: RevenueCurrency, params?: Record<string, WTParam \| undefined>) => Promise<void>`
- `useTrackScreen()` → `(screen: WTScreen) => Promise<void>`
- `useTrackOnMount(effect, options?)` → fires once on mount; Strict Mode-safe, no stale closures. `waitForInit` delays until init
- `useTrackOnUnmount(effect, options?)` → fires on unmount; Strict Mode-safe, no stale closures. `waitForInit` skips the event if init has not finished
- `useTrackOnChange(effect, deps, options?)` → fires when `deps` change (not on mount by default); Strict Mode-safe, no stale closures. `deps` must keep a stable length. `waitForInit` delays the first run until init

All hooks must be used inside a `WiseTrackProvider`.

### Re-exports

Everything from the `wisetrack` SDK is re-exported, including `WiseTrack`, `WTEvent`, `RevenueCurrency`, `WTUserEnvironment`, `WTLogger`, `WTLogLevel`, and all related types. See the [WiseTrack SDK docs](https://docs.wisetrack.io) for the full configuration and tracking reference.

## License

MIT © [WiseTrack](https://wisetrack.io)
