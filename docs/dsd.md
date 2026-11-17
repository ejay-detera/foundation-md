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

### 1.1 Craft Floor & Anti-Slop Rules (The Don'ts)

Base design standard follows the **`impeccable`** craft floor and strict design-system token discipline (`[THEME_FILE_PATH]`). Avoid generic AI-slop patterns across all surfaces:

**Hierarchy, Content & Layout**
- **Show the actual product:** Use real UI, artifacts, and domain content—never abstract blobs, decorative mockups, or generic hero-metric cards.
- **Enlarge the main feature:** Give the primary workflow or artifact dominant visual scale instead of uniform equal-size card grids.
- **Group with spacing:** Use whitespace and proximity to organize related elements rather than wrapping everything in bordered/shadowed cards or nested cards.
- **Make headlines specific:** Write concrete, product-specific copy; never vague AI hype.
- **Emphasize the CTA:** Keep one clear primary action per screen/section with unmistakable visual weight.

**Copy, Badges & Embellishments (Strict Bans)**
- **Delete filler & pill badges:** Ban decorative pill-shaped status tags, eyebrow/kicker badges above headings, and hype chips.
- **Drop redundant labels:** Remove kickers, eyebrows, and repeated labels when the heading or context already speaks.
- **Unitalicize random words:** Never add arbitrary italics to mid-headline words for faux editorial flair.
- **Remove embellishments:** Ban random `FIG//` annotation stamps, blueprint grids, section numbers (`01 / 02`), gradients (gradient text, gradient fills/borders), glassmorphism/backdrop-blur crutches, ambient neon/purple glows, and decorative sparkles.

**Color, Geometry, Type & Icons**
- **Add an accent color purposefully:** Use a single restrained accent token for focus/action; avoid flat gray wash or rainbow palettes.
- **Improve text contrast:** Meet WCAG minimums (body/placeholder ≥ 4.5:1, large text ≥ 3:1); tint secondary text from surface/foreground rather than low-contrast gray.
- **Inner radius = outer - padding:** Keep nested corner radii concentric (`Radius.inner = Radius.outer - padding`).
- **Align by eye, not just pixels:** Apply optical alignment (e.g. asymmetric icons, glyph offsets, header baselines) instead of blind mathematical centering.
- **Mono only where needed:** Reserve monospace strictly for code, hashes, and measurements—never as an aesthetic costume for headings, labels, or body text.
- **Wrap headlines properly:** Balance multi-line headings (`text-wrap: balance`) and constrain line measure; avoid single-word orphans.
- **Use tabular nums:** Apply `tabular-nums` on counters, prices, dates, and table columns so digits align without jitter.
- **Keep icons consistent:** Use one coherent vector/SVG icon set with uniform stroke and weight. **No emoji as icons.**

**States & Feedback**
- **Add loading states:** Every async view, action, and initial page load needs explicit, smooth loading/in-flight states without blank flashes or layout shifts.
- **Animate useful feedback:** Motion signals state transitions, layout shifts, and user feedback—never decorative loops.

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

- **Group with spacing first:** Separate sections and clusters using `Spacing.*` tokens before reaching for borders or card containers.
- **Concentric radii:** Nested rounded elements must satisfy `inner radius = outer radius - padding` (clamped at `0`).
- **Optical alignment:** Adjust icon/text offsets and padding optically by eye where glyph geometry sits off-center.

### 2.4 Typography

Faces: [PRIMARY_FONT] weights [WEIGHTS]. Display face: [DISPLAY_FONT or none], loaded in `[LAYOUT_FILE]`.

| Role | Face | Weight |
|---|---|---|
| Display / brand mark | [DISPLAY_FONT] | [WEIGHT] |
| Headings | [PRIMARY_FONT] | [WEIGHT] |
| Body | [PRIMARY_FONT] | [WEIGHT] |
| Labels, buttons | [PRIMARY_FONT] | [WEIGHT] |
| Numerals and amounts | [PRIMARY_FONT] | [WEIGHT] |

- Use the display face for brand expression only. Never for body copy, numerals, or text a user reads under stress.
- **Mono only where needed:** Never use monospace for general UI, headings, labels, or body copy (reserve strictly for code, hashes, and tabular measurements).
- **No random italics:** Do not italicize isolated headline words for decoration.
- **Balanced headline wrapping:** Balance multi-line headings (`text-wrap: balance`) and prevent single-word orphans.
- **Tabular numerals:** Enable `tabular-nums` (`font-variant-numeric: tabular-nums`) for all numerals, amounts, counters, timestamps, and table columns.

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

Inputs: validation message below the field; never color-only errors. Cards: [RADIUS], [FILL], [PADDING_TOKEN]; do not wrap content in nested cards when spacing suffices, and follow `inner radius = outer - padding`. Never use filler or pill badges as card kickers.

**Form tooling (JavaScript / TypeScript frontend, if applicable):**
- Use **FormKit** (`@formkit`) for structured form composition, schema-driven fields, accessibility attributes, and validation handling.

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

[ANIMATION_LIBRARY] [VERSION or none]. Motion signals state change, animates useful feedback, and smooths delivery; it never decorates.

### 6.1 Loading States & Useful Feedback
- **Smooth initial loading:** Website/app initial load and route transitions must feel smooth via non-blocking staggered reveals and explicit loading states, with zero cumulative layout shift (CLS) or abrupt asset pops.
- **Useful feedback only:** Animate hover/press confirmation, layout changes, and async progress; ban perpetual idle loops.
- **Reduced motion:** Respect `prefers-reduced-motion`; replace positional movement with subtle opacity fades.

| Interaction | Guidance |
|---|---|
| Initial load / async state | Smooth, non-blocking reveal or skeleton; zero layout jump |
| Press feedback | Immediate, subtle |
| Step transition | Directional, short |
| In-flight high-impact action | Persistent labeled progress; no unlabeled spinner |
| Success | Brief; no looping celebration |

### 6.2 Frontend Motion Stack (JavaScript / TypeScript Frontend, if applicable)
When the project uses a JavaScript/TypeScript web frontend:
- **Lenis (`lenis`):** Smooth momentum scrolling.
- **GSAP (`gsap`):** Orchestrated initial load timelines, sequences, and keyframe animations.
- **Motion (`motion` / Framer Motion):** Declarative layout motion, mount/unmount transitions, and gestures.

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
- [ ] Anti-slop bans enforced (§1.1): no filler/pill badges, redundant labels, random italics, decorative mono, `FIG//`, gradients, glassmorphism, or emoji icons
- [ ] Concentric radii (`inner = outer - padding`), `tabular-nums`, balanced headlines, contrast thresholds, and loading states verified
