# Test Cases — TQ-1 Login

| ID | Title | AC | Priority | Type | Preconditions | Steps | Test Data | Expected Result |
|----|-------|----|----------|------|---------------|-------|-----------|-----------------|
| TC_LOGIN_001 | Valid user can log in | AC1 | High | Positive | User is logged out | 1. Open the Login page<br>2. Enter email and password<br>3. Click Login | customer@practicesoftwaretesting.com / welcome01 | User is redirected to the My Account page, and the user's name appears in the header |

| TC_LOGIN_002 | Login fails with a wrong password | AC2 | High | Negative | User is logged out | 1. Open the Login page<br>2. Enter a valid email and a wrong password<br>3. Click Login | customer@practicesoftwaretesting.com / welcome0@1 | An error message "Invalid email or password" is shown, and the user stays on the Login page (not logged in) |

| TC_LOGIN_003 | Login fails with an empty email | AC3 | Medium | Negative | User is logged out | 1. Open the Login page<br>2. Leave the email empty and enter a valid password<br>3. Click Login | (empty) / welcome01 | "Email is required" is shown under the Email field, and the user stays on the Login page |

| TC_LOGIN_004 | Login fails with a wrong email and a wrong password | AC2 | High | Negative | User is logged out | 1. Open the Login page<br>2. Enter wrong email and a wrong password<br>3. Click Login | customering@practicesoftwaretesting.com / welcome0@1 | An error message "Invalid email or password" is shown, and the user stays on the Login page (not logged in) |

