# PostHog and Sentry: Local Dev Setup and E2E Verification

**Related docs:**
- [Sentry Integration Guide](Sentry.md) — architecture, `AppLogger` wiring, cost estimation
- [PostHog Integration Guide](Posthog-Integration.md) — architecture, clean-architecture layering, feature flags
- [PostHog Event Tracking Reference](PostHog-Event-Tracking.md) — event taxonomy, naming conventions

This page covers the steps to get PostHog and Sentry working on your own machine against the **dev** environment, and how to confirm the wiring actually works end to end. It does not cover the internal architecture, that's in the two related docs above.

---

## 1. Get access to the dashboards

You need an invite to both before you can do anything else. Ping a team lead if you don't have access yet.

| Dashboard | URL | Project |
|-----------|-----|---------|
| PostHog | https://us.posthog.com | "Construculator - Dev" |
| Sentry | https://sentry.io | "flutter" |

## 2. Add the keys to your local `.env.dev`

`assets/env/.env.dev` is gitignored on purpose, it holds real secrets, so it's never in the repo and a `git pull` won't give it to you. Each developer adds these values themselves:

| Key | Where to find it |
|-----|-------------------|
| `POSTHOG_API_KEY` | PostHog → Project Settings → Project API Key |
| `POSTHOG_HOST` | `https://us.i.posthog.com` |
| `SENTRY_DSN` | Sentry → Settings → Projects → flutter → Client Keys (DSN) |
| `ANALYTICS_ENABLED` | Set to `"true"` |

`ANALYTICS_ENABLED` is the master switch for PostHog specifically (see `analyticsEnabledKey` in `lib/libraries/config/env_constants.dart`). There's no separate flag to disable just event tracking or just feature flags, it's all or nothing. Sentry has no equivalent switch: an empty `SENTRY_DSN` disables it, a populated one enables it, independent of `ANALYTICS_ENABLED`.

See `assets/env/.env.template` for the full list of keys the app expects.

## 3. Git worktrees

`.env.dev` won't carry over to a new `git worktree` automatically since it's gitignored. Copy it in manually:

```bash
cp assets/env/.env.dev <worktree-path>/assets/env/.env.dev
```

## 4. Run the app and confirm it works

Run on a real device or emulator: Android, iOS, web, or macOS.

> **PostHog's Flutter plugin has no Linux or Windows desktop implementation.** The `posthog_flutter` package ships `android/`, `darwin/` (iOS/macOS), and a web implementation, there's no `linux/` or `windows/` folder in the package at all. If you're developing from a Linux or Windows machine, target a phone, an emulator, or a browser, not the Linux/Windows desktop build, or PostHog calls will silently fail to register on that platform.

Once running:

1. Log in, click around a few screens, log out.
2. **PostHog:** go to us.posthog.com → Activity → Live Events. Events should show up within seconds.
3. **Sentry:** trigger a real error (a failed network call, or force an unhandled exception) and check Issues in the flutter project.

---

## Verified working (2026-09-08)

Both were confirmed wired up end to end against the dev environment following the steps above: PostHog events appeared in Live Events, and a triggered error showed up in Sentry Issues.
