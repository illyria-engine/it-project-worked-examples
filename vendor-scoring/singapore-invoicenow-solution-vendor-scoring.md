# Vendor scoring matrix for a Singapore InvoiceNow-Ready solution

A filled-in vendor scoring matrix for a small Singapore trading business choosing how it will send invoice data to the tax authority through InvoiceNow before its date of 1 April 2028: 16 requirements marked Must, Should or Could, three options scored from 0 to 5, weighted totals and a rank, with one option knocked out by a Must.

The three options are invented and stand for turning on the InvoiceNow feature of the accounting package the business already uses, moving to another cloud accounting package from the InvoiceNow-Ready list, and keeping the current package while a separate access point service takes uploaded invoice files. The business is GST-registered, its annual supplies are under the first threshold, it issues about 150 invoices a month and has one finance person working with an outside bookkeeper. Must counts 5, Should 3 and Could 1; five-year cost is a Should weighted 5. It is an example of how to compare options, not advice on what the rules require: confirm that with your tax adviser.

Why this project has a date: the tax authority's GST InvoiceNow Requirement page on iras.gov.sg, read on 12 December 2026, says all GST-registered businesses must submit invoice data through InvoiceNow-Ready Solutions in phases. Existing GST-registered businesses with total annual supplies of 200,000 Singapore dollars or less must start on 1 April 2028, those up to 1,000,000 Singapore dollars on 1 April 2029, those up to 4,000,000 on 1 April 2030, and the rest and all GST groups on 1 April 2031. A business applying for compulsory GST registration on or after 1 April 2028 starts on the first day of the sixth month after the month it applies. This page is an example of comparing options, not advice. Check the page again before you plan.

**Option B leads with 85.4%, 2.2 points ahead of Option A. That is close: score the deciding requirements again together before you choose. Option C fails a Must.**

| # | Requirement | Priority | Weight | Option A | Option B | Option C |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | The solution is on the InvoiceNow-Ready Solutions list on the day we sign, or connects through an accredited access point | Must | 5 | 5 | 5 | 5 |
| 2 | Invoice data for every GST invoice reaches the tax authority without retyping | Must | 5 | 5 | 5 | 2 |
| 3 | Credit notes and corrected invoices are sent the same way | Must | 5 | 4 | 5 | 0 |
| 4 | The business is registered in the Singapore Peppol directory with its entity number as part of set-up | Must | 5 | 5 | 5 | 4 |
| 5 | Live and tested by our implementation date, with a named contact for set-up | Must | 5 | 4 | 3 | 4 |
| 6 | A failed submission is shown to finance with a reason, before the GST return | Should | 3 | 3 | 5 | 3 |
| 7 | Five-year cost: subscription, per-invoice fees, set-up, data move | Should | 5 | 5 | 3 | 3 |
| 8 | No change to how finance raises invoices day to day | Should | 3 | 5 | 2 | 3 |
| 9 | The outside bookkeeper can work in it with their own sign-in | Should | 3 | 4 | 5 | 2 |
| 10 | A report that matches the invoices sent against the GST return | Should | 3 | 3 | 4 | 2 |
| 11 | Customers on Peppol receive the invoice itself through the network, not only the tax copy | Should | 3 | 4 | 5 | 3 |
| 12 | Supplier invoices from Peppol arrive in the accounts without retyping | Should | 3 | 3 | 5 | 2 |
| 13 | All our data exportable if we change provider | Should | 3 | 3 | 4 | 4 |
| 14 | Help in our working hours, with set-up guides for small businesses | Should | 3 | 4 | 4 | 3 |
| 15 | Payment status from the bank matched to invoices | Could | 1 | 2 | 4 | 1 |
| 16 | Inventory and quotes in the same package | Could | 1 | 4 | 3 | 1 |
|  | Weighted score |  |  | 83.2% | 85.4% | 56.4% |
|  | Rank |  |  | 2 | 1 | 3 (fails a Must) |

[Open these rows in the free Vendor scoring matrix builder](https://masterinvictus.com/products/vendor-scoring-builder/?utm_source=github&utm_campaign=singapore-invoicenow-solution-vendor-scoring#log=v1.eyJrIjoidmVuZG9yIiwicCI6IlNpbmdhcG9yZSBJbnZvaWNlTm93IHNvbHV0aW9uIHNlbGVjdGlvbiIsInIiOltbIlRoZSBzb2x1dGlvbiBpcyBvbiB0aGUgSW52b2ljZU5vdy1SZWFkeSBTb2x1dGlvbnMgbGlzdCBvbiB0aGUgZGF5IHdlIHNpZ24sIG9yIGNvbm5lY3RzIHRocm91Z2ggYW4gYWNjcmVkaXRlZCBhY2Nlc3MgcG9pbnQiLCJNdXN0IiwiIiwiNSIsIjUiLCI1IiwiIl0sWyJJbnZvaWNlIGRhdGEgZm9yIGV2ZXJ5IEdTVCBpbnZvaWNlIHJlYWNoZXMgdGhlIHRheCBhdXRob3JpdHkgd2l0aG91dCByZXR5cGluZyIsIk11c3QiLCIiLCI1IiwiNSIsIjIiLCIiXSxbIkNyZWRpdCBub3RlcyBhbmQgY29ycmVjdGVkIGludm9pY2VzIGFyZSBzZW50IHRoZSBzYW1lIHdheSIsIk11c3QiLCIiLCI0IiwiNSIsIjAiLCIiXSxbIlRoZSBidXNpbmVzcyBpcyByZWdpc3RlcmVkIGluIHRoZSBTaW5nYXBvcmUgUGVwcG9sIGRpcmVjdG9yeSB3aXRoIGl0cyBlbnRpdHkgbnVtYmVyIGFzIHBhcnQgb2Ygc2V0LXVwIiwiTXVzdCIsIiIsIjUiLCI1IiwiNCIsIiJdLFsiTGl2ZSBhbmQgdGVzdGVkIGJ5IG91ciBpbXBsZW1lbnRhdGlvbiBkYXRlLCB3aXRoIGEgbmFtZWQgY29udGFjdCBmb3Igc2V0LXVwIiwiTXVzdCIsIiIsIjQiLCIzIiwiNCIsIiJdLFsiQSBmYWlsZWQgc3VibWlzc2lvbiBpcyBzaG93biB0byBmaW5hbmNlIHdpdGggYSByZWFzb24sIGJlZm9yZSB0aGUgR1NUIHJldHVybiIsIlNob3VsZCIsIiIsIjMiLCI1IiwiMyIsIiJdLFsiRml2ZS15ZWFyIGNvc3Q6IHN1YnNjcmlwdGlvbiwgcGVyLWludm9pY2UgZmVlcywgc2V0LXVwLCBkYXRhIG1vdmUiLCJTaG91bGQiLCI1IiwiNSIsIjMiLCIzIiwiIl0sWyJObyBjaGFuZ2UgdG8gaG93IGZpbmFuY2UgcmFpc2VzIGludm9pY2VzIGRheSB0byBkYXkiLCJTaG91bGQiLCIiLCI1IiwiMiIsIjMiLCIiXSxbIlRoZSBvdXRzaWRlIGJvb2trZWVwZXIgY2FuIHdvcmsgaW4gaXQgd2l0aCB0aGVpciBvd24gc2lnbi1pbiIsIlNob3VsZCIsIiIsIjQiLCI1IiwiMiIsIiJdLFsiQSByZXBvcnQgdGhhdCBtYXRjaGVzIHRoZSBpbnZvaWNlcyBzZW50IGFnYWluc3QgdGhlIEdTVCByZXR1cm4iLCJTaG91bGQiLCIiLCIzIiwiNCIsIjIiLCIiXSxbIkN1c3RvbWVycyBvbiBQZXBwb2wgcmVjZWl2ZSB0aGUgaW52b2ljZSBpdHNlbGYgdGhyb3VnaCB0aGUgbmV0d29yaywgbm90IG9ubHkgdGhlIHRheCBjb3B5IiwiU2hvdWxkIiwiIiwiNCIsIjUiLCIzIiwiIl0sWyJTdXBwbGllciBpbnZvaWNlcyBmcm9tIFBlcHBvbCBhcnJpdmUgaW4gdGhlIGFjY291bnRzIHdpdGhvdXQgcmV0eXBpbmciLCJTaG91bGQiLCIiLCIzIiwiNSIsIjIiLCIiXSxbIkFsbCBvdXIgZGF0YSBleHBvcnRhYmxlIGlmIHdlIGNoYW5nZSBwcm92aWRlciIsIlNob3VsZCIsIiIsIjMiLCI0IiwiNCIsIiJdLFsiSGVscCBpbiBvdXIgd29ya2luZyBob3Vycywgd2l0aCBzZXQtdXAgZ3VpZGVzIGZvciBzbWFsbCBidXNpbmVzc2VzIiwiU2hvdWxkIiwiIiwiNCIsIjQiLCIzIiwiIl0sWyJQYXltZW50IHN0YXR1cyBmcm9tIHRoZSBiYW5rIG1hdGNoZWQgdG8gaW52b2ljZXMiLCJDb3VsZCIsIiIsIjIiLCI0IiwiMSIsIiJdLFsiSW52ZW50b3J5IGFuZCBxdW90ZXMgaW4gdGhlIHNhbWUgcGFja2FnZSIsIkNvdWxkIiwiIiwiNCIsIjMiLCIxIiwiIl1dLCJ4IjpbIk9wdGlvbiBBIiwiT3B0aW9uIEIiLCJPcHRpb24gQyIsIiJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [singapore-invoicenow-solution-vendor-scoring.csv](singapore-invoicenow-solution-vendor-scoring.csv).

## What usually goes wrong

### Waiting for the letter

The tax authority has notified businesses registered before 2026 of their date, and its page says businesses are encouraged to onboard early. Providers get busy as each phase approaches. Check your own date with the authority's calculator now, and make being live by that date a Must row, so an option that cannot commit is out.

### Only testing one clean invoice

One invoice that goes through proves little. The failures come from credit notes, corrections and customers with missing details. List those cases before the trial, run them with your own data, and score the rows on what you saw rather than on a brochure.

### Changing more than you need to

Moving to a new accounting package to meet the requirement changes how finance works every day, moves years of records and retrains the bookkeeper. For a small business that may be right, but score the disruption as its own row and compare it with turning on the feature in the package you already use.

## Checked against

- [Inland Revenue Authority of Singapore: GST InvoiceNow Requirement](https://www.iras.gov.sg/taxes/goods-services-tax-(gst)/gst-invoicenow-requirement)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/singapore-invoicenow-solution-vendor-scoring/?utm_source=github&utm_campaign=singapore-invoicenow-solution-vendor-scoring). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
