# UAT sign-off for invoicing in Poland's KSeF

A filled-in UAT sign-off for a small business in Poland whose invoicing software will issue and receive invoices through KSeF, the national e-invoicing system: 20 test cases across issuing, sending, receiving, corrections, offline and access, with testers by role, results, defects and the exit criteria applied.

The example is a family firm that issues about 60 invoices a month from an online invoicing tool, tested in KSeF's test environment against a 90% pass rate. Eighteen cases passed and two failed, so the verdict is not ready. One failure is rated High: an invoice issued while KSeF was unreachable was never sent once it came back. It is an example of testing the change, not tax advice.

Why this project has a date: the KSeF page of Poland's Ministry of Finance on when KSeF applies, read on 11 December 2026, gives 1 January 2027 as the date the smallest taxpayers, whose invoiced sales stay at or under PLN 10,000 gross a month, must issue invoices in KSeF, and the date penalties start to apply. On 16 September 2026 the ministry proposed deferring penalties to 31 December 2027; that needs a change in the law and was not law on the day it was read. This page is an example of testing the change, not tax advice.

**Not ready for sign-off. Not met: No open Critical or High defect. 18 passed, 2 failed, 0 blocked, 0 not run. 1 medium or low defect still open: list it as a known issue in the sign-off. Every test case run: 20 of 20 run. Pass rate at or above 90%: 90% passed (18 of 20). No open Critical or High defect: 0 critical, 1 high open.**

| ID | Area | Test case | Tester | Result | Defect severity | Defect status | Note | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Issuing | A standard domestic invoice is created in the tool and accepted by KSeF with its number | Office manager | Pass |  |  |  | OK |
| TC-02 | Issuing | An invoice with two VAT rates and a discount is accepted and the totals match | Office manager | Pass |  |  |  | OK |
| TC-03 | Issuing | An invoice to a customer without a tax number is handled the way the accountant agreed | Accountant | Pass |  |  |  | OK |
| TC-04 | Issuing | An invoice to a customer abroad is accepted and shows the right currency | Office manager | Pass |  |  |  | OK |
| TC-05 | Sending | The customer receives a readable copy with a way to check it in KSeF | Office manager | Pass |  |  |  | OK |
| TC-06 | Sending | An invoice rejected by KSeF shows the reason in the tool and is not counted as issued | Office manager | Fail | Medium | Open | The reason is shown only as a code | OK |
| TC-07 | Receiving | Purchase invoices issued to us in KSeF appear in the tool | Accountant | Pass |  |  |  | OK |
| TC-08 | Receiving | A purchase invoice is matched to the supplier already in our records | Accountant | Pass |  |  |  | OK |
| TC-09 | Corrections | A correcting invoice refers to the KSeF number of the invoice it corrects | Accountant | Pass |  |  |  | OK |
| TC-10 | Corrections | A cancelled sale is handled by a correction, not by deleting the invoice | Accountant | Pass |  |  |  | OK |
| TC-11 | Offline | An invoice issued while KSeF is unreachable is sent automatically once it is back | Owner | Fail | High | Open | The invoice stayed in the tool marked as waiting | OK |
| TC-12 | Offline | An invoice issued while our internet is down follows the offline procedure the tool documents | Owner | Pass |  |  |  | OK |
| TC-13 | Access | The owner has granted the office manager the right to issue invoices in KSeF | Owner | Pass |  |  |  | OK |
| TC-14 | Access | The accountant's office can read our invoices with the access we granted | Accountant | Pass |  |  |  | OK |
| TC-15 | Access | A former employee's access has been removed | Owner | Pass |  |  |  | OK |
| TC-16 | Records | Every issued invoice is found by its KSeF number a week later | Office manager | Pass |  |  |  | OK |
| TC-17 | Records | The monthly sales list matches the invoices in KSeF | Accountant | Pass |  |  |  | OK |
| TC-18 | Customers | Customer records hold the tax numbers KSeF needs, checked for the 20 largest customers | Office manager | Pass |  |  |  | OK |
| TC-19 | Operations | Card and cash sales at the counter are invoiced the way the accountant agreed | Accountant | Pass |  |  |  | OK |
| TC-20 | Operations | The first-day checklist names who checks that invoices are going out | Owner | Pass |  |  |  | OK |

[Open these rows in the free UAT sign-off builder](https://masterinvictus.com/products/uat-sign-off-builder/?utm_source=github&utm_campaign=poland-ksef-small-business-uat-sign-off#log=v1.eyJrIjoidWF0IiwicCI6IktTZUYgaW52b2ljaW5nIiwiciI6W1siSXNzdWluZyIsIkEgc3RhbmRhcmQgZG9tZXN0aWMgaW52b2ljZSBpcyBjcmVhdGVkIGluIHRoZSB0b29sIGFuZCBhY2NlcHRlZCBieSBLU2VGIHdpdGggaXRzIG51bWJlciIsIk9mZmljZSBtYW5hZ2VyIiwiUGFzcyIsIiIsIiIsIiJdLFsiSXNzdWluZyIsIkFuIGludm9pY2Ugd2l0aCB0d28gVkFUIHJhdGVzIGFuZCBhIGRpc2NvdW50IGlzIGFjY2VwdGVkIGFuZCB0aGUgdG90YWxzIG1hdGNoIiwiT2ZmaWNlIG1hbmFnZXIiLCJQYXNzIiwiIiwiIiwiIl0sWyJJc3N1aW5nIiwiQW4gaW52b2ljZSB0byBhIGN1c3RvbWVyIHdpdGhvdXQgYSB0YXggbnVtYmVyIGlzIGhhbmRsZWQgdGhlIHdheSB0aGUgYWNjb3VudGFudCBhZ3JlZWQiLCJBY2NvdW50YW50IiwiUGFzcyIsIiIsIiIsIiJdLFsiSXNzdWluZyIsIkFuIGludm9pY2UgdG8gYSBjdXN0b21lciBhYnJvYWQgaXMgYWNjZXB0ZWQgYW5kIHNob3dzIHRoZSByaWdodCBjdXJyZW5jeSIsIk9mZmljZSBtYW5hZ2VyIiwiUGFzcyIsIiIsIiIsIiJdLFsiU2VuZGluZyIsIlRoZSBjdXN0b21lciByZWNlaXZlcyBhIHJlYWRhYmxlIGNvcHkgd2l0aCBhIHdheSB0byBjaGVjayBpdCBpbiBLU2VGIiwiT2ZmaWNlIG1hbmFnZXIiLCJQYXNzIiwiIiwiIiwiIl0sWyJTZW5kaW5nIiwiQW4gaW52b2ljZSByZWplY3RlZCBieSBLU2VGIHNob3dzIHRoZSByZWFzb24gaW4gdGhlIHRvb2wgYW5kIGlzIG5vdCBjb3VudGVkIGFzIGlzc3VlZCIsIk9mZmljZSBtYW5hZ2VyIiwiRmFpbCIsIk1lZGl1bSIsIk9wZW4iLCJUaGUgcmVhc29uIGlzIHNob3duIG9ubHkgYXMgYSBjb2RlIl0sWyJSZWNlaXZpbmciLCJQdXJjaGFzZSBpbnZvaWNlcyBpc3N1ZWQgdG8gdXMgaW4gS1NlRiBhcHBlYXIgaW4gdGhlIHRvb2wiLCJBY2NvdW50YW50IiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVjZWl2aW5nIiwiQSBwdXJjaGFzZSBpbnZvaWNlIGlzIG1hdGNoZWQgdG8gdGhlIHN1cHBsaWVyIGFscmVhZHkgaW4gb3VyIHJlY29yZHMiLCJBY2NvdW50YW50IiwiUGFzcyIsIiIsIiIsIiJdLFsiQ29ycmVjdGlvbnMiLCJBIGNvcnJlY3RpbmcgaW52b2ljZSByZWZlcnMgdG8gdGhlIEtTZUYgbnVtYmVyIG9mIHRoZSBpbnZvaWNlIGl0IGNvcnJlY3RzIiwiQWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIkNvcnJlY3Rpb25zIiwiQSBjYW5jZWxsZWQgc2FsZSBpcyBoYW5kbGVkIGJ5IGEgY29ycmVjdGlvbiwgbm90IGJ5IGRlbGV0aW5nIHRoZSBpbnZvaWNlIiwiQWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIk9mZmxpbmUiLCJBbiBpbnZvaWNlIGlzc3VlZCB3aGlsZSBLU2VGIGlzIHVucmVhY2hhYmxlIGlzIHNlbnQgYXV0b21hdGljYWxseSBvbmNlIGl0IGlzIGJhY2siLCJPd25lciIsIkZhaWwiLCJIaWdoIiwiT3BlbiIsIlRoZSBpbnZvaWNlIHN0YXllZCBpbiB0aGUgdG9vbCBtYXJrZWQgYXMgd2FpdGluZyJdLFsiT2ZmbGluZSIsIkFuIGludm9pY2UgaXNzdWVkIHdoaWxlIG91ciBpbnRlcm5ldCBpcyBkb3duIGZvbGxvd3MgdGhlIG9mZmxpbmUgcHJvY2VkdXJlIHRoZSB0b29sIGRvY3VtZW50cyIsIk93bmVyIiwiUGFzcyIsIiIsIiIsIiJdLFsiQWNjZXNzIiwiVGhlIG93bmVyIGhhcyBncmFudGVkIHRoZSBvZmZpY2UgbWFuYWdlciB0aGUgcmlnaHQgdG8gaXNzdWUgaW52b2ljZXMgaW4gS1NlRiIsIk93bmVyIiwiUGFzcyIsIiIsIiIsIiJdLFsiQWNjZXNzIiwiVGhlIGFjY291bnRhbnQncyBvZmZpY2UgY2FuIHJlYWQgb3VyIGludm9pY2VzIHdpdGggdGhlIGFjY2VzcyB3ZSBncmFudGVkIiwiQWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIkFjY2VzcyIsIkEgZm9ybWVyIGVtcGxveWVlJ3MgYWNjZXNzIGhhcyBiZWVuIHJlbW92ZWQiLCJPd25lciIsIlBhc3MiLCIiLCIiLCIiXSxbIlJlY29yZHMiLCJFdmVyeSBpc3N1ZWQgaW52b2ljZSBpcyBmb3VuZCBieSBpdHMgS1NlRiBudW1iZXIgYSB3ZWVrIGxhdGVyIiwiT2ZmaWNlIG1hbmFnZXIiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZWNvcmRzIiwiVGhlIG1vbnRobHkgc2FsZXMgbGlzdCBtYXRjaGVzIHRoZSBpbnZvaWNlcyBpbiBLU2VGIiwiQWNjb3VudGFudCIsIlBhc3MiLCIiLCIiLCIiXSxbIkN1c3RvbWVycyIsIkN1c3RvbWVyIHJlY29yZHMgaG9sZCB0aGUgdGF4IG51bWJlcnMgS1NlRiBuZWVkcywgY2hlY2tlZCBmb3IgdGhlIDIwIGxhcmdlc3QgY3VzdG9tZXJzIiwiT2ZmaWNlIG1hbmFnZXIiLCJQYXNzIiwiIiwiIiwiIl0sWyJPcGVyYXRpb25zIiwiQ2FyZCBhbmQgY2FzaCBzYWxlcyBhdCB0aGUgY291bnRlciBhcmUgaW52b2ljZWQgdGhlIHdheSB0aGUgYWNjb3VudGFudCBhZ3JlZWQiLCJBY2NvdW50YW50IiwiUGFzcyIsIiIsIiIsIiJdLFsiT3BlcmF0aW9ucyIsIlRoZSBmaXJzdC1kYXkgY2hlY2tsaXN0IG5hbWVzIHdobyBjaGVja3MgdGhhdCBpbnZvaWNlcyBhcmUgZ29pbmcgb3V0IiwiT3duZXIiLCJQYXNzIiwiIiwiIiwiIl1dLCJ4IjpbIjkwIl19) to change them and export your own copy. The same rows as a spreadsheet: [poland-ksef-small-business-uat-sign-off.csv](poland-ksef-small-business-uat-sign-off.csv).

## What usually goes wrong

### The tool is assumed to do it all

Small firms rely on their invoicing tool and expect a switch to be flipped. The tool sends the invoice, but the firm still has to grant access in KSeF, keep customer tax numbers right, handle rejections and know what to do when the system is down. Test each of those, not only the happy path.

### Offline is never tested

National systems are sometimes unreachable, and so is a small office's internet. An invoice issued in that window has to reach KSeF later, and a tool that leaves it waiting quietly means a missed obligation. Test both kinds of outage in the test environment and rate a lost invoice as High, as here.

### Access rights are left with one person

Granting rights in KSeF is often done once by the owner and forgotten. When the owner is away, nobody else can grant access, and when someone leaves, their access stays. Write down who holds which rights, give a second person the ability to manage them, and check them when staff change.

## Checked against

- [KSeF, Ministry of Finance: rules and legal basis for KSeF](https://ksef.podatki.gov.pl/ksef-news/zasady-obowiazywania-ksef-i-przepisy-prawne/)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/poland-ksef-small-business-uat-sign-off/?utm_source=github&utm_campaign=poland-ksef-small-business-uat-sign-off). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
