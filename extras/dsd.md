# Design System & Anti-Slop Craft: [PROJECT_NAME]

**Token authority:** `[THEME_FILE_PATH]` (e.g., `src/app/globals.css`, Tailwind theme, or native token file) · **Appearance:** `[LIGHT / DARK / BOTH]` · **Platform:** `[Web / Mobile / Desktop]`

> Copy into `docs/dsd.md` only for projects with a UI. Point to the real theme file instead of duplicating hex tables here—code tokens always win.

## 1. Surface Brief

| Surface | Mode (`Persuade / Experience / Operate / Read`) | Audience & primary task | One primary action | Fixed / scroll / narrow behavior | Success condition |
|---|---|---|---|---|---|
| [SURFACE_1] | [MODE] | [AUDIENCE + TASK] | [PRIMARY_CTA] | [FIXED_REGIONS; SCROLL_REGIONS; NARROW_VIEWPORT_CHANGE] | [USER_OUTCOME] |

## 2. Hard Floor — Anti-Slop Bans (Don't → Do)

Every UI screen and component must clear this floor. Any intentional exception must be explicit and justified in the PR or an ADR.

**Hierarchy, Content & Layout**
- Don't use abstract blobs, decorative mockups, or fake hero-metric cards → **Do** show real product UI, domain artifacts, and truthful data.
- Don't wrap everything in uniform equal-size card grids or nested bordered/shadowed cards → **Do** give the main workflow dominant visual scale and group related items with whitespace and proximity.
- Don't write vague AI-hype headlines → **Do** write concrete, product-specific copy.
- Don't scatter competing CTAs → **Do** keep one unmistakable primary action per screen/section (explicit confirmation for irreversible actions).
- Don't fabricate metrics, testimonials, logos, or placeholder data disguised as real → **Do** label fixtures explicitly or show honest empty states.

**Copy, Badges & Embellishments (Strict Bans)**
- Don't add decorative pill-shaped status tags, eyebrow/kicker badges above headings, or hype chips → **Do** let the heading and plain hierarchy speak.
- Don't add redundant labels repeating what the heading already says → **Do** delete redundant kickers and eyebrows.
- Don't italicize random mid-headline words for faux editorial flair → **Do** keep headline weight/style deliberate and clean.
- Don't add `FIG//` annotation stamps, blueprint grids, section numbers (`01 / 02`), gradients (gradient text, fills, or borders), glassmorphism/backdrop-blur crutches, ambient neon/purple glows, or decorative sparkles → **Do** use flat intentional surfaces, crisp borders/spacing, and solid theme tokens.

**Color, Geometry, Typography & Icons**
- Don't hardcode arbitrary hex colors or use flat gray wash / rainbow palettes → **Do** use `[THEME_FILE_PATH]` tokens with one restrained accent for focus/action.
- Don't use low-contrast gray text or color as the only status signal → **Do** meet WCAG minimums (body/placeholder ≥ 4.5:1, large text ≥ 3:1) and pair every status with a label plus icon/shape.
- Don't mismatch nested corner radii → **Do** keep radii concentric (`inner = outer - padding`).
- Don't rely blindly on mathematical centering for asymmetric glyphs → **Do** align optically (baselines, icon offsets).
- Don't use monospace as an aesthetic costume for headings, labels, or body text → **Do** reserve monospace strictly for code, hashes, and measurements.
- Don't leave awkward single-word headline orphans or jittery digits → **Do** balance multi-line headings (`text-wrap: balance`), constrain measure, and apply `tabular-nums` to counters, prices, dates, and table columns.
- Don't mix icon styles or use emoji as icons → **Do** use one coherent SVG/vector icon set with uniform stroke and weight.

**States, Motion & Touch**
- Don't ship happy-path-only screenshots → **Do** design explicit loading, empty, error, validation, denial, overflow, and retry/recovery states (no blank flashes or layout shifts).
- Don't add decorative looping animations → **Do** animate state transitions, layout shifts, and user feedback only (respect `prefers-reduced-motion`).
- Don't ship cramped tap targets or keyboard traps → **Do** keep interactive targets ≥ `44×44` (`px`/`pt`/`dp`), visible focus rings, and semantic landmarks.

## 3. Creative Freedom Above the Floor

Once the anti-slop bans, token discipline, accessibility, and full error/loading states are met, **explore boldly**: asymmetric editorial layouts, decisive typography scale, bespoke product interactions, and memorable craft tailored to `[PROJECT_NAME]`. Generic safe templates are a missed opportunity.

## 4. Typography & Motion Pointers

- **UI font:** `[PRIMARY_FONT]` · **Display font (headings only, never body/numerals):** `[DISPLAY_FONT_OR_SAME]`
- **Motion posture:** *Operate/Read* → native scroll/forms and snappy functional transitions; *Persuade/Experience* → purposeful scroll/reveal choreography only when it elevates the product story.

## 5. Runtime Visual Verification

Before marking UI work complete, verify in a real browser/simulator (Playwright, DevTools, or screenshots) across desktop and compact viewports: zero console/hydration errors, zero broken controls, real loading/error/empty states exercised, and WCAG contrast checked. Attach desktop and compact-viewport screenshots to the PR (do not commit binary images to git), and test list, table, or collection surfaces with at least `100` items to verify layout and scrolling hold up.
