# Test Summary Report — Toolshop, Sprint 1

| | |
|---|---|
| Application | Practice Software Testing (Toolshop) |
| Sprint | Sprint 1 (27 Nov – 11 Dec 2026) |
| Author | Abdalaziz Zinati |
| Jira | Project TQ |
| Versions tested | Bug-hunting version (exploratory), main version (baseline) |

## 1. Summary
Two exploratory sessions found **11 defects** across Login, Search, Cart and Navigation,
including **4 High** severity defects that block core shopping flows (adding to cart,
changing quantity, removing items, navigating Home).
**Recommendation: No-Go** until the High severity defects are fixed and retested.

## 2. Scope Covered
| Story | Coverage | Status |
|-------|----------|--------|
| TQ-1 Login | Exploratory session 02 + API checks in Postman | Covered |
| TQ-2 Search & Filter | Partly covered in session 01 | Partial |
| TQ-3 Shopping Cart | Partly covered in session 01 | Partial |
| TQ-4 Checkout | Observations only in session 01 | Not covered |

## 3. Defects
| Severity | Count | Jira |
|----------|-------|------|
| High | 4 | TQ-6, TQ-10, TQ-11, TQ-13 |
| Medium | 6 | TQ-7, TQ-8, TQ-9, TQ-12, TQ-15, TQ-16 |
| Low | 1 | TQ-14 |
| **Total** | **11** | |

**By area:** Cart 3 · Search 4 · Login 3 · Navigation 1

**Most important findings:**
- **Cart is unusable** (TQ-6, TQ-10, TQ-11): customers cannot add items reliably, change quantities or remove items. Direct loss of sales.
- **Home link opens Contact** (TQ-13): breaks navigation from several pages.
- **API returns 500 instead of 401** on /users/refresh (TQ-14): found through DevTools and confirmed in Postman; also present on the main version.

## 4. Improvements Raised
- No Back button between checkout steps (I1)
- No link back to Home after order confirmation (I2)
- No account lockout or rate limiting after repeated failed logins (L6, security)

## 5. Exit Criteria
| Criterion (from the Test Plan) | Met? |
|--------------------------------|------|
| All planned test cases executed | ❌ Test cases not written yet |
| No open Critical defects; High defects reviewed with the PO | ⚠️ No Critical; 4 High open |
| At least 4 exploratory sessions | ❌ 2 of 4 completed |
| Test Summary Report written | ✅ |

## 6. What Moves to Sprint 2
Schedule risk (Test Plan, risk 3) occurred. Following its mitigation, Login was tested
first and the remaining work moves to Sprint 2:
- Test cases and RTM for all four stories
- Exploratory sessions for Search & Filter and Checkout
- Retesting of fixed defects

## 7. Lessons Learned
- Comparing the bug-hunting version with the main version (baseline) turned "possible bugs" into confirmed defects.
- Checking the Network tab found an API defect that is invisible in the UI.
- Sessions must stay within their charter; session 01 drifted away from Login.