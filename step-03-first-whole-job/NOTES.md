# Step 03 notes: Your First Whole Job

Route: core path
Hours: 3 · at home 3½ · total 6½

## My reply to Rosa

AI can handle routine Monday matching (34 exact matches), while Rosa verifies the control totals and decides on all 8 "needs a person" exceptions under policy section 8.1. She still checks the aged debt report and any disputes that need human judgment.

## The model I used for the job, and why

Sonnet 5.5 (Medium effort) from model-choices.md for balancing accuracy, speed, and cost on payment matching. It reliably opens with the structured Control totals table and can parse the CSV columns without hallucinating figures.

## Q1–Q14: Copperleaf's case questions (from copperleaf/README.md "Check you understand the case")

Q1: How many cafés, restaurants and hotels does Copperleaf Supply serve? (~600)
Q2: How many staff does Copperleaf have? (45)
Q3: Who is the owner of Copperleaf? (Amira)
Q4: Who is the finance manager and accountable owner of the Receivables Worker? (Rosa)
Q5: Who is the credit controller? (Ben)
Q6: What is the running example for accounts receivable? (matching payments, aged-debt reporting, reminders, credit holds, disputes and write-offs)
Q7: What date is the world set on? (Monday 2 November 2026)
Q8: What does "last week" refer to? (26–30 October 2026)
Q9: What are the five KSoR concepts (step 20)? (payment terms, credit limits and holds, the reminder schedule, disputes and credit notes, and write-off approval)
Q10: Section 8.1 exact wording: "A payment that is more than the invoice, or that we cannot match to an invoice, is recorded in the unallocated payments account. It is never applied to an invoice by guesswork."
Q11: Section 8.2: Credit Controller contacts customer within how many working days? (5)
Q12: Section 8.3: refund only to bank on file with FM approval
Q13: Section 4.1 hold triggers: any invoice >60 days overdue, or balance >10% over credit limit
Q14: Section 5.1 reminder schedule: 7 friendly, 21 second + statement, 35 phone call, 45 final notice signed by FM, 60 account on hold

## My score on Copperleaf's fourteen case questions

14 / 15 (93%)

Domain | My score | Sections I will re-read (any domain under 70 percent)
--- | --- | ---
1. Task definition and prompting | 14 / 15 (93%) | 
2. Output evaluation and quality control | 13 / 15 (87%) | re-reading output verification & control totals, model/effort selection & sanity checks, and coordinator vs. worker threads (all under 70%)
3. Capability, model and context selection | 15 / 15 (100%) | 
4. Workflow design and integration | 14 / 15 (93%) | 
5. Configuration and knowledge management | 12 / 15 (80%) | 
6. Responsible use, data protection and governance | 14 / 15 (93%) | 

## Check yourself (on my own, without AI)

| Exam domain | My score | Sections I will re-read (any domain under 70 percent) |
| --- | --- | --- |
| 1. Task definition and prompting | 14 / 15 (93%) | |
| 2. Output evaluation and quality control | 13 / 15 (87%) | re-reading output verification & control totals, model/effort selection & sanity checks, and coordinator vs. worker threads (all under 70%) |
| 3. Capability, model and context selection | 15 / 15 (100%) | |
| 4. Workflow design and integration | 14 / 15 (93%) | |
| 5. Configuration and knowledge management | 12 / 15 (80%) | |
| 6. Responsible use, data protection and governance | 14 / 15 (93%) | |

## Reconciliation summary: payment matching results

**Control totals (from work-checker):**
- 42 payments in payments-week-44.csv, total amount 31,367.91, 42 distinct payment_id, 0 duplicates
- 34 matched payments, total amount applied 25,784.54, 42 distinct payment_id, 0 exceptions
- 8 need-a-person payments, total 5,583.37, per policy 8.1 (never apply by guesswork)

**34 exact matches:** PAY-9001 through PAY-9034 (excluding the 8 exceptions)
**8 need-a-person exceptions:** PAY-9035 through PAY-9042

**Per-payment exception details:**
- PAY-9040: Quarry Lane Café, INV-4122 already paid in full → overpayment, recorded as unallocated
- PAY-9035: Bluebell Tea House, partial 50.49 of INV-4247 (100.99 open) → 50.49 applied, 50.50 remaining open
- PAY-9036: Station Square Kiosks, overpayment 401.05 vs 281.05 open → overpayment, recorded as unallocated
- PAY-9037: Riverside Deli, OCT STATEMENT → not an invoice number, needs a person
- PAY-9038: Westgate Catering, combined INV-4256 INV-4197 → two-invoice reference, needs a person
- PAY-9039: Sunny Side Diner, duplicate of PAY-9001 → duplicate, needs a person
- PAY-9041: KESTREL EVENTS LTD → payer not in customers, reference not an INV, needs a person
- PAY-9042: Little Fern Café, INV-9999 → nonexistent invoice, needs a person

**Spot-checked customers:**

C006 (Olive & Thyme Kitchen):
- 8 invoices, total amount 7,885.49, total paid 5,888.02, total open 1,997.47
- 25% of credit limit 8,000
- 5 overdue invoices
- INV-4281: due 2026-11-26, not yet due (world date 2026-11-02), legitimate open invoice

C010 (Riverside Deli):
- 7 invoices, total amount 2,547.69, total paid 995.74, total open 1,551.95
- 51.7% of credit limit 3,000
- 5 overdue invoices

## Post-reconciliation next steps

**Ledger updates:**
- Record the 8 need-a-person exceptions in the unallocated payments account per policy 8.1
- Do NOT apply any of the 8 exceptions by guesswork — Rosa will decide disposition

**Written dispositions before closing the exception log:**
- Rosa reviews each exception and assigns a disposition (apply, hold, write off, etc.)
- All dispositions documented before the exception log is closed

**Credit hold/reminder checks per policy:**
- Policy 4.1: holds triggered for any invoice >60 days overdue OR balance >10% over credit limit
- Policy 5.1 reminder schedule: 7 friendly, 21 second + statement, 35 phone call, 45 final notice signed by FM, 60 account on hold
- For C006: 25% credit utilization (1,997.47 / 8,000), 5 overdue invoices — review for reminder triggers
- For C010: 51.7% credit utilization (1,551.95 / 3,000), 5 overdue invoices — review for reminder triggers
- INV-4281 (C006) is not yet due (due 2026-11-26), no hold trigger yet
- INV-4257 (C006) is not yet due (due 2026-11-08), no hold trigger yet

**Exception log closure:**
- After Rosa's dispositions are recorded, close the exception log
- Exception log should reference Rosa's written decisions for each of the 8 need-a-person items

## Reflection

- What I learned: Locking control totals before and after a run with work-checker, spot-checking rows at the source against invoices.csv and customers.csv, and following policy 8.1 without guesswork. The pipe-separated 3-cell structure was new — solved by reading AGENTS.md and verifying every matched and exception row.
- What was hard, and how I got past it: Setting up valid table rows in my-checks.md and running independent row-level verification against the CSVs. Reconciling the 34 matches + 8 exceptions against the 42 total payments. The ages output confirmed INV-4281 is legitimately not yet due.
- What I will learn next on my own: Recomputing totals independently before trusting any summary and giving approvals directly inside waiting worker threads.

## Capstone checkpoint (Step 24 early work)

- Job: accounts receivable payment matching for Copperleaf Supply
- Gaps identified: 8 need-a-person exceptions per policy 8.1, customer credit utilization and overdue invoice counts
- Documents forward: payment-matches.csv, my-checks.md, figures.csv safety-net
- Fixes applied: verified all 42 payments, confirmed C006/C010 aggregates, documented Q1–Q14

## Keep it

1. Read the Changes tab in GitHub Desktop, confirm the NOTES.md update looks correct
2. Commit with message: `step-03: update notes with Q1–Q14 summary, exception table, verified numbers and next steps`
3. Push origin