# T1 — Requirements

Student: Amir Baiguzhinov | ID: 24B030993 | Group: Thu, 14-17

## Audience
Primary: course instructor and assessors. Secondary: classmates, collaborators and visitors interested in the student's education, projects and interests.

## Goals
- Present an accurate personal and academic profile.
- Support Kazakh, Russian and English.
- Provide clear navigation and professional project links.
- Work on common desktop and mobile sizes.
- Demonstrate traceable requirements, tests, AI review and deployment evidence.

## Scope
In scope: static single-page portfolio, responsive navigation, language selector, education, experience, projects, skills, interests, professional links, privacy and accessibility review. Out of scope: accounts, authentication, visitor profiles, payments, CMS, analytics and Aruskin.ai application functionality.

## Risks
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Incorrect personal claims | Medium | High | Owner verifies each biographical statement |
| Translation inconsistency | Medium | Medium | Review each language and metadata |
| Mobile layout defect | Medium | Medium | Test 360px, 768px and 1440px |
| Broken external link | Medium | Medium | Check outbound links at release |
| Private data exposure | Low | High | Privacy review; exclude private identifiers |
| Missing evidence | High | High | Track deliverables and attach genuine evidence |
| Incorrect repository naming/template | Medium | High | Confirm course naming/template requirements |

## Backlog
P1: verify required course template and repository structure against the instructor's current brief.
P1: verify required data-testid, data-section and dynamic html lang markers against exact guide selectors.
P1: execute the manual/browser checks and attach genuine evidence.
P1: confirm owner-approved school subtitle and all biographical details.
P1: complete AI exchange records using actual prompts and complete responses.
P2: complete a real participant usability check if required by the brief.
P2: generate PDF report, AI evidence PDF and presentation from approved source documents.
P2: verify deployment, record release commit and create v1.0 tag.

## Iterations
Iteration 1 — Baseline: profile content, navigation, three-language interface, responsive layout, repository baseline.
Iteration 2 — Submission readiness: traceability, executed tests, privacy/accessibility review, AI review, deployment evidence and final artifacts.

## Acceptance
Requirements and tests are maintained in requirements.csv and tests.csv. Each user story has an acceptance criterion. No test is reported as passed until the described check is actually performed.
