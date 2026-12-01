# T7 — Agentic code review

## Review scope
Review HTML semantics, language-switching behavior, responsive navigation, privacy, external links, maintainability and assignment compliance. Record the exact reviewed commit and AI tool/model for each actual review.

## Decision table
| ID | Suggestion / finding | Decision | Rationale | Change / evidence |
|---|---|---|---|---|
| AR-01 | Add skip-to-content link and semantic main landmark | Accepted | Improves keyboard navigation and page structure; both are present in reviewed HTML | Verify by keyboard test |
| AR-02 | Close mobile navigation after selecting an anchor | Accepted | Prevents menu remaining open; implemented in script.js | Verify mobile interaction |
| AR-03 | Respect reduced-motion preferences | Accepted | Supports users requesting reduced motion; CSS rule exists | Verify computed behavior |
| AR-04 | Document privacy and data-handling boundaries | Corrected | Clarifies static-site behavior versus hosting/third-party logs | docs/02_content_privacy.md; owner review pending |
| AR-05 | Add authentication and visitor accounts | Rejected | Out of scope and adds unnecessary personal-data and security burden | No change |
| AR-06 | Mark planned tests PASS without execution | Rejected | Would fabricate evidence; outcomes must reflect actual execution | Tests remain pending |

These are preliminary review decisions, not proof of six AI conversations. Attach actual prompts and complete responses in ai/ and confirm each decision against the real exchange.

## Checklist
- [ ] Attach actual AI review exchange.
- [ ] Confirm accepted suggestions in final commit.
- [ ] Record corrected suggestion with before/after evidence.
- [ ] Record rejected suggestion and reason.
- [ ] Run regression tests after code changes.
- [ ] Record tool, model, date and reviewed commit.