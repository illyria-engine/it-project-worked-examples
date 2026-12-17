# UAT sign-off for the EU move to T+1 settlement

A filled-in UAT sign-off for a broker's post-trade changes before EU securities settlement moves from two business days to one: 22 test cases across trade capture, allocation and confirmation, settlement instructions, funding, securities lending and reporting, with testers by role, results, defects and the exit criteria applied.

The example is the end of the second internal test cycle, measured against a 95% pass rate, before the firm joins industry-wide testing. Nineteen cases passed, two failed and one is blocked, so the verdict is not ready. One failure is rated Critical: allocations from one large client arrive too late in the day for settlement instructions to go out on trade date.

Why this project has a date: ESMA's press release of October 2026, one year to go for T+1 settlement, read on 11 December 2026 in a copy of 17 October 2026, gives 11 October 2027 as the date EU securities settlement moves to T+1 and says the regulatory framework is complete. Check the release and ESMA's later notices before you plan.

**Not ready for sign-off. Not met: Every test case run; Pass rate at or above 95%; No open Critical or High defect. 19 passed, 2 failed, 1 blocked, 0 not run. 1 medium or low defect still open: list it as a known issue in the sign-off. Every test case run: 0 not run, 1 blocked. Pass rate at or above 95%: 86.3% passed (19 of 22). No open Critical or High defect: 1 critical, 0 high open.**

| ID | Area | Test case | Tester | Result | Defect severity | Defect status | Note | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Trade capture | Trades booked by the desk reach the post-trade system within the agreed minutes, all day | Operations analyst | Pass |  |  |  | OK |
| TC-02 | Trade capture | Late trades after the market close are flagged and routed to the evening team | Operations analyst | Pass |  |  |  | OK |
| TC-03 | Allocation | Block trades from institutional clients are allocated on trade date | Client services lead | Pass |  |  |  | OK |
| TC-04 | Allocation | Allocations from the largest client arrive in time for instructions on trade date | Client services lead | Fail | Critical | Open | The client's file arrives at 19:30; instructions need it by 18:00 | OK |
| TC-05 | Allocation | A rejected allocation is corrected and resent the same day | Operations analyst | Pass |  |  |  | OK |
| TC-06 | Confirmation | Confirmations are matched with the counterparty on trade date | Operations analyst | Pass |  |  |  | OK |
| TC-07 | Confirmation | Unmatched confirmations raise an alert before the instruction cut-off | Operations analyst | Pass |  |  |  | OK |
| TC-08 | Settlement instructions | Instructions are sent to the depository on trade date for a standard trade | Settlements lead | Pass |  |  |  | OK |
| TC-09 | Settlement instructions | Standing settlement instructions are read from the new static data source | Static data lead | Pass |  |  |  | OK |
| TC-10 | Settlement instructions | A trade with missing settlement details is stopped and shown on the exceptions list | Settlements lead | Fail | Medium | Open | The trade was stopped but did not appear on the list | OK |
| TC-11 | Settlement instructions | Instructions for a cross-border trade go to the right agent with the right deadline | Settlements lead | Pass |  |  |  | OK |
| TC-12 | Funding | The cash forecast for the next day includes trades settling at T+1 | Treasury analyst | Pass |  |  |  | OK |
| TC-13 | Funding | Foreign exchange for a trade in another currency is booked in time to fund settlement | Treasury analyst | Pass |  |  |  | OK |
| TC-14 | Securities lending | A recall of lent securities is sent early enough to cover a sale settling at T+1 | Lending desk lead | Pass |  |  |  | OK |
| TC-15 | Securities lending | Lending availability is updated after the day's sales | Lending desk lead | Blocked |  |  | Waiting for the lending agent's test environment | OK |
| TC-16 | Corporate actions | Record date and entitlement checks use the new settlement cycle | Corporate actions lead | Pass |  |  |  | OK |
| TC-17 | Fails | A failed settlement is reported and chased the morning after | Settlements lead | Pass |  |  |  | OK |
| TC-18 | Fails | Penalties for failed settlement are calculated and charged to the right party | Settlements lead | Pass |  |  |  | OK |
| TC-19 | Reporting | Regulatory transaction reports are unchanged by the new cycle | Regulatory reporting lead | Pass |  |  |  | OK |
| TC-20 | Reporting | Client statements show the new settlement dates | Client services lead | Pass |  |  |  | OK |
| TC-21 | Operations | The evening team's checklist covers the work moved from the next morning | Operations manager | Pass |  |  |  | OK |
| TC-22 | Operations | Batch jobs finish before the earlier cut-offs on a heavy day | Operations manager | Pass |  |  |  | OK |

[Open these rows in the free UAT sign-off builder](https://masterinvictus.com/products/uat-sign-off-builder/?utm_source=github&utm_campaign=eu-t-plus-1-settlement-uat-sign-off#log=v1.eyJrIjoidWF0IiwicCI6IkVVIFQrMSBzZXR0bGVtZW50IiwiciI6W1siVHJhZGUgY2FwdHVyZSIsIlRyYWRlcyBib29rZWQgYnkgdGhlIGRlc2sgcmVhY2ggdGhlIHBvc3QtdHJhZGUgc3lzdGVtIHdpdGhpbiB0aGUgYWdyZWVkIG1pbnV0ZXMsIGFsbCBkYXkiLCJPcGVyYXRpb25zIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJUcmFkZSBjYXB0dXJlIiwiTGF0ZSB0cmFkZXMgYWZ0ZXIgdGhlIG1hcmtldCBjbG9zZSBhcmUgZmxhZ2dlZCBhbmQgcm91dGVkIHRvIHRoZSBldmVuaW5nIHRlYW0iLCJPcGVyYXRpb25zIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJBbGxvY2F0aW9uIiwiQmxvY2sgdHJhZGVzIGZyb20gaW5zdGl0dXRpb25hbCBjbGllbnRzIGFyZSBhbGxvY2F0ZWQgb24gdHJhZGUgZGF0ZSIsIkNsaWVudCBzZXJ2aWNlcyBsZWFkIiwiUGFzcyIsIiIsIiIsIiJdLFsiQWxsb2NhdGlvbiIsIkFsbG9jYXRpb25zIGZyb20gdGhlIGxhcmdlc3QgY2xpZW50IGFycml2ZSBpbiB0aW1lIGZvciBpbnN0cnVjdGlvbnMgb24gdHJhZGUgZGF0ZSIsIkNsaWVudCBzZXJ2aWNlcyBsZWFkIiwiRmFpbCIsIkNyaXRpY2FsIiwiT3BlbiIsIlRoZSBjbGllbnQncyBmaWxlIGFycml2ZXMgYXQgMTk6MzA7IGluc3RydWN0aW9ucyBuZWVkIGl0IGJ5IDE4OjAwIl0sWyJBbGxvY2F0aW9uIiwiQSByZWplY3RlZCBhbGxvY2F0aW9uIGlzIGNvcnJlY3RlZCBhbmQgcmVzZW50IHRoZSBzYW1lIGRheSIsIk9wZXJhdGlvbnMgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIkNvbmZpcm1hdGlvbiIsIkNvbmZpcm1hdGlvbnMgYXJlIG1hdGNoZWQgd2l0aCB0aGUgY291bnRlcnBhcnR5IG9uIHRyYWRlIGRhdGUiLCJPcGVyYXRpb25zIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJDb25maXJtYXRpb24iLCJVbm1hdGNoZWQgY29uZmlybWF0aW9ucyByYWlzZSBhbiBhbGVydCBiZWZvcmUgdGhlIGluc3RydWN0aW9uIGN1dC1vZmYiLCJPcGVyYXRpb25zIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJTZXR0bGVtZW50IGluc3RydWN0aW9ucyIsIkluc3RydWN0aW9ucyBhcmUgc2VudCB0byB0aGUgZGVwb3NpdG9yeSBvbiB0cmFkZSBkYXRlIGZvciBhIHN0YW5kYXJkIHRyYWRlIiwiU2V0dGxlbWVudHMgbGVhZCIsIlBhc3MiLCIiLCIiLCIiXSxbIlNldHRsZW1lbnQgaW5zdHJ1Y3Rpb25zIiwiU3RhbmRpbmcgc2V0dGxlbWVudCBpbnN0cnVjdGlvbnMgYXJlIHJlYWQgZnJvbSB0aGUgbmV3IHN0YXRpYyBkYXRhIHNvdXJjZSIsIlN0YXRpYyBkYXRhIGxlYWQiLCJQYXNzIiwiIiwiIiwiIl0sWyJTZXR0bGVtZW50IGluc3RydWN0aW9ucyIsIkEgdHJhZGUgd2l0aCBtaXNzaW5nIHNldHRsZW1lbnQgZGV0YWlscyBpcyBzdG9wcGVkIGFuZCBzaG93biBvbiB0aGUgZXhjZXB0aW9ucyBsaXN0IiwiU2V0dGxlbWVudHMgbGVhZCIsIkZhaWwiLCJNZWRpdW0iLCJPcGVuIiwiVGhlIHRyYWRlIHdhcyBzdG9wcGVkIGJ1dCBkaWQgbm90IGFwcGVhciBvbiB0aGUgbGlzdCJdLFsiU2V0dGxlbWVudCBpbnN0cnVjdGlvbnMiLCJJbnN0cnVjdGlvbnMgZm9yIGEgY3Jvc3MtYm9yZGVyIHRyYWRlIGdvIHRvIHRoZSByaWdodCBhZ2VudCB3aXRoIHRoZSByaWdodCBkZWFkbGluZSIsIlNldHRsZW1lbnRzIGxlYWQiLCJQYXNzIiwiIiwiIiwiIl0sWyJGdW5kaW5nIiwiVGhlIGNhc2ggZm9yZWNhc3QgZm9yIHRoZSBuZXh0IGRheSBpbmNsdWRlcyB0cmFkZXMgc2V0dGxpbmcgYXQgVCsxIiwiVHJlYXN1cnkgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIkZ1bmRpbmciLCJGb3JlaWduIGV4Y2hhbmdlIGZvciBhIHRyYWRlIGluIGFub3RoZXIgY3VycmVuY3kgaXMgYm9va2VkIGluIHRpbWUgdG8gZnVuZCBzZXR0bGVtZW50IiwiVHJlYXN1cnkgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIlNlY3VyaXRpZXMgbGVuZGluZyIsIkEgcmVjYWxsIG9mIGxlbnQgc2VjdXJpdGllcyBpcyBzZW50IGVhcmx5IGVub3VnaCB0byBjb3ZlciBhIHNhbGUgc2V0dGxpbmcgYXQgVCsxIiwiTGVuZGluZyBkZXNrIGxlYWQiLCJQYXNzIiwiIiwiIiwiIl0sWyJTZWN1cml0aWVzIGxlbmRpbmciLCJMZW5kaW5nIGF2YWlsYWJpbGl0eSBpcyB1cGRhdGVkIGFmdGVyIHRoZSBkYXkncyBzYWxlcyIsIkxlbmRpbmcgZGVzayBsZWFkIiwiQmxvY2tlZCIsIiIsIiIsIldhaXRpbmcgZm9yIHRoZSBsZW5kaW5nIGFnZW50J3MgdGVzdCBlbnZpcm9ubWVudCJdLFsiQ29ycG9yYXRlIGFjdGlvbnMiLCJSZWNvcmQgZGF0ZSBhbmQgZW50aXRsZW1lbnQgY2hlY2tzIHVzZSB0aGUgbmV3IHNldHRsZW1lbnQgY3ljbGUiLCJDb3Jwb3JhdGUgYWN0aW9ucyBsZWFkIiwiUGFzcyIsIiIsIiIsIiJdLFsiRmFpbHMiLCJBIGZhaWxlZCBzZXR0bGVtZW50IGlzIHJlcG9ydGVkIGFuZCBjaGFzZWQgdGhlIG1vcm5pbmcgYWZ0ZXIiLCJTZXR0bGVtZW50cyBsZWFkIiwiUGFzcyIsIiIsIiIsIiJdLFsiRmFpbHMiLCJQZW5hbHRpZXMgZm9yIGZhaWxlZCBzZXR0bGVtZW50IGFyZSBjYWxjdWxhdGVkIGFuZCBjaGFyZ2VkIHRvIHRoZSByaWdodCBwYXJ0eSIsIlNldHRsZW1lbnRzIGxlYWQiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZXBvcnRpbmciLCJSZWd1bGF0b3J5IHRyYW5zYWN0aW9uIHJlcG9ydHMgYXJlIHVuY2hhbmdlZCBieSB0aGUgbmV3IGN5Y2xlIiwiUmVndWxhdG9yeSByZXBvcnRpbmcgbGVhZCIsIlBhc3MiLCIiLCIiLCIiXSxbIlJlcG9ydGluZyIsIkNsaWVudCBzdGF0ZW1lbnRzIHNob3cgdGhlIG5ldyBzZXR0bGVtZW50IGRhdGVzIiwiQ2xpZW50IHNlcnZpY2VzIGxlYWQiLCJQYXNzIiwiIiwiIiwiIl0sWyJPcGVyYXRpb25zIiwiVGhlIGV2ZW5pbmcgdGVhbSdzIGNoZWNrbGlzdCBjb3ZlcnMgdGhlIHdvcmsgbW92ZWQgZnJvbSB0aGUgbmV4dCBtb3JuaW5nIiwiT3BlcmF0aW9ucyBtYW5hZ2VyIiwiUGFzcyIsIiIsIiIsIiJdLFsiT3BlcmF0aW9ucyIsIkJhdGNoIGpvYnMgZmluaXNoIGJlZm9yZSB0aGUgZWFybGllciBjdXQtb2ZmcyBvbiBhIGhlYXZ5IGRheSIsIk9wZXJhdGlvbnMgbWFuYWdlciIsIlBhc3MiLCIiLCIiLCIiXV0sIngiOlsiOTUiXX0) to change them and export your own copy. The same rows as a spreadsheet: [eu-t-plus-1-settlement-uat-sign-off.csv](eu-t-plus-1-settlement-uat-sign-off.csv).

## What usually goes wrong

### The bottleneck is a client, not a system

Most of the work is in the firm's own systems, but the hardest delays come from outside: a client that sends allocations in the evening, an agent with an early cut-off, a lending agent that recalls overnight. Test with the real timing of your largest clients and agents, and give the failing case a Critical rating, as here, because no code change fixes it.

### Testing stops at the firm's own walls

Internal tests pass against simulators that answer at once. The settlement chain includes custodians, agents and depositories with their own cut-offs and test windows. Plan the internal cycles to finish before industry-wide testing, and log every external test environment you depend on as a blocked case until it is available.

### The morning work moves to the evening without staff

Shortening the cycle moves exception handling from the next morning to the evening of trade date. If the evening team is the same size as today, the work arrives and nobody does it. Test the evening checklist as a case of its own, and plan the rota before go-live.

## Checked against

- [ESMA: one year to go for T+1 settlement, press release](https://www.esma.europa.eu/sites/default/files/2026-10/ESMA71-545613100-2889_One_year_to_go_for_T_1_settlement_the_regulatory_framework_is_complete__now_let_s_make_it_happen_-_Press_release.pdf)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/eu-t-plus-1-settlement-uat-sign-off/?utm_source=github&utm_campaign=eu-t-plus-1-settlement-uat-sign-off). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
