# Exploratory Testing Charter Template

**URL:** [URL to explore]

**Mode:** [ ] Read-Only (default) [ ] Practice (demo site only)

**Session Date/Time:** [YYYY-MM-DD HH:MM:SS UTC]

**Session Duration:** [X minutes]

**Total Actions Completed:** [X/25]

---

## Mission

[What are we testing? Which features or areas? What's the goal?]

Example:
```
Test the e-commerce product browsing experience: 
- Can users find products via navigation and search?
- Do filters work correctly?
- Is product information complete and accurate?
- Are there accessibility issues?
```

---

## Approach

[How will we explore? In what order? Which areas first?]

### Primary Areas
- **Area 1:** [name and description]
  - [sub-area or specific features]
- **Area 2:** [name and description]
  - [sub-area or specific features]
- **Area 3:** [name and description]

Example:
```
### Primary Areas
- **Homepage:** Navigation, layout, main CTA buttons
  - Check all header links work
  - Verify hero section loads
- **Search & Discovery:** Search box, filters, sorting
  - Test search functionality
  - Apply various filters
  - Check result accuracy
- **Product Details:** Product page content, add-to-cart
  - Verify product information complete
  - Check images load
  - Test add-to-cart button
```

---

## QA Focus Areas

[What QA concerns are we looking for?]

- [ ] **Functionality:** Do features work as intended?
- [ ] **Validation:** Are inputs validated? Do forms reject invalid data?
- [ ] **Accessibility:** Is the site navigable for all users? Screen reader compatible?
- [ ] **Performance:** Is the site responsive? Do pages load quickly?
- [ ] **Edge Cases:** What happens with unusual inputs? Empty results? Large numbers?
- [ ] **Security:** Are there obvious vulnerabilities? Sensitive data exposed?
- [ ] **Data Consistency:** Does displayed data match expected values?

---

## Constraints & Limits

- **Mode:** Read-Only (no data creation/modification) OR Practice (demo site only)
- **Time Limit:** 10 minutes maximum
- **Action Limit:** 25 exploratory actions maximum
- **Error Verification:** Any error/suspicious behavior must be reproduced 2x before reporting

---

## Session Progress

[Fill in as you explore - capture observations in real-time]

### Observation 1
- **Time:** [00:00-00:30]
- **Area:** [which area of site]
- **Action:** [what I did]
- **Result:** [what I observed]
- **Potential Issue?** [Yes/No/Maybe]
- **Notes:** [any relevant details]

### Observation 2
- **Time:** [00:30-01:00]
- **Area:** [which area of site]
- **Action:** [what I did]
- **Result:** [what I observed]
- **Potential Issue?** [Yes/No/Maybe]
- **Notes:** [any relevant details]

### Observation 3
[continue as you progress...]

---

## Key Findings Summary

[High-level summary before diving into detailed report]

- **Total observations:** [X]
- **Potential issues spotted:** [X]
- **Areas fully explored:** [list]
- **Areas not fully explored:** [list] (why?)
- **Overall impression:** [working well / has issues / mixed]

---

## Next Steps

[Recommendations for QA team to verify findings]

- Verify Issue 1: [description of manual verification needed]
- Verify Issue 2: [description of manual verification needed]
- Run automated checks: [which tools/tests to run]
- Test on additional platforms: [browsers, devices, OS]
