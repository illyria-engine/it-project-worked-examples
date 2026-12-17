# Hypercare tracker for the first two weeks after an ERP go-live

A filled-in hypercare tracker for the first two weeks after an ERP go-live: 20 issues as they were raised day by day, each with an area, a priority, an owner role and a status, and the exit check as it stands on day 12.

The example went live on Monday 1 February 2027 and is read on Friday 12 February. The exit rule is the builder's: no open P1 or P2, none raised in the last five days, and every open item owned. On day 12 none of the three is met, and the log shows why.

**Day 12 after go-live. 7 open (0 P1, 2 P2, 3 P3, 2 P4), 1 overdue. Not ready to exit hypercare. Not met: No open P1 or P2; No P1 or P2 raised in the last 5 days; Every open item has an owner. No open P1 or P2: 0 P1, 2 P2 open. No P1 or P2 raised in the last 5 days: last raised 2027-02-09, 3 days ago. Every open item has an owner: 1 without an owner.**

| ID | Raised | Issue | Area | Priority | Owner | Status | Resolved | Age (days) | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HC-01 | 2027-02-01 | Forty users cannot sign in: roles from the last wave were not assigned | Access | P1 | Security lead | Resolved | 2027-02-01 |  | OK |
| HC-02 | 2027-02-01 | Pick lists do not print at the second warehouse | Warehouse | P1 | Infrastructure lead | Resolved | 2027-02-01 |  | OK |
| HC-03 | 2027-02-01 | Customers on contract prices get the list price on new orders | Sales | P1 | Pricing lead | Resolved | 2027-02-02 |  | OK |
| HC-04 | 2027-02-01 | Handheld scanners time out on goods receipt | Warehouse | P2 | Infrastructure lead | Resolved | 2027-02-03 |  | OK |
| HC-05 | 2027-02-02 | Orders from trading partners arrive but are not created: item cross-references missing | Interfaces | P2 | Integration lead | Resolved | 2027-02-04 |  | OK |
| HC-06 | 2027-02-02 | Purchase approvals go to the requester's former manager | Purchasing | P2 | Security lead | Resolved | 2027-02-05 |  | OK |
| HC-07 | 2027-02-02 | Invoice layout leaves out the customer's purchase order number | Billing | P3 | Finance lead | Resolved | 2027-02-08 |  | OK |
| HC-08 | 2027-02-03 | The bank rejects the first payment file: one field in the wrong format | Finance | P1 | Treasury lead | Resolved | 2027-02-04 |  | OK |
| HC-09 | 2027-02-03 | Consignment stock shows in the wrong location | Warehouse | P2 | Data lead | Resolved | 2027-02-08 |  | OK |
| HC-10 | 2027-02-03 | The open orders report takes several minutes to run | Reports | P3 | Reporting lead | Workaround |  | 9 | OK |
| HC-11 | 2027-02-04 | Bank statement import leaves most lines unmatched | Finance | P2 | Finance lead | Workaround |  | 8 | Overdue: P2 target is 3 days |
| HC-12 | 2027-02-04 | Unit of measure wrong on 60 migrated items | Data | P2 | Data lead | Resolved | 2027-02-09 |  | OK |
| HC-13 | 2027-02-05 | Tax code missing on invoices for services sold abroad | Finance | P2 | Finance lead | Resolved | 2027-02-09 |  | OK |
| HC-14 | 2027-02-05 | Users ask how to correct a posted goods receipt | Training | P4 | Change lead | Resolved | 2027-02-08 |  | OK |
| HC-15 | 2027-02-08 | Credit check blocks orders: migrated open items are counted twice | Sales | P1 | Finance lead | Resolved | 2027-02-09 |  | OK |
| HC-16 | 2027-02-08 | Remittance emails go to suppliers' old contact addresses | Finance | P3 | Data lead | Open |  | 4 | OK |
| HC-17 | 2027-02-09 | The accrual job fails in the first trial run for month end | Finance | P2 | Finance lead | Open |  | 3 | OK |
| HC-18 | 2027-02-09 | Dashboard totals differ from the ledger because they refresh at different times | Reports | P3 | Reporting lead | Open |  | 3 | OK |
| HC-19 | 2027-02-10 | Request for a new field on the order screen | Sales | P4 | Product owner | Open |  | 2 | OK |
| HC-20 | 2027-02-11 | Reason codes for returns are missing from the list | Sales | P4 |  | Open |  | 1 | No owner |

[Open these rows in the free Hypercare tracker](https://masterinvictus.com/products/hypercare-tracker/?utm_source=github&utm_campaign=erp-go-live-hypercare-tracker#log=v1.eyJrIjoiaHlwZXJjYXJlIiwicCI6IkVSUCBnby1saXZlIiwiciI6W1siMjAyNy0wMi0wMSIsIkZvcnR5IHVzZXJzIGNhbm5vdCBzaWduIGluOiByb2xlcyBmcm9tIHRoZSBsYXN0IHdhdmUgd2VyZSBub3QgYXNzaWduZWQiLCJBY2Nlc3MiLCJQMSIsIlNlY3VyaXR5IGxlYWQiLCJSZXNvbHZlZCIsIjIwMjctMDItMDEiXSxbIjIwMjctMDItMDEiLCJQaWNrIGxpc3RzIGRvIG5vdCBwcmludCBhdCB0aGUgc2Vjb25kIHdhcmVob3VzZSIsIldhcmVob3VzZSIsIlAxIiwiSW5mcmFzdHJ1Y3R1cmUgbGVhZCIsIlJlc29sdmVkIiwiMjAyNy0wMi0wMSJdLFsiMjAyNy0wMi0wMSIsIkN1c3RvbWVycyBvbiBjb250cmFjdCBwcmljZXMgZ2V0IHRoZSBsaXN0IHByaWNlIG9uIG5ldyBvcmRlcnMiLCJTYWxlcyIsIlAxIiwiUHJpY2luZyBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTAyLTAyIl0sWyIyMDI3LTAyLTAxIiwiSGFuZGhlbGQgc2Nhbm5lcnMgdGltZSBvdXQgb24gZ29vZHMgcmVjZWlwdCIsIldhcmVob3VzZSIsIlAyIiwiSW5mcmFzdHJ1Y3R1cmUgbGVhZCIsIlJlc29sdmVkIiwiMjAyNy0wMi0wMyJdLFsiMjAyNy0wMi0wMiIsIk9yZGVycyBmcm9tIHRyYWRpbmcgcGFydG5lcnMgYXJyaXZlIGJ1dCBhcmUgbm90IGNyZWF0ZWQ6IGl0ZW0gY3Jvc3MtcmVmZXJlbmNlcyBtaXNzaW5nIiwiSW50ZXJmYWNlcyIsIlAyIiwiSW50ZWdyYXRpb24gbGVhZCIsIlJlc29sdmVkIiwiMjAyNy0wMi0wNCJdLFsiMjAyNy0wMi0wMiIsIlB1cmNoYXNlIGFwcHJvdmFscyBnbyB0byB0aGUgcmVxdWVzdGVyJ3MgZm9ybWVyIG1hbmFnZXIiLCJQdXJjaGFzaW5nIiwiUDIiLCJTZWN1cml0eSBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTAyLTA1Il0sWyIyMDI3LTAyLTAyIiwiSW52b2ljZSBsYXlvdXQgbGVhdmVzIG91dCB0aGUgY3VzdG9tZXIncyBwdXJjaGFzZSBvcmRlciBudW1iZXIiLCJCaWxsaW5nIiwiUDMiLCJGaW5hbmNlIGxlYWQiLCJSZXNvbHZlZCIsIjIwMjctMDItMDgiXSxbIjIwMjctMDItMDMiLCJUaGUgYmFuayByZWplY3RzIHRoZSBmaXJzdCBwYXltZW50IGZpbGU6IG9uZSBmaWVsZCBpbiB0aGUgd3JvbmcgZm9ybWF0IiwiRmluYW5jZSIsIlAxIiwiVHJlYXN1cnkgbGVhZCIsIlJlc29sdmVkIiwiMjAyNy0wMi0wNCJdLFsiMjAyNy0wMi0wMyIsIkNvbnNpZ25tZW50IHN0b2NrIHNob3dzIGluIHRoZSB3cm9uZyBsb2NhdGlvbiIsIldhcmVob3VzZSIsIlAyIiwiRGF0YSBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTAyLTA4Il0sWyIyMDI3LTAyLTAzIiwiVGhlIG9wZW4gb3JkZXJzIHJlcG9ydCB0YWtlcyBzZXZlcmFsIG1pbnV0ZXMgdG8gcnVuIiwiUmVwb3J0cyIsIlAzIiwiUmVwb3J0aW5nIGxlYWQiLCJXb3JrYXJvdW5kIiwiIl0sWyIyMDI3LTAyLTA0IiwiQmFuayBzdGF0ZW1lbnQgaW1wb3J0IGxlYXZlcyBtb3N0IGxpbmVzIHVubWF0Y2hlZCIsIkZpbmFuY2UiLCJQMiIsIkZpbmFuY2UgbGVhZCIsIldvcmthcm91bmQiLCIiXSxbIjIwMjctMDItMDQiLCJVbml0IG9mIG1lYXN1cmUgd3Jvbmcgb24gNjAgbWlncmF0ZWQgaXRlbXMiLCJEYXRhIiwiUDIiLCJEYXRhIGxlYWQiLCJSZXNvbHZlZCIsIjIwMjctMDItMDkiXSxbIjIwMjctMDItMDUiLCJUYXggY29kZSBtaXNzaW5nIG9uIGludm9pY2VzIGZvciBzZXJ2aWNlcyBzb2xkIGFicm9hZCIsIkZpbmFuY2UiLCJQMiIsIkZpbmFuY2UgbGVhZCIsIlJlc29sdmVkIiwiMjAyNy0wMi0wOSJdLFsiMjAyNy0wMi0wNSIsIlVzZXJzIGFzayBob3cgdG8gY29ycmVjdCBhIHBvc3RlZCBnb29kcyByZWNlaXB0IiwiVHJhaW5pbmciLCJQNCIsIkNoYW5nZSBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTAyLTA4Il0sWyIyMDI3LTAyLTA4IiwiQ3JlZGl0IGNoZWNrIGJsb2NrcyBvcmRlcnM6IG1pZ3JhdGVkIG9wZW4gaXRlbXMgYXJlIGNvdW50ZWQgdHdpY2UiLCJTYWxlcyIsIlAxIiwiRmluYW5jZSBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTAyLTA5Il0sWyIyMDI3LTAyLTA4IiwiUmVtaXR0YW5jZSBlbWFpbHMgZ28gdG8gc3VwcGxpZXJzJyBvbGQgY29udGFjdCBhZGRyZXNzZXMiLCJGaW5hbmNlIiwiUDMiLCJEYXRhIGxlYWQiLCJPcGVuIiwiIl0sWyIyMDI3LTAyLTA5IiwiVGhlIGFjY3J1YWwgam9iIGZhaWxzIGluIHRoZSBmaXJzdCB0cmlhbCBydW4gZm9yIG1vbnRoIGVuZCIsIkZpbmFuY2UiLCJQMiIsIkZpbmFuY2UgbGVhZCIsIk9wZW4iLCIiXSxbIjIwMjctMDItMDkiLCJEYXNoYm9hcmQgdG90YWxzIGRpZmZlciBmcm9tIHRoZSBsZWRnZXIgYmVjYXVzZSB0aGV5IHJlZnJlc2ggYXQgZGlmZmVyZW50IHRpbWVzIiwiUmVwb3J0cyIsIlAzIiwiUmVwb3J0aW5nIGxlYWQiLCJPcGVuIiwiIl0sWyIyMDI3LTAyLTEwIiwiUmVxdWVzdCBmb3IgYSBuZXcgZmllbGQgb24gdGhlIG9yZGVyIHNjcmVlbiIsIlNhbGVzIiwiUDQiLCJQcm9kdWN0IG93bmVyIiwiT3BlbiIsIiJdLFsiMjAyNy0wMi0xMSIsIlJlYXNvbiBjb2RlcyBmb3IgcmV0dXJucyBhcmUgbWlzc2luZyBmcm9tIHRoZSBsaXN0IiwiU2FsZXMiLCJQNCIsIiIsIk9wZW4iLCIiXV0sIngiOlsiMjAyNy0wMi0wMSIsIjIwMjctMDItMTIiLCI1Il19) to change them and export your own copy. The same rows as a spreadsheet: [erp-go-live-hypercare-tracker.csv](erp-go-live-hypercare-tracker.csv).

## What usually goes wrong

### A workaround is counted as a fix

The bank statement import (HC-11) has had a workaround since day 4: the finance team matches lines by hand. It is still open, it is a P2, and it is five days past its target. If workarounds close tickets, hypercare ends on time and the support team inherits a system that needs manual effort every day.

### The second wave arrives when the room has emptied

Day-one issues are about access, printing and prices. The second wave comes with the first payment run, the first bank reconciliation and the first month-end, which is why new P1 and P2 items appear here in week two. Keep the project team in place until the first period close is done, whatever the calendar said.

### Requests for change fill the issue log

HC-19 is a request for a new field. Nothing is broken, so it belongs in the change log to wait its turn. If every wish is logged as an issue, the count never falls, the exit check never passes, and the people fixing real breaks are pulled into design discussions.

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/erp-go-live-hypercare-tracker/?utm_source=github&utm_campaign=erp-go-live-hypercare-tracker). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
