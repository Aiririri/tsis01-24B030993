# T3 — Design and architecture

## Architecture
Static single-page website:
- index.html: semantic page structure and content sections.
- style.css: typography, layout, responsive breakpoints, reduced-motion support and visual design.
- script.js: mobile navigation and language dictionary/translation behavior.
- Google Fonts: external font delivery (DM Sans, Manrope, DM Mono).
- InfinityFree: intended static hosting target; live deployment details must be confirmed.

## Main sections
Home → About → Education → Experience → Projects → Skills → Interests → Contact. Language selector switches between kk, ru and en.

## Design decisions
| Decision | Reason | Trade-off |
|---|---|---|
| Single-page layout | Fast orientation and simple navigation | Long page; anchors matter |
| Plain HTML/CSS/JS | No build system or package dependencies | Manual structure and behavior checks |
| Three-language dictionary | Consistent UI without framework | Translation keys can drift |
| Responsive CSS breakpoints | Supports phone, tablet and desktop | Must verify actual viewports |
| No authentication or form | Informational portfolio only | No private editing or submissions |
| External Google Fonts | Consistent typography | Requires network access |

## Interaction
Header navigation uses in-page anchors. Mobile navigation is controlled by a button with aria-expanded; Escape closes the menu. Language buttons use data-lang and aria-pressed; translation logic is in script.js. Verify persistence and document language through execution before claiming them.

See requirements.csv, tests.csv and diagrams/sitemap.mmd. Add wireframe and component diagrams after design verification.