# Module: Mobile Client

**Activate when** the product ships a native or cross-platform mobile app. Copy into `docs/modules/mobile-client.md` and record activation in `docs/foundation.md` §3.

Read the exact versioned docs/types for the pinned framework version in the lockfile before writing code.

## 1. Rules

1. Use idiomatic state/component composition for the chosen platform (SwiftUI, Jetpack Compose, Flutter, React Native, etc.) rather than forcing foreign framework patterns.
2. Minimum touch target `44×44` platform units (`pt`/`dp`).
3. Respect safe areas. Reserve the bottom inset in scrollable content.
4. Use native styling APIs and tokens from `[THEME_FILE_PATH]`. No repeated inline style objects.
5. Pair every status with a label plus a shape or icon, never color alone.
6. Store secrets and session tokens in hardware-backed/OS secure storage (Keychain / Keystore), never plain storage.
7. Give biometric or device approval an explicit on-screen fallback. Never dead-end a user.
8. Show plain-language permission prompts at the moment of need.
9. Handle offline, slow network, stale cache, and background/resume for every network flow.
10. Respect reduced-motion, screen-reader labels, and dynamic/large-font accessibility settings.
11. Validate and re-authorize deep links / universal links at the destination boundary; never trust URL parameters alone.

## 2. Role Surfaces

| Route group | Navigator | Screens | Role |
|---|---|---|---|
| `(auth)` | Stack | [AUTH_SCREENS] | Anonymous |
| `([ROLE_1])` | [NAVIGATOR] | [SCREENS] | [ROLE_1] |
| `([ROLE_2])` | [NAVIGATOR] | [SCREENS] | [ROLE_2] |

Client route guards are UX only. Server/data-layer checks enforce access (`docs/security.md` §3).

## 3. Device Security

| Concern | Control | Status |
|---|---|---|
| Token storage | [SECURE_STORAGE] | [STATUS] |
| Biometric approval | [LIBRARY, fallback] | [STATUS] |
| Screenshot / clipboard exposure | [POLICY] | [STATUS] |
| Deep-link / universal-link validation | [POLICY + AUTH_CHECK] | [STATUS] |
| Release signing & store key ownership | [OWNER + KEYSTORE_CUSTODY] | [STATUS] |

## 4. Build and Release

| Build | Command | Notes |
|---|---|---|
| Development | `[DEV_BUILD_COMMAND]` | |
| Preview / demo | `[PREVIEW_BUILD_COMMAND]` | |
| Production | `[PRODUCTION_BUILD_COMMAND]` | Run `[RELEASE_CHECK_COMMAND]` first to catch missing env values. |

## 5. Self-Check

- [ ] Touch targets and safe areas verified on a real device or simulator
- [ ] Biometric flow has a tested fallback
- [ ] No secret in the client bundle
- [ ] Offline, error, and deep-link authz paths tested
