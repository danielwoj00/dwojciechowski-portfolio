# Example Login System Requirements

## REQ-001: User Login

The system shall allow users to log in using an email address and password. When a user enters valid credentials and clicks the Sign In button, the system shall authenticate the user and create an active session. The user shall be redirected to the dashboard. The system shall store the session securely.

## REQ-002: Password Validation

Passwords must be at least 8 characters long and contain at least one uppercase letter, one lowercase letter, one digit, and one special character. Invalid passwords shall be rejected with a clear error message.

## REQ-003: Session Timeout

User sessions shall automatically expire after 30 minutes of inactivity. When a session expires, the user shall be logged out and redirected to the login page with a message stating "Your session has expired."

## REQ-004: Failed Login Attempts

After 5 failed login attempts within 15 minutes, the user account shall be locked for 15 minutes. A locked account shall not be able to log in. The system shall send an email notification to the user's registered email address.

## REQ-005: Remember Me

If the user checks the "Remember Me" checkbox on the login form, the session duration shall be extended to 30 days. If unchecked, the session shall expire after 30 minutes as defined in REQ-003.

## REQ-006: Concurrent Sessions

A user shall not be able to have more than one active session at the same time. If a user logs in from a different device, the previous session shall be terminated.

## REQ-007: Error Messages

The system shall display specific error messages for the following scenarios:
- Username/email not found: "No account with this email exists"
- Incorrect password: "Password is incorrect"
- Account locked: "Account is temporarily locked. Please try again in 15 minutes"
- Session expired: "Your session has expired. Please log in again"

## REQ-008: Security

The system shall use HTTPS for all login communications. Passwords shall be hashed using bcrypt with a minimum salt round of 10. Session tokens shall be stored in secure, HTTP-only cookies.
