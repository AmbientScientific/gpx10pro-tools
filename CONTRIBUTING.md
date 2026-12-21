# Contributing to gpx10pro-tools

This repository is **public**. Everything merged to `main` is visible to anyone on the internet.

## Who contributes
- Responsible team: Software / Tools
- Coordinator: Dheeraj
- Content is submitted only by members of the assigned department team.

## How to submit content
1. Create a branch from `main`: `docs/<area>-<short-description>` or `fix/<short-description>`.
2. Replace the placeholder text you were assigned. Keep the section headings.
3. Update the **Content Ownership** block: Content Owner = your name, Status = Submitted.
4. Open a pull request using the pull-request template and complete its checklist.
5. Request review from your department lead (Level 1).
6. After Level 1 approval, request central review (Level 2) and add the label `needs-central-review`.
7. Only a Level 2 reviewer merges to `main`.

## Two-level approval
| Level | Reviewer | Checks |
|---|---|---|
| 1 | Department lead | Technical accuracy, completeness, correctness, documentation quality |
| 2 | Central Engineering / Management | Confidentiality, intellectual property, public-release suitability, licensing, customer data protection |

Do not merge content that has not passed both levels. See [docs/REVIEW-CHECKLIST.md](docs/REVIEW-CHECKLIST.md).

## Writing rules
- Use `[CONTENT REQUIRED – OWNER TO PROVIDE]` wherever information is not yet available. Never guess.
- Never invent specifications, performance numbers, power figures, supported peripherals, features, release dates or marketing claims.
- Write plain, short sentences. Use metric units and state test conditions for every measured value.
- Put images next to the Markdown file that uses them; use relative links.

## Never commit
Credentials, tokens, signing keys, customer names or data, internal paths or hostnames, internal logs,
confidential chip architecture, unreleased specifications, complete board layouts, unapproved BOMs,
restricted compiler binaries, or third-party code without a compatible licence.
