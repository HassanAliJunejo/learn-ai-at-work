# Check of step-03-first-whole-job/work/claude/payment-matches.csv (allocations)

Checked on 2026-12-22 with the work-checker skill. The numbers come from the code reports listed below (no AI in them, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it.

**What I checked:** `step-03-first-whole-job/work/claude/payment-matches.csv` against `copperleaf/payments-week-44.csv` and `copperleaf/invoices.csv` (open = amount minus amount_paid), as of 2026-12-22.
**How the files reached the code:** run in your folder (check the *Files read* sizes and line counts match yours).

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/checker-allocations.md`](checker-allocations.md) | 2 |

For each exception, in the code's own words, then the likely cause:
- [ ] **"INV-4256 INV-4197 isn't in the invoices file".** Likely because the reference names two invoices combined ("INV-4256 INV-4197"), which the code reads as one invoice number; check line 37 of `work/claude/payment-matches.csv` (PAY-9038).
- [ ] **"INV-9999 isn't in the invoices file".** Likely because there is no invoice INV-9999; check line 38 of `work/claude/payment-matches.csv` (PAY-9042).

## 2. Claude's review: leads to check yourself

- [ ] **Scope of the allocations check.** The code checks: no payment used twice, no payment applied for more than its amount, no invoice overpaid, no unknown invoice or payment. It found no doubles, no overspend, no overpayments — but that's because all 8 "needs a person" rows have `amount_applied` of 0.00, so nothing was actually applied. The code cannot see partial, overpaid, already-paid, duplicate or unreferenced situations; those live in the match file's `result`/`reason` columns, which `total` already sorted (34 matched, 8 needs a person).
- [ ] **The two unknown-invoice exceptions are real.** INV-4256 INV-4197 is a combined reference, not a single invoice; INV-9999 does not exist. Both rows are already flagged "needs a person" in the match file with policy reasons (sections 8.1 and 8.2).
- [ ] **Control totals agree.** Payments file: 42 payments totalling 31,367.91. Match file: 42 payments, amount total 31,367.91, amount_applied total 25,784.54. All 42 payments have something applied (all 8 needs-a-person rows applied 0.00), none unapplied.

## 3. Not checked

- Whether each needs-a-person payment should be re-matched, held, or queried with the customer — that's Ben's/Rosa's decision under the policy.
- The customers.csv file (the allocations check doesn't read customers; PAY-9041's payer-not-a-customer issue comes from the match file's reason, not from this check).

## 4. Your decisions

- [ ] Leave the 8 needs-a-person payments unapplied (amount_applied 0.00) — do not apply any by guesswork (policy section 8.1).
- [ ] For PAY-9038 and PAY-9042, follow section 8.1 (record in unallocated payments) and section 8.2 (Credit Controller contacts the customer within 5 working days).
- [ ] Log each exception and its handling in `work/my-checks.md`.
