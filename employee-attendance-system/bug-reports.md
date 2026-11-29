# Bug Reports - Employee Attendance System - Login

## BUG-001: System error on very large ID input
- **Severity:** High | **Priority:** P2 | **Status:** New | **Module:** Login | **Test case:** TC-FUN-004
- **Steps:** 1) Open the Login page. 2) Enter 500+ characters in the ID field. 3) Click the login button.
- **Expected:** Input is limited or a proper validation message is shown.
- **Actual:** Generic "System Error: Retry Later" (unhandled error).
- **Environment:** Chrome (version: ___), OS: ___

## BUG-002: Password placeholder is masked
- **Severity:** Low | **Priority:** P3 | **Status:** New | **Module:** Login | **Test case:** TC-UI-007
- **Steps:** 1) Open the Login page. 2) Look at the password field before typing.
- **Expected:** Placeholder is readable text ("Password").
- **Actual:** Placeholder appears as dots.

## BUG-003: Missing "Show Password" toggle
- **Severity:** Low | **Priority:** P3 | **Status:** New | **Module:** Login | **Test case:** TC-UI-005
- **Steps:** 1) Open the Login page. 2) Type any password.
- **Expected:** User can toggle password visibility.
- **Actual:** No eye icon or toggle available.
