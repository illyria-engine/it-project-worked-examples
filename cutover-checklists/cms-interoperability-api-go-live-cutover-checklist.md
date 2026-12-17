# Cutover checklist for a CMS interoperability API go-live

A filled-in cutover checklist for the evening a health plan opens its new APIs for patients, providers, other payers and prior authorization to outside callers: 19 tasks from freezing changes to the handover, each with an owner role, a duration and how to undo it.

The example is a regional health plan whose APIs were built by a supplier and tested end to end with test partners. The go-live opens them to production callers and switches the data feeds behind them to live. What each API must do is set by the rule and by counsel's reading of it; this page covers the evening of the go-live, not legal or regulatory advice. Times run from Sunday 18:00.

Why this project has a date: the CMS page on the Interoperability and Prior Authorization final rule (CMS-0057-F), read on 11 December 2026, says its API requirements for impacted payers apply primarily from 1 January 2027. This page is an example of running the go-live, not legal or regulatory advice: ask counsel what the rule requires of your plan.

**Planned: Sun 2026-12-27 18:00 to Mon 2026-12-28 00:15 (6h 15m). 2 go / no-go checkpoints.**

| # | Phase | Task | Owner | Duration | After | Planned start | Planned end | Rollback |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Preparation | Confirm the entry criteria: end-to-end tests passed with test partners, the security review signed off, the privacy officer approved the go-live | Cutover lead | 20m | Start | Sun 2026-12-27 18:00 | Sun 2026-12-27 18:20 |  |
| 2 | Preparation | Freeze changes to the APIs, the data feeds and the identity service | Release manager | 10m | 1 | Sun 2026-12-27 18:20 | Sun 2026-12-27 18:30 | Lift the freeze |
| 3 | Preparation | Check the production certificates, keys and client registrations for the first partners | Security engineer | 30m | 2 | Sun 2026-12-27 18:30 | Sun 2026-12-27 19:00 |  |
| 4 | Preparation | Check the live data feeds from claims, member and authorization systems ran today and are complete | Data lead | 30m | 3 | Sun 2026-12-27 19:00 | Sun 2026-12-27 19:30 |  |
| 5 | Go / no-go | Checkpoint 1, start the go-live: tests, security, privacy and data feeds all green | Cutover lead | 10m | 4 | Sun 2026-12-27 19:30 | Sun 2026-12-27 19:40 |  |
| 6 | Cutover | Switch the APIs' data sources from the test copies to the live feeds | Integration lead | 30m | 5 | Sun 2026-12-27 19:40 | Sun 2026-12-27 20:10 | Switch back to the test copies and close external access |
| 7 | Cutover | Open the API gateway to production callers, with rate limits and logging on | Platform engineer | 20m | 6 | Sun 2026-12-27 20:10 | Sun 2026-12-27 20:30 | Close the gateway to production callers |
| 8 | Validation | A test member signs in through a registered app and reads their own claims | Member services lead | 30m | 7 | Sun 2026-12-27 20:30 | Sun 2026-12-27 21:00 |  |
| 9 | Validation | A test provider reads a shared patient's data and submits a prior authorization request | Provider relations lead | 30m | 8 | Sun 2026-12-27 21:00 | Sun 2026-12-27 21:30 |  |
| 10 | Validation | A partner payer's test request for a member's data is answered with the member's consent recorded | Integration lead | 30m | 9 | Sun 2026-12-27 21:30 | Sun 2026-12-27 22:00 |  |
| 11 | Validation | A request without permission is refused and logged | Security engineer | 15m | 10 | Sun 2026-12-27 22:00 | Sun 2026-12-27 22:15 |  |
| 12 | Validation | Check the logs and dashboards show every test call, with response times inside the agreed limits | Operations lead | 20m | 11 | Sun 2026-12-27 22:15 | Sun 2026-12-27 22:35 |  |
| 13 | Go / no-go | Checkpoint 2: keep the APIs open, or close the gateway while the cause is found | Project sponsor | 15m | 12 | Sun 2026-12-27 22:35 | Sun 2026-12-27 22:50 |  |
| 14 | Hypercare | Publish the production addresses and documentation for developers | Product owner | 15m | 13 | Sun 2026-12-27 22:50 | Sun 2026-12-27 23:05 | Take the production pages down |
| 15 | Hypercare | Tell the first partners and the service desk that the APIs are live | Provider relations lead | 15m | 14 | Sun 2026-12-27 23:05 | Sun 2026-12-27 23:20 |  |
| 16 | Hypercare | Set the alerts for errors, refused calls and slow responses to the on-call queue | Operations lead | 15m | 15 | Sun 2026-12-27 23:20 | Sun 2026-12-27 23:35 |  |
| 17 | Hypercare | Agree the daily check of prior authorization requests and their response times for the first month | Utilization management lead | 15m | 16 | Sun 2026-12-27 23:35 | Sun 2026-12-27 23:50 |  |
| 18 | Hypercare | Record the go-live date and the evidence of the tests for the compliance file | Compliance lead | 15m | 17 | Sun 2026-12-27 23:50 | Mon 2026-12-28 00:05 |  |
| 19 | Hypercare | Hand over to the on-call engineer: what to watch, the way back, and who decides to use it | Operations lead | 10m | 18 | Mon 2026-12-28 00:05 | Mon 2026-12-28 00:15 |  |

[Open these rows in the free Cutover checklist builder](https://masterinvictus.com/products/cutover-checklist-builder/?utm_source=github&utm_campaign=cms-interoperability-api-go-live-cutover-checklist#log=v1.eyJrIjoiY3V0b3ZlciIsInAiOiJDTVMgaW50ZXJvcGVyYWJpbGl0eSBBUElzIGdvLWxpdmUiLCJyIjpbWyJQcmVwYXJhdGlvbiIsIkNvbmZpcm0gdGhlIGVudHJ5IGNyaXRlcmlhOiBlbmQtdG8tZW5kIHRlc3RzIHBhc3NlZCB3aXRoIHRlc3QgcGFydG5lcnMsIHRoZSBzZWN1cml0eSByZXZpZXcgc2lnbmVkIG9mZiwgdGhlIHByaXZhY3kgb2ZmaWNlciBhcHByb3ZlZCB0aGUgZ28tbGl2ZSIsIkN1dG92ZXIgbGVhZCIsIjIwIiwiIiwiIl0sWyJQcmVwYXJhdGlvbiIsIkZyZWV6ZSBjaGFuZ2VzIHRvIHRoZSBBUElzLCB0aGUgZGF0YSBmZWVkcyBhbmQgdGhlIGlkZW50aXR5IHNlcnZpY2UiLCJSZWxlYXNlIG1hbmFnZXIiLCIxMCIsIiIsIkxpZnQgdGhlIGZyZWV6ZSJdLFsiUHJlcGFyYXRpb24iLCJDaGVjayB0aGUgcHJvZHVjdGlvbiBjZXJ0aWZpY2F0ZXMsIGtleXMgYW5kIGNsaWVudCByZWdpc3RyYXRpb25zIGZvciB0aGUgZmlyc3QgcGFydG5lcnMiLCJTZWN1cml0eSBlbmdpbmVlciIsIjMwIiwiIiwiIl0sWyJQcmVwYXJhdGlvbiIsIkNoZWNrIHRoZSBsaXZlIGRhdGEgZmVlZHMgZnJvbSBjbGFpbXMsIG1lbWJlciBhbmQgYXV0aG9yaXphdGlvbiBzeXN0ZW1zIHJhbiB0b2RheSBhbmQgYXJlIGNvbXBsZXRlIiwiRGF0YSBsZWFkIiwiMzAiLCIiLCIiXSxbIkdvIC8gbm8tZ28iLCJDaGVja3BvaW50IDEsIHN0YXJ0IHRoZSBnby1saXZlOiB0ZXN0cywgc2VjdXJpdHksIHByaXZhY3kgYW5kIGRhdGEgZmVlZHMgYWxsIGdyZWVuIiwiQ3V0b3ZlciBsZWFkIiwiMTAiLCIiLCIiXSxbIkN1dG92ZXIiLCJTd2l0Y2ggdGhlIEFQSXMnIGRhdGEgc291cmNlcyBmcm9tIHRoZSB0ZXN0IGNvcGllcyB0byB0aGUgbGl2ZSBmZWVkcyIsIkludGVncmF0aW9uIGxlYWQiLCIzMCIsIiIsIlN3aXRjaCBiYWNrIHRvIHRoZSB0ZXN0IGNvcGllcyBhbmQgY2xvc2UgZXh0ZXJuYWwgYWNjZXNzIl0sWyJDdXRvdmVyIiwiT3BlbiB0aGUgQVBJIGdhdGV3YXkgdG8gcHJvZHVjdGlvbiBjYWxsZXJzLCB3aXRoIHJhdGUgbGltaXRzIGFuZCBsb2dnaW5nIG9uIiwiUGxhdGZvcm0gZW5naW5lZXIiLCIyMCIsIiIsIkNsb3NlIHRoZSBnYXRld2F5IHRvIHByb2R1Y3Rpb24gY2FsbGVycyJdLFsiVmFsaWRhdGlvbiIsIkEgdGVzdCBtZW1iZXIgc2lnbnMgaW4gdGhyb3VnaCBhIHJlZ2lzdGVyZWQgYXBwIGFuZCByZWFkcyB0aGVpciBvd24gY2xhaW1zIiwiTWVtYmVyIHNlcnZpY2VzIGxlYWQiLCIzMCIsIiIsIiJdLFsiVmFsaWRhdGlvbiIsIkEgdGVzdCBwcm92aWRlciByZWFkcyBhIHNoYXJlZCBwYXRpZW50J3MgZGF0YSBhbmQgc3VibWl0cyBhIHByaW9yIGF1dGhvcml6YXRpb24gcmVxdWVzdCIsIlByb3ZpZGVyIHJlbGF0aW9ucyBsZWFkIiwiMzAiLCIiLCIiXSxbIlZhbGlkYXRpb24iLCJBIHBhcnRuZXIgcGF5ZXIncyB0ZXN0IHJlcXVlc3QgZm9yIGEgbWVtYmVyJ3MgZGF0YSBpcyBhbnN3ZXJlZCB3aXRoIHRoZSBtZW1iZXIncyBjb25zZW50IHJlY29yZGVkIiwiSW50ZWdyYXRpb24gbGVhZCIsIjMwIiwiIiwiIl0sWyJWYWxpZGF0aW9uIiwiQSByZXF1ZXN0IHdpdGhvdXQgcGVybWlzc2lvbiBpcyByZWZ1c2VkIGFuZCBsb2dnZWQiLCJTZWN1cml0eSBlbmdpbmVlciIsIjE1IiwiIiwiIl0sWyJWYWxpZGF0aW9uIiwiQ2hlY2sgdGhlIGxvZ3MgYW5kIGRhc2hib2FyZHMgc2hvdyBldmVyeSB0ZXN0IGNhbGwsIHdpdGggcmVzcG9uc2UgdGltZXMgaW5zaWRlIHRoZSBhZ3JlZWQgbGltaXRzIiwiT3BlcmF0aW9ucyBsZWFkIiwiMjAiLCIiLCIiXSxbIkdvIC8gbm8tZ28iLCJDaGVja3BvaW50IDI6IGtlZXAgdGhlIEFQSXMgb3Blbiwgb3IgY2xvc2UgdGhlIGdhdGV3YXkgd2hpbGUgdGhlIGNhdXNlIGlzIGZvdW5kIiwiUHJvamVjdCBzcG9uc29yIiwiMTUiLCIiLCIiXSxbIkh5cGVyY2FyZSIsIlB1Ymxpc2ggdGhlIHByb2R1Y3Rpb24gYWRkcmVzc2VzIGFuZCBkb2N1bWVudGF0aW9uIGZvciBkZXZlbG9wZXJzIiwiUHJvZHVjdCBvd25lciIsIjE1IiwiIiwiVGFrZSB0aGUgcHJvZHVjdGlvbiBwYWdlcyBkb3duIl0sWyJIeXBlcmNhcmUiLCJUZWxsIHRoZSBmaXJzdCBwYXJ0bmVycyBhbmQgdGhlIHNlcnZpY2UgZGVzayB0aGF0IHRoZSBBUElzIGFyZSBsaXZlIiwiUHJvdmlkZXIgcmVsYXRpb25zIGxlYWQiLCIxNSIsIiIsIiJdLFsiSHlwZXJjYXJlIiwiU2V0IHRoZSBhbGVydHMgZm9yIGVycm9ycywgcmVmdXNlZCBjYWxscyBhbmQgc2xvdyByZXNwb25zZXMgdG8gdGhlIG9uLWNhbGwgcXVldWUiLCJPcGVyYXRpb25zIGxlYWQiLCIxNSIsIiIsIiJdLFsiSHlwZXJjYXJlIiwiQWdyZWUgdGhlIGRhaWx5IGNoZWNrIG9mIHByaW9yIGF1dGhvcml6YXRpb24gcmVxdWVzdHMgYW5kIHRoZWlyIHJlc3BvbnNlIHRpbWVzIGZvciB0aGUgZmlyc3QgbW9udGgiLCJVdGlsaXphdGlvbiBtYW5hZ2VtZW50IGxlYWQiLCIxNSIsIiIsIiJdLFsiSHlwZXJjYXJlIiwiUmVjb3JkIHRoZSBnby1saXZlIGRhdGUgYW5kIHRoZSBldmlkZW5jZSBvZiB0aGUgdGVzdHMgZm9yIHRoZSBjb21wbGlhbmNlIGZpbGUiLCJDb21wbGlhbmNlIGxlYWQiLCIxNSIsIiIsIiJdLFsiSHlwZXJjYXJlIiwiSGFuZCBvdmVyIHRvIHRoZSBvbi1jYWxsIGVuZ2luZWVyOiB3aGF0IHRvIHdhdGNoLCB0aGUgd2F5IGJhY2ssIGFuZCB3aG8gZGVjaWRlcyB0byB1c2UgaXQiLCJPcGVyYXRpb25zIGxlYWQiLCIxMCIsIiIsIiJdXSwicyI6IjIwMjYtMTItMjdUMTg6MDAifQ) to change them and export your own copy. The same rows as a spreadsheet: [cms-interoperability-api-go-live-cutover-checklist.csv](cms-interoperability-api-go-live-cutover-checklist.csv).

## What usually goes wrong

### The test data hid the live data's problems

APIs tested on clean test copies often meet live data that is incomplete, late or shaped differently. The first real member then sees missing claims. Check the live feeds before the go-live, as task 4 does, and run the validation calls against live data for test members before anyone outside is told the APIs are open.

### Refusals are not tested

Go-live tests prove that the right caller gets the right data. The harder question is whether the wrong caller gets nothing: an app without consent, a provider without a relationship to the patient, an expired registration. Test a refused call as its own task, as here, and check it lands in the log.

### Nobody watches the prior authorization clock

Prior authorization requests that arrive through an API still need decisions in the time the plan is held to. If the new channel's requests are not visible to the team that decides them, they sit unseen. Agree who checks the queue and the response times each day for the first month, and report it.

## Checked against

- [CMS: Interoperability and Prior Authorization final rule (CMS-0057-F)](https://www.cms.gov/priorities/burden-reduction/overview/interoperability/policies-regulations/cms-interoperability-prior-authorization-final-rule-cms-0057-f)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/cms-interoperability-api-go-live-cutover-checklist/?utm_source=github&utm_campaign=cms-interoperability-api-go-live-cutover-checklist). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
