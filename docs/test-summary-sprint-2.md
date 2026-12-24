# Test Summary Report — Toolshop, Sprint 2

| | |
|---|---|
| Application | Practice Software Testing (Toolshop) |
| Sprint | Sprint 2 (11 – 24 Dec 2026) |
| Author | Abdalaziz Zinati |
| Jira | Project TQ |

## 1. Summary
Sprint 2 was re-planned on 21 Dec to a single goal: **test cases and an RTM for TQ-1 Login**.
That goal was completed: **10 test cases cover all 5 acceptance criteria**.
Automation, CI and the remaining exploratory sessions moved to Sprint 3.

## 2. Completed
| Deliverable | Result |
|-------------|--------|
| Test cases for TQ-1 Login | 10 test cases (5 positive, 5 negative) |
| Requirements Traceability Matrix | 5 of 5 acceptance criteria covered |
| Link to Jira defects | TC_LOGIN_010 linked to TQ-16 |

Location: `docs/test-cases/login.md`

## 3. Scope Changes
The original sprint scope was too large for the time available. On 21 Dec it was reduced,
and these items moved to the backlog for Sprint 3:
- Session 03: Search & Filter
- Session 04: Checkout
- Automation setup (Playwright Java)
- Automating the Login test cases
- CI on GitHub Actions

The due date for "Test cases + RTM (Login)" moved from 17 Dec to 24 Dec.

## 4. Defects
- No new defects were reported this sprint (no exploratory or execution work was planned after re-planning).
- The 11 defects from Sprint 1 remain open, including 4 High severity.

## 5. Release Recommendation
**No-Go remains**, unchanged from Sprint 1, because the 4 High severity defects in Cart and Navigation are still open.

## 6. Lessons Learned
- **Plan smaller sprints.** Seven tasks in two weeks was too much; a sprint goal of 2–3 tasks is realistic.
- **Re-plan early.** Reducing the scope on 21 Dec let the sprint end with its goal met instead of nothing finished.
- **One change per test case.** Each negative test changes only one input, so a failure points to one cause.
- **Expected results come from the baseline.** Error texts were copied from the main version, not from memory.

## 7. Plan for Sprint 3
1. Execute the 10 Login test cases on both versions and record the results
2. Automation setup and automated Login tests with Playwright Java
3. CI on GitHub Actions