# Connector Testing

This repo exists to exercise the SurfWise GitHub connector end to end. The data below was generated on 2026-11-19.

## Coverage matrix

| Entity | State | Notes |
|--------|-------|-------|
| Issues | open, closed | #1, #3, #4, #8, #9 open; #2 closed via PR merge |
| Issue labels | bug, enhancement, documentation, question, good first issue | spread across issues |
| Issue comments | 2 on #3, 1 on #9 | multi-comment thread on #3 |
| Pull requests | open, merged, closed-unmerged | #11 open, #5 merged, #10 closed |
| PR comments | 2 on #11 | review-style comments |
| Cross references | Fixes/Closes/Refs | PRs reference their issues |
| Security advisories | published, critical/high/medium | GHSA-8677-5prr-9628, GHSA-8j5x-xrx5-q8qx, GHSA-8rhp-22hm-v7g6; pip + npm ecosystems with version ranges |
| Code | Python, JavaScript, Markdown | `src/`, `tests/`, `docs/` |
| Wiki | this wiki | pages + sidebar |

## What a successful run looks like

1. Files indexed with language detection.
2. Issues and PRs indexed with state, labels and comments.
3. Wiki pages indexed with working cross-links.
4. Search hits resolve back to the right entity type.
