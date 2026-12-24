# Checker report: allocations in step-03-first-whole-job/work/claude/payment-matches.csv

Made by `the work-checker skill (scripts/check.py)` on 2026-12-22 16:19. It is a fixed set of rules, with no AI in it: the same files always give the same report. Don't edit this file; run the checker again instead.

**Inputs:** matches: `step-03-first-whole-job/work/claude/payment-matches.csv`; payments: `copperleaf/payments-week-44.csv`; invoices: `copperleaf/invoices.csv` (open = amount minus amount_paid)

## Exceptions to look into (2)

- [ ] INV-4256 INV-4197 isn't in the invoices file
- [ ] INV-9999 isn't in the invoices file

## Results

| Measure | Result |
| --- | --- |
| Payments in the payments file | 42, totalling 31,367.91 |
| Payments with something applied | 42, applying 25,784.54 |
| Payments with nothing applied | 0: none |

## Files read

Each file's size, line count and fingerprint, so you can confirm the checker read your copy:

- `step-03-first-whole-job/work/claude/payment-matches.csv`: 11,741 bytes, 43 lines, sha256 a8092223df43
- `copperleaf/payments-week-44.csv`: 3,061 bytes, 43 lines, sha256 425fee875830
- `copperleaf/invoices.csv`: 10,480 bytes, 188 lines, sha256 48397c694685

Seal (lets `stepcheck` confirm this report is unedited): cc00f67fb9f031e2
