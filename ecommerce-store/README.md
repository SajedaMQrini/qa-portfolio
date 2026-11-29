# E-commerce Store - Manual Testing

**Testing basis:** exploratory testing on the live site, with expected results defined by comparison to a similar reference website and common UX/security practices (no formal requirements document)

**Type:** Manual testing | **Languages:** Arabic / English | **Scope:** Store page, Product Details page

## Summary
| Total | Pass | Fail | Improvement proposals |
|---|---|---|---|
| 15 | 10 | 3 | 2 |

## Coverage
- UI: image consistency, button alignment, hover effects, quantity controls
- Localization: currency format (JOD / د.أ) when switching language
- Functional: product redirection, add to cart (guest), subtotal, availability badge
- Access control: guest view of the Reviews section
- Regression: header/footer consistency

## Key Findings
- Availability badge is hardcoded in HTML and ignores stock/quantity
- Subtotal does not update when quantity changes
- Currency unit missing on the product page (inconsistent with Store page)
- Improvement: product image/title are not clickable; empty Reviews section for guests

## Files
- [Test cases (PDF)](./ecommerce-test-cases.pdf)
- [Test cases (Excel)](./ecommerce-test-cases.xlsx)
- [Bug reports](./bug-reports.md)
