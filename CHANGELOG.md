# Changelog

The major version matches the `wisetrack` major this package supports. Minor and patch releases are changes to the React wrapper. `2.1.1` can ship without a new SDK release.

## 2.1.1

- Support for new features of `wisetrack` 2.5.1.

## 2.1.0

- Support for the diagnostics features of `wisetrack` 2.4.0.
- Documentation updates.

## 2.0.0

First stable release. Requires `wisetrack` ^2.3.0 and React 18 or newer.

- `WiseTrackProvider` initializes the SDK once, with `appFrameWork` defaulting to `"react"`.
- `screenDataProviders` names automatic URL screens before `init()`, so the first page is included.
- Tracking hooks send immediately. The SDK queues calls made before tracking starts. `waitForInit` restores the old gate.
- `onDeeplink` and `useDeeplink` deliver each deeplink once per page load. A link that arrives before `useDeeplink` mounts is held in memory for the first subscriber. A URL left in storage from an earlier visit is not replayed. A link from an `init()` that finished before the provider mounted is held by the SDK and delivered once when the provider attaches its listener.
- `retry()` runs startup again after a failed init.
- One ESM build, with `"use client"` so Next.js App Router can render the provider.
