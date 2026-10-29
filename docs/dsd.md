# Design System Document (DSD): [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [BRD](brd.md) · [PRD](prd.md) · [SAD](sad.md) · [SDD](sdd.md) · [Flow](flow.md) · [Build](build.md) · [Glossary](glossary.md)

---

> **Source-of-truth rule.** [`foundation.md`](foundation.md) is canonical. Resolve conflicts there first, then propagate.
>
> **Token authority.** `[THEME_FILE_PATH]` is the implementation authority. If a value here disagrees with that file, the file wins and this document is corrected.
>
> **Appearance scope.** [PROJECT_NAME] supports **[SUPPORTED_APPEARANCE_MODE]**. [OTHER_MODE] is **TBD** (§3.2).
>
> **Platform.** [Web / Mobile / Desktop / Multiple]. Mobile-specific rules: [`modules/mobile-client.md`](modules/mobile-client.md).

---

## 1. Design Philosophy

**Audience:** [N] audiences in one [CLIENT_TYPE]: [AUDIENCE_DESCRIPTIONS]. Clarity outranks personality.

1. **Legibility before decoration.** High-contrast text on [BACKGROUND]; brand color carries meaning, not mood.
2. **[PRIMARY_COLOR] means action and identity; [SECONDARY_COLOR] means active or selected.**
3. **One primary action per screen.** Irreversible or high-impact steps are explicit and confirmable, never incidental taps.
4. **[Wizards over dense forms / other principle].** [REASON]
5. **State is visible.** Every in-progress item shows where it is (for example prepared, submitted, confirmed, failed).
6. **[ENVIRONMENT_DISCLAIMER: say when data is simulated].**

**Avoid:** dense grids on small screens; color as the only signal; motion that competes with reading; ambiguity about whether something is real.

### 1.1 Craft Floor & Anti-Patterns (The Don'ts)

Base design standard follows the **`impeccable`** craft floor. The following anti-patterns are strictly banned across all surfaces:

- **No pill badges:** Do not use pill-shaped containers for status, tags, or badges.
- **No monospace as UI typography:** Monospace is reserved exclusively for raw code, cryptohashes, and precise tabular measurement. Never use monospace as an aesthetic "technical" costume for headings, labels, or body text.
- **No random `FIG//` markers:** Ban fake Figma annotation stamps, blueprint framing artifacts, or pseudotechnical label prefixes (`FIG//01`, `MODULE_0X`).
- **No gradients:** Ban gradient text, colored gradient borders, and arbitrary multi-stop gradient background cards. Emphasis comes from size, weight, and hierarchy.
- **No glassmorphism:** Ban frosted glass, arbitrary backdrop blur, and semi-transparent milky cards. Use crisp, deliberate surface fills.
- **No emoji as icons:** Never use unicode emoji or glyphs as interface icons. Use a coherent, dedicated vector icon set or authored SVGs with uniform stroke weight and optical balance.
- **No typical AI design tropes:** Ban ambient neon/purple glows, AI sparkles/glitter ornaments, floating cards with arbitrary icons, and generic hero-metric cards (large number + small label + accent ring) standing in for actual product structure.

---

## 2. Design Tokens

All values come from `[THEME_FILE_PATH]`. Never hardcode a value that has a token.

### 2.1 Brand colors

| Token | Value | Usage |
|---|---|---|
| `[NAMESPACE].[PRIMARY_NAME]` | `[PRIMARY_HEX]` | Primary action, identity |
| `[NAMESPACE].[SECONDARY_NAME]` | `[SECONDARY_HEX]` | Active/selected state, emphasis |
| `[NAMESPACE].[ACCENT_NAME]` | `[ACCENT_HEX]` | Accent; use sparingly |
| `[NAMESPACE].[NEUTRAL_NAME]` | `[NEUTRAL_HEX]` | Fills, separators |
| `[NAMESPACE].[MUTED_NAME]` | `[MUTED_HEX]` | Muted text, disabled |

### 2.2 Surface colors

| Token | [PRIMARY_MODE] | [SECONDARY_MODE] (defined, not supported) |
|---|---|---|
| `text` | `[VALUE]` | `[VALUE]` |
| `background` | `[VALUE]` | `[VALUE]` |
| `backgroundElement` | `[VALUE]` | `[VALUE]` |
| `textSecondary` | `[VALUE]` | `[VALUE]` |

### 2.3 Spacing, radius, layout

Base unit [BASE_UNIT]. Scale [LINEAR / non-linear].

| Token | Value | Typical use |
|---|---|---|
| `Spacing.[STEP]` | [VALUE] | [USE] |
| `Radius.[SIZE]` | [VALUE] | [USE] |
| `[LAYOUT_TOKEN]` | [VALUE] | [MEANING, e.g., max content width] |

### 2.4 Typography

Faces: [PRIMARY_FONT] weights [WEIGHTS]. Display face: [DISPLAY_FONT or none], loaded in `[LAYOUT_FILE]`.

| Role | Face | Weight |
|---|---|---|
| Display / brand mark | [DISPLAY_FONT] | [WEIGHT] |
| Headings | [PRIMARY_FONT] | [WEIGHT] |
| Body | [PRIMARY_FONT] | [WEIGHT] |
| Labels, buttons | [PRIMARY_FONT] | [WEIGHT] |
| Numerals and amounts | [PRIMARY_FONT] | [WEIGHT] |

Use the display face for brand expression only. Never for body copy, numerals, or text a user reads under stress. Never use monospace for general UI, body copy, or headings (reserve strictly for raw code, cryptohashes, and precise data).

### 2.5 Elevation

[DESCRIPTION or **TBD** — none exist]

---

## 3. Appearance Modes

### 3.1 [PRIMARY_MODE] — supported

[DESCRIPTION]

### 3.2 [SECONDARY_MODE] — TBD

Treat as unsupported until: every screen is audited for hardcoded [PRIMARY_MODE]-only colors; brand-on-[SECONDARY_MODE] contrast is verified; the team decides to force [PRIMARY_MODE] or support automatic switching. Do not claim support or add [SECONDARY_MODE]-only styling before then.

---

## 4. Components

Structural rules are enforced by `AGENTS.md`.

### 4.1 Structure

- A screen or component beyond about 150 lines splits into a feature folder.
- Screens own state, effects, and data; render is a short composition.
- Sub-components take props and emit callbacks; modals own their form state.
- Shared UI in `src/components/shared/`; shared types in `src/types/[domain].ts`.
- Functional components with hooks. No `any`.

### 4.2 Buttons

| Variant | Fill | Label | Use |
|---|---|---|---|
| Primary | `[PRIMARY_COLOR]` | [CONTRAST_TEXT] | The single main action |
| Secondary | [FILL] | [LABEL] | Alternative action |
| Tertiary / ghost | transparent | [LABEL] | Low-emphasis |
| Destructive | [COLOR] | [CONTRAST_TEXT] | Irreversible or consequential |
| Disabled | [FILL] | [LABEL] | Blocked; pair with a reason |

Minimum target [SIZE]. High-impact submits show an in-flight state and cannot be double-submitted.

### 4.3 Inputs, cards, forms

Inputs: validation message below the field; never color-only errors. Cards: [RADIUS], [FILL], [PADDING_TOKEN].

**Form tooling (JavaScript / TypeScript frontend):**
- Use **FormKit** (`@formkit`) for structured form composition, schema-driven forms, accessibility attributes, and robust validation handling.

### 4.4 Status representation

Every status pairs a **label** with a **shape or icon**, never color alone. State names come from [`glossary.md`](glossary.md) §3.

| State | Presentation |
|---|---|
| [STATE_PENDING] | Neutral, [LABEL] |
| [STATE_IN_FLIGHT] | In progress, [LABEL] |
| [STATE_DONE] | [PRESENTATION] |
| [STATE_FAILED] | Destructive, with a concrete next step |
| Simulated | Explicit notice |

### 4.5 [SPECIAL_SURFACES]

[Camera, scanner, charts, editors, approval flows. Display rules and input rules. Delete if none.] Any approval step needs an on-screen fallback so no user dead-ends.

---

## 5. Navigation

[N] shells.

| Shell | Pattern | Description |
|---|---|---|
| [ROLE_1] | [NAV_PATTERN] | [DESCRIPTION] |
| Auth | [NAV_PATTERN] | [DESCRIPTION] |

---

## 6. Motion

Motion signals state change, guides orientation, and smooths delivery; it never decorates or distracts. All transitions must feel fluid and natural.

### 6.1 Loading & Transitions
- **Page & site loading:** Website initial load must be exceptionally smooth. Use orchestrated, non-blocking staggered reveals without cumulative layout shift (CLS). Avoid abrupt asset pops, unstyled flashes, or jarring layout jumps.
- **Reduced motion:** Respect `prefers-reduced-motion`; replace positional translations with subtle opacity fades.

| Interaction | Guidance |
|---|---|
| Initial load / entrance | Smooth, orchestrated staggered reveal; non-blocking; zero layout jump |
| Press feedback | Immediate, subtle |
| Step transition | Directional, short |
| In-flight high-impact action | Persistent labeled progress; no unlabeled spinner |
| Success | Brief; no looping celebration |

### 6.2 Frontend Motion Stack (JavaScript / TypeScript Frontend)
When building with a JavaScript/TypeScript web stack:
- **Lenis (`lenis`):** Smooth momentum scrolling.
- **GSAP (`gsap`):** Orchestrated page-load timelines, sequencing, and complex keyframe animations.
- **Motion (`motion` / Framer Motion):** Declarative component layout transitions, mount/unmount animations, and micro-gestures.

---

## 7. Accessibility

**Committed:** [TARGET_SIZE] targets; label plus shape for every status; plain-language errors; a fallback so no user is locked out; readable line length; safe-area and responsive layout.

**Not yet verified** (do not claim): WCAG [LEVEL] contrast audit ([COLOR_PAIRS]); screen-reader label coverage; large-text behavior; language support beyond [DEFAULT_LANGUAGE].

Full accessibility needs testing with assistive technology and expert review. Checks: [`test-plan.md`](test-plan.md) §1.

---

## 8. Open Design Work

| Item | Status |
|---|---|
| Type scale as shared tokens | **TBD** |
| [SECONDARY_MODE] support | **TBD** (§3.2) |
| Contrast verification | **TBD** |
| Screen-reader labels | **TBD** |
| Localization | **TBD** |
| Elevation tokens | **TBD** |

---

## Self-Check

- [ ] Every token traced to `[THEME_FILE_PATH]`
- [ ] Supported mode stated; other mode marked TBD with exit criteria
- [ ] Navigation documented per shell
- [ ] Status names match the glossary
- [ ] Display font limited to display use
- [ ] Accessibility "not yet verified" list kept honest
