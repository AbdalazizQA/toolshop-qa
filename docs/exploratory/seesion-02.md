# Exploratory Session 02

| | |
|---|---|
| Charter | Explore Login on the bug-hunting version with valid, invalid and edge-case inputs, to discover defects in validation, error messages and session handling |
| Tester | Abdalaziz Zinati |
| Date | 2026-12-03 to 2026-12-09 |
| Duration | 30 minutes + follow-up investigation |
| Version | Bug-hunting, compared against the main version (baseline) |
| Tools | Chrome DevTools (Network), Postman |

## Findings

| ID | Finding | Type | Severity | Jira |
|----|---------|------|----------|------|
| L1 | GET /users/refresh returns 500 without a token instead of 401 (main version too) | Bug (API) | Low | TQ-14 |
| L2+L3 | Field validation missing: generic "Invalid email or password" for empty fields and invalid email format | Bug | Medium | TQ-15 |
| L4 | Login fails when the email has uppercase letters | Bug | Medium | TQ-16 |
| L6 | No account lockout or rate limiting after repeated failed logins | Improvement (security) | Medium | [TQ-? / Not logged yet] |

## Working as expected
- Wrong credentials show a generic "Invalid email or password" (good security practice: doesn't reveal whether the email exists)
- Password is case-sensitive (WELCOME01 rejected)
- Password field is masked
- Tab and Enter work for keyboard login
- Logout followed by Back does not return to the account
- Session persists after closing and reopening the tab (expected behavior)

## Notes
- The refresh 500 was found through DevTools (initiator: network-interceptor.js) and confirmed in Postman: refresh works with a valid token (200) and fails only without one (500).
- Baseline comparison with the main version confirmed L2, L3 and L4 as defects.