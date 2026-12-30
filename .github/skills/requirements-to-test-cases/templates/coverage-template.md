# Test Case Coverage Analysis

Document showing which requirements are covered by test cases and which are not.

---

## Coverage Summary

| Requirement ID | Title | Test Cases | Type | Coverage Status | Notes |
|----------------|-------|-----------|------|-----------------|-------|
| REQ-001 | User login with valid credentials | TC001 | Positive | ✅ Fully Covered | Happy path tested |
| REQ-001 | User login error handling | TC002, TC004 | Negative | ✅ Fully Covered | Missing username, invalid password |
| REQ-002 | Session timeout | TC003 | Boundary | ✅ Fully Covered | Boundary value at max timeout |
| REQ-003 | Password strength validation | - | - | ⚠️ Partially Covered | Positive case in TC001; negative cases need clarification (see open-questions.md) |
| REQ-004 | Multi-factor authentication | - | - | ❌ Not Covered | Requirement ambiguous; not addressed in current requirements |
| REQ-005 | User-friendly interface | - | - | ❌ Not Testable | Subjective criterion; measurable sub-requirements needed |

---

## Covered Requirements

### Fully Covered (✅)

**REQ-001: User login with valid credentials**
- Test Cases: TC001, TC002
- Techniques: Use Case Testing, Equivalence Partitioning
- Coverage:
  - [x] Valid credentials accepted
  - [x] Session created
  - [x] User redirected to dashboard
  - [x] Empty username rejected
  - [x] Invalid password rejected

**REQ-002: Session timeout**
- Test Cases: TC003
- Techniques: Boundary Value Analysis
- Coverage:
  - [x] Session expires at defined timeout
  - [x] User redirected to login after expiry
  - [x] Session token invalidated

---

## Partially Covered (⚠️)

**REQ-003: Password strength validation**
- Current Coverage: Positive case only (TC001 uses valid password)
- Gaps:
  - [ ] Minimum length enforcement
  - [ ] Special characters requirement
  - [ ] Dictionary word check
  - [ ] Consecutive character limits
- Recommendation: Requires clarification of strength rules in open-questions.md; then design TC005-TC008

---

## Not Covered (❌)

| Requirement ID | Reason | Action Required |
|----------------|--------|-----------------|
| REQ-004 | Multi-factor authentication | Requirement not mentioned in source document; clarify if in scope |
| REQ-005 | User interface usability | Subjective metric; define measurable criteria (e.g., "login completed in max 3 steps") |
| REQ-006 | Accessibility | Not in source requirements; if in scope, define WCAG level and design accessibility test cases |

---

## Uncovered Scenarios

| Scenario | Requirement | Test Case Status | Notes |
|----------|-------------|-----------------|-------|
| Concurrent login attempts | REQ-002 | ❌ Not Covered | Does system allow multiple sessions? Race condition handling? |
| Account lockout after failed attempts | REQ-001 | ❌ Not Covered | Is there a limit on failed login attempts? |
| "Remember me" functionality | REQ-004 | ❌ Not Covered | Is this feature in scope? |
| Cross-browser compatibility | Generic | ❌ Not Covered | Which browsers are supported? |

---

## Coverage Metrics

- **Total Requirements:** 6
- **Fully Covered:** 2 (33%)
- **Partially Covered:** 1 (17%)
- **Not Covered:** 3 (50%)
- **Total Test Cases:** 3
- **Average Test Cases per Requirement:** 0.5

---

## Recommendations

1. **High Priority:** Clarify REQ-003 (password strength) and design additional negative test cases
2. **Medium Priority:** Confirm scope for REQ-004 (multi-factor auth) and REQ-006 (accessibility)
3. **Medium Priority:** Design test cases for account lockout and concurrent login scenarios
4. **Ongoing:** Update coverage after each requirements clarification

---

## Notes

- Coverage is based on the requirements document as provided
- Assumptions are documented in `open-questions.md`
- Coverage percentages may change as ambiguous requirements are clarified
