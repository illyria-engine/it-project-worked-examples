# Weekly status report for a migration in its cutover month

A filled-in weekly status report for a system migration two weeks before its cutover weekend: 12 workstreams, each with a red, amber or green rating, a trend, what was done, what is next and what the steering group is asked to decide.

The example is the report for the week ending Friday 5 March 2027, with cutover planned for the weekend of 20 March. One workstream is red, so the project is red: the report says so in its first line and puts the five asks above the detail.

**Week ending 2027-03-05. Overall RED: 1 red, 4 amber, 7 green. 5 asks for the steering group. 2 workstreams flagged.**

| Workstream | RAG | Trend | Done this week | Next week | Ask | Check |
| --- | --- | --- | --- | --- | --- | --- |
| Interfaces | Red | Worsening | The payment interface failed its end-to-end test: the bank rejected the file format | Retest as soon as the bank gives a test slot | Sponsor calls the bank this week: without a test slot before the 12th, week-one payments are made by hand | OK |
| Data migration | Amber | Improving | Trial load 3 loaded 99.2% of records; the 410 failures trace to two address rules | Fix the two rules; final rehearsal load on the 13th | Business owners approve by the 12th the list of records to fix by hand | OK |
| Cutover plan | Amber | Steady | Rehearsal 1 ran three hours over the window; the two longest steps are known | Rehearsal 2 with the loads run side by side | Decide by Wednesday: a four-hour longer outage, or history loaded after go-live | OK |
| Reporting | Amber | Improving | 14 of the 18 day-one reports rebuilt and checked against the old system | The last four reports; sign-off by the report owners | Finance confirms by the 10th whether two of the four can wait until after go-live | OK |
| Support readiness | Amber | Steady | Hypercare rota drafted; the service desk has no access to the new system yet | Access and knowledge articles for the desk |  | Amber with no ask |
| Testing | Green | Improving | UAT cycle 2 closed at 97% passed with no open critical or high defect; sign-off received | Regression test of the last three fixes |  | OK |
| Infrastructure | Green | Steady | Production environment built and handed over; backup and restore proven | Set monitoring thresholds; change freeze from the 15th |  | OK |
| Security and access | Green | Steady | Roles assigned to 92% of users; access review signed by audit | Assign the remaining users; test sign-in with each site |  | OK |
| Training | Green | Worsening | 60% of users trained; two site sessions cancelled for lack of rooms | Rebook both sites; publish the quick guides |  | Green but worsening |
| Business readiness | Green | Steady | Each department named its go-live contact; manual fallback steps written for orders and payments | Walk through the first-day plan with each department |  | OK |
| Decommissioning | Green | Steady | Retention period for the old system agreed with finance and audit | Plan read-only access from go-live |  | OK |
| Go-live decision | Green | Steady | Go / no-go criteria agreed at the steering group; 11 of 18 met today | Checkpoint on the 12th; decision meeting on the 18th | Steering members hold the 18th at 16:00 for the decision | OK |

[Open these rows in the free Weekly status report builder](https://masterinvictus.com/products/status-report-builder/?utm_source=github&utm_campaign=migration-cutover-month-status-report#log=v1.eyJrIjoic3RhdHVzIiwicCI6IlN5c3RlbSBtaWdyYXRpb24iLCJyIjpbWyJEYXRhIG1pZ3JhdGlvbiIsIkFtYmVyIiwiSW1wcm92aW5nIiwiVHJpYWwgbG9hZCAzIGxvYWRlZCA5OS4yJSBvZiByZWNvcmRzOyB0aGUgNDEwIGZhaWx1cmVzIHRyYWNlIHRvIHR3byBhZGRyZXNzIHJ1bGVzIiwiRml4IHRoZSB0d28gcnVsZXM7IGZpbmFsIHJlaGVhcnNhbCBsb2FkIG9uIHRoZSAxM3RoIiwiQnVzaW5lc3Mgb3duZXJzIGFwcHJvdmUgYnkgdGhlIDEydGggdGhlIGxpc3Qgb2YgcmVjb3JkcyB0byBmaXggYnkgaGFuZCJdLFsiQ3V0b3ZlciBwbGFuIiwiQW1iZXIiLCJTdGVhZHkiLCJSZWhlYXJzYWwgMSByYW4gdGhyZWUgaG91cnMgb3ZlciB0aGUgd2luZG93OyB0aGUgdHdvIGxvbmdlc3Qgc3RlcHMgYXJlIGtub3duIiwiUmVoZWFyc2FsIDIgd2l0aCB0aGUgbG9hZHMgcnVuIHNpZGUgYnkgc2lkZSIsIkRlY2lkZSBieSBXZWRuZXNkYXk6IGEgZm91ci1ob3VyIGxvbmdlciBvdXRhZ2UsIG9yIGhpc3RvcnkgbG9hZGVkIGFmdGVyIGdvLWxpdmUiXSxbIkludGVyZmFjZXMiLCJSZWQiLCJXb3JzZW5pbmciLCJUaGUgcGF5bWVudCBpbnRlcmZhY2UgZmFpbGVkIGl0cyBlbmQtdG8tZW5kIHRlc3Q6IHRoZSBiYW5rIHJlamVjdGVkIHRoZSBmaWxlIGZvcm1hdCIsIlJldGVzdCBhcyBzb29uIGFzIHRoZSBiYW5rIGdpdmVzIGEgdGVzdCBzbG90IiwiU3BvbnNvciBjYWxscyB0aGUgYmFuayB0aGlzIHdlZWs6IHdpdGhvdXQgYSB0ZXN0IHNsb3QgYmVmb3JlIHRoZSAxMnRoLCB3ZWVrLW9uZSBwYXltZW50cyBhcmUgbWFkZSBieSBoYW5kIl0sWyJUZXN0aW5nIiwiR3JlZW4iLCJJbXByb3ZpbmciLCJVQVQgY3ljbGUgMiBjbG9zZWQgYXQgOTclIHBhc3NlZCB3aXRoIG5vIG9wZW4gY3JpdGljYWwgb3IgaGlnaCBkZWZlY3Q7IHNpZ24tb2ZmIHJlY2VpdmVkIiwiUmVncmVzc2lvbiB0ZXN0IG9mIHRoZSBsYXN0IHRocmVlIGZpeGVzIiwiIl0sWyJJbmZyYXN0cnVjdHVyZSIsIkdyZWVuIiwiU3RlYWR5IiwiUHJvZHVjdGlvbiBlbnZpcm9ubWVudCBidWlsdCBhbmQgaGFuZGVkIG92ZXI7IGJhY2t1cCBhbmQgcmVzdG9yZSBwcm92ZW4iLCJTZXQgbW9uaXRvcmluZyB0aHJlc2hvbGRzOyBjaGFuZ2UgZnJlZXplIGZyb20gdGhlIDE1dGgiLCIiXSxbIlNlY3VyaXR5IGFuZCBhY2Nlc3MiLCJHcmVlbiIsIlN0ZWFkeSIsIlJvbGVzIGFzc2lnbmVkIHRvIDkyJSBvZiB1c2VyczsgYWNjZXNzIHJldmlldyBzaWduZWQgYnkgYXVkaXQiLCJBc3NpZ24gdGhlIHJlbWFpbmluZyB1c2VyczsgdGVzdCBzaWduLWluIHdpdGggZWFjaCBzaXRlIiwiIl0sWyJSZXBvcnRpbmciLCJBbWJlciIsIkltcHJvdmluZyIsIjE0IG9mIHRoZSAxOCBkYXktb25lIHJlcG9ydHMgcmVidWlsdCBhbmQgY2hlY2tlZCBhZ2FpbnN0IHRoZSBvbGQgc3lzdGVtIiwiVGhlIGxhc3QgZm91ciByZXBvcnRzOyBzaWduLW9mZiBieSB0aGUgcmVwb3J0IG93bmVycyIsIkZpbmFuY2UgY29uZmlybXMgYnkgdGhlIDEwdGggd2hldGhlciB0d28gb2YgdGhlIGZvdXIgY2FuIHdhaXQgdW50aWwgYWZ0ZXIgZ28tbGl2ZSJdLFsiVHJhaW5pbmciLCJHcmVlbiIsIldvcnNlbmluZyIsIjYwJSBvZiB1c2VycyB0cmFpbmVkOyB0d28gc2l0ZSBzZXNzaW9ucyBjYW5jZWxsZWQgZm9yIGxhY2sgb2Ygcm9vbXMiLCJSZWJvb2sgYm90aCBzaXRlczsgcHVibGlzaCB0aGUgcXVpY2sgZ3VpZGVzIiwiIl0sWyJCdXNpbmVzcyByZWFkaW5lc3MiLCJHcmVlbiIsIlN0ZWFkeSIsIkVhY2ggZGVwYXJ0bWVudCBuYW1lZCBpdHMgZ28tbGl2ZSBjb250YWN0OyBtYW51YWwgZmFsbGJhY2sgc3RlcHMgd3JpdHRlbiBmb3Igb3JkZXJzIGFuZCBwYXltZW50cyIsIldhbGsgdGhyb3VnaCB0aGUgZmlyc3QtZGF5IHBsYW4gd2l0aCBlYWNoIGRlcGFydG1lbnQiLCIiXSxbIlN1cHBvcnQgcmVhZGluZXNzIiwiQW1iZXIiLCJTdGVhZHkiLCJIeXBlcmNhcmUgcm90YSBkcmFmdGVkOyB0aGUgc2VydmljZSBkZXNrIGhhcyBubyBhY2Nlc3MgdG8gdGhlIG5ldyBzeXN0ZW0geWV0IiwiQWNjZXNzIGFuZCBrbm93bGVkZ2UgYXJ0aWNsZXMgZm9yIHRoZSBkZXNrIiwiIl0sWyJEZWNvbW1pc3Npb25pbmciLCJHcmVlbiIsIlN0ZWFkeSIsIlJldGVudGlvbiBwZXJpb2QgZm9yIHRoZSBvbGQgc3lzdGVtIGFncmVlZCB3aXRoIGZpbmFuY2UgYW5kIGF1ZGl0IiwiUGxhbiByZWFkLW9ubHkgYWNjZXNzIGZyb20gZ28tbGl2ZSIsIiJdLFsiR28tbGl2ZSBkZWNpc2lvbiIsIkdyZWVuIiwiU3RlYWR5IiwiR28gLyBuby1nbyBjcml0ZXJpYSBhZ3JlZWQgYXQgdGhlIHN0ZWVyaW5nIGdyb3VwOyAxMSBvZiAxOCBtZXQgdG9kYXkiLCJDaGVja3BvaW50IG9uIHRoZSAxMnRoOyBkZWNpc2lvbiBtZWV0aW5nIG9uIHRoZSAxOHRoIiwiU3RlZXJpbmcgbWVtYmVycyBob2xkIHRoZSAxOHRoIGF0IDE2OjAwIGZvciB0aGUgZGVjaXNpb24iXV0sIngiOlsiMjAyNy0wMy0wNSJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [migration-cutover-month-status-report.csv](migration-cutover-month-status-report.csv).

## What usually goes wrong

### Green until the week it turns red

A workstream that reports green for months and red in the cutover month was never green. The trend column is there to catch it: training is green but worsening in this report, and the builder flags it. A steering group can act on worsening three weeks out. It cannot act on a surprise.

### A colour with nothing asked

Support readiness is amber with no ask, and the report flags that too. Amber tells the steering group that something is wrong. Without an ask, the group has nothing to do about it. Either state the help or the decision needed, or accept that the workstream lead is handling it and say when it returns to green.

### The decisions are on page four

In the cutover month the steering group has perhaps two meetings left, and each open decision has a date after which it makes itself. This report puts the asks first, each with who and by when. The outage length must be decided by Wednesday because rehearsal 2 depends on it.

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/migration-cutover-month-status-report/?utm_source=github&utm_campaign=migration-cutover-month-status-report). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
