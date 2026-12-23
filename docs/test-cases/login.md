# Test Cases — TQ-1 Login

| ID | Title | AC | Priority | Type | Preconditions | Steps | Test Data | Expected Result |
|----|-------|----|----------|------|---------------|-------|-----------|-----------------|
| TC_LOGIN_001 | Valid user can log in | AC1 | High | Positive | User is logged out | 1. Open the Login page<br>2. Enter email and password<br>3. Click Login | customer@practicesoftwaretesting.com / welcome01 | User is redirected to the My Account page, and the user's name appears in the header |
| TC_LOGIN_002 | Login fails with a wrong password | AC2 | High | Negative | User is logged out | 1. Open the Login page<br>2. Enter a valid email and a wrong password<br>3. Click Login | customer@practicesoftwaretesting.com / welcome0@1 | An error message "Invalid email or password" is shown, and the user stays on the Login page (not logged in) |
| TC_LOGIN_003 | Login fails with an empty email | AC3 | Medium | Negative | User is logged out | 1. Open the Login page<br>2. Leave the email empty and enter a valid password<br>3. Click Login | (empty) / welcome01 | "Email is required" is shown under the Email field, and the user stays on the Login page |
| TC_LOGIN_004 | Login fails with a wrong email and a wrong password | AC2 | High | Negative | User is logged out | 1. Open the Login page<br>2. Enter an unregistered email and a wrong password<br>3. Click Login | customering@practicesoftwaretesting.com / welcome0@1 | An error message "Invalid email or password" is shown, and the user stays on the Login page (not logged in) |
| TC_LOGIN_005 | Login fails with an empty password | AC3 | Medium | Negative | User is logged out | 1. Open the Login page<br>2. Enter a valid Email and leave the password empty<br>3. Click Login | customer@practicesoftwaretesting.com / (empty) | "Password is required" is shown under the password field, and the user stays on the Login page |
| TC_LOGIN_006 | Login fails with both fields empty | AC3 | Medium | Negative | User is logged out | 1. Open the Login page<br>2. leave the email empty and the password empty<br>3. Click Login | (empty) / (empty) | "Email is required" and "Password is required" are shown each under its own field, and the user stays on the Login page |
| TC_LOGIN_007 | Login fails with email without @ | AC3 | Medium | Negative | User is logged out | 1. Open the Login page<br>2. Enter the email without @ and enter a valid password<br>3. Click Login | customerpracticesoftwaretesting.com / welcome01 | "Email format is invalid" is shown under email field, and the user stays on the Login page |
| TC_LOGIN_008 | Password is masked while typing | AC4 | High | Positive | User is logged out | 1. Open the Login page<br>2. Type a password in the Password field | welcome01 | the password is shown as dots (•••••••••), not as plain text |
| TC_LOGIN_009 | Logged-in user can log out | AC5 | High | Positive | User is logged in as customer2@practicesoftwaretesting.com | 1. Open the user menu in the header<br>2. Click "Sign out" | - | user is redirected to the page login, and the user's name no longer appears in the header |
| TC_LOGIN_010 | Login succeeds with an uppercase email | AC1 | Medium | Positive | User is logged out | 1. Open the Login page<br>2. Enter the email in uppercase and a vaild password<br>3. Click Login | CUSTOMER2@PRACTICESOFTWARETESTING.COM / welcome01 | User is redirected to the My Account page (related bug on the bug-hunting version: TQ-16) |

## Requirements Traceability Matrix

| AC | Requirement | Test Cases | Coverage |
|----|-------------|------------|----------|
| AC1 | Valid user is logged in and sees the account page | TC_LOGIN_001, TC_LOGIN_010 | ✅ |
| AC2 | Wrong email or password shows an error; user stays logged out | TC_LOGIN_002, TC_LOGIN_004 | ✅ |
| AC3 | Empty or invalid fields show a validation message | TC_LOGIN_003, TC_LOGIN_005, TC_LOGIN_006, TC_LOGIN_007 | ✅ |
| AC4 | Password field hides the characters typed | TC_LOGIN_008 | ✅ |
| AC5 | Logged-in user can log out | TC_LOGIN_009 | ✅ |

All 5 acceptance criteria are covered.