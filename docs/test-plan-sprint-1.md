# Test Plan — Toolshop, Sprint 1

| | |
|---|---|
| Application | Practice Software Testing (Toolshop) — https://practicesoftwaretesting.com |
| Sprint | Sprint 1 (2 weeks) |
| Author | Abdalaziz Zinati |
| Jira | Project TQ |

## 1. Objective
Verify that a customer can log in, find products, manage a cart and complete checkout,
and report defects found through structured and exploratory testing.

## 2. Scope
**In scope**
- TQ-1 Login
- TQ-2 Search & Filter Products
- TQ-3 Shopping Cart
- TQ-4 Checkout

**Out of scope**
- Registration, password reset, admin panel, chat assistant, live shop activity
- Performance, load and full security testing
- Mobile devices (desktop browsers only this sprint)
- Automation (planned for Sprint 2)

## 3. Test Approach
| Type | How |
|------|-----|
| Functional | Test cases written from each story's acceptance criteria |
| Negative | Invalid inputs, empty fields, wrong credentials |
| Boundary | Quantities, price filters, field lengths |
| Exploratory | 30-minute charter-based sessions on the bug-hunting version |
| UI / Usability | Layout, error messages, keyboard navigation |

**Test design techniques:** equivalence partitioning, boundary value analysis, error guessing.

## 4. Test Environment
| | |
|---|---|
| Main version | https://practicesoftwaretesting.com |
| Bug-hunting version | Used for exploratory sessions |
| Browsers | [ Google Chrome Version 157.0.8103.80 ] ← اكتب الـbrowsers اللي رح تفحص عليها ونسختها |
| OS | [ Windows 11 pro ] ← نظام التشغيل تبعك |

## 5. Test Data from view the "Documentation" for this application on website
| Role | Email | Password |
|------|-------|----------|
| Customer 1 | customer@practicesoftwaretesting.com | welcome01 |
| Customer 2 | customer2@practicesoftwaretesting.com | welcome01 |
| Admin (not in scope) | admin@practicesoftwaretesting.com | welcome01 |

## 6. Entry Criteria
- User stories have acceptance criteria and are in Sprint 1
- The test environment is available
- Test accounts work

## 7. Exit Criteria
- All planned test cases executed
- No open Critical defects; High defects reviewed with the PO
- At least 4 exploratory sessions completed (one per story)
- Test Summary Report written

## 8. Deliverables
- Test cases with RTM
- Exploratory session notes
- Defect reports in Jira
- Test Summary Report

## 9. Risks
| Risk | Impact | Mitigation |
|------|--------|-----------|
| The public demo site is down or slow | Testing blocked | Retry later; log the downtime |
| Shared demo data changes (other testers use the same accounts) | Unexpected cart or order data | Use Customer 2 as a backup; reset the cart before each test |
| Testing takes longer than the 2-week sprint | Some stories not fully tested by sprint end | Prioritize by risk: test Login and Checkout first; move unfinished work to Sprint 2 and record it in the Test Summary Report |

## 10. Tools
Jira (stories, defects), Chrome DevTools, GitHub (documents), screen capture for evidence.