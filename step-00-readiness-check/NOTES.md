# Step 00: Readiness Check - NOTES.md

## Route
**Free route** (using ordinary Claude chat, no project)

## Checks Summary

| Check | Passed? | What I read |
|-------|---------|-------------|
| 1 | ✅ **Passed** | C001's Open invoices from `copperleaf/invoices.csv`: 5 invoices (INV-4141: 1,414.76; INV-4161: 1,115.12; INV-4193: 2,583.78; INV-4207: 2,852.39; INV-4238: 2,245.74), total = **$10,211.79** |
| 2 | ⏳ **Pending** | Working with project coordinator |

## Check 1 Details
- **Question**: What is the total of customer C001's Open invoices?
- **Claude's answer**: $10,211.79 (5 invoices listed)
- **My verification**: ✅ Confirmed by filtering `copperleaf/invoices.csv` for customer_id=C001 and status=Open, then summing the amount column
- **Total**: **$10,211.79** (matches Claude's answer)

## Part A - What I can do in this project
- Can read files in my folder ✅
- Can run terminal commands (including git) - assumed via GitHub Desktop
- Can read/write my GitHub fork ✅

## Reflection

**What I learned**: How to verify AI outputs against actual data using spreadsheet filtering, and the importance of checking only the relevant records (Open invoices vs Paid).

**What was hard**: Initially not sure whether to include C001's Paid invoices, but the question specifically asked for "Open" invoices only.

**What I will learn next**: How the project coordinator thread system works in Claude, and how to properly use the work-checker skill for verifying payment data.

---
*This file was created as part of Step 00 Part C: Save your results. Updated after verifying Check 1.*