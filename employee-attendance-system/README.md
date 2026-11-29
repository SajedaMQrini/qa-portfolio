[README.md](https://github.com/user-attachments/files/35567162/README.md)
# Employee Attendance System - Manual Testing

**Testing basis:** exploratory testing on the live site, with expected results defined by comparison to a similar reference website and common UX/security practices (no formal requirements document)

**Type:** Manual testing | **Scope:** UI/UX + Functional + Validation | **Browser:** Chrome (desktop + mobile view)

## Summary
| Total | Pass | Fail | Improvement proposals |
|---|---|---|---|
| 45 | 33 | 10 | 2 |

## Modules covered
| Module | Test cases | Focus |
|---|---|---|
| Login | 19 | UI/UX (11) and functional (8): masking, hover/focus, responsive, input limits, trim, Enter key, session |
| Staff Attendance | 8 | GPS check-in (remote/on-site), double-click prevention, check-out logic, session after exit |
| Employee Profile | 9 | Field validation: mandatory fields, min length, duplicates, negative values, schedule rules |
| Contracts | 4 | Date logic, duplicate contract handling, file upload restriction, UI consistency |
| Tasks | 5 | Empty/long input, double submission, concurrent submissions |

## Bugs found (Login module)
| ID | Summary | Severity | Priority |
|---|---|---|---|
| BUG-001 | Generic "System Error" on very long ID input (500+ chars) | High | P2 |
| BUG-002 | Password placeholder shown as dots | Low | P3 |
| BUG-003 | Missing "Show Password" toggle | Low | P3 |

Other failed cases (see the test-cases file): missing server-side validation for negative values and invalid map links, reversed contract dates accepted, a profile with zero workdays accepted, silent failure on long task titles.

## Files
- [Test cases (PDF)](./attendance-test-cases.pdf)
- [Test cases (Excel)](./attendance-test-cases.xlsx)
- [Bug reports](./bug-reports.md)

> Company names, URLs, credentials, and sensitive findings have been removed from this public version.
