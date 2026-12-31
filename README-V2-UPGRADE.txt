BASOTECH BOS — ENTERPRISE UI UPGRADE V2
========================================

Startup
-------
1. Extract the ZIP archive.
2. Open the extracted BASOTECH_BOS_ENTERPRISE_UI_UPGRADE_V2 folder.
3. Double-click index.html (or OPEN-FIRST.html) in Google Chrome.
4. Sign in with your existing account.

Offline operation
-----------------
The application continues to use local HTML, CSS, JavaScript and browser LocalStorage.
No CDN, cloud service, Node.js, installation or internet connection has been added.

Debt Management
---------------
Open Debt Management from the sidebar. Existing unpaid/part-paid credit transactions are
safely surfaced as legacy debt entries without changing or clearing the original records.
New debt entries and repayments are stored in BASOTECH_BOS_ENTERPRISE_V1_debts and
BASOTECH_BOS_ENTERPRISE_V1_debtPayments LocalStorage keys. Repayments reduce debt balances
and are not added to sales or revenue. Payment receipts and statements can be printed.
CSV export is available from the debt page.

Data safety
-----------
No LocalStorage key is cleared or reset by this upgrade. Existing user accounts, records,
customers, services, expenses, payroll, inventory, and settings are retained. The first
visit to Debt Management performs a non-destructive import of legacy outstanding balances.

Important limitations
---------------------
This package was validated by static checks and targeted JavaScript checks. Full end-to-end
browser testing with your live browser database, every role account, and real operational
records must still be completed on the target machine. Back up your browser data before
deploying any application update.


V2 FUNCTIONALITY REVIEW — PATCH NOTES
-------------------------------------
This review added the following safeguards:
- Transaction entry now rejects zero/negative collection amounts and negative or non-numeric payments.
- Debt registration validates customer, service/item, original amount and initial payment.
- Debt registration updates the matching customer outstanding balance.
- Debt repayment updates the debt ledger and matching customer balance. For imported
  legacy debts linked to an original transaction, the source transaction paid/balance/status
  fields are also reconciled.
- Debt repayments remain receivable collections and are not counted as new service sales.
- Debt Management now appears once in the main navigation.

Checks completed on this package:
- ZIP archive integrity check: passed.
- JavaScript syntax check for both shared JavaScript files: passed.
- Inline JavaScript syntax check across all HTML pages: passed (50 inline script blocks).
- Local HTML/CSS/JS references reviewed; template-generated image/attachment references
  are data-driven and are not missing static files.
- External CDN/script/style dependencies: none found.
- Duplicate HTML IDs: none found.

Testing boundary:
- This review did not run a full interactive acceptance test against your actual Chrome
  LocalStorage database or every staff/admin account. Browser-level testing is still
  required on the target computer before using this package for live financial records.
- The offline browser prototype stores data and credentials locally; it is not a secure
  multi-user production SaaS backend. Keep regular backups and restrict access to the PC.
