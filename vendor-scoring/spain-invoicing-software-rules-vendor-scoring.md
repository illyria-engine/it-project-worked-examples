# Vendor scoring matrix for Spain's invoicing software rules

A filled-in vendor scoring matrix for choosing the billing software that meets Spain's invoicing software rules (SIF, VERI*FACTU): 16 requirements marked Must, Should or Could, three options scored from 0 to 5, weighted totals and a rank, with one option knocked out by a Must.

The three options are invented and stand for the billing module of the company's current ERP supplier, a general-purpose invoicing product from another vendor, and a low-cost cloud invoicing service built for small firms. The company is a distributor with two legal entities in Spain, about 9,000 invoices a month and a finance team of six. Must counts 5, Should 3 and Could 1; three-year cost is a Should weighted 5. The matrix asks each supplier to show how its product meets the requirements; it does not say what the law requires of your company, which your adviser reads from the regulation.

Why this project has a date: the Agencia Tributaria's notice on the extended adaptation period, read on 12 December 2026 (page updated 10 December 2026), says taxpayers must have their invoicing systems adapted before 6 October 2028, following Real Decreto-ley 43/2026 of 24 November. The earlier dates were January 1 and July 1, 2027. Check the page again before you plan.

**Option A leads with 74.8%, 8 points ahead of Option B. Option C fails a Must.**

| # | Requirement | Priority | Weight | Option A | Option B | Option C |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | The supplier states in writing that the product meets the Spanish regulation on invoicing systems, and names the version that does | Must | 5 | 4 | 4 | 3 |
| 2 | Each invoice record is created at the moment the invoice is issued and cannot be changed or deleted afterwards without a trace | Must | 5 | 4 | 4 | 4 |
| 3 | Records are chained so that a missing or altered record can be detected | Must | 5 | 4 | 3 | 4 |
| 4 | Invoices carry the QR code and the wording the rules ask for, and it prints and reads on our own invoice layouts | Must | 5 | 4 | 4 | 3 |
| 5 | Records can be sent to the tax agency as the rules describe, or kept and produced on request, and we can switch between the two | Must | 5 | 4 | 2 | 0 |
| 6 | Corrections, credit notes and cancellations are recorded as new records and keep a link to the invoice they correct | Must | 5 | 4 | 4 | 3 |
| 7 | An event log records what the system did, with dates, and cannot be edited by our own users | Must | 5 | 3 | 4 | 3 |
| 8 | Both of our legal entities, each with its own tax number, series and settings, run on one installation | Must | 5 | 5 | 2 | 2 |
| 9 | Invoices from our webshop, our ERP and manual entry all pass through the same recording step | Should | 3 | 4 | 2 | 2 |
| 10 | Sending errors are shown to the finance team with the invoice and the reason, and can be retried without issuing a second invoice | Should | 3 | 3 | 4 | 3 |
| 11 | Test mode against the tax agency's test service, so we can rehearse before the date | Should | 3 | 4 | 4 | 3 |
| 12 | Three-year cost: licences or usage, the move itself, changes to our invoice layouts, testing, training | Should | 5 | 2 | 3 | 5 |
| 13 | Existing customers, tax rates, series and open invoices move across with a reconciliation we can check | Should | 3 | 4 | 3 | 3 |
| 14 | Finance staff can learn it in a month, with training and support in Spanish | Should | 3 | 3 | 4 | 4 |
| 15 | Exports of invoice records and the event log in a form our auditors and our adviser can read | Could | 1 | 4 | 3 | 2 |
| 16 | Notice from the supplier when the rules or the tax agency's technical specification change | Could | 1 | 4 | 3 | 2 |
|  | Weighted score |  |  | 74.8% | 66.8% | 59.4% |
|  | Rank |  |  | 1 | 2 | 3 (fails a Must) |

[Open these rows in the free Vendor scoring matrix builder](https://masterinvictus.com/products/vendor-scoring-builder/?utm_source=github&utm_campaign=spain-invoicing-software-rules-vendor-scoring#log=v1.eyJrIjoidmVuZG9yIiwicCI6IlNwYWluIGludm9pY2luZyBzb2Z0d2FyZSByZXBsYWNlbWVudCIsInIiOltbIlRoZSBzdXBwbGllciBzdGF0ZXMgaW4gd3JpdGluZyB0aGF0IHRoZSBwcm9kdWN0IG1lZXRzIHRoZSBTcGFuaXNoIHJlZ3VsYXRpb24gb24gaW52b2ljaW5nIHN5c3RlbXMsIGFuZCBuYW1lcyB0aGUgdmVyc2lvbiB0aGF0IGRvZXMiLCJNdXN0IiwiIiwiNCIsIjQiLCIzIiwiIl0sWyJFYWNoIGludm9pY2UgcmVjb3JkIGlzIGNyZWF0ZWQgYXQgdGhlIG1vbWVudCB0aGUgaW52b2ljZSBpcyBpc3N1ZWQgYW5kIGNhbm5vdCBiZSBjaGFuZ2VkIG9yIGRlbGV0ZWQgYWZ0ZXJ3YXJkcyB3aXRob3V0IGEgdHJhY2UiLCJNdXN0IiwiIiwiNCIsIjQiLCI0IiwiIl0sWyJSZWNvcmRzIGFyZSBjaGFpbmVkIHNvIHRoYXQgYSBtaXNzaW5nIG9yIGFsdGVyZWQgcmVjb3JkIGNhbiBiZSBkZXRlY3RlZCIsIk11c3QiLCIiLCI0IiwiMyIsIjQiLCIiXSxbIkludm9pY2VzIGNhcnJ5IHRoZSBRUiBjb2RlIGFuZCB0aGUgd29yZGluZyB0aGUgcnVsZXMgYXNrIGZvciwgYW5kIGl0IHByaW50cyBhbmQgcmVhZHMgb24gb3VyIG93biBpbnZvaWNlIGxheW91dHMiLCJNdXN0IiwiIiwiNCIsIjQiLCIzIiwiIl0sWyJSZWNvcmRzIGNhbiBiZSBzZW50IHRvIHRoZSB0YXggYWdlbmN5IGFzIHRoZSBydWxlcyBkZXNjcmliZSwgb3Iga2VwdCBhbmQgcHJvZHVjZWQgb24gcmVxdWVzdCwgYW5kIHdlIGNhbiBzd2l0Y2ggYmV0d2VlbiB0aGUgdHdvIiwiTXVzdCIsIiIsIjQiLCIyIiwiMCIsIiJdLFsiQ29ycmVjdGlvbnMsIGNyZWRpdCBub3RlcyBhbmQgY2FuY2VsbGF0aW9ucyBhcmUgcmVjb3JkZWQgYXMgbmV3IHJlY29yZHMgYW5kIGtlZXAgYSBsaW5rIHRvIHRoZSBpbnZvaWNlIHRoZXkgY29ycmVjdCIsIk11c3QiLCIiLCI0IiwiNCIsIjMiLCIiXSxbIkFuIGV2ZW50IGxvZyByZWNvcmRzIHdoYXQgdGhlIHN5c3RlbSBkaWQsIHdpdGggZGF0ZXMsIGFuZCBjYW5ub3QgYmUgZWRpdGVkIGJ5IG91ciBvd24gdXNlcnMiLCJNdXN0IiwiIiwiMyIsIjQiLCIzIiwiIl0sWyJCb3RoIG9mIG91ciBsZWdhbCBlbnRpdGllcywgZWFjaCB3aXRoIGl0cyBvd24gdGF4IG51bWJlciwgc2VyaWVzIGFuZCBzZXR0aW5ncywgcnVuIG9uIG9uZSBpbnN0YWxsYXRpb24iLCJNdXN0IiwiIiwiNSIsIjIiLCIyIiwiIl0sWyJJbnZvaWNlcyBmcm9tIG91ciB3ZWJzaG9wLCBvdXIgRVJQIGFuZCBtYW51YWwgZW50cnkgYWxsIHBhc3MgdGhyb3VnaCB0aGUgc2FtZSByZWNvcmRpbmcgc3RlcCIsIlNob3VsZCIsIiIsIjQiLCIyIiwiMiIsIiJdLFsiU2VuZGluZyBlcnJvcnMgYXJlIHNob3duIHRvIHRoZSBmaW5hbmNlIHRlYW0gd2l0aCB0aGUgaW52b2ljZSBhbmQgdGhlIHJlYXNvbiwgYW5kIGNhbiBiZSByZXRyaWVkIHdpdGhvdXQgaXNzdWluZyBhIHNlY29uZCBpbnZvaWNlIiwiU2hvdWxkIiwiIiwiMyIsIjQiLCIzIiwiIl0sWyJUZXN0IG1vZGUgYWdhaW5zdCB0aGUgdGF4IGFnZW5jeSdzIHRlc3Qgc2VydmljZSwgc28gd2UgY2FuIHJlaGVhcnNlIGJlZm9yZSB0aGUgZGF0ZSIsIlNob3VsZCIsIiIsIjQiLCI0IiwiMyIsIiJdLFsiVGhyZWUteWVhciBjb3N0OiBsaWNlbmNlcyBvciB1c2FnZSwgdGhlIG1vdmUgaXRzZWxmLCBjaGFuZ2VzIHRvIG91ciBpbnZvaWNlIGxheW91dHMsIHRlc3RpbmcsIHRyYWluaW5nIiwiU2hvdWxkIiwiNSIsIjIiLCIzIiwiNSIsIiJdLFsiRXhpc3RpbmcgY3VzdG9tZXJzLCB0YXggcmF0ZXMsIHNlcmllcyBhbmQgb3BlbiBpbnZvaWNlcyBtb3ZlIGFjcm9zcyB3aXRoIGEgcmVjb25jaWxpYXRpb24gd2UgY2FuIGNoZWNrIiwiU2hvdWxkIiwiIiwiNCIsIjMiLCIzIiwiIl0sWyJGaW5hbmNlIHN0YWZmIGNhbiBsZWFybiBpdCBpbiBhIG1vbnRoLCB3aXRoIHRyYWluaW5nIGFuZCBzdXBwb3J0IGluIFNwYW5pc2giLCJTaG91bGQiLCIiLCIzIiwiNCIsIjQiLCIiXSxbIkV4cG9ydHMgb2YgaW52b2ljZSByZWNvcmRzIGFuZCB0aGUgZXZlbnQgbG9nIGluIGEgZm9ybSBvdXIgYXVkaXRvcnMgYW5kIG91ciBhZHZpc2VyIGNhbiByZWFkIiwiQ291bGQiLCIiLCI0IiwiMyIsIjIiLCIiXSxbIk5vdGljZSBmcm9tIHRoZSBzdXBwbGllciB3aGVuIHRoZSBydWxlcyBvciB0aGUgdGF4IGFnZW5jeSdzIHRlY2huaWNhbCBzcGVjaWZpY2F0aW9uIGNoYW5nZSIsIkNvdWxkIiwiIiwiNCIsIjMiLCIyIiwiIl1dLCJ4IjpbIk9wdGlvbiBBIiwiT3B0aW9uIEIiLCJPcHRpb24gQyIsIiJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [spain-invoicing-software-rules-vendor-scoring.csv](spain-invoicing-software-rules-vendor-scoring.csv).

## What usually goes wrong

### The date is treated as settled

The 6 October 2028 date was set by a decree-law of 24 November 2026, and a decree-law has to be confirmed by Congress, so it can change again. Earlier dates were January and July 2027. Plan the project to finish well before 6 October 2028 instead of on it, and read the tax agency's page again before each step.

### Every supplier says it is compliant

A sales page that says a product is ready for the rules proves little. Ask each supplier for the written statement, the version it covers, the date of its last update for the tax agency's technical specification and a test you can run yourself: issue, correct and cancel an invoice, then read the records and the event log. Score what you saw, not what was promised.

### Only the invoicing screen is checked

Invoices also come from the webshop, from a point-of-sale system, from a subscription run and from files someone uploads. Any of them that bypasses the recording step leaves a gap. List every place an invoice is created, route each through the new software, and test the odd ones: part payments, rectified invoices and invoices issued on behalf of someone else.

## Checked against

- [Agencia Tributaria: notice on the extension of the adaptation period for invoicing systems](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/nota-informativa-ampliacion-plazo-adaptacion-facturacion.html)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/spain-invoicing-software-rules-vendor-scoring/?utm_source=github&utm_campaign=spain-invoicing-software-rules-vendor-scoring). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
