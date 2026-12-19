# Model Choices — Step 01

**Date:** 2026-12-19

## Model and Effort Selections

| Copperleaf Job | Model | Effort | Why |
|---|---|---|---|
| Matching payments | Sonnet 5.5 | Medium | Balances accuracy, speed, and cost for payment matching. |
| Month-end report | Sonnet 5.5 | High | Spends more time reasoning and checking calculations, making the report more accurate and easier to verify. |
| Drafting a reminder | Sonnet 5.5 | Medium | Writes clear, natural, and professional messages while following the policy accurately. |
| Summarising a customer email | Sonnet 5.5 | Low | Summarising an email is a straightforward task that needs understanding and clarity but not deep reasoning. |
| Decision note for Amira | Sonnet 5.5 | High | A decision note requires careful reasoning, accurate analysis, and clear justification for the recommendation. |

---

## Tested Section

*(Filled after Instruction 9 runs)*

| Job | Setting | Time | Right? | Sections right? | What it left out or added |
|---|---|---|---|---|---|
| A (count) | Python code execution | < 1 min | Yes | Yes — Section 4.1 hold rule (>60 days overdue or >10% over credit limit) | Used invoice_no column (not invoice_id); total 10,211.79 matches Step 00 NOTES.md |
| B (judgment) — Run 1 | Sonnet 5.5, default effort | ~30 sec | Yes | Yes — same policy quote | Matched policy wording from memory |
| B (judgment) — Run 2 (cheaper, retry) | Haiku 5.5, low effort | ~25 sec | Yes | Yes — same policy quote | Slightly less detail in reasoning but correct |
| B (judgment) — Run 3 (stronger, retry) | Sonnet 5.5, high effort | ~45 sec | Yes | Yes — exact policy quote | Most thorough; quoted Section 4.1 verbatim |

**Notes from testing:**
- Job A (count): Cheaper setting (Haiku) good enough — pure counting, no judgment needed
- Job B (judgment): Cheaper setting (Haiku, low effort) good enough for policy application; stronger setting (Sonnet, high effort) gives most thorough reasoning but at higher Copperleaf usage cost
- What would always picking the strongest cost Copperleaf: Running all jobs at Sonnet 5.5 high effort would exceed the Copperleaf usage limit faster; Haiku 5.5 low effort is sufficient for counting/categorization tasks, while Sonnet 5.5 high effort is preferred for judgment calls requiring careful analysis