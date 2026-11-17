# Module: Mobile Client

**Activate when** the product ships a native or cross-platform mobile app. Record activation in [`foundation.md`](../foundation.md) §0 (Active Modules). Otherwise mark `N/A — no mobile client` or prune the file and all incoming links together ([`index.md`](../index.md) §1).

**Source of truth:** [`foundation.md`](../foundation.md) · **Grounding:** [`grounding.md`](../grounding.md)

Read the exact versioned docs for the framework before writing code. Framework APIs change between versions; check the pinned version in [`evidence.md`](../evidence.md) §5.

---

## 1. Rules

1. Use idiomatic state/component composition for the chosen platform (SwiftUI, Jetpack Compose, Flutter, React Native, etc.) rather than forcing framework-specific patterns.
2. Minimum touch target `44×44` platform units (`pt`/`dp`).
3. Respect safe areas. Reserve the bottom inset in scrollable content.
4. Styles use the framework's native styling API and tokens from `[THEME_FILE_PATH]`. No inline style objects for repeated patterns.
5. Every status shows a label plus a shape or icon, never color alone (`dsd.md` §4.4).
6. Secrets and session tokens go in hardware-backed/OS secure storage (Keychain / Keystore), never plain storage.
7. Biometric or device approval always has an explicit on-screen fallback. Never dead-end a user.
8. Permission prompts use plain-language copy and appear at the moment of need.
9. Handle offline, slow network, stale cache, and backgrounding/resume for every flow that calls the network.
10. Respect reduced-motion, screen-reader labels, and dynamic/large-font accessibility settings.
11. Validate and re-authorize deep links / universal links at the destination boundary; never trust URL parameters alone.

## 2. Role Surfaces

One binary can host several role surfaces behind a redirect guard.

| Route group | Navigator | Screens | Role |
|---|---|---|---|
| `(auth)` | Stack | [AUTH_SCREENS] | Anonymous |
| `([ROLE_1])` | [NAVIGATOR] | [SCREENS] | [ROLE_1] |
| `([ROLE_2])` | [NAVIGATOR] | [SCREENS] | [ROLE_2] |

The guard is UX. The server or data layer enforces access ([`security.md`](../security.md) §5).

## 3. Device Security

| Concern | Control | Status |
|---|---|---|
| Token storage | [SECURE_STORAGE] | [STATUS] |
| Biometric approval | [LIBRARY, fallback] | [STATUS] |
| Screenshot / clipboard exposure | [POLICY] | [STATUS] |
| Jailbreak / root handling | [POLICY or TBD] | [STATUS] |
| Deep-link / universal-link validation | [POLICY + AUTH_CHECK] | [STATUS] |
| Release signing & store key ownership | [OWNER + KEYSTORE_CUSTODY] | [STATUS] |

## 4. Build and Release

| Build | Command | Notes |
|---|---|---|
| Development | `[DEV_BUILD_COMMAND]` | |
| Preview / demo | `[PREVIEW_BUILD_COMMAND]` | |
| Production | `[PRODUCTION_BUILD_COMMAND]` | Run `[RELEASE_CHECK_COMMAND]` first. A build with a missing environment can fall back to a placeholder, install cleanly, and silently fail at runtime. |

## 5. Where This Module Adds Content to the Core Docs

| Doc | Add |
|---|---|
| [`sad.md`](../sad.md) §1.4 | Route-group topology |
| [`dsd.md`](../dsd.md) §4 | Layout tokens (tab bar, bottom inset), touch targets |
| [`build.md`](../build.md) §5 | Platform run commands |
| [`test-plan.md`](../test-plan.md) §1 | Device and simulator matrix: [PLATFORMS and OS versions, TBD] |

## Self-Check

- [ ] Touch targets and safe areas verified on a real device or simulator
- [ ] Biometric flow has a tested fallback
- [ ] No secret in the client bundle
- [ ] Release check passes before any production build
