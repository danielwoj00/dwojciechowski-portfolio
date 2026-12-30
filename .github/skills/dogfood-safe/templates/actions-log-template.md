# Exploratory Testing Actions Log Template

**URL:** [URL tested]

**Mode:** [ ] Read-Only [ ] Practice

**Session Start:** [HH:MM:SS UTC]

**Session End:** [HH:MM:SS UTC]

**Total Duration:** [X minutes Y seconds]

**Total Actions:** [X/25]

---

## Actions Log

[Document each exploratory action - what you did, what you observed, any potential issues]

### Action 1
- **Time Elapsed:** 0:00-0:30
- **Description:** [What did you do? Be specific - don't just say "clicked button", say "clicked 'Add to Cart' button on Samsung Monitor product"]
- **Observation:** [What happened? What did you see, hear, or experience?]
  - [Detail 1]
  - [Detail 2]
- **Potential Issue Found?** No / Yes / Maybe
- **Issue Details (if found):** [What's suspicious?]
- **Notes:** [Any relevant context or follow-up needed?]

**Example:**

### Action 1
- **Time Elapsed:** 0:00-0:45
- **Description:** Loaded homepage, examined main navigation
- **Observation:** 
  - Homepage loaded in ~1.5 seconds
  - Main navigation bar visible with links: Products, Categories, About, Contact
  - Hero banner displays product image and "Shop Now" CTA button
  - Page responsive on desktop view
  - No layout shift or missing elements observed
- **Potential Issue Found?** No
- **Notes:** Navigation clean and professional. CTA button is red and prominent.

---

### Action 2
- **Time Elapsed:** 0:45-1:30
- **Description:** Clicked "Products" link in main navigation
- **Observation:**
  - Products page loaded in ~2 seconds
  - Grid layout with 12 products visible
  - Each product card shows: image, name, price, rating, "Add to Cart" button
  - Pagination controls at bottom: "Page 1 of 5"
  - Filter sidebar on left: Price, Brand, Rating, Availability
- **Potential Issue Found?** No
- **Notes:** Grid layout clean. All product images loaded correctly. No broken images.

---

### Action 3
- **Time Elapsed:** 1:30-2:15
- **Description:** Applied price filter: set minimum $50, maximum $200
- **Observation:**
  - Clicked price slider on left sidebar
  - Dragged min to $50, max to $200
  - Products list updated instantly
  - Now showing 7 products matching filter
  - Filter state persisted when scrolling down
  - "Clear Filters" button appeared next to filter title
- **Potential Issue Found?** No
- **Notes:** Filter working smoothly. No lag or reload needed.

---

### Action 4
- **Time Elapsed:** 2:15-3:00
- **Description:** Searched for product: entered "keyboard" in search box and pressed Enter
- **Observation:**
  - Typed "keyboard" in search box (top of page)
  - Pressed Enter
  - Page showed loading spinner for 3 seconds
  - Results page displayed 8 products matching "keyboard"
  - Page title changed to "Search Results: keyboard"
  - Products displayed in grid format same as category view
- **Potential Issue Found?** No
- **Notes:** Search responsive and fast. Results are relevant.

---

### Action 5
- **Time Elapsed:** 3:00-3:45
- **Description:** Searched for non-existent product: "xyz123notreal"
- **Observation:**
  - Typed "xyz123notreal" in search box
  - Pressed Enter
  - Loading spinner appeared for 8 seconds (longer than Action 4)
  - Page displayed: "No products found matching 'xyz123notreal'"
  - Message was clear and helpful
  - Suggested: "Try a different search" with link to browse categories
- **Potential Issue Found?** Maybe
- **Issue Details:** Search response time inconsistent (3 sec for valid search, 8 sec for invalid search)
- **Notes:** Need to verify: is this normal? Database performance issue? Network latency?

---

### Action 6
- **Time Elapsed:** 3:45-4:30
- **Description:** Clicked on first product: "Wireless Mouse - Pro Model"
- **Observation:**
  - Clicked product image
  - Product detail page loaded in ~1.5 seconds
  - Page shows: large product image (zoomable), product name, price, rating, description, specifications table
  - "Add to Cart" button available in multiple places (top and bottom of page)
  - Customer reviews section visible
  - Related products section shows 4 similar items
- **Potential Issue Found?** No
- **Notes:** Product page complete and well-organized.

---

### Action 7
- **Time Elapsed:** 4:30-5:15
- **Description:** Examined product specifications table
- **Observation:**
  - Specifications table displays: 10 rows × 2 columns (Property | Value)
  - Properties include: Brand, Model, Color, Connectivity, DPI, Buttons, Battery Life, Warranty
  - All values populated and readable
  - Text color has good contrast with white background
  - Table responsive on desktop
- **Potential Issue Found?** No
- **Notes:** Specification data complete and accessible.

---

### Action 8
- **Time Elapsed:** 5:15-6:00
- **Description:** Clicked "Add to Cart" button for wireless mouse
- **Observation:**
  - Clicked "Add to Cart" button (green button, top right of product details)
  - Page displayed success message: "Item added to cart" (green banner, top of page)
  - Message disappeared after 3 seconds
  - Cart icon in top navigation showed "1" badge (item count)
  - Product page content unchanged - user can continue shopping
- **Potential Issue Found?** No
- **Notes:** Add to cart works smoothly with clear feedback.

---

### Action 9
- **Time Elapsed:** 6:00-6:45
- **Description:** Clicked cart icon to view shopping cart
- **Observation:**
  - Clicked cart icon (top right navigation)
  - Navigated to cart page
  - Page shows: 1 item in cart (Wireless Mouse - Pro Model)
  - Cart item displays: product image, name, price ($29.99), quantity (1), subtotal ($29.99)
  - Cart totals: Subtotal $29.99, Shipping (free), Tax $2.40, Total $32.39
  - "Continue Shopping" and "Checkout" buttons available
- **Potential Issue Found?** No
- **Notes:** Cart functional and calculations correct.

---

### Action 10
- **Time Elapsed:** 6:45-7:30
- **Description:** Edited cart quantity - changed from 1 to 2
- **Observation:**
  - Located quantity field in cart (shows "1")
  - Clicked quantity field and changed to "2"
  - Page updated: Subtotal now $59.98 (2 × $29.99)
  - Tax recalculated: $4.80
  - Total updated: $64.78
  - Update was instant (no page reload)
- **Potential Issue Found?** No
- **Notes:** Cart quantity update works correctly and recalculates totals.

---

### Action 11
- **Time Elapsed:** 7:30-8:15
- **Description:** Filled search box with special characters: "@#$%&*()"
- **Observation:**
  - Typed special characters in search box
  - Pressed Enter
  - Page displayed: "No results found"
  - No error message or page crash
  - Page remained functional, search box ready for new input
- **Potential Issue Found?** No
- **Notes:** Special character handling works correctly - no security issues detected.

---

### Action 12
- **Time Elapsed:** 8:15-9:00
- **Description:** Searched for very long string: 100+ character input
- **Observation:**
  - Typed 100+ character string in search box: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  - Pressed Enter
  - Search processed without crashing
  - Results page: "No products found"
  - Page remained functional, layout intact
- **Potential Issue Found?** No
- **Notes:** Long input handling works - no buffer overflow or layout issues.

---

### Action 13
- **Time Elapsed:** 9:00-9:30
- **Description:** Navigated back to homepage and scrolled to footer
- **Observation:**
  - Clicked "Home" link in navigation
  - Homepage loaded
  - Scrolled to footer
  - Footer displays: copyright, company info, links (About, Contact, Privacy, Terms)
  - Social media icons visible (Facebook, Twitter, Instagram)
  - Email subscription form with input field and "Subscribe" button
- **Potential Issue Found?** Maybe
- **Issue Details:** Email field has no label or validation visible - accessibility concern
- **Notes:** Need to verify: is email validation present? Is field accessible to screen readers?

---

### Action 14
- **Time Elapsed:** 9:30-10:00
- **Description:** Examined footer email subscription form
- **Observation:**
  - Located email input field in footer
  - Field has placeholder text: "Enter your email"
  - No visible form label
  - "Subscribe" button next to field (orange button)
  - No validation error messages visible (field is empty)
- **Potential Issue Found?** Yes
- **Issue Details:** 
  - No form field label (accessibility violation)
  - Unclear if field is required
  - No indication of what happens after subscribe
- **Notes:** Potential accessibility issue. Screen reader users won't know what this field is for.

---

## Summary

- **Total actions completed:** 14/25 (time limit reached at 10 minutes)
- **High-priority observations:** 1 (search response time inconsistency)
- **Medium-priority observations:** 1 (email subscription form accessibility)
- **Low-priority observations:** 0
- **Areas fully explored:** 
  - Homepage navigation
  - Product browsing and filtering
  - Search functionality
  - Product details page
  - Shopping cart
  - Input validation (special characters, long strings)
  - Footer
- **Areas not explored (time limit):**
  - Checkout flow
  - User account/login
  - Wishlist
  - Product reviews submission
  - Responsive design on mobile devices

---

## Issues Requiring Verification

1. **Search Response Time:** Inconsistent response times (3 sec vs 8 sec) - needs investigation
2. **Email Subscription Form:** Missing form label - accessibility violation
