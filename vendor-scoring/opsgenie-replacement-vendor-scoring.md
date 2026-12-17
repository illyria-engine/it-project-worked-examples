# Vendor scoring matrix for replacing Opsgenie

A filled-in vendor scoring matrix for choosing the on-call and alerting tool that replaces Opsgenie: 16 requirements marked Must, Should or Could, three options scored from 0 to 5, weighted totals and a rank, with one option knocked out by a Must.

The options are invented and stand for the publisher's own service management product, a specialist on-call tool, and the alerting built into the monitoring platform already in use. Staying with the same publisher is scored as a real option beside the others. Must counts 5, Should 3 and Could 1; five-year cost is a Should weighted 5. The team runs eight on-call rotations across three time zones and takes alerts from about thirty sources.

Why this project has a date: Atlassian's Opsgenie migration page, read on 11 December 2026, gives 15 December 2027 as the end of support and shutdown, and says data not moved by then is deleted. Edition changes and new sites already ended on 4 June 2025. Moving to the same publisher's service management product is one option on a sheet like this one, scored like the others.

**Option B leads with 85%, 3.9 points ahead of Option A. That is close: score the deciding requirements again together before you choose. Option C fails a Must.**

| # | Requirement | Priority | Weight | Option A | Option B | Option C |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | On-call schedules with rotations, overrides and time zones for all eight teams | Must | 5 | 4 | 5 | 2 |
| 2 | Escalation rules: who is paged next, after how long, until someone acknowledges | Must | 5 | 4 | 5 | 3 |
| 3 | Every alert source we use today can send to it, or a documented interface covers it | Must | 5 | 4 | 4 | 4 |
| 4 | Phone call, text message and mobile app notifications that reach people at night | Must | 5 | 4 | 5 | 0 |
| 5 | Schedules, escalation rules and integrations can be moved over by a tested method | Must | 5 | 5 | 3 | 2 |
| 6 | Alert history we need for incident reviews exported before the old data is deleted | Must | 5 | 4 | 4 | 4 |
| 7 | Grouping and suppression of noisy alerts so one fault pages once | Should | 3 | 3 | 5 | 4 |
| 8 | Incidents link to tickets, chat channels and the status page | Should | 3 | 5 | 4 | 3 |
| 9 | Reports on pages per person, out-of-hours load and time to acknowledge | Should | 3 | 3 | 5 | 2 |
| 10 | Five-year cost: licences by user type, notifications, add-ons, migration effort | Should | 5 | 4 | 3 | 4 |
| 11 | Single sign-on and user provisioning from our identity provider | Should | 3 | 5 | 4 | 4 |
| 12 | Hosting and data location we accept, and all our data exportable when we leave | Should | 3 | 4 | 4 | 4 |
| 13 | Teams can change their own schedules without an administrator | Should | 3 | 4 | 5 | 3 |
| 14 | Heartbeat checks that page when a job stops reporting | Could | 1 | 3 | 4 | 4 |
| 15 | Runbook links and automated first steps attached to an alert | Could | 1 | 3 | 4 | 3 |
| 16 | Stakeholder notifications for people who are not on call | Could | 1 | 4 | 4 | 2 |
|  | Weighted score |  |  | 81.1% | 85% | 58.6% |
|  | Rank |  |  | 2 | 1 | 3 (fails a Must) |

[Open these rows in the free Vendor scoring matrix builder](https://masterinvictus.com/products/vendor-scoring-builder/?utm_source=github&utm_campaign=opsgenie-replacement-vendor-scoring#log=v1.eyJrIjoidmVuZG9yIiwicCI6Ik9wc2dlbmllIHJlcGxhY2VtZW50IiwiciI6W1siT24tY2FsbCBzY2hlZHVsZXMgd2l0aCByb3RhdGlvbnMsIG92ZXJyaWRlcyBhbmQgdGltZSB6b25lcyBmb3IgYWxsIGVpZ2h0IHRlYW1zIiwiTXVzdCIsIiIsIjQiLCI1IiwiMiIsIiJdLFsiRXNjYWxhdGlvbiBydWxlczogd2hvIGlzIHBhZ2VkIG5leHQsIGFmdGVyIGhvdyBsb25nLCB1bnRpbCBzb21lb25lIGFja25vd2xlZGdlcyIsIk11c3QiLCIiLCI0IiwiNSIsIjMiLCIiXSxbIkV2ZXJ5IGFsZXJ0IHNvdXJjZSB3ZSB1c2UgdG9kYXkgY2FuIHNlbmQgdG8gaXQsIG9yIGEgZG9jdW1lbnRlZCBpbnRlcmZhY2UgY292ZXJzIGl0IiwiTXVzdCIsIiIsIjQiLCI0IiwiNCIsIiJdLFsiUGhvbmUgY2FsbCwgdGV4dCBtZXNzYWdlIGFuZCBtb2JpbGUgYXBwIG5vdGlmaWNhdGlvbnMgdGhhdCByZWFjaCBwZW9wbGUgYXQgbmlnaHQiLCJNdXN0IiwiIiwiNCIsIjUiLCIwIiwiIl0sWyJTY2hlZHVsZXMsIGVzY2FsYXRpb24gcnVsZXMgYW5kIGludGVncmF0aW9ucyBjYW4gYmUgbW92ZWQgb3ZlciBieSBhIHRlc3RlZCBtZXRob2QiLCJNdXN0IiwiIiwiNSIsIjMiLCIyIiwiIl0sWyJBbGVydCBoaXN0b3J5IHdlIG5lZWQgZm9yIGluY2lkZW50IHJldmlld3MgZXhwb3J0ZWQgYmVmb3JlIHRoZSBvbGQgZGF0YSBpcyBkZWxldGVkIiwiTXVzdCIsIiIsIjQiLCI0IiwiNCIsIiJdLFsiR3JvdXBpbmcgYW5kIHN1cHByZXNzaW9uIG9mIG5vaXN5IGFsZXJ0cyBzbyBvbmUgZmF1bHQgcGFnZXMgb25jZSIsIlNob3VsZCIsIiIsIjMiLCI1IiwiNCIsIiJdLFsiSW5jaWRlbnRzIGxpbmsgdG8gdGlja2V0cywgY2hhdCBjaGFubmVscyBhbmQgdGhlIHN0YXR1cyBwYWdlIiwiU2hvdWxkIiwiIiwiNSIsIjQiLCIzIiwiIl0sWyJSZXBvcnRzIG9uIHBhZ2VzIHBlciBwZXJzb24sIG91dC1vZi1ob3VycyBsb2FkIGFuZCB0aW1lIHRvIGFja25vd2xlZGdlIiwiU2hvdWxkIiwiIiwiMyIsIjUiLCIyIiwiIl0sWyJGaXZlLXllYXIgY29zdDogbGljZW5jZXMgYnkgdXNlciB0eXBlLCBub3RpZmljYXRpb25zLCBhZGQtb25zLCBtaWdyYXRpb24gZWZmb3J0IiwiU2hvdWxkIiwiNSIsIjQiLCIzIiwiNCIsIiJdLFsiU2luZ2xlIHNpZ24tb24gYW5kIHVzZXIgcHJvdmlzaW9uaW5nIGZyb20gb3VyIGlkZW50aXR5IHByb3ZpZGVyIiwiU2hvdWxkIiwiIiwiNSIsIjQiLCI0IiwiIl0sWyJIb3N0aW5nIGFuZCBkYXRhIGxvY2F0aW9uIHdlIGFjY2VwdCwgYW5kIGFsbCBvdXIgZGF0YSBleHBvcnRhYmxlIHdoZW4gd2UgbGVhdmUiLCJTaG91bGQiLCIiLCI0IiwiNCIsIjQiLCIiXSxbIlRlYW1zIGNhbiBjaGFuZ2UgdGhlaXIgb3duIHNjaGVkdWxlcyB3aXRob3V0IGFuIGFkbWluaXN0cmF0b3IiLCJTaG91bGQiLCIiLCI0IiwiNSIsIjMiLCIiXSxbIkhlYXJ0YmVhdCBjaGVja3MgdGhhdCBwYWdlIHdoZW4gYSBqb2Igc3RvcHMgcmVwb3J0aW5nIiwiQ291bGQiLCIiLCIzIiwiNCIsIjQiLCIiXSxbIlJ1bmJvb2sgbGlua3MgYW5kIGF1dG9tYXRlZCBmaXJzdCBzdGVwcyBhdHRhY2hlZCB0byBhbiBhbGVydCIsIkNvdWxkIiwiIiwiMyIsIjQiLCIzIiwiIl0sWyJTdGFrZWhvbGRlciBub3RpZmljYXRpb25zIGZvciBwZW9wbGUgd2hvIGFyZSBub3Qgb24gY2FsbCIsIkNvdWxkIiwiIiwiNCIsIjQiLCIyIiwiIl1dLCJ4IjpbIk9wdGlvbiBBIiwiT3B0aW9uIEIiLCJPcHRpb24gQyIsIiJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [opsgenie-replacement-vendor-scoring.csv](opsgenie-replacement-vendor-scoring.csv).

## What usually goes wrong

### The alert sources are counted from memory

On-call tools collect alert sources for years: monitoring, cloud accounts, backups, a script someone pointed at the old address. A missed one fails silently, because nothing pages to say it is not paging. Export the list of integrations from the old tool, match each one to an owner, and send a test alert from every source through the new tool before the old one is switched off.

### History is left to the shutdown date

Incident reviews, audits and capacity planning lean on alert history. When a service shuts down, data that was not exported in time is gone. Decide what history you need and for how long, export it early, check that it opens, and make that a Must row so every option is judged on how it gets there.

### Night-time paging is tested in the daytime

A demonstration in office hours shows a notification arriving on a phone on a desk. The question is whether it wakes a person at three in the morning on a phone set to do not disturb. Ask each option to page your own on-call staff overnight during the trial, and score that row from what happened.

## Checked against

- [Atlassian: Opsgenie migration and end of support](https://www.atlassian.com/software/opsgenie/migration)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/opsgenie-replacement-vendor-scoring/?utm_source=github&utm_campaign=opsgenie-replacement-vendor-scoring). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
