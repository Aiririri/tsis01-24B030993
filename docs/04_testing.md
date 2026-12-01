# T6 — Testing, quality and security

## Strategy
Test inventory is in tests.csv. It covers language selection, navigation, content, responsive layout, accessibility, privacy, external links and deployment. Execute against a recorded commit and environment.

## Manual environment
Record date, tester, device/OS, browser/version, viewport and commit or deployed URL. Use 360px mobile, 768px tablet and 1440px desktop where available.

## Automated checks
The source is plain HTML/CSS/JavaScript and has no package manifest or test runner in the reviewed root. Do not claim automated tests have passed until a validator/linter is actually run and its exact command, version and output are recorded. Suggested checks: HTML validation, link checking, whitespace/diff review and browser console inspection.

## Manual checks
- Language switching and translated page metadata.
- Keyboard navigation, visible focus, Escape behavior and mobile menu.
- Internal anchors and outbound links.
- No horizontal overflow at target viewport sizes.
- Readability and translation completeness.
- Privacy inventory and absence of secrets.

## Security
No authentication or user data submission is present in the reviewed static source. Review external links for safe target blank usage with rel=noreferrer; verify hosting HTTPS; inspect repository and history for secrets; keep student ID out of public site content. Reassess if forms, analytics, APIs or accounts are added.

Results are pending. Enter actual outcomes in tests.csv and attach genuine screenshots under docs/evidence/.