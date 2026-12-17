# Hypercare tracker for the weeks after an S/4HANA conversion

A filled-in hypercare tracker for the first thirty days after an SAP S/4HANA system conversion: 20 issues as they were raised, each with an area, a priority, an owner role and a status, and the exit check as it stands in the middle of the first month-end close.

The example went live on Monday 7 June 2027 and is read on Tuesday 6 July. The log has two waves. The first week brings what every conversion brings: missing roles, changed screens, custom programs that read tables which changed. Then it goes quiet, and the first month-end close starts a second wave. The exit rule is the builder's: no open P1 or P2, none raised in the last five days, and every open item owned.

Why this project has a date: SAP has said mainstream maintenance for SAP Business Suite 7, which includes SAP ERP 6.0, ends on 31 December 2027, with optional extended maintenance to the end of 2030. Check SAP's own pages for the terms that apply to your system.

**Day 30 after go-live. 6 open (0 P1, 1 P2, 2 P3, 3 P4), 2 overdue. Not ready to exit hypercare. Not met: No open P1 or P2; No P1 or P2 raised in the last 5 days. No open P1 or P2: 0 P1, 1 P2 open. No P1 or P2 raised in the last 5 days: last raised 2027-07-02, 4 days ago. Every open item has an owner: 6 open, all owned.**

| ID | Raised | Issue | Area | Priority | Owner | Status | Resolved | Age (days) | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HC-01 | 2027-06-07 | Warehouse and sales users lack the roles for the apps that replaced their old screens | Access | P1 | Security lead | Resolved | 2027-06-07 |  | OK |
| HC-02 | 2027-06-07 | Delivery notes print in an old layout without batch numbers | Output | P1 | Development lead | Resolved | 2027-06-08 |  | OK |
| HC-03 | 2027-06-07 | A custom pricing report stops with an error: it reads a table that changed | Custom code | P2 | Development lead | Resolved | 2027-06-09 |  | OK |
| HC-04 | 2027-06-07 | The stock overview by plant takes minutes to open | Performance | P2 | Basis lead | Resolved | 2027-06-10 |  | OK |
| HC-05 | 2027-06-08 | New customers cannot be created: the number range for the new partner record is not set | Master data | P2 | Master data lead | Resolved | 2027-06-08 |  | OK |
| HC-06 | 2027-06-08 | Messages from the warehouse system queue up: a field is longer than the interface expects | Interfaces | P3 | Integration lead | Resolved | 2027-06-10 |  | OK |
| HC-07 | 2027-06-08 | Credit controllers cannot find where to release blocked orders: the step moved to a new app | Training | P3 | Change lead | Resolved | 2027-06-11 |  | OK |
| HC-08 | 2027-06-09 | Bank statement lines for one bank post to the wrong account | Finance | P2 | Finance lead | Resolved | 2027-06-11 |  | OK |
| HC-09 | 2027-06-09 | Three custom reports show totals that differ from before the conversion | Custom code | P3 | Development lead | Resolved | 2027-06-16 |  | OK |
| HC-10 | 2027-06-10 | The nightly job chain finishes two hours later than it used to | Performance | P3 | Basis lead | Resolved | 2027-06-17 |  | OK |
| HC-11 | 2027-06-11 | Request for more tiles on the start page | Usability | P4 | Change lead | Open |  | 25 | Overdue: P4 target is 20 days |
| HC-12 | 2027-06-14 | The purchase approval skips the second approver above the limit | Purchasing | P3 | Security lead | Resolved | 2027-06-18 |  | OK |
| HC-13 | 2027-06-16 | Invoices sent by email arrive without the attachment for two sales organisations | Output | P3 | Development lead | Resolved | 2027-06-22 |  | OK |
| HC-14 | 2027-06-21 | Request for a new column in the open orders list | Usability | P4 | Product owner | Open |  | 15 | OK |
| HC-15 | 2027-06-30 | The depreciation run stops with an error on assets bought during the year | Finance | P2 | Finance lead | Resolved | 2027-07-01 |  | OK |
| HC-16 | 2027-07-01 | The foreign currency valuation posts to an account missing from the new mapping | Finance | P2 | Finance lead | Resolved | 2027-07-02 |  | OK |
| HC-17 | 2027-07-01 | The intercompany reconciliation report is not where the close checklist says | Finance | P3 | Finance lead | Workaround |  | 5 | OK |
| HC-18 | 2027-07-02 | Settlement of production orders at period end runs four times longer than in the rehearsal | Controlling | P2 | Basis lead | Workaround |  | 4 | Overdue: P2 target is 3 days |
| HC-19 | 2027-07-02 | The balance sheet by segment differs from the group reporting pack by a rounding rule | Finance | P3 | Finance lead | Open |  | 4 | OK |
| HC-20 | 2027-07-05 | The close checklist still names the old transactions | Training | P4 | Change lead | Open |  | 1 | OK |

[Open these rows in the free Hypercare tracker](https://masterinvictus.com/products/hypercare-tracker/?utm_source=github&utm_campaign=s4hana-conversion-hypercare-tracker#log=v1.eyJrIjoiaHlwZXJjYXJlIiwicCI6IlMvNEhBTkEgY29udmVyc2lvbiIsInIiOltbIjIwMjctMDYtMDciLCJXYXJlaG91c2UgYW5kIHNhbGVzIHVzZXJzIGxhY2sgdGhlIHJvbGVzIGZvciB0aGUgYXBwcyB0aGF0IHJlcGxhY2VkIHRoZWlyIG9sZCBzY3JlZW5zIiwiQWNjZXNzIiwiUDEiLCJTZWN1cml0eSBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTA2LTA3Il0sWyIyMDI3LTA2LTA3IiwiRGVsaXZlcnkgbm90ZXMgcHJpbnQgaW4gYW4gb2xkIGxheW91dCB3aXRob3V0IGJhdGNoIG51bWJlcnMiLCJPdXRwdXQiLCJQMSIsIkRldmVsb3BtZW50IGxlYWQiLCJSZXNvbHZlZCIsIjIwMjctMDYtMDgiXSxbIjIwMjctMDYtMDciLCJBIGN1c3RvbSBwcmljaW5nIHJlcG9ydCBzdG9wcyB3aXRoIGFuIGVycm9yOiBpdCByZWFkcyBhIHRhYmxlIHRoYXQgY2hhbmdlZCIsIkN1c3RvbSBjb2RlIiwiUDIiLCJEZXZlbG9wbWVudCBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTA2LTA5Il0sWyIyMDI3LTA2LTA3IiwiVGhlIHN0b2NrIG92ZXJ2aWV3IGJ5IHBsYW50IHRha2VzIG1pbnV0ZXMgdG8gb3BlbiIsIlBlcmZvcm1hbmNlIiwiUDIiLCJCYXNpcyBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTA2LTEwIl0sWyIyMDI3LTA2LTA4IiwiTmV3IGN1c3RvbWVycyBjYW5ub3QgYmUgY3JlYXRlZDogdGhlIG51bWJlciByYW5nZSBmb3IgdGhlIG5ldyBwYXJ0bmVyIHJlY29yZCBpcyBub3Qgc2V0IiwiTWFzdGVyIGRhdGEiLCJQMiIsIk1hc3RlciBkYXRhIGxlYWQiLCJSZXNvbHZlZCIsIjIwMjctMDYtMDgiXSxbIjIwMjctMDYtMDgiLCJNZXNzYWdlcyBmcm9tIHRoZSB3YXJlaG91c2Ugc3lzdGVtIHF1ZXVlIHVwOiBhIGZpZWxkIGlzIGxvbmdlciB0aGFuIHRoZSBpbnRlcmZhY2UgZXhwZWN0cyIsIkludGVyZmFjZXMiLCJQMyIsIkludGVncmF0aW9uIGxlYWQiLCJSZXNvbHZlZCIsIjIwMjctMDYtMTAiXSxbIjIwMjctMDYtMDgiLCJDcmVkaXQgY29udHJvbGxlcnMgY2Fubm90IGZpbmQgd2hlcmUgdG8gcmVsZWFzZSBibG9ja2VkIG9yZGVyczogdGhlIHN0ZXAgbW92ZWQgdG8gYSBuZXcgYXBwIiwiVHJhaW5pbmciLCJQMyIsIkNoYW5nZSBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTA2LTExIl0sWyIyMDI3LTA2LTA5IiwiQmFuayBzdGF0ZW1lbnQgbGluZXMgZm9yIG9uZSBiYW5rIHBvc3QgdG8gdGhlIHdyb25nIGFjY291bnQiLCJGaW5hbmNlIiwiUDIiLCJGaW5hbmNlIGxlYWQiLCJSZXNvbHZlZCIsIjIwMjctMDYtMTEiXSxbIjIwMjctMDYtMDkiLCJUaHJlZSBjdXN0b20gcmVwb3J0cyBzaG93IHRvdGFscyB0aGF0IGRpZmZlciBmcm9tIGJlZm9yZSB0aGUgY29udmVyc2lvbiIsIkN1c3RvbSBjb2RlIiwiUDMiLCJEZXZlbG9wbWVudCBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTA2LTE2Il0sWyIyMDI3LTA2LTEwIiwiVGhlIG5pZ2h0bHkgam9iIGNoYWluIGZpbmlzaGVzIHR3byBob3VycyBsYXRlciB0aGFuIGl0IHVzZWQgdG8iLCJQZXJmb3JtYW5jZSIsIlAzIiwiQmFzaXMgbGVhZCIsIlJlc29sdmVkIiwiMjAyNy0wNi0xNyJdLFsiMjAyNy0wNi0xMSIsIlJlcXVlc3QgZm9yIG1vcmUgdGlsZXMgb24gdGhlIHN0YXJ0IHBhZ2UiLCJVc2FiaWxpdHkiLCJQNCIsIkNoYW5nZSBsZWFkIiwiT3BlbiIsIiJdLFsiMjAyNy0wNi0xNCIsIlRoZSBwdXJjaGFzZSBhcHByb3ZhbCBza2lwcyB0aGUgc2Vjb25kIGFwcHJvdmVyIGFib3ZlIHRoZSBsaW1pdCIsIlB1cmNoYXNpbmciLCJQMyIsIlNlY3VyaXR5IGxlYWQiLCJSZXNvbHZlZCIsIjIwMjctMDYtMTgiXSxbIjIwMjctMDYtMTYiLCJJbnZvaWNlcyBzZW50IGJ5IGVtYWlsIGFycml2ZSB3aXRob3V0IHRoZSBhdHRhY2htZW50IGZvciB0d28gc2FsZXMgb3JnYW5pc2F0aW9ucyIsIk91dHB1dCIsIlAzIiwiRGV2ZWxvcG1lbnQgbGVhZCIsIlJlc29sdmVkIiwiMjAyNy0wNi0yMiJdLFsiMjAyNy0wNi0yMSIsIlJlcXVlc3QgZm9yIGEgbmV3IGNvbHVtbiBpbiB0aGUgb3BlbiBvcmRlcnMgbGlzdCIsIlVzYWJpbGl0eSIsIlA0IiwiUHJvZHVjdCBvd25lciIsIk9wZW4iLCIiXSxbIjIwMjctMDYtMzAiLCJUaGUgZGVwcmVjaWF0aW9uIHJ1biBzdG9wcyB3aXRoIGFuIGVycm9yIG9uIGFzc2V0cyBib3VnaHQgZHVyaW5nIHRoZSB5ZWFyIiwiRmluYW5jZSIsIlAyIiwiRmluYW5jZSBsZWFkIiwiUmVzb2x2ZWQiLCIyMDI3LTA3LTAxIl0sWyIyMDI3LTA3LTAxIiwiVGhlIGZvcmVpZ24gY3VycmVuY3kgdmFsdWF0aW9uIHBvc3RzIHRvIGFuIGFjY291bnQgbWlzc2luZyBmcm9tIHRoZSBuZXcgbWFwcGluZyIsIkZpbmFuY2UiLCJQMiIsIkZpbmFuY2UgbGVhZCIsIlJlc29sdmVkIiwiMjAyNy0wNy0wMiJdLFsiMjAyNy0wNy0wMSIsIlRoZSBpbnRlcmNvbXBhbnkgcmVjb25jaWxpYXRpb24gcmVwb3J0IGlzIG5vdCB3aGVyZSB0aGUgY2xvc2UgY2hlY2tsaXN0IHNheXMiLCJGaW5hbmNlIiwiUDMiLCJGaW5hbmNlIGxlYWQiLCJXb3JrYXJvdW5kIiwiIl0sWyIyMDI3LTA3LTAyIiwiU2V0dGxlbWVudCBvZiBwcm9kdWN0aW9uIG9yZGVycyBhdCBwZXJpb2QgZW5kIHJ1bnMgZm91ciB0aW1lcyBsb25nZXIgdGhhbiBpbiB0aGUgcmVoZWFyc2FsIiwiQ29udHJvbGxpbmciLCJQMiIsIkJhc2lzIGxlYWQiLCJXb3JrYXJvdW5kIiwiIl0sWyIyMDI3LTA3LTAyIiwiVGhlIGJhbGFuY2Ugc2hlZXQgYnkgc2VnbWVudCBkaWZmZXJzIGZyb20gdGhlIGdyb3VwIHJlcG9ydGluZyBwYWNrIGJ5IGEgcm91bmRpbmcgcnVsZSIsIkZpbmFuY2UiLCJQMyIsIkZpbmFuY2UgbGVhZCIsIk9wZW4iLCIiXSxbIjIwMjctMDctMDUiLCJUaGUgY2xvc2UgY2hlY2tsaXN0IHN0aWxsIG5hbWVzIHRoZSBvbGQgdHJhbnNhY3Rpb25zIiwiVHJhaW5pbmciLCJQNCIsIkNoYW5nZSBsZWFkIiwiT3BlbiIsIiJdXSwieCI6WyIyMDI3LTA2LTA3IiwiMjAyNy0wNy0wNiIsIjUiXX0) to change them and export your own copy. The same rows as a spreadsheet: [s4hana-conversion-hypercare-tracker.csv](s4hana-conversion-hypercare-tracker.csv).

## What usually goes wrong

### Hypercare ends before the first close

By the third week this log is quiet, and a team that exits on ticket counts alone would have gone home on day 20. Then month-end runs depreciation, valuation and settlement for the first time on the converted system, and three new P2 issues arrive in three days. Write the first close into the exit rule as an event, whatever the counts say.

### Custom programs are tested by the users, live

A conversion changes tables and screens under years of custom reports and forms. The pre-checks find the ones that will not compile; the ones that run and give a different answer are found by a user comparing totals, as in HC-09. Before go-live, pick the custom reports people rely on and compare their output on the converted rehearsal system with production.

### A workaround is counted as fixed

HC-18 has a workaround: the settlement is started earlier so the close still finishes. It is still open, still a P2, and on day 30 it is past its target. If workarounds leave the list, the long-running job becomes next month's surprise for a support team that never heard of it. Keep them open until the cause is fixed or the owner accepts them in writing.

## Checked against

- [SAP Support: maintenance strategy for SAP S/4HANA and SAP Business Suite 7](https://support.sap.com/en/release-upgrade-maintenance/maintenance-information/maintenance-strategy/s4hana-business-suite7.html)
- [SAP News, October 2026: beyond 2030 for SAP Business Suite 7 customers](https://news.sap.com/2026/10/beyond-2030-sap-business-suite-7-sap-netweaver-customers-third-party-databases-java/)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/s4hana-conversion-hypercare-tracker/?utm_source=github&utm_campaign=s4hana-conversion-hypercare-tracker). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
