# Discount Codes System Requirements

## Purpose and Scope

This document defines business and functional requirements for applying promotional discount codes to customer orders in the online store.

## Requirements

### REQ-001: Applying a Discount Code

The checkout process shall provide a field where a customer, including a guest customer, can enter a discount code before placing an order. After submission, the system shall show the resulting discount in the order summary.

### REQ-002: Percentage Discounts

Percentage-based codes shall reduce the eligible merchandise subtotal by the percentage configured for the campaign. The maximum discount should be appropriate for the campaign.

### REQ-003: Fixed-Amount Discounts

A fixed-amount code shall reduce the eligible merchandise subtotal by its configured amount. The discount shall not reduce the merchandise subtotal below zero.

### REQ-004: Number of Codes per Order

Customers may apply only one discount code to an order. The checkout shall reject any attempt to enter a second code.

### REQ-005: Minimum Purchase

When a campaign specifies a minimum purchase amount, the eligible merchandise subtotal before discounts and excluding shipping and tax shall meet or exceed that amount for the code to be applied.

### REQ-006: Code Validity Period

A code shall be redeemable from its configured start timestamp, inclusive, until its configured expiration timestamp, exclusive. The system shall evaluate both timestamps using UTC server time.

### REQ-007: Code Validation Feedback

When a code cannot be applied, the checkout shall display a clear and helpful message explaining why the code was rejected.

### REQ-008: Customer Redemption Limit

A campaign configured for one redemption per customer shall permit no more than one completed order per customer account to use that code. An order that is not placed shall not count as a redemption.

### REQ-009: Campaign Redemption Limit

For campaigns with a global redemption limit, the system shall stop accepting the code after the configured number of completed orders have redeemed it.

### REQ-010: New-Customer Eligibility

Codes designated for new customers shall be available to customers whose accounts were created recently.

### REQ-011: Combining Campaign Offers

A campaign marked as combinable may be used with one other discount code on the same order, provided both codes are otherwise eligible.

### REQ-012: Checkout Validation Response

The system shall validate a submitted code quickly enough that customers can continue checkout without a noticeable wait.

### REQ-013: Excluded Products

Campaigns may specify products or categories that are excluded from a discount. Items on sale shall not be eligible for a discount code.

### REQ-014: Refund Calculation

If an order containing a discount code is refunded, the amount refunded for each returned item shall be based on the amount the customer paid for that item after the discount was allocated.

### REQ-015: Sale-Item Eligibility

Unless a campaign explicitly excludes a product or category, items already marked as on sale shall remain eligible for the campaign discount.

### REQ-016: Code Entry Format

Discount codes shall be matched without regard to letter case. The system shall remove leading and trailing spaces from a submitted code before validation.
