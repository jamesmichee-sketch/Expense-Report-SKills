# Expense report skills

Two independent Agent Skills for drafting employee reimbursements. Bring your own blank form, policy and private data. No account details, company files or schedules ship with these skills.

**[Open the two copyable prompts](Expense_Report_Prompts.pdf)** · **[Download both skills and tests](Expense_Report_Skills_GitHub.tar.gz)**

## Quick start

Download and extract the package above. Open the extracted expense-report-skills folder.

1. Open the skills directory. Install the desired folder in a compatible Agent Skills host. If using both, install each separately. Keep this project read only.
2. In a private session say “Set up my employee expense reports. Start with practice data. Ask one question group at a time.”
3. For mixed cards say “Review my selected card for business expenses. Check earlier travel bookings and show me possible duplicates before drafting.”
4. For a host without skill support, copy the prompts in Expense_Report_Prompts.pdf. A pasted prompt does not install code or grant access.

| Folder | Role |
| --- | --- |
| skills/prepare-expense-reports | Employee setup, allocation checks, forms and weekly packets |
| skills/review-card-expenses | Mixed cards, late postings, trip searches, corrections and optional scheduling |

## Run the offline example

From the repository root, use Python 3.9 or later. No other packages are required.

    cd skills/prepare-expense-reports
    python scripts/check.py assets/example.json
    python test_expenses.py

Expected result is one accepted fictional purchase with 6000 and 2000 minor units allocated to two entities. A pending transaction and a previously claimed transaction are held back. See references/review.md for the JSON contract.

## Privacy and limits

The local checker only evaluates normalized JSON. It cannot authorize a claim. Bank access, email, scheduling, storage, spreadsheet editing and PDF creation depend on the host. No unattended submission or payment is configured. A connected bank is optional. Use employee approved statements and verify the employer policy before signing.

Keep private files, company policies, settings, tokens, screenshots, real receipts, reports and logs outside this project. Use only invented cases in issues and tests. Do not commit any private profile. The bundled allowlist reduces accidental additions but cannot protect edits to tracked files.
