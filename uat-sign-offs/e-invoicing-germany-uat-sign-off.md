# UAT sign-off for e-invoicing in Germany

A filled-in UAT sign-off for an ERP change that issues and receives structured e-invoices for business customers in Germany: 24 test cases across issuing, sending, receiving, archive and reporting, with testers by role, results, defects and the exit criteria applied.

The example is the end of the second test cycle, measured against a 95% pass rate. Twenty-one cases passed, two failed and one is blocked, so the verdict is not ready. One of the failures is rated High: an invoice with missing master data was sent anyway and bounced at the customer. Where a case says "the rule the tax team chose", the choice is yours to make with your adviser.

Why this project has a date: as the Stuttgart chamber of industry and commerce summarises the German rules, every domestic business has had to be able to receive e-invoices since 1 January 2025. Issuing them to domestic business customers becomes mandatory on 1 January 2027 for businesses with more than 800,000 euros of turnover in the year before, and on 1 January 2028 for the rest. XRechnung and ZUGFeRD from version 2.0.1 are named as accepted formats, and small-amount invoices up to 250 euros are among the exceptions. This is a test example and not tax advice.

**Not ready for sign-off. Not met: Every test case run; Pass rate at or above 95%; No open Critical or High defect. 21 passed, 2 failed, 1 blocked, 0 not run. 1 medium or low defect still open: list it as a known issue in the sign-off. Every test case run: 0 not run, 1 blocked. Pass rate at or above 95%: 87.5% passed (21 of 24). No open Critical or High defect: 0 critical, 1 high open.**

| ID | Area | Test case | Tester | Result | Defect severity | Defect status | Note | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Issuing | A domestic business invoice comes out as a structured e-invoice in the agreed format and passes a validator | Billing clerk | Pass |  |  |  | OK |
| TC-02 | Issuing | The same invoice in the hybrid format: the readable page and the embedded data show the same amounts | Billing clerk | Pass |  |  |  | OK |
| TC-03 | Issuing | An invoice with two tax rates and a discount: totals and the tax breakdown validate | Billing clerk | Pass |  |  |  | OK |
| TC-04 | Issuing | A credit note refers to the number of the invoice it corrects | Billing clerk | Pass |  |  |  | OK |
| TC-05 | Issuing | An invoice carries the buyer reference or order number the customer asks for | Billing clerk | Fail | Medium | Open | The field is empty when the order arrived through the interface | OK |
| TC-06 | Issuing | A customer whose master record lacks required data: the invoice is stopped before sending, with a clear message | Master data lead | Fail | High | Open | The invoice was sent and failed the customer's validation | OK |
| TC-07 | Issuing | An invoice to a customer abroad or to a consumer goes out as it did before | Billing clerk | Pass |  |  |  | OK |
| TC-08 | Issuing | A small-amount invoice follows the rule the tax team chose | Tax accountant | Pass |  |  |  | OK |
| TC-09 | Issuing | A corrected invoice: both the first and the corrected document are kept and linked | Tax accountant | Pass |  |  |  | OK |
| TC-10 | Sending | The e-invoice goes by email to the address in the customer's master record | Billing clerk | Pass |  |  |  | OK |
| TC-11 | Sending | The e-invoice goes through the customer's portal or network where the customer requires one | Billing clerk | Blocked |  |  | The customer has not yet granted test access | OK |
| TC-12 | Sending | A bounced or rejected invoice returns to a work queue that has an owner | Credit controller | Pass |  |  |  | OK |
| TC-13 | Receiving | A structured e-invoice received by email is read into payables with its header and lines | Payables clerk | Pass |  |  |  | OK |
| TC-14 | Receiving | A hybrid invoice is received: the embedded data is used, not the picture | Payables clerk | Pass |  |  |  | OK |
| TC-15 | Receiving | A received file that fails validation goes to an exception queue with the reason | Payables clerk | Pass |  |  |  | OK |
| TC-16 | Receiving | A plain PDF from a domestic supplier is handled by the rule the tax team chose | Payables clerk | Pass |  |  |  | OK |
| TC-17 | Receiving | A received e-invoice matches its purchase order and goods receipt | Payables clerk | Pass |  |  |  | OK |
| TC-18 | Receiving | The same e-invoice received twice is caught as a duplicate | Payables clerk | Pass |  |  |  | OK |
| TC-19 | Receiving | An approver can open a readable view of a received e-invoice | Cost centre manager | Pass |  |  |  | OK |
| TC-20 | Archive | The original structured file is archived unchanged and found again by invoice number | Tax accountant | Pass |  |  |  | OK |
| TC-21 | Archive | An invoice archived before the change still opens | Tax accountant | Pass |  |  |  | OK |
| TC-22 | Master data | Customers are marked in bulk with their format and their e-invoice address | Master data lead | Pass |  |  |  | OK |
| TC-23 | Reporting | The tax return figures for the test period agree with the e-invoices issued and received | Tax accountant | Pass |  |  |  | OK |
| TC-24 | Reporting | A list of invoices sent, delivered, rejected and still waiting can be run for any day | Credit controller | Pass |  |  |  | OK |

[Open these rows in the free UAT sign-off builder](https://masterinvictus.com/products/uat-sign-off-builder/?utm_source=github&utm_campaign=e-invoicing-germany-uat-sign-off#log=v1.eyJrIjoidWF0IiwicCI6IkUtaW52b2ljaW5nIGZvciBHZXJtYW55IiwiciI6W1siSXNzdWluZyIsIkEgZG9tZXN0aWMgYnVzaW5lc3MgaW52b2ljZSBjb21lcyBvdXQgYXMgYSBzdHJ1Y3R1cmVkIGUtaW52b2ljZSBpbiB0aGUgYWdyZWVkIGZvcm1hdCBhbmQgcGFzc2VzIGEgdmFsaWRhdG9yIiwiQmlsbGluZyBjbGVyayIsIlBhc3MiLCIiLCIiLCIiXSxbIklzc3VpbmciLCJUaGUgc2FtZSBpbnZvaWNlIGluIHRoZSBoeWJyaWQgZm9ybWF0OiB0aGUgcmVhZGFibGUgcGFnZSBhbmQgdGhlIGVtYmVkZGVkIGRhdGEgc2hvdyB0aGUgc2FtZSBhbW91bnRzIiwiQmlsbGluZyBjbGVyayIsIlBhc3MiLCIiLCIiLCIiXSxbIklzc3VpbmciLCJBbiBpbnZvaWNlIHdpdGggdHdvIHRheCByYXRlcyBhbmQgYSBkaXNjb3VudDogdG90YWxzIGFuZCB0aGUgdGF4IGJyZWFrZG93biB2YWxpZGF0ZSIsIkJpbGxpbmcgY2xlcmsiLCJQYXNzIiwiIiwiIiwiIl0sWyJJc3N1aW5nIiwiQSBjcmVkaXQgbm90ZSByZWZlcnMgdG8gdGhlIG51bWJlciBvZiB0aGUgaW52b2ljZSBpdCBjb3JyZWN0cyIsIkJpbGxpbmcgY2xlcmsiLCJQYXNzIiwiIiwiIiwiIl0sWyJJc3N1aW5nIiwiQW4gaW52b2ljZSBjYXJyaWVzIHRoZSBidXllciByZWZlcmVuY2Ugb3Igb3JkZXIgbnVtYmVyIHRoZSBjdXN0b21lciBhc2tzIGZvciIsIkJpbGxpbmcgY2xlcmsiLCJGYWlsIiwiTWVkaXVtIiwiT3BlbiIsIlRoZSBmaWVsZCBpcyBlbXB0eSB3aGVuIHRoZSBvcmRlciBhcnJpdmVkIHRocm91Z2ggdGhlIGludGVyZmFjZSJdLFsiSXNzdWluZyIsIkEgY3VzdG9tZXIgd2hvc2UgbWFzdGVyIHJlY29yZCBsYWNrcyByZXF1aXJlZCBkYXRhOiB0aGUgaW52b2ljZSBpcyBzdG9wcGVkIGJlZm9yZSBzZW5kaW5nLCB3aXRoIGEgY2xlYXIgbWVzc2FnZSIsIk1hc3RlciBkYXRhIGxlYWQiLCJGYWlsIiwiSGlnaCIsIk9wZW4iLCJUaGUgaW52b2ljZSB3YXMgc2VudCBhbmQgZmFpbGVkIHRoZSBjdXN0b21lcidzIHZhbGlkYXRpb24iXSxbIklzc3VpbmciLCJBbiBpbnZvaWNlIHRvIGEgY3VzdG9tZXIgYWJyb2FkIG9yIHRvIGEgY29uc3VtZXIgZ29lcyBvdXQgYXMgaXQgZGlkIGJlZm9yZSIsIkJpbGxpbmcgY2xlcmsiLCJQYXNzIiwiIiwiIiwiIl0sWyJJc3N1aW5nIiwiQSBzbWFsbC1hbW91bnQgaW52b2ljZSBmb2xsb3dzIHRoZSBydWxlIHRoZSB0YXggdGVhbSBjaG9zZSIsIlRheCBhY2NvdW50YW50IiwiUGFzcyIsIiIsIiIsIiJdLFsiSXNzdWluZyIsIkEgY29ycmVjdGVkIGludm9pY2U6IGJvdGggdGhlIGZpcnN0IGFuZCB0aGUgY29ycmVjdGVkIGRvY3VtZW50IGFyZSBrZXB0IGFuZCBsaW5rZWQiLCJUYXggYWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIlNlbmRpbmciLCJUaGUgZS1pbnZvaWNlIGdvZXMgYnkgZW1haWwgdG8gdGhlIGFkZHJlc3MgaW4gdGhlIGN1c3RvbWVyJ3MgbWFzdGVyIHJlY29yZCIsIkJpbGxpbmcgY2xlcmsiLCJQYXNzIiwiIiwiIiwiIl0sWyJTZW5kaW5nIiwiVGhlIGUtaW52b2ljZSBnb2VzIHRocm91Z2ggdGhlIGN1c3RvbWVyJ3MgcG9ydGFsIG9yIG5ldHdvcmsgd2hlcmUgdGhlIGN1c3RvbWVyIHJlcXVpcmVzIG9uZSIsIkJpbGxpbmcgY2xlcmsiLCJCbG9ja2VkIiwiIiwiIiwiVGhlIGN1c3RvbWVyIGhhcyBub3QgeWV0IGdyYW50ZWQgdGVzdCBhY2Nlc3MiXSxbIlNlbmRpbmciLCJBIGJvdW5jZWQgb3IgcmVqZWN0ZWQgaW52b2ljZSByZXR1cm5zIHRvIGEgd29yayBxdWV1ZSB0aGF0IGhhcyBhbiBvd25lciIsIkNyZWRpdCBjb250cm9sbGVyIiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVjZWl2aW5nIiwiQSBzdHJ1Y3R1cmVkIGUtaW52b2ljZSByZWNlaXZlZCBieSBlbWFpbCBpcyByZWFkIGludG8gcGF5YWJsZXMgd2l0aCBpdHMgaGVhZGVyIGFuZCBsaW5lcyIsIlBheWFibGVzIGNsZXJrIiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVjZWl2aW5nIiwiQSBoeWJyaWQgaW52b2ljZSBpcyByZWNlaXZlZDogdGhlIGVtYmVkZGVkIGRhdGEgaXMgdXNlZCwgbm90IHRoZSBwaWN0dXJlIiwiUGF5YWJsZXMgY2xlcmsiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZWNlaXZpbmciLCJBIHJlY2VpdmVkIGZpbGUgdGhhdCBmYWlscyB2YWxpZGF0aW9uIGdvZXMgdG8gYW4gZXhjZXB0aW9uIHF1ZXVlIHdpdGggdGhlIHJlYXNvbiIsIlBheWFibGVzIGNsZXJrIiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVjZWl2aW5nIiwiQSBwbGFpbiBQREYgZnJvbSBhIGRvbWVzdGljIHN1cHBsaWVyIGlzIGhhbmRsZWQgYnkgdGhlIHJ1bGUgdGhlIHRheCB0ZWFtIGNob3NlIiwiUGF5YWJsZXMgY2xlcmsiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZWNlaXZpbmciLCJBIHJlY2VpdmVkIGUtaW52b2ljZSBtYXRjaGVzIGl0cyBwdXJjaGFzZSBvcmRlciBhbmQgZ29vZHMgcmVjZWlwdCIsIlBheWFibGVzIGNsZXJrIiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVjZWl2aW5nIiwiVGhlIHNhbWUgZS1pbnZvaWNlIHJlY2VpdmVkIHR3aWNlIGlzIGNhdWdodCBhcyBhIGR1cGxpY2F0ZSIsIlBheWFibGVzIGNsZXJrIiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVjZWl2aW5nIiwiQW4gYXBwcm92ZXIgY2FuIG9wZW4gYSByZWFkYWJsZSB2aWV3IG9mIGEgcmVjZWl2ZWQgZS1pbnZvaWNlIiwiQ29zdCBjZW50cmUgbWFuYWdlciIsIlBhc3MiLCIiLCIiLCIiXSxbIkFyY2hpdmUiLCJUaGUgb3JpZ2luYWwgc3RydWN0dXJlZCBmaWxlIGlzIGFyY2hpdmVkIHVuY2hhbmdlZCBhbmQgZm91bmQgYWdhaW4gYnkgaW52b2ljZSBudW1iZXIiLCJUYXggYWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIkFyY2hpdmUiLCJBbiBpbnZvaWNlIGFyY2hpdmVkIGJlZm9yZSB0aGUgY2hhbmdlIHN0aWxsIG9wZW5zIiwiVGF4IGFjY291bnRhbnQiLCJQYXNzIiwiIiwiIiwiIl0sWyJNYXN0ZXIgZGF0YSIsIkN1c3RvbWVycyBhcmUgbWFya2VkIGluIGJ1bGsgd2l0aCB0aGVpciBmb3JtYXQgYW5kIHRoZWlyIGUtaW52b2ljZSBhZGRyZXNzIiwiTWFzdGVyIGRhdGEgbGVhZCIsIlBhc3MiLCIiLCIiLCIiXSxbIlJlcG9ydGluZyIsIlRoZSB0YXggcmV0dXJuIGZpZ3VyZXMgZm9yIHRoZSB0ZXN0IHBlcmlvZCBhZ3JlZSB3aXRoIHRoZSBlLWludm9pY2VzIGlzc3VlZCBhbmQgcmVjZWl2ZWQiLCJUYXggYWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIlJlcG9ydGluZyIsIkEgbGlzdCBvZiBpbnZvaWNlcyBzZW50LCBkZWxpdmVyZWQsIHJlamVjdGVkIGFuZCBzdGlsbCB3YWl0aW5nIGNhbiBiZSBydW4gZm9yIGFueSBkYXkiLCJDcmVkaXQgY29udHJvbGxlciIsIlBhc3MiLCIiLCIiLCIiXV0sIngiOlsiOTUiXX0) to change them and export your own copy. The same rows as a spreadsheet: [e-invoicing-germany-uat-sign-off.csv](e-invoicing-germany-uat-sign-off.csv).

## What usually goes wrong

### The test stops when the file is created

A project can show a valid file on a screen and call the case passed. The customer's system then rejects it for a missing reference, or the email goes to an address nobody reads. Test to the other end: validate the file with an independent validator, send it to real customers who agreed to help, and test what happens when it comes back.

### Master data is the real project

A structured invoice has required fields that a printed one hid: the buyer's identifiers, the reference a customer insists on, an address in the right parts. Every gap in the customer file becomes a rejected invoice and a late payment. Clean the customer and supplier records before UAT, and test the stop for incomplete records, which is the High defect here.

### Receiving was built for the day-one format only

Suppliers switch at different times, so for a long while payables receives a mix: structured files, hybrids and plain PDFs. A process that handles only the tidy case sends the rest to someone's inbox. Test each kind, test the invalid file, and decide with the tax team what happens to each before the first real one arrives.

## Checked against

- [IHK Region Stuttgart: e-invoices, end of the transition period (in German)](https://www.ihk.de/stuttgart/fuer-unternehmen/recht-und-steuern/steuerrecht/steuermeldungen/e-rechnungen)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/e-invoicing-germany-uat-sign-off/?utm_source=github&utm_campaign=e-invoicing-germany-uat-sign-off). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
