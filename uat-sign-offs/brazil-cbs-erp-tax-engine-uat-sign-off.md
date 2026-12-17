# UAT sign-off for the CBS replacing PIS and Cofins in Brazil

A filled-in UAT sign-off for a distributor in Brazil changing its ERP tax engine and electronic invoices for the consumption tax reform of Lei Complementar 214/2025, under which PIS and Cofins are repealed and the CBS is charged in full from 1 January 2027: 20 test cases across sales, purchases, returns, the year-end switch and reporting, with testers by role, results, defects and the exit criteria applied.

The example is a wholesale distributor in São Paulo state that issues about 9,000 electronic invoices (NF-e) a month from one ERP. Through 2026 its invoices have carried the CBS and IBS at the test rates beside PIS and Cofins. The new tax rules ran in the ERP's test system against the tax authority's test environment, against a 95% pass rate. Eighteen cases passed, one failed and one is blocked, so the verdict is not ready. The failure is rated Critical: an invoice issued just after midnight on 1 January took the 2026 rules. It is an example of testing the change, not tax advice.

Why this project has a date: Lei Complementar 214/2025 on the Planalto site, read on 12 December 2026, sets the CBS at 0.9% and the IBS at 0.1% for 2026 in Article 346 and Article 343. For 2027 and 2028, Article 347 sets the CBS at its reference rate less 0.1 percentage point and Article 344 sets the IBS at 0.05% for the state and 0.05% for the municipality. Article 542 repeals the PIS and Cofins provisions it lists from 1 January 2027. Check the page again before you plan. This page is an example of testing the change, not tax advice.

**Not ready for sign-off. Not met: Every test case run; Pass rate at or above 95%; No open Critical or High defect. 18 passed, 1 failed, 1 blocked, 0 not run. Every test case run: 0 not run, 1 blocked. Pass rate at or above 95%: 90% passed (18 of 20). No open Critical or High defect: 1 critical, 0 high open.**

| ID | Area | Test case | Tester | Result | Defect severity | Defect status | Note | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Sales | A standard sale dated in 2027 carries the CBS and IBS at the 2027 rates and no PIS or Cofins | Tax analyst | Pass |  |  |  | OK |
| TC-02 | Sales | The CBS and IBS fields of the NF-e follow the current technical note and the invoice is authorised | Fiscal analyst | Pass |  |  |  | OK |
| TC-03 | Sales | A sale of a product with a reduced rate takes the reduced CBS and IBS for its classification code | Tax analyst | Pass |  |  |  | OK |
| TC-04 | Sales | A sale of a basic food basket product carries a zero CBS and IBS rate | Tax analyst | Pass |  |  |  | OK |
| TC-05 | Sales | An export sale carries no CBS or IBS and the export is recorded | Fiscal analyst | Pass |  |  |  | OK |
| TC-06 | Sales | A sale to a customer in another state shows the IBS for the place of destination | Fiscal analyst | Pass |  |  |  | OK |
| TC-07 | Purchases | CBS on a supplier's invoice is recorded as a credit when the invoice is booked | Accounts payable analyst | Pass |  |  |  | OK |
| TC-08 | Purchases | An invoice from a supplier in the Simples Nacional regime gives the credit the supplier's invoice shows | Accounts payable analyst | Pass |  |  |  | OK |
| TC-09 | Purchases | A purchase invoice dated in 2026 and booked in 2027 keeps the 2026 treatment | Accounts payable analyst | Pass |  |  |  | OK |
| TC-10 | Returns | A customer's return in 2027 of goods sold in 2026 reverses PIS and Cofins, not CBS at the full rate | Tax analyst | Pass |  |  |  | OK |
| TC-11 | Returns | A credit note in 2027 for a 2027 sale reverses the CBS and IBS of the original invoice | Fiscal analyst | Pass |  |  |  | OK |
| TC-12 | Year end | An invoice issued at 00:05 on 1 January takes the 2027 rules | Fiscal analyst | Fail | Critical | Open | The tax rule switch reads the date the order was entered, not the invoice date | OK |
| TC-13 | Year end | Orders entered in December and invoiced in January are recalculated on invoicing | Billing supervisor | Pass |  |  |  | OK |
| TC-14 | Year end | The tax rate table for 2027 is loaded and dated from 1 January | ERP analyst | Blocked |  |  | Waiting on the ERP supplier's tax table update | OK |
| TC-15 | Pricing | Price lists show prices with the new taxes, and the margin report matches | Commercial controller | Pass |  |  |  | OK |
| TC-16 | Reporting | The monthly CBS position from the ERP matches the sum of authorised invoices | Tax manager | Pass |  |  |  | OK |
| TC-17 | Reporting | No PIS or Cofins is calculated on any document dated in 2027 | Tax manager | Pass |  |  |  | OK |
| TC-18 | Ledger | CBS and IBS post to their own ledger accounts, apart from the old PIS and Cofins accounts | Financial controller | Pass |  |  |  | OK |
| TC-19 | Operations | The billing team's first-day checklist names who checks that invoices are being authorised | Billing supervisor | Pass |  |  |  | OK |
| TC-20 | Operations | A rejected invoice shows the authority's reason in the ERP and is not counted as issued | Billing supervisor | Pass |  |  |  | OK |

[Open these rows in the free UAT sign-off builder](https://masterinvictus.com/products/uat-sign-off-builder/?utm_source=github&utm_campaign=brazil-cbs-erp-tax-engine-uat-sign-off#log=v1.eyJrIjoidWF0IiwicCI6IkNCUyBFUlAgdGF4IGVuZ2luZSBjaGFuZ2UiLCJyIjpbWyJTYWxlcyIsIkEgc3RhbmRhcmQgc2FsZSBkYXRlZCBpbiAyMDI3IGNhcnJpZXMgdGhlIENCUyBhbmQgSUJTIGF0IHRoZSAyMDI3IHJhdGVzIGFuZCBubyBQSVMgb3IgQ29maW5zIiwiVGF4IGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJTYWxlcyIsIlRoZSBDQlMgYW5kIElCUyBmaWVsZHMgb2YgdGhlIE5GLWUgZm9sbG93IHRoZSBjdXJyZW50IHRlY2huaWNhbCBub3RlIGFuZCB0aGUgaW52b2ljZSBpcyBhdXRob3Jpc2VkIiwiRmlzY2FsIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJTYWxlcyIsIkEgc2FsZSBvZiBhIHByb2R1Y3Qgd2l0aCBhIHJlZHVjZWQgcmF0ZSB0YWtlcyB0aGUgcmVkdWNlZCBDQlMgYW5kIElCUyBmb3IgaXRzIGNsYXNzaWZpY2F0aW9uIGNvZGUiLCJUYXggYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIlNhbGVzIiwiQSBzYWxlIG9mIGEgYmFzaWMgZm9vZCBiYXNrZXQgcHJvZHVjdCBjYXJyaWVzIGEgemVybyBDQlMgYW5kIElCUyByYXRlIiwiVGF4IGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJTYWxlcyIsIkFuIGV4cG9ydCBzYWxlIGNhcnJpZXMgbm8gQ0JTIG9yIElCUyBhbmQgdGhlIGV4cG9ydCBpcyByZWNvcmRlZCIsIkZpc2NhbCBhbmFseXN0IiwiUGFzcyIsIiIsIiIsIiJdLFsiU2FsZXMiLCJBIHNhbGUgdG8gYSBjdXN0b21lciBpbiBhbm90aGVyIHN0YXRlIHNob3dzIHRoZSBJQlMgZm9yIHRoZSBwbGFjZSBvZiBkZXN0aW5hdGlvbiIsIkZpc2NhbCBhbmFseXN0IiwiUGFzcyIsIiIsIiIsIiJdLFsiUHVyY2hhc2VzIiwiQ0JTIG9uIGEgc3VwcGxpZXIncyBpbnZvaWNlIGlzIHJlY29yZGVkIGFzIGEgY3JlZGl0IHdoZW4gdGhlIGludm9pY2UgaXMgYm9va2VkIiwiQWNjb3VudHMgcGF5YWJsZSBhbmFseXN0IiwiUGFzcyIsIiIsIiIsIiJdLFsiUHVyY2hhc2VzIiwiQW4gaW52b2ljZSBmcm9tIGEgc3VwcGxpZXIgaW4gdGhlIFNpbXBsZXMgTmFjaW9uYWwgcmVnaW1lIGdpdmVzIHRoZSBjcmVkaXQgdGhlIHN1cHBsaWVyJ3MgaW52b2ljZSBzaG93cyIsIkFjY291bnRzIHBheWFibGUgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIlB1cmNoYXNlcyIsIkEgcHVyY2hhc2UgaW52b2ljZSBkYXRlZCBpbiAyMDI2IGFuZCBib29rZWQgaW4gMjAyNyBrZWVwcyB0aGUgMjAyNiB0cmVhdG1lbnQiLCJBY2NvdW50cyBwYXlhYmxlIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZXR1cm5zIiwiQSBjdXN0b21lcidzIHJldHVybiBpbiAyMDI3IG9mIGdvb2RzIHNvbGQgaW4gMjAyNiByZXZlcnNlcyBQSVMgYW5kIENvZmlucywgbm90IENCUyBhdCB0aGUgZnVsbCByYXRlIiwiVGF4IGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZXR1cm5zIiwiQSBjcmVkaXQgbm90ZSBpbiAyMDI3IGZvciBhIDIwMjcgc2FsZSByZXZlcnNlcyB0aGUgQ0JTIGFuZCBJQlMgb2YgdGhlIG9yaWdpbmFsIGludm9pY2UiLCJGaXNjYWwgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIlllYXIgZW5kIiwiQW4gaW52b2ljZSBpc3N1ZWQgYXQgMDA6MDUgb24gMSBKYW51YXJ5IHRha2VzIHRoZSAyMDI3IHJ1bGVzIiwiRmlzY2FsIGFuYWx5c3QiLCJGYWlsIiwiQ3JpdGljYWwiLCJPcGVuIiwiVGhlIHRheCBydWxlIHN3aXRjaCByZWFkcyB0aGUgZGF0ZSB0aGUgb3JkZXIgd2FzIGVudGVyZWQsIG5vdCB0aGUgaW52b2ljZSBkYXRlIl0sWyJZZWFyIGVuZCIsIk9yZGVycyBlbnRlcmVkIGluIERlY2VtYmVyIGFuZCBpbnZvaWNlZCBpbiBKYW51YXJ5IGFyZSByZWNhbGN1bGF0ZWQgb24gaW52b2ljaW5nIiwiQmlsbGluZyBzdXBlcnZpc29yIiwiUGFzcyIsIiIsIiIsIiJdLFsiWWVhciBlbmQiLCJUaGUgdGF4IHJhdGUgdGFibGUgZm9yIDIwMjcgaXMgbG9hZGVkIGFuZCBkYXRlZCBmcm9tIDEgSmFudWFyeSIsIkVSUCBhbmFseXN0IiwiQmxvY2tlZCIsIiIsIiIsIldhaXRpbmcgb24gdGhlIEVSUCBzdXBwbGllcidzIHRheCB0YWJsZSB1cGRhdGUiXSxbIlByaWNpbmciLCJQcmljZSBsaXN0cyBzaG93IHByaWNlcyB3aXRoIHRoZSBuZXcgdGF4ZXMsIGFuZCB0aGUgbWFyZ2luIHJlcG9ydCBtYXRjaGVzIiwiQ29tbWVyY2lhbCBjb250cm9sbGVyIiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVwb3J0aW5nIiwiVGhlIG1vbnRobHkgQ0JTIHBvc2l0aW9uIGZyb20gdGhlIEVSUCBtYXRjaGVzIHRoZSBzdW0gb2YgYXV0aG9yaXNlZCBpbnZvaWNlcyIsIlRheCBtYW5hZ2VyIiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVwb3J0aW5nIiwiTm8gUElTIG9yIENvZmlucyBpcyBjYWxjdWxhdGVkIG9uIGFueSBkb2N1bWVudCBkYXRlZCBpbiAyMDI3IiwiVGF4IG1hbmFnZXIiLCJQYXNzIiwiIiwiIiwiIl0sWyJMZWRnZXIiLCJDQlMgYW5kIElCUyBwb3N0IHRvIHRoZWlyIG93biBsZWRnZXIgYWNjb3VudHMsIGFwYXJ0IGZyb20gdGhlIG9sZCBQSVMgYW5kIENvZmlucyBhY2NvdW50cyIsIkZpbmFuY2lhbCBjb250cm9sbGVyIiwiUGFzcyIsIiIsIiIsIiJdLFsiT3BlcmF0aW9ucyIsIlRoZSBiaWxsaW5nIHRlYW0ncyBmaXJzdC1kYXkgY2hlY2tsaXN0IG5hbWVzIHdobyBjaGVja3MgdGhhdCBpbnZvaWNlcyBhcmUgYmVpbmcgYXV0aG9yaXNlZCIsIkJpbGxpbmcgc3VwZXJ2aXNvciIsIlBhc3MiLCIiLCIiLCIiXSxbIk9wZXJhdGlvbnMiLCJBIHJlamVjdGVkIGludm9pY2Ugc2hvd3MgdGhlIGF1dGhvcml0eSdzIHJlYXNvbiBpbiB0aGUgRVJQIGFuZCBpcyBub3QgY291bnRlZCBhcyBpc3N1ZWQiLCJCaWxsaW5nIHN1cGVydmlzb3IiLCJQYXNzIiwiIiwiIiwiIl1dLCJ4IjpbIjk1Il19) to change them and export your own copy. The same rows as a spreadsheet: [brazil-cbs-erp-tax-engine-uat-sign-off.csv](brazil-cbs-erp-tax-engine-uat-sign-off.csv).

## What usually goes wrong

### The switch is tested on dates, not on documents

The rules change at midnight, but an ERP holds several dates on each document: when the order was entered, when it was invoiced, when it was booked. A tax engine that reads the wrong one sends the first invoices of January out under the old rules. Test invoices issued on both sides of midnight, from orders entered in December, and rate a wrong tax on live invoices as Critical, as here.

### Returns of old sales are forgotten

Goods sold in 2026 come back in 2027, and the return must undo the taxes that were charged then, not the ones charged now. A tax engine that applies today's rules to every return reverses the wrong tax. Write test cases for returns and credit notes on sales from both years, with real invoice numbers.

### The rate table is left to the supplier

The tax engine is only as right as the table it reads. If the ERP supplier ships the 2027 table late, the test runs on a placeholder and passes. Keep the case blocked until the real table is loaded, agree the supplier's date in writing, and plan a check of the first day's invoices by the tax team.

## Checked against

- [Planalto: Lei Complementar 214, de 16 de janeiro de 2025](https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp214.htm)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/brazil-cbs-erp-tax-engine-uat-sign-off/?utm_source=github&utm_campaign=brazil-cbs-erp-tax-engine-uat-sign-off). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
