# 9. Frontend (the workbench) and accessibility

The engineering skill doesn't cover accessibility. The standard here is **WCAG 2.2 level AA**, written from general knowledge of the standard rather than a source checked in this repo. Confirm it against w3.org/TR/WCAG22 when implementing. When building charts, load the `dataviz` skill first.

## 9.1 Who uses it, on what
- Credit and risk analysts at banks, microfinance banks and BNPL lenders. They mostly use office laptops, but they often check numbers on **Android phones over Nigerian mobile networks**, which can be slow, variable or expensive per megabyte.
- They work in spreadsheets, SQL and Python, so the workbench is a **way in** to data and exports, not a consumer dashboard (Playbook §4).
- Some users have disabilities: low vision, colour blindness, motor impairments, or use screen readers. Accessibility is also a procurement question: banks and DFIs increasingly ask for it.

## 9.2 Rendering approach: server-rendered HTML with htmx
- **Pages are HTML rendered on the server** (FastAPI + Jinja). **htmx** swaps parts of the page (the tree, cards, tables) without a full reload.
- **Why not a React/Vue single-page app?** A SPA needs a large JavaScript bundle before showing anything, a second codebase and build chain, and duplicated validation and authorization logic. Server-rendered HTML:
  - is fast on slow phones;
  - works (read-only) even when JavaScript fails or is off, which matters for Opera Mini's extreme mode, common in Nigeria;
  - has much less to maintain for two people.
- **Progressive enhancement:** every page is usable as plain HTML links and forms. JavaScript improves it (instant filtering, the SQL editor, interactive charts) but is never required to *read* data.
- **Self-hosted assets:** htmx, a small chart library and the editor are served from our domain (the CSP forbids third-party scripts). Files have content-hashed names and are cached at the edge for a year.

## 9.3 Performance budget (enforced in CI with Lighthouse CI on key pages)
| Budget | Limit |
|---|---|
| JavaScript on first load (gzip) | ≤ 100 KB (htmx ≈ 15 KB; charts are lazy-loaded only on chart views) |
| CSS (gzip) | ≤ 40 KB |
| HTML of a typical page | ≤ 60 KB |
| Web fonts | **None at first.** The system font stack saves a request and works for every script. |
| Largest Contentful Paint (LCP), Lagos, 4G profile, p75 | < 2.5 s |
| Interaction to Next Paint (INP) | < 200 ms |
| Cumulative Layout Shift (CLS) | < 0.1 |
| Works on "Slow 3G" | Yes, a usable page within 6 s |

Also: Brotli at the edge, HTTP/2 and HTTP/3, `<link rel=preload>` only for critical CSS, images as SVG (icons) or modern formats with explicit sizes, and **paginated tables** (never 10,000 rows in the DOM).

## 9.4 Layout (from the Playbook wireframe)
| Region | Content | Accessibility notes |
|---|---|---|
| Header | Org switcher, user menu, skip link "Skip to main content" | `<header>`, a skip link that is the first focusable element |
| Left rail: schema and geo tree | 37 states + FCT → 774 LGAs; 12 sectors → 45 sub-sectors; licence tags and last-updated dates | A **WAI-ARIA tree pattern** (arrow keys, Home/End, type-ahead), *or* nested lists of links (simpler and fully accessible). **We start with nested links plus a search box.** |
| Main: KPI cards | Median inflow, p25–p75, churn, risk index, with a **confidence and lineage badge** | Each card is a heading plus a `<dl>`. The badge has a text label ("Confidence 0.88, 3 sources"), not colour alone. Suppressed values show "Suppressed: not enough data" as text. |
| Charts | Time series and distributions | Each chart has a **text summary** plus a **"Show as table" toggle**. Patterns or direct labels as well as colour. Sufficient contrast. |
| Query and export panel | SQL editor, templates, Export CSV/Parquet, Python/R snippet, API key link | The editor (CodeMirror 6, keyboard-accessible) comes with a **plain `<textarea>` fallback**. Results go in a proper `<table>` with `<caption>` and `<th scope>`. |
| Citation footer | Attribution strings for everything on screen | Real text, never an image |

## 9.5 WCAG 2.2 AA: what it means in our UI
| Requirement (WCAG ref) | How we meet it |
|---|---|
| Text alternatives (1.1.1) | Every chart has a text summary and a table. Icons with meaning have `aria-label`. |
| Info and relationships (1.3.1) | Semantic HTML: landmarks, headings in order, real `<table>`s with headers, `<label>`s for inputs |
| Use of colour (1.4.1) | Status, confidence and suppression are never shown by colour alone |
| Contrast (1.4.3, 1.4.11) | Text ≥ 4.5:1 (large text ≥ 3:1); UI component and chart-line contrast ≥ 3:1. Design tokens are checked in CI. |
| Reflow and resize (1.4.10, 1.4.4) | Works at 320 px wide and at 200% zoom without horizontal scrolling (tables scroll inside their own container) |
| Keyboard (2.1.1, 2.1.2) | Everything works by keyboard; no keyboard traps (the editor's Esc leaves it) |
| Timing (2.2.1) | Before the 30-minute idle sign-out, a warning lets the user extend the session |
| Focus visible and not obscured (2.4.7, 2.4.11) | A strong focus outline; sticky headers never cover the focused element |
| Target size (2.5.8) | Clickable targets at least 24×24 CSS px |
| Language (3.1.1) | `<html lang="en-NG">` |
| Errors (3.3.1, 3.3.3) | Errors in text, next to the field, linked with `aria-describedby`, with a suggestion |
| Accessible authentication (3.3.8) | No puzzles or memory tests. Passkeys offered. Paste allowed. Handled by the IdP: **check its login page meets this before choosing it.** |
| Status messages (4.1.3) | htmx updates announce through an `aria-live="polite"` region (for example "Showing 24 results"). Loading states are announced. |
| Consistent help (3.2.6) | Help and contact link in the same place on every page |
| Motion | `prefers-reduced-motion` respected; no auto-playing animation |

## 9.6 How accessibility is tested
| Test | When |
|---|---|
| axe-core through Playwright on every key page (sign-in callback, tree, KPI view, chart view, query panel, keys page) | Every PR (CI job `a11y`). Serious or critical violations fail. |
| Lighthouse CI accessibility and performance scores | Every PR on key pages. Thresholds: accessibility = 100 on automated checks, performance budget per §9.3. |
| Manual keyboard-only pass | Each release with UI changes |
| Screen reader pass: NVDA + Firefox (Windows), TalkBack + Chrome (Android) | Quarterly and before Phase 3 |
| Zoom 200%, 320 px width, Windows high-contrast mode | Each release with UI changes |
| A user with a disability in design-partner testing | Aim for at least once before Phase 3 |

**Automated tools catch only part of the problems.** The manual passes are required, not optional. We publish an **accessibility statement** page listing known gaps and a contact.

## 9.7 Local formats
- **Currency:** `₦2,850,000` or a compact `₦2.85M`, with the full value in a tooltip or `title` and in exports. Exports always carry full precision.
- **Numbers:** thousands separators in the UI, raw numbers in CSV and API.
- **Dates:** the UI shows West Africa Time (WAT, UTC+1) with a label. The API and exports use ISO-8601 UTC.
- **Language:** English first. Strings are kept in templates in a form ready for translation, so Hausa, Yoruba, Igbo or French (for other African markets) can be added later without a rewrite.

## 9.8 Browser support
- The last two versions of Chrome, Edge, Firefox and Safari; Chrome on Android 10+; Samsung Internet.
- Opera Mini (extreme mode) gets read-only, no-JS pages, which already work by design.
- No Internet Explorer.
