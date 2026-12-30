# requirements-to-test-cases

## Name
requirements-to-test-cases

## Description
Transform requirements documents into structured test cases applying ISTQB techniques. Identifies requirement issues (ambiguities, gaps, contradictions) and designs comprehensive test suites with positive, negative, and boundary cases. Outputs are ready for import into test management tools (TestRail, Xray, Zephyr, etc.).

## Argument hint
Path to requirements file (.md, .txt, or URL)

## disable-model-invocation
true

---

## Purpose

This skill is for QA engineers who need to convert requirements documents into professional test cases. It follows ISTQB best practices to ensure:
- **Coverage**: every requirement has test cases or is marked as untestable
- **Quality**: test cases are specific, measurable, and traceable to requirements
- **Professionalism**: output imports into standard test management tools

## Methodology (ISTQB-based)

### Phase 1: Parse and Validate Input

**Action:** Read the requirements file. Extract all requirement statements.

**What to look for:**
- Requirements with explicit IDs (REQ-001, SPEC-2.1, etc.) → preserve as-is
- Requirements without IDs → auto-assign sequential IDs (REQ-001, REQ-002, ...)
- Requirement type (Functional / Non-Functional / Acceptance Criteria)
- Each requirement statement should be one logical unit (not a paragraph with multiple requirements)

**Output:** A structured list of requirements with consistent IDs.

---

### Phase 2: Analyze Requirements for Issues (Critical)

**Goal:** Identify problems BEFORE writing test cases. This separates good test suites from bad ones.

**Analyze each requirement for:**

**A. Ambiguities (vague language, missing context)**
- Vague terms: "quickly", "user-friendly", "good performance" → no measurable outcome
- Missing specifics: "user should..." but no mention of error cases, boundary conditions, or preconditions
- Unclear actors/systems: who/what does the action? under what conditions?
- Example of ambiguous REQ: "System shall validate input." → Validate what? All fields? Which fields? What error message?
- Example of clear REQ: "System shall reject login if password is fewer than 8 characters and display error 'Password must be at least 8 characters.'"

**B. Contradictions (conflicting requirements)**
- One REQ says "user stays logged in for 30 days" (REQ-X)
- Another says "session expires after 15 minutes of inactivity" (REQ-Y)
- These may both be true (long "remember me" session vs. inactivity timeout) OR they may contradict
- Mark for stakeholder clarification

**C. Gaps (missing requirements)**
- No error handling defined: what happens if username not found? If password wrong? Network error?
- No boundary conditions: what if input is empty? Too long? Special characters?
- No performance SLAs: response time? Concurrent users?
- No data format specs: email format? Phone number format?
- No security mention: encryption? Data storage? Audit logs?
- Implicit but unstated: who can access this feature? After login only?

**D. Non-Testable Requirements**
- Subjective success criteria: "system should be intuitive", "good user experience"
- Not measurable: "fast", "secure", "reliable"
- These need to be rewritten with measurable criteria OR explicitly marked as "out of scope for automated testing"

**Record all issues in `open-questions.md`** with the category, description, and suggestion for clarification.

---

### Phase 3: Design Test Cases using ISTQB Techniques

For each requirement (or group of related requirements), select and apply appropriate ISTQB testing techniques:

**1. Equivalence Partitioning (EP)**
- Divide input domain into classes where behavior should be the same
- Example: for "password must be 8-16 characters", partition: `[0-7]`, `[8-16]`, `[17+]`
- Design one test case per partition (valid + invalid)

**2. Boundary Value Analysis (BVA)**
- Test at boundaries and just inside/outside them
- Example: for 8-16 char password: test 7, 8, 9, 15, 16, 17 characters
- Test all boundaries: min-1, min, min+1, max-1, max, max+1

**3. Decision Table Testing**
- When logic has multiple conditions with combinations
- Example: "If (payment method == card AND country == EU AND amount > 100) then verify CVV"
- Create a truth table; test each combination of conditions

**4. State Transition Testing**
- For requirements with states or workflows
- Example: Order states: Created → Paid → Shipped → Delivered
- Test valid transitions (Paid → Shipped) and invalid transitions (Shipped → Created)

**5. Use Case / Business Flow Testing**
- Happy path: main successful scenario
- Alternate paths: variations that should still succeed
- Error paths: expected failures with recovery

**6. Requirement-Based Testing**
- For unique, one-off requirements
- Design a simple positive and negative test

**Apply multiple techniques per requirement if needed.** Record the technique used in each test case.

---

### Phase 4: Create Test Cases

**For each test case, define:**

| Field | Definition | Required |
|-------|-----------|----------|
| **Test ID** | Unique identifier (e.g., TC001, TC-REQ-002-03). Sequential within output. | Yes |
| **Title** | Short, specific description of what is being tested | Yes |
| **Requirement ID(s)** | Link to source requirement(s) | Yes |
| **Priority** | **High** (critical functionality, high risk), **Medium** (normal functionality), **Low** (nice-to-have, low risk). Base on requirement importance and risk if requirement fails. | Yes |
| **Type** | **Positive** (valid input, expected success), **Negative** (invalid input, expected failure), **Boundary** (edge values) | Yes |
| **Technique** | Which ISTQB technique applied (EP, BVA, Decision Table, State Transition, Use Case, etc.) | Yes |
| **Preconditions** | Initial system state required (data, user role, session, environment settings). Be specific. | Usually needed |
| **Test Data** | Actual values used (not "valid input" but "email=test@example.com, password=Pass123!") | Yes |
| **Steps** | Numbered sequence of actions. Each step = one user/system action. | Yes |
| **Expected Result** | Specific outcome per step (not "login succeeds" but "user redirected to /dashboard and session cookie stored with HttpOnly flag") | Yes |

**Key principles:**
- **One test case = one scenario.** If you're testing both "login succeeds" and "logout works", that's two test cases.
- **Each step has one action and one expected result.** Not "enter password AND click login" in one step.
- **Test data is explicit and real.** Not "valid password" but "P@ssw0rd123".
- **Expected results are observable.** What screen/page appears? What message? What data is stored?
- **Preconditions are specific.** Not "user exists" but "user with email=john@test.com and password=P@ss123! exists in database".

---

### Phase 5: Mark Assumptions

Requirements often have gaps. When you design a test case that assumes something NOT explicitly stated in the requirement, mark it:

```
[ASSUMPTION: Explanation of what you assume]
```

**Example:**
- Requirement says: "User can reset password"
- You assume: "Password reset email sent within 2 minutes" (not in requirement)
- Mark in test case: `[ASSUMPTION: Password reset email is sent within 2 minutes of request]`
- Record in `open-questions.md` for stakeholder confirmation

**Do not invent data or behavior.** If you're unsure, assume conservatively and ask.

---

### Phase 6: Verify Coverage

Create a coverage matrix:
- Each requirement gets a row
- For each requirement, list which test cases cover it
- Mark status: ✅ Fully Covered, ⚠️ Partially Covered, ❌ Not Covered
- For uncovered requirements, explain why (e.g., "untestable - requires business decision")

**Example:**
```
REQ-001 | TC001, TC002, TC003 | ✅ Fully Covered
REQ-002 | TC004 | ⚠️ Partially Covered (negative cases missing - see open-questions.md)
REQ-003 | - | ❌ Not Covered (non-testable - vague success criteria)
```

---

### Phase 7: Quality Assurance / Validation

**Before finalizing, check:**

1. **No duplicate test cases** - each test case is unique
2. **Traceability** - every test case traces back to at least one requirement; no "invented" tests
3. **No missing steps** - each test case has preconditions and clear steps from start to finish
4. **Expected results are specific** - no vague expectations like "it works" or "no errors"
5. **Coverage is complete** - every requirement is either tested or marked as untestable with reason
6. **Test data is realistic** - values match actual system constraints (e.g., email format, password rules)
7. **Assumptions are documented** - all [ASSUMPTION: ...] tags are listed in open-questions.md
8. **Priority assignment is justified** - High/Medium/Low based on risk and requirement importance, not random

---

## Output Files and Formats

**Output directory:** `qa-output/requirements-to-test-cases/[TIMESTAMP]/`
- Timestamp format: `YYYY-MM-DD_HH-MM-SS` (e.g., `2026-12-30_15-18-00`)
- Create this directory automatically

### File 1: `test-cases.md`

**Purpose:** Human-readable test cases for review in browser/editor or Git.

**Format:** Markdown with this structure:
```markdown
# Test Cases

**Source:** [input filename]
**Generated:** [YYYY-MM-DD HH:MM:SS UTC]
**Total Test Cases:** [X]
**Coverage:** [Y of Z requirements fully covered]

---

## TC001: Title of test case

| Field | Value |
|-------|-------|
| Requirement ID(s) | REQ-001, REQ-002 |
| Priority | High |
| Type | Positive |
| Technique | Use Case Testing |
| Preconditions | User account exists and is active; User is not logged in |
| Test Data | username=john@example.com, password=P@ss123! |

### Steps

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Navigate to /login | Login form displayed; fields: username, password, "Sign In" button |
| 2 | Enter username john@example.com | Username field populated; no validation error |
| 3 | Enter password P@ss123! | Password field populated and masked with dots |
| 4 | Click "Sign In" button | POST request to /api/login with credentials; HTTP 200 response |
| 5 | Verify redirect | User navigated to /dashboard; session cookie "sessionId" present (HttpOnly, Secure flags) |
| 6 | Verify session | GET /api/user returns HTTP 200 with user data (authenticated request) |

**Expected Outcome:** User successfully logs in, session is created, authenticated requests work.

---

## TC002: Title of next test case
[repeat structure above]
```

### File 2: `test-cases.csv`

**Purpose:** Import into test management tools (TestRail, Xray, Zephyr, Azure Test Plans, Excel).

**Format:**
- UTF-8 encoding (no BOM)
- Comma-separated values
- Quotes (") around fields that contain commas or quotes
- Quotes inside quoted fields escaped as "" (double quote)
- Header row (column names) in first row
- One row per step (Step No varies, Test ID repeats for multi-step cases)

**Columns (in order):**
```
Test ID,Title,Requirement ID,Priority,Type,Technique,Preconditions,Step No,Action,Test Data,Expected Result
```

**Example:**
```csv
Test ID,Title,Requirement ID,Priority,Type,Technique,Preconditions,Step No,Action,Test Data,Expected Result
TC001,Valid login,REQ-001,High,Positive,Use Case Testing,"User account exists; User not logged in",1,Navigate to /login,,Login form displayed
TC001,Valid login,REQ-001,High,Positive,Use Case Testing,"User account exists; User not logged in",2,Enter username,username=john@example.com,Username field populated
TC001,Valid login,REQ-001,High,Positive,Use Case Testing,"User account exists; User not logged in",3,Enter password,password=P@ss123!,Password masked
TC001,Valid login,REQ-001,High,Positive,Use Case Testing,"User account exists; User not logged in",4,Click Sign In button,,HTTP 200; redirected to /dashboard
TC002,Empty username error,REQ-001,High,Negative,Equivalence Partitioning,User on login form,1,Leave username empty; enter password,password=P@ss123!,Form accepts password input
TC002,Empty username error,REQ-001,High,Negative,Equivalence Partitioning,User on login form,2,Click Sign In button,,Error message shown: "Username is required"
```

**Notes on CSV:**
- One row = one step
- Test ID repeats for all steps of a multi-step test case
- Other fields (Title, Requirement ID, Priority, Type, Technique, Preconditions) repeat too
- When a step has no test data, leave the field empty (,,)
- Commas in field values: wrap the entire field in quotes. Example: `"User account exists, is active, not logged in"`

### File 3: `open-questions.md`

**Purpose:** Ambiguities, contradictions, gaps, and non-testable requirements that require stakeholder clarification.

**Format:**
```markdown
# Open Questions & Ambiguities

**Source:** [input filename]
**Generated:** [YYYY-MM-DD HH:MM:SS UTC]

---

## Ambiguous Requirements

| Requirement ID | Issue | Suggested Clarification |
|----------------|-------|------------------------|
| REQ-001 | "Login should be quick" - no time SLA | Define "quick": <1 second? <5 seconds? |
| REQ-003 | "Password must be strong" - no definition | Specify: min length, character types, dictionary check? |

---

## Contradictions

| Issue | Conflicting Requirements | Recommendation |
|-------|-------------------------|-----------------|
| Session handling | REQ-002 (auto-logout in 15 min) vs. REQ-005 ("stay logged in 30 days") | Clarify: does auto-logout apply only when inactive? |

---

## Gaps (Missing Requirements)

| Gap | Impact | Recommendation |
|-----|--------|-----------------|
| No error messages defined | Cannot write precise expected results for negative tests | Specify exact error text for each failure scenario |
| No network/timeout handling | Cannot test resilience | Define behavior on network errors, timeouts |
| No data retention / audit trail | Cannot test compliance | Define audit logging requirements |

---

## Non-Testable Requirements

| Requirement ID | Issue | Recommendation |
|----------------|-------|-----------------|
| REQ-007 | "System should be user-friendly" | Redefine with measurable criteria (e.g., "login completed in 3 steps") or mark as out of scope for automated testing |

---

## Unresolved Assumptions

| Test Case | Assumption | Action Required |
|-----------|-----------|-----------------|
| TC002 | Error message text is exactly "Username is required" | Confirm actual error message with product/UX team |
| TC003 | Session timeout is 30 minutes | Verify config value; test may fail if timeout is different |

---

## Recommended Next Steps

1. Review with product owner / business analyst
2. Update requirements document with clarifications
3. Re-run test case generation if requirements change significantly
```

### File 4: `coverage.md`

**Purpose:** Summary of requirement coverage and gaps.

**Format:**
```markdown
# Test Case Coverage Analysis

**Source:** [input filename]
**Generated:** [YYYY-MM-DD HH:MM:SS UTC]
**Total Requirements:** [X]
**Fully Covered:** [Y] | **Partially Covered:** [Z] | **Not Covered:** [W]

---

## Coverage Summary

| Requirement ID | Title | Test Cases | Coverage | Notes |
|----------------|-------|-----------|----------|-------|
| REQ-001 | User login | TC001, TC002 | ✅ Fully | Positive and negative cases |
| REQ-002 | Session timeout | TC003 | ✅ Fully | Boundary value at max timeout |
| REQ-003 | Password strength | - | ⚠️ Partial | Positive only; negative cases need requirement clarification |
| REQ-004 | Multi-factor auth | - | ❌ Not Covered | Requirement unclear; see open-questions.md |

---

## Fully Covered Requirements
[List and briefly explain what is tested]

---

## Partially Covered Requirements
[List gaps and explain what is missing]

---

## Not Covered Requirements
[List and explain why (untestable, out of scope, etc.)]

---

## Coverage Metrics

- Requirements analyzed: [X]
- Requirements with test cases: [Y]
- Average test cases per requirement: [Z]
- Coverage percentage: [X%]
```

---

## Quality Checklist (Before Output)

Before finalizing output, verify:

- [ ] All requirements parsed and assigned IDs
- [ ] Issues (ambiguities, contradictions, gaps) identified and documented in open-questions.md
- [ ] Non-testable requirements identified and explained
- [ ] At least one test case per testable requirement
- [ ] No duplicate test cases
- [ ] All test cases have specific test data (not generic "valid/invalid input")
- [ ] All expected results are specific and observable
- [ ] All assumptions marked with [ASSUMPTION: ...] and listed in open-questions.md
- [ ] Coverage matrix complete (every requirement assigned a status: Fully / Partially / Not Covered)
- [ ] CSV file: UTF-8 encoding, properly quoted, can be imported into test management tool
- [ ] Markdown readable: headings, tables, formatting correct

---

## Notes for Users

- **This skill generates test design artifacts, not executable tests.** Output is for review and import into test management tools or execution platforms.
- **Quality of output depends on quality of input.** If requirements are vague, test cases will have many assumptions.
- **All assumptions must be validated with stakeholders.** Do not assume and proceed without confirmation.
- **Results are a draft.** QA engineer should review, adjust test data to match actual system, and approve before execution.
- **Traceability is key.** Every test case must link back to a requirement. Every requirement must be tested or marked as untestable with reason.
