# Potential Issues Report Template

**URL:** [URL tested]

**Session Duration:** [X minutes]

**Total Actions:** [X/25]

**Issues Flagged:** [Y]

---

## High Priority (Verify First)

[Critical issues that could block functionality or harm user experience]

### Issue 1: [Title - be specific]

- **Location:** [Exact location on page - section, page URL, component name]
- **What I Did:** [Exact steps taken]
- **What I Observed:** [Specific observation - not "it's broken" but actual result]
- **Why It's Suspicious:** [Why this might be a problem - reference QA concerns]
- **Severity:** Critical / High
- **QA Action Required:**
  - [Step 1 to verify]
  - [Step 2 to verify]
  - [What tools/checks needed]
- **Evidence:** [Any relevant details - error message, screenshot description, timing]

**Example:**

### Issue 1: Search Timeout on Non-Existent Products

- **Location:** Homepage > Search Box (top right corner)
- **What I Did:** 
  1. Entered search term "xyz123notaproduct"
  2. Pressed Enter
  3. Waited for results
- **What I Observed:** 
  - Page displayed loading spinner for 12 seconds
  - Spinner disappeared without loading results
  - No "No results found" message displayed
  - Page remained on products list unchanged
- **Why It's Suspicious:** 
  - Search timeout is unusual (earlier searches returned in <5 seconds)
  - User gets no feedback - doesn't know if search failed or is still loading
  - Accessibility issue: unclear state
- **Severity:** High
- **QA Action Required:**
  - Reproduce this search term on multiple browsers (Chrome, Firefox, Safari, Edge)
  - Check DevTools Network tab: does request complete? What's the response?
  - Check server logs for errors
  - Try other non-existent search terms to confirm pattern
  - Load test: does search fail under heavy traffic?
- **Evidence:** Spinner visible 12+ seconds, then disappeared; no error message

---

### Issue 2: [Title]

- **Location:** [where]
- **What I Did:** [exact steps]
- **What I Observed:** [specific result]
- **Why It's Suspicious:** [reason]
- **Severity:** Critical / High
- **QA Action Required:**
  - [verification steps]
- **Evidence:** [details]

---

## Medium Priority (Verify Next)

[Issues that affect user experience or quality but aren't blocking]

### Issue 3: [Title]

- **Location:** [where]
- **What I Did:** [exact steps]
- **What I Observed:** [specific result]
- **Why It's Suspicious:** [reason]
- **Severity:** Medium
- **QA Action Required:**
  - [verification steps]
- **Evidence:** [details]

### Issue 4: [Title]

[repeat format]

---

## Low Priority (Verify If Time)

[Minor issues - polish, nice-to-have fixes, edge cases]

### Issue 5: [Title]

- **Location:** [where]
- **What I Did:** [exact steps]
- **What I Observed:** [specific result]
- **Why It's Suspicious:** [reason]
- **Severity:** Low
- **QA Action Required:**
  - [verification steps]
- **Evidence:** [details]

---

## Patterns & Trends

[Any patterns noticed across multiple issues?]

- [Pattern 1]: "Forms throughout the site are missing field labels - accessibility issue across app"
- [Pattern 2]: "Search functionality consistently slow on specific product categories"
- [Pattern 3]: [any other systemic issues]

---

## Summary

| Category | Count | Priority |
|----------|-------|----------|
| Broken Features | X | Critical |
| Validation Gaps | X | High |
| Accessibility Issues | X | High |
| Performance Issues | X | Medium |
| Data Inconsistencies | X | Medium |
| UI/UX Problems | X | Low |
| Security Concerns | X | Critical |

**Total Issues to Verify:** [Y]

**Recommended QA Focus:** [What to test first based on severity and impact]

---

## Reproducibility

- **Issues confirmed (reproduced 2x):** [which ones - only report these as "confirmed"]
- **Issues suspicious (observed 1x):** [which ones - flag for verification]
- **Need more testing:** [which ones - insufficient evidence]
