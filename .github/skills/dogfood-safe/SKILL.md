# dogfood-safe

## Name
dogfood-safe

## Description
Exploratory testing skill for AI-driven vulnerability scanning. Navigate a webpage or application, identify potential issues (broken features, validation gaps, accessibility problems, performance issues) and report findings for manual QA verification.

## Argument hint
URL to explore

## disable-model-invocation
true

---

## Purpose

This skill performs exploratory testing from a QA engineer perspective. It:
- Navigates a given URL/application
- Looks for typical QA concerns (bugs, vulnerabilities, design flaws, edge cases)
- Reports findings as "potential issues for manual verification"
- Provides a starting point for deeper manual testing

**Key principle:** This is AI-assisted exploration, not automated testing. AI flags suspicious areas; QA engineer verifies them manually.

---

## Methodology

### Phase 1: Create Exploration Charter

Before navigating, define:
- **URL to test**
- **Main areas to explore** (homepage, search, forms, filters, checkout, settings, etc.)
- **QA focus areas** (functionality, validation, accessibility, performance, edge cases, security)
- **Constraints** (time limit: 10 min, action limit: 25, read-only mode by default, except practice mode)

**Output:** charter.md

### Phase 2: Navigate and Observe

**Mode 1: Read-Only (default)**
- Allowed: clicking, scrolling, reading, observing page structure
- NOT allowed: creating accounts, making purchases, deleting data, submitting forms with real data
- Goal: observe how page behaves, what might break

**Mode 2: Practice (optional, demo site only)**
- Site: https://practicesoftwaretesting.com (or equivalent sandbox)
- Allowed: add to cart, search, filter, fill forms with test data
- NOT allowed: checkout, payment, account creation
- Goal: test interactions more deeply in a safe environment

### Phase 3: Look for Potential Issues

As you navigate, **actively search for:**

**1. Broken Features**
- Button doesn't work / link returns 404
- Page doesn't load completely
- Timeout or error message appears
- Feature described in UI but doesn't exist

**2. Validation Gaps**
- Empty field accepted when it shouldn't be
- Negative numbers accepted for quantity
- Special characters break input
- Format validation missing (email, phone, date)
- Maximum input length not enforced
- SQL injection risk (obvious weakness)

**3. Accessibility Issues**
- Missing alt text on images
- No form field labels
- Keyboard navigation doesn't work
- Color contrast too low for readability
- No focus indicators on interactive elements

**4. UI/UX Problems**
- Unclear or missing instructions
- Ambiguous button labels
- Status messages missing (loading, success, error)
- Navigation confusing or broken
- Poor error messages (not helpful)

**5. Performance Issues**
- Page loads slowly (>3 seconds)
- Interactions lag or freeze
- Unnecessary API calls
- Large images not optimized

**6. Data Inconsistencies**
- Cart count doesn't match items shown
- Product price changes unexpectedly
- Filters not working (selected filter ignored)
- Stale data displayed

**7. Security/Privacy Concerns**
- Sensitive data visible in URL or console
- Authentication bypass possible (logout ineffective)
- CORS misconfiguration
- Password field not masked

**8. Edge Cases Not Handled**
- Searching for non-existent item
- Filtering with conflicting criteria
- Rapid clicking causes race condition
- Very long input breaks layout

### Phase 4: Document Findings

For each potential issue found:
- **Location:** where on the page / which feature
- **What you did:** exact steps
- **What you observed:** what happened
- **Why it's suspicious:** why this might be a problem
- **Severity:** Critical / High / Medium / Low (based on impact)
- **Action required:** what QA should verify manually

**Key rule:** Be specific. Not "search doesn't work" but "searched for 'xyz123', got timeout error after 10 seconds, then no results displayed."

### Phase 5: Track and Summarize

As you go:
- Count actions (aim for 15-25 exploratory steps)
- Track time (aim for 5-10 minutes of focused exploration)
- Note any patterns (e.g., "forms consistently missing validation")
- Prioritize findings (critical issues first)

**Output:** potential-issues.md, actions-log.md

---

## Output Files and Formats

**Output directory:** `qa-output/dogfood-safe/[TIMESTAMP]/`
- Timestamp format: `YYYY-MM-DD_HH-MM-SS`

### File 1: `charter.md`

**Purpose:** Exploration plan and high-level observations.

**Format:**
```markdown
# Exploratory Testing Charter

**URL:** [URL to test]
**Mode:** Read-Only / Practice
**Session Date:** [YYYY-MM-DD HH:MM:SS UTC]
**Session Duration:** [X minutes]
**Total Actions:** [X/25]

## Mission
[What are we testing? Which features/areas?]

## Approach
[Strategy for exploration]
- Area 1: [homepage, navigation]
- Area 2: [search and filters]
- Area 3: [product details and add-to-cart]
- Area 4: [checkout/forms]

## QA Focus
- Functionality: do features work as expected?
- Validation: are inputs validated?
- Accessibility: is site navigable for all users?
- Performance: is site responsive?
- Edge cases: what breaks?

## Constraints
- Mode: Read-Only (no data creation/modification)
- Time: 10 minutes max
- Actions: 25 max
- Errors: must be reproduced 2x to report

## Key Observations
[As exploration proceeds]
- Navigation works, all main links functional
- Search feature exists but seems slow (needs verification)
- Form labels missing on checkout page (potential accessibility issue)
```

### File 2: `potential-issues.md`

**Purpose:** List of potential issues flagged during exploration for QA verification.

**Format:**
```markdown
# Potential Issues Report

**URL:** [URL]
**Session Duration:** [X min]
**Total Actions:** [X]
**Issues Flagged:** [Y]

## High Priority (Verify First)

### Issue 1: Search Field Timeout
- **Location:** Homepage, search box (top right)
- **What I Did:** Entered search term "keyboard", pressed Enter
- **Observation:** Spinning loader appeared for 10+ seconds, then disappeared; no results shown
- **Why Suspicious:** Search should return results quickly or show "no results" message
- **Severity:** High (core feature broken)
- **QA Action Required:** 
  - Reproduce on multiple browsers
  - Check server logs for errors
  - Verify network requests in DevTools
  - Try different search terms

### Issue 2: Missing Form Labels
- **Location:** Contact form (Footer)
- **What I Did:** Scrolled to footer, found form with 3 input fields
- **Observation:** Fields have no labels, only placeholder text
- **Why Suspicious:** Accessibility issue; form inaccessible to screen readers; confusing for users
- **Severity:** Medium (accessibility barrier)
- **QA Action Required:**
  - Run accessibility scanner (WAVE, Axe)
  - Test with screen reader (NVDA, JAWS)
  - Verify field purposes are clear to assistive tech

## Medium Priority (Verify Next)

### Issue 3: [repeat format]

## Low Priority (Verify If Time)

### Issue 4: [repeat format]

## Summary
- Total issues flagged: [Y]
- Reproduced twice: [which ones]
- Require immediate attention: [count]
```

### File 3: `actions-log.md`

**Purpose:** Detailed log of all exploratory actions and observations.

**Format:**
```markdown
# Exploratory Testing Actions Log

**URL:** [URL]
**Session Start:** [HH:MM:SS UTC]
**Session End:** [HH:MM:SS UTC]
**Total Duration:** [X min Y sec]
**Total Actions:** [X/25]

## Actions

### Action 1
- **Time:** 0:00-0:30
- **Description:** Loaded homepage, observed page structure
- **Observation:** 
  - Homepage loaded in ~2 seconds
  - Main navigation: Home, Products, Search, Cart, Account
  - Hero image displays correctly
  - No obvious layout issues
- **Potential Issue Found?** No
- **Notes:** Navigation clear and accessible

### Action 2
- **Time:** 0:30-1:15
- **Description:** Clicked "Products" link in navigation
- **Observation:**
  - Products page loaded with 20 items displayed
  - Each product shows: image, name, price, "Add to Cart" button
  - Pagination controls visible at bottom (Page 1 of 5)
- **Potential Issue Found?** No
- **Notes:** Grid layout clean, images load quickly

### Action 3
- **Time:** 1:15-2:00
- **Description:** Searched for "monitor" in search box
- **Observation:**
  - Entered "monitor", pressed Enter
  - Loading spinner appeared for 8 seconds
  - Results page showed 7 items matching "monitor"
  - Filters available on left (price, brand, rating)
- **Potential Issue Found?** Maybe
- **Notes:** Search slow but functional; needs verification - is 8 sec normal?

### Action 4
- **Time:** 2:00-2:45
- **Description:** Applied price filter: $100-$500
- **Observation:**
  - Clicked price range slider
  - Selected $100 min, $500 max
  - Results updated: now showing 3 items
  - Filtered state persisted when scrolling
- **Potential Issue Found?** No
- **Notes:** Filter works, results update correctly

### Action 5
- **Time:** 2:45-3:30
- **Description:** Searched for non-existent product: "xyz123abc"
- **Observation:**
  - Entered search term, pressed Enter
  - Spinner appeared for 10 seconds
  - After spinner: page shows "No results found"
  - Message is clear and helpful
- **Potential Issue Found?** Yes - slow response time
- **Notes:** Empty result handled well, but response time inconsistent (8 sec vs 10 sec)

### Action 6
[continue for all 25 actions or until 10 minutes elapsed]

...

### Action 25

---

## Summary

- **Total actions completed:** 25/25
- **Time spent:** 10 min 0 sec (hit time limit)
- **High-priority issues found:** 2
- **Medium-priority issues found:** 3
- **Low-priority issues found:** 1
- **Issues requiring immediate verification:** 2

## Next Steps for QA

1. Reproduce high-priority issues in controlled environment
2. Run automated accessibility scan
3. Check performance with different network conditions
4. Verify on multiple browsers and devices
5. Load test: does search timeout under heavy load?
```

---

## Quality Checklist

Before finalizing output:

- [ ] Charter clearly states mission, areas explored, focus areas
- [ ] All potential issues are specific (location, steps, observation, reason)
- [ ] No invented issues (only report what you observed)
- [ ] Severity assigned based on impact, not random
- [ ] Actions log tracks all 25 steps (or time limit reached)
- [ ] Time and action count accurate
- [ ] QA action items are clear (what to verify, how)
- [ ] Issues are reproducible (attempted 2x if critical)
- [ ] No sensitive data in output (no credentials, PII)

---

## Important Rules

1. **Read-Only by default:** No creating accounts, making purchases, or submitting real data
2. **Practice mode only on demo site:** https://practicesoftwaretesting.com
3. **Errors must be reproduced 2x** before flagging as "confirmed"
4. **Be specific:** Not "site is slow" but "search took 10 seconds to return results"
5. **No invented issues:** Report only what you observed
6. **Prioritize:** Critical issues first, then high, medium, low
7. **Time and action limits:** 10 min max, 25 actions max (or stop when limit hit)

---

## Notes

- **This is exploratory testing**, not automated regression testing
- **Output is for human QA review** - AI flags, QA verifies
- **Goal:** Give QA engineer a head start - "here's where problems might be"
- **Not a replacement for manual testing** - use as a starting point
- **Results are observations only** - confirmation via manual verification required
