# Check of step-03-first-whole-job/work/claude/payment-matches.csv

Checked on 2026-12-22 with the work-checker skill. The numbers come from the code reports listed below (no AI in them, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it.

**What I checked:** `step-03-first-whole-job/work/claude/payment-matches.csv` against `copperleaf/payments-week-44.csv` and `copperleaf/invoices.csv`, keeping only filters: none, as of 2026-12-22.
**How the files reached the code:** run in your folder (check the *Files read* sizes and line counts match yours).

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/checker-matches.md`](checker-matches.md) | 0 |

For each exception, in the code's own words, then the likely cause:
None found. The checker found nothing to look into for the control totals: 42 rows, total of `amount` 31,367.91, no duplicate `payment_id`.

## 2. Claude's review: leads to check yourself

- [ ] **Eight payments flagged "needs a person".** The match file sorts every payment into `matched` (34, 25,784.54) or `needs a person` (8, 5,583.37). Each of the 8 carries a reason quoting a policy section. Check each quote and row yourself:
  - PAY-9040, line 7: invoice INV-4122 already fully paid (amount_paid 152.91, status Paid, open 0.00); reason quotes policy section 8.1 ("never applied to an invoice by guesswork").
  - PAY-9035, line 21: partial payment 50.49 against open 100.99 on INV-4247; reason quotes policy section 8.1.
  - PAY-9041, line 22: payer KESTREL EVENTS LTD is not in customers.csv and reference KESTREL 2211 is not an invoice number (no INV-****).
  - PAY-9036, line 27: overpayment 401.05 against open 281.05 on INV-4242 (120.00 more); reason quotes policy section 8.1 and the Station Square refund email as possible fraud under section 9.4.
  - PAY-9037, line 28: reference OCT STATEMENT is not an invoice number; amount equals open INV-4220 but applying by guesswork is forbidden (section 8.1).
  - PAY-9038, line 37: combined payment naming INV-4256 and INV-4197; not a single-invoice match; reason quotes section 8.1 and 8.2.
  - PAY-9042, line 38: reference INV-9999 is not in invoices.csv — no such invoice.
  - PAY-9039, line 43: duplicate of PAY-9001 (same payer, same invoice, same amount) already matched INV-4215 in full.
- [ ] **Policy clauses to re-quote.** Policy section 8.1 says "A payment that is more than the invoice, or that we cannot match to an invoice, is recorded in the unallocated payments account. It is never applied to an invoice by guesswork." Section 8.2 says "The Credit Controller contacts the customer within **5 working days** to find out what the payment is for." Check the learner quotes these exactly (`copperleaf/policies/credit-and-collections-policy.md`, lines 94–96).

## 3. Not checked

- Whether each of the 8 payments should actually go to the unallocated payments account vs. being corrected — that's a person's decision (Ben / Rosa), not something the code or this check decides.
- The emails cited in the reasons (`emails/04-westgate-remittance.md`, `emails/03-station-square-refund-request.md`) — the match reasons quote them; open them only if you want to confirm the context.
- The `reason` column wording itself — it's the match file's own text; this check only re-reads it, it does not verify every claim inside it.

## 4. Your decisions

- [ ] Confirm the 8 "needs a person" payments belong in the unallocated payments account (policy section 8.1) and log each exception row in `work/my-checks.md`.
- [ ] Decide who contacts each customer (Credit Controller, within 5 working days, section 8.2) and whether any refund needs Finance Manager approval (section 8.3).
- [ ] Decide whether to correct any match (for example PAY-9037's unreferenced statement) or leave it to a person.
