# UAT sign-off for a finance system

A filled-in UAT sign-off for a new finance system at the end of the second test cycle: 23 test cases across ledger, payables, receivables, bank, assets, close and access, with testers by role, results, defects and the exit criteria applied.

The example measures against a 95% pass rate. Twenty cases passed, two failed and one is blocked, so the verdict is not ready, and the page shows which three things would change it. The cases are the ones a finance controller and an auditor would both ask about.

**Not ready for sign-off. Not met: Every test case run; Pass rate at or above 95%; No open Critical or High defect. 20 passed, 2 failed, 1 blocked, 0 not run. 2 medium or low defects still open: list them as known issues in the sign-off. Every test case run: 0 not run, 1 blocked. Pass rate at or above 95%: 86.9% passed (20 of 23). No open Critical or High defect: 0 critical, 1 high open.**

| ID | Area | Test case | Tester | Result | Defect severity | Defect status | Note | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | General ledger | Post a manual journal that needs approval | Financial accountant | Pass |  |  |  | OK |
| TC-02 | General ledger | Reverse a posted journal into the next period | Financial accountant | Pass |  |  |  | OK |
| TC-03 | General ledger | A posting to a closed period is refused | Financial accountant | Pass |  |  |  | OK |
| TC-04 | Payables | An invoice that matches its order and receipt within tolerance posts without a touch | Payables clerk | Pass |  |  |  | OK |
| TC-05 | Payables | An invoice over tolerance is blocked and goes to the buyer | Payables clerk | Pass |  |  |  | OK |
| TC-06 | Payables | A second invoice with the same supplier and number is refused | Payables clerk | Fail | High | Open | Accepted when the number differs only by a leading zero | OK |
| TC-07 | Payables | The payment run creates the bank file and the remittance advices | Treasury analyst | Pass | Low | Open | Remittance shows the internal document number before the supplier's | OK |
| TC-08 | Payables | A change to a supplier's bank details needs a second approver | Payables supervisor | Pass |  |  |  | OK |
| TC-09 | Receivables | Raise an invoice and a credit note with the right tax | Receivables clerk | Pass |  |  |  | OK |
| TC-10 | Receivables | Apply one receipt across several invoices, one of them part paid | Receivables clerk | Pass |  |  |  | OK |
| TC-11 | Receivables | The reminder run picks overdue items and skips disputed ones | Credit controller | Fail | Medium | Open | Disputed items included for one customer group | OK |
| TC-12 | Bank | Import a bank statement and match it automatically | Treasury analyst | Pass |  |  |  | OK |
| TC-13 | Bank | Reconcile the bank account at period end | Treasury analyst | Pass |  |  |  | OK |
| TC-14 | Fixed assets | Capitalise an asset and run a month of depreciation | Asset accountant | Pass |  |  |  | OK |
| TC-15 | Fixed assets | Dispose of an asset and post the gain or loss | Asset accountant | Pass |  |  |  | OK |
| TC-16 | Tax | The tax report agrees to the tax accounts in the ledger | Tax accountant | Pass |  |  |  | OK |
| TC-17 | Intercompany | Post an intercompany invoice; both sides match and eliminate | Group accountant | Blocked |  |  | Test data for the second company not loaded | OK |
| TC-18 | Period close | Run the foreign currency revaluation and check its postings | Financial accountant | Pass |  |  |  | OK |
| TC-19 | Period close | Run accruals and their automatic reversal | Financial accountant | Pass |  |  |  | OK |
| TC-20 | Period close | Close the period and open the next, subledgers first | Finance controller | Pass |  |  |  | OK |
| TC-21 | Reports | Trial balance, balance sheet and profit and loss agree to the migrated opening balances | Finance controller | Pass |  |  |  | OK |
| TC-22 | Access | A payables clerk cannot both create a supplier and pay it | Internal auditor | Pass |  |  |  | OK |
| TC-23 | Access | The audit trail shows who changed master data and when | Internal auditor | Pass |  |  |  | OK |

[Open these rows in the free UAT sign-off builder](https://masterinvictus.com/products/uat-sign-off-builder/?utm_source=github&utm_campaign=finance-system-uat-sign-off#log=v1.eyJrIjoidWF0IiwicCI6IkZpbmFuY2Ugc3lzdGVtIiwiciI6W1siR2VuZXJhbCBsZWRnZXIiLCJQb3N0IGEgbWFudWFsIGpvdXJuYWwgdGhhdCBuZWVkcyBhcHByb3ZhbCIsIkZpbmFuY2lhbCBhY2NvdW50YW50IiwiUGFzcyIsIiIsIiIsIiJdLFsiR2VuZXJhbCBsZWRnZXIiLCJSZXZlcnNlIGEgcG9zdGVkIGpvdXJuYWwgaW50byB0aGUgbmV4dCBwZXJpb2QiLCJGaW5hbmNpYWwgYWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIkdlbmVyYWwgbGVkZ2VyIiwiQSBwb3N0aW5nIHRvIGEgY2xvc2VkIHBlcmlvZCBpcyByZWZ1c2VkIiwiRmluYW5jaWFsIGFjY291bnRhbnQiLCJQYXNzIiwiIiwiIiwiIl0sWyJQYXlhYmxlcyIsIkFuIGludm9pY2UgdGhhdCBtYXRjaGVzIGl0cyBvcmRlciBhbmQgcmVjZWlwdCB3aXRoaW4gdG9sZXJhbmNlIHBvc3RzIHdpdGhvdXQgYSB0b3VjaCIsIlBheWFibGVzIGNsZXJrIiwiUGFzcyIsIiIsIiIsIiJdLFsiUGF5YWJsZXMiLCJBbiBpbnZvaWNlIG92ZXIgdG9sZXJhbmNlIGlzIGJsb2NrZWQgYW5kIGdvZXMgdG8gdGhlIGJ1eWVyIiwiUGF5YWJsZXMgY2xlcmsiLCJQYXNzIiwiIiwiIiwiIl0sWyJQYXlhYmxlcyIsIkEgc2Vjb25kIGludm9pY2Ugd2l0aCB0aGUgc2FtZSBzdXBwbGllciBhbmQgbnVtYmVyIGlzIHJlZnVzZWQiLCJQYXlhYmxlcyBjbGVyayIsIkZhaWwiLCJIaWdoIiwiT3BlbiIsIkFjY2VwdGVkIHdoZW4gdGhlIG51bWJlciBkaWZmZXJzIG9ubHkgYnkgYSBsZWFkaW5nIHplcm8iXSxbIlBheWFibGVzIiwiVGhlIHBheW1lbnQgcnVuIGNyZWF0ZXMgdGhlIGJhbmsgZmlsZSBhbmQgdGhlIHJlbWl0dGFuY2UgYWR2aWNlcyIsIlRyZWFzdXJ5IGFuYWx5c3QiLCJQYXNzIiwiTG93IiwiT3BlbiIsIlJlbWl0dGFuY2Ugc2hvd3MgdGhlIGludGVybmFsIGRvY3VtZW50IG51bWJlciBiZWZvcmUgdGhlIHN1cHBsaWVyJ3MiXSxbIlBheWFibGVzIiwiQSBjaGFuZ2UgdG8gYSBzdXBwbGllcidzIGJhbmsgZGV0YWlscyBuZWVkcyBhIHNlY29uZCBhcHByb3ZlciIsIlBheWFibGVzIHN1cGVydmlzb3IiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZWNlaXZhYmxlcyIsIlJhaXNlIGFuIGludm9pY2UgYW5kIGEgY3JlZGl0IG5vdGUgd2l0aCB0aGUgcmlnaHQgdGF4IiwiUmVjZWl2YWJsZXMgY2xlcmsiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZWNlaXZhYmxlcyIsIkFwcGx5IG9uZSByZWNlaXB0IGFjcm9zcyBzZXZlcmFsIGludm9pY2VzLCBvbmUgb2YgdGhlbSBwYXJ0IHBhaWQiLCJSZWNlaXZhYmxlcyBjbGVyayIsIlBhc3MiLCIiLCIiLCIiXSxbIlJlY2VpdmFibGVzIiwiVGhlIHJlbWluZGVyIHJ1biBwaWNrcyBvdmVyZHVlIGl0ZW1zIGFuZCBza2lwcyBkaXNwdXRlZCBvbmVzIiwiQ3JlZGl0IGNvbnRyb2xsZXIiLCJGYWlsIiwiTWVkaXVtIiwiT3BlbiIsIkRpc3B1dGVkIGl0ZW1zIGluY2x1ZGVkIGZvciBvbmUgY3VzdG9tZXIgZ3JvdXAiXSxbIkJhbmsiLCJJbXBvcnQgYSBiYW5rIHN0YXRlbWVudCBhbmQgbWF0Y2ggaXQgYXV0b21hdGljYWxseSIsIlRyZWFzdXJ5IGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJCYW5rIiwiUmVjb25jaWxlIHRoZSBiYW5rIGFjY291bnQgYXQgcGVyaW9kIGVuZCIsIlRyZWFzdXJ5IGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJGaXhlZCBhc3NldHMiLCJDYXBpdGFsaXNlIGFuIGFzc2V0IGFuZCBydW4gYSBtb250aCBvZiBkZXByZWNpYXRpb24iLCJBc3NldCBhY2NvdW50YW50IiwiUGFzcyIsIiIsIiIsIiJdLFsiRml4ZWQgYXNzZXRzIiwiRGlzcG9zZSBvZiBhbiBhc3NldCBhbmQgcG9zdCB0aGUgZ2FpbiBvciBsb3NzIiwiQXNzZXQgYWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIlRheCIsIlRoZSB0YXggcmVwb3J0IGFncmVlcyB0byB0aGUgdGF4IGFjY291bnRzIGluIHRoZSBsZWRnZXIiLCJUYXggYWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIkludGVyY29tcGFueSIsIlBvc3QgYW4gaW50ZXJjb21wYW55IGludm9pY2U7IGJvdGggc2lkZXMgbWF0Y2ggYW5kIGVsaW1pbmF0ZSIsIkdyb3VwIGFjY291bnRhbnQiLCJCbG9ja2VkIiwiIiwiIiwiVGVzdCBkYXRhIGZvciB0aGUgc2Vjb25kIGNvbXBhbnkgbm90IGxvYWRlZCJdLFsiUGVyaW9kIGNsb3NlIiwiUnVuIHRoZSBmb3JlaWduIGN1cnJlbmN5IHJldmFsdWF0aW9uIGFuZCBjaGVjayBpdHMgcG9zdGluZ3MiLCJGaW5hbmNpYWwgYWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIlBlcmlvZCBjbG9zZSIsIlJ1biBhY2NydWFscyBhbmQgdGhlaXIgYXV0b21hdGljIHJldmVyc2FsIiwiRmluYW5jaWFsIGFjY291bnRhbnQiLCJQYXNzIiwiIiwiIiwiIl0sWyJQZXJpb2QgY2xvc2UiLCJDbG9zZSB0aGUgcGVyaW9kIGFuZCBvcGVuIHRoZSBuZXh0LCBzdWJsZWRnZXJzIGZpcnN0IiwiRmluYW5jZSBjb250cm9sbGVyIiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVwb3J0cyIsIlRyaWFsIGJhbGFuY2UsIGJhbGFuY2Ugc2hlZXQgYW5kIHByb2ZpdCBhbmQgbG9zcyBhZ3JlZSB0byB0aGUgbWlncmF0ZWQgb3BlbmluZyBiYWxhbmNlcyIsIkZpbmFuY2UgY29udHJvbGxlciIsIlBhc3MiLCIiLCIiLCIiXSxbIkFjY2VzcyIsIkEgcGF5YWJsZXMgY2xlcmsgY2Fubm90IGJvdGggY3JlYXRlIGEgc3VwcGxpZXIgYW5kIHBheSBpdCIsIkludGVybmFsIGF1ZGl0b3IiLCJQYXNzIiwiIiwiIiwiIl0sWyJBY2Nlc3MiLCJUaGUgYXVkaXQgdHJhaWwgc2hvd3Mgd2hvIGNoYW5nZWQgbWFzdGVyIGRhdGEgYW5kIHdoZW4iLCJJbnRlcm5hbCBhdWRpdG9yIiwiUGFzcyIsIiIsIiIsIiJdXSwieCI6WyI5NSJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [finance-system-uat-sign-off.csv](finance-system-uat-sign-off.csv).

## What usually goes wrong

### Only the happy path is tested

A finance system is judged by what it refuses: the duplicate invoice, the posting to a closed period, the clerk who tries to pay a supplier they created. Seven of the cases here test a refusal or a control. A UAT that shows only that invoices post has left untested the part the auditors will look at first.

### Blocked is read as not important

The intercompany case is blocked because test data was missing, which says nothing about whether intercompany works. A blocked case is an untested process. It counts against the exit criteria until it is run, and here it would be found at the first group close.

### Sign-off without the known issues written down

When this log is ready there will still be a low defect on the remittance layout. That is acceptable if the sign-off names it, with an owner and a date. Business owners who sign a clean page and then meet the defect in week one stop trusting the next sign-off they are asked for.

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/finance-system-uat-sign-off/?utm_source=github&utm_campaign=finance-system-uat-sign-off). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
