# Requirements Analysis Template

Use this template as a checklist when analyzing requirements before writing test cases.

## 1. Requirement Parsing

**Requirement ID:** [AUTO]
**Original Text:** 
**Type:** [ ] Functional [ ] Non-Functional [ ] Acceptance Criteria

---

## 2. Issue Analysis

### Ambiguities
- [ ] Unclear terms or conditions?
- [ ] Missing context or assumptions?
- [ ] Subjective success criteria?

**Issues Found:**
```
- [Issue 1]: Description
- [Issue 2]: Description
```

### Contradictions
- [ ] Conflicts with other requirements?
- [ ] Incompatible constraints?

**Contradictions:**
```
- Conflicts with REQ-X: Description
```

### Gaps
- [ ] Missing error handling?
- [ ] No boundary conditions specified?
- [ ] Missing performance/data constraints?
- [ ] No mention of edge cases?

**Gaps Identified:**
```
- Missing: Description
- Missing: Description
```

---

## 3. Testability Assessment

**Is this requirement testable?** [ ] Yes [ ] No [ ] Partially

**Measurable outcome defined?** [ ] Yes [ ] No

**If not testable, reason:**
```
[Explain why]
```

---

## 4. Test Case Technique Selection

Which ISTQB techniques apply?

- [ ] Equivalence Partitioning
  - Partitions: [List]
  
- [ ] Boundary Value Analysis
  - Min/Max/Edge values: [List]
  
- [ ] Decision Table
  - Conditions: [List]
  - Decision outcomes: [List]
  
- [ ] State Transition Testing
  - States: [List]
  - Transitions: [List]
  
- [ ] Use Case Testing
  - Main flow: [Describe]
  - Alternate flows: [Describe]

---

## 5. Test Case Summary

**Positive Test Cases (Happy Path):**
```
TC-00X: [Title]
TC-00X: [Title]
```

**Negative Test Cases (Error Handling):**
```
TC-00X: [Title]
TC-00X: [Title]
```

**Boundary Test Cases:**
```
TC-00X: [Title]
```

---

## 6. Coverage Check

- [ ] Requirement fully covered
- [ ] Requirement partially covered (gaps documented)
- [ ] Requirement not testable (explained in open-questions.md)

**Assumptions Made:**
```
[ASSUMPTION: Description]
```

