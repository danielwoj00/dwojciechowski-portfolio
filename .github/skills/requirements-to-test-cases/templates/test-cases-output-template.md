# Test Cases

Generated from: [requirements-file]  
Timestamp: [AUTO]  
Total Test Cases: [X]  
Coverage: [Y/Z requirements covered]

---

## TC001: Example - Valid User Login

| Field | Value |
|-------|-------|
| Requirement ID | REQ-001 |
| Priority | High |
| Type | Positive |
| Technique | Use Case Testing |
| Preconditions | User account exists and is active; User is not logged in |

### Steps

| Step | Action | Test Data | Expected Result |
|------|--------|-----------|-----------------|
| 1 | Navigate to login page | - | Login form is displayed with username and password fields |
| 2 | Enter valid username | testuser@example.com | Email field populated; no error message |
| 3 | Enter valid password | ValidPass123 | Password field populated; characters masked with dots or asterisks |
| 4 | Click "Sign In" button | - | User is authenticated; redirected to dashboard/home page; session cookie stored |

**Expected Outcome:** User successfully logs in and accesses protected resources.

---

## TC002: Negative - Empty Username Field

| Field | Value |
|-------|-------|
| Requirement ID | REQ-001 |
| Priority | High |
| Type | Negative |
| Technique | Equivalence Partitioning |
| Preconditions | User is on login page |

### Steps

| Step | Action | Test Data | Expected Result |
|------|--------|-----------|-----------------|
| 1 | Leave username field empty | password=ValidPass123 | Password field accepts input |
| 2 | Click "Sign In" button | - | Form is NOT submitted; error message appears: "Username is required" or "Email is required" |
| 3 | Verify username field focus | - | Focus remains on username field or highlights in red |

**Expected Outcome:** System prevents login with empty username and provides clear feedback.

**[ASSUMPTION: Error message wording is "Username is required" - confirm exact text with UX/product]**

---

## TC003: Boundary - Session Expiry at Maximum Timeout

| Field | Value |
|-------|-------|
| Requirement ID | REQ-002 |
| Priority | Medium |
| Type | Boundary |
| Technique | Boundary Value Analysis |
| Preconditions | User is logged in; session timeout configured to 30 minutes |

### Steps

| Step | Action | Test Data | Expected Result |
|------|--------|-----------|-----------------|
| 1 | Perform login | - | User session created with expiry timestamp = now + 30 min |
| 2 | Wait until (expiry_time + 1 second) | timestamp = T_expiry + 1s | No automatic logout yet (verify via API call or page load) |
| 3 | Attempt to access protected resource after timeout | URL = /dashboard | User session is invalid; redirected to login page; message shown: "Your session has expired" |

**Expected Outcome:** Session expires exactly at timeout boundary and user is logged out.

**[ASSUMPTION: Session timeout is 30 minutes - confirm actual value from system documentation]**

---

## Coverage Summary

| Requirement ID | Test Cases | Status |
|----------------|-----------|--------|
| REQ-001 | TC001, TC002 | Covered |
| REQ-002 | TC003 | Covered |
| REQ-003 | - | Not covered (see open-questions.md) |

---

## Notes

- Results are draft test design artifacts
- Each test case must be reviewed and approved before execution
- Assumptions marked [ASSUMPTION: ...] require clarification with requirements owner
- For detailed assumptions and gaps, see `open-questions.md`
