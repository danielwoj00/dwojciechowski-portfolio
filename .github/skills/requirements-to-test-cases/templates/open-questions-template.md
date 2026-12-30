# Open Questions & Ambiguities

Requirements analysis identified the following issues that need clarification before test execution.

---

## Ambiguous Requirements

| Requirement ID | Issue | Suggested Clarification |
|----------------|-------|------------------------|
| REQ-001 | "User should log in quickly" - no time constraint specified | Define "quickly": milliseconds, seconds, or subjective? SLA? |
| REQ-002 | "Session should be secure" - no details on encryption, token type, or validation | Specify: JWT, session cookies, OAuth2, etc.? Encryption algorithm? |
| REQ-003 | "Password must be strong" - no definition of strength | Specify: min length, character types required, dictionary check? |

---

## Contradictions

| Issue | Conflicting Requirements | Recommendation |
|-------|-------------------------|-----------------|
| Session handling | REQ-002 (auto logout on inactivity) vs. REQ-004 ("user should stay logged in") | Clarify: should auto-logout apply even if user is active? Define "active" behavior. |

---

## Gaps (Missing Requirements)

| Gap | Recommendation |
|-----|-----------------|
| No error messages defined | Specify exact error text for: invalid username, invalid password, account locked, session expired |
| No password recovery flow | Is there a "Forgot Password" link? How does it work? |
| No data retention policy | How long are login attempts logged? Are failed attempts rate-limited? |
| No browser compatibility | Which browsers/versions are supported? Mobile? |

---

## Non-Testable Requirements

| Requirement ID | Issue | Recommendation |
|----------------|-------|-----------------|
| REQ-005 | "System should be user-friendly" | Redefine: measurable criteria? (e.g., "login completed in 3 steps", "form labels in ISO-639 language codes") |
| REQ-006 | "Performance should be good" | Specify: response time SLA in milliseconds? Concurrent user capacity? |

---

## Unresolved Assumptions

| Test Case | Assumption | Impact |
|-----------|-----------|--------|
| TC002 | Error message text is "Username is required" | Test will fail if actual message is different; adjust expected result. |
| TC003 | Session timeout is 30 minutes | Test duration and boundary value depend on this. Verify with deployment config. |
| TC001 | Email format is validated (testuser@example.com accepted) | If system uses different email domain or format, test data must be adjusted. |

---

## Recommended Next Steps

1. **Review with Product Owner:** Clarify ambiguous and contradictory requirements
2. **Update Requirements Document:** Add definitions for security, performance, error handling
3. **Document Decisions:** Record final clarifications in a requirements addendum
4. **Re-run Test Case Generation:** Update test cases if requirements change

---

## Questions Requiring Stakeholder Input

- Q1: What is the exact error message text for each error scenario?
- Q2: Which browsers and versions must the login form support?
- Q3: Is there a maximum number of failed login attempts before account lockout?
- Q4: How is the password validation implemented (regex, library, custom)?
- Q5: Are login attempts logged for audit purposes? How long are logs retained?

