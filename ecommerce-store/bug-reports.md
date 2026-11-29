# Bug Reports - E-commerce Store

## BUG-EC-001: Availability badge is static and ignores stock/quantity
- **Module:** Product Details | **Severity:** Medium | **Priority:** P2 | **Status:** New
- **Related test case:** EC_S_13
- **Environment:** Chrome (version: ___), OS: ___
- **Steps to reproduce:**
  1. Open any single product page (any product).
  2. Note the availability badge ("متوفر").
  3. Increase the quantity to an unrealistic number (e.g. 105).
- **Expected:** Badge reflects real stock; if quantity exceeds stock, a validation message appears; at 0 stock the badge changes to "Out of Stock" and Add to Cart is disabled.
- **Actual:** Badge stays "Available" regardless of quantity. In DevTools it is hardcoded in the HTML.
- **Attachment:** screenshot / DevTools capture

## BUG-EC-002: Subtotal does not update with quantity
- **Module:** Product Details | **Severity:** Medium | **Priority:** P2 | **Status:** New
- **Related test case:** EC_S_14
- **Steps to reproduce:**
  1. Open a product page (unit price 1500.00).
  2. Click (+) to set quantity to 2, then 5.
  3. Observe the displayed price.
- **Expected:** Subtotal = unit price x quantity (e.g. 3000.00 for 2).
- **Actual:** Price stays 1500.00; no subtotal is calculated or shown.
- **Attachment:** screen recording

## BUG-EC-003: Currency unit missing on Product Details page
- **Module:** Product Details | **Severity:** Low | **Priority:** P3 | **Status:** New
- **Related test case:** EC_S_11
- **Steps to reproduce:**
  1. Note the price format on the Store page (shows JOD / د.أ).
  2. Open a product and check the price.
- **Expected:** Price includes the currency unit, consistent with the Store page.
- **Actual:** Value shows (1500.00) with no currency.

## Improvement Proposals
- **EC_S_06:** Make product image and title clickable links to the product page.
- **EC_S_15:** Show a "No reviews yet" message and a "Login to review" prompt for guests instead of an empty section.
