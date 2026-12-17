# Go / no-go checklist for a core system upgrade

A filled-in go / no-go checklist for upgrading a core business system over a weekend: 18 criteria across business, technical, data, support and operations, each with an owner role, whether it is mandatory, its status and the evidence.

The example shows the list at the decision meeting on the Thursday before the upgrade. Fifteen criteria are met, one mandatory criterion is waived with a written reason, and two optional ones are open, so the rules give GO WITH CONDITIONS and name the three conditions.

**GO WITH CONDITIONS. Every mandatory criterion is met or waived with a reason; 3 conditions to close after go-live. 15 of 18 criteria met.**

| # | Area | Criterion | Owner | Mandatory | Status | Evidence | Effect |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Business | UAT signed off by each business owner | Business owners | Yes | Met | Sign-off record dated the Friday before | OK |
| 2 | Business | No period end, payroll run or peak day in the window or the two working days after | Finance lead | Yes | Met | Calendar checked with finance, payroll and operations | OK |
| 3 | Business | Users told the outage times and what changes on Monday | Comms lead | No | Met | Notice sent; reminder scheduled for Friday | OK |
| 4 | Business | Training on the changed screens given to every team | Change lead | No | Not met | Two warehouse shifts still to do; sessions booked for Monday 06:00 | Condition |
| 5 | Technical | Upgrade rehearsed end to end on a copy of production, inside the window | Technical lead | Yes | Met | Rehearsal 2 took 9h 40m against a 14h window | OK |
| 6 | Technical | No open critical or high defects | Test lead | Yes | Met | Defect log at 16:00 today | OK |
| 7 | Technical | Every interface tested against the upgraded version | Integration lead | Yes | Met | 14 of 14 passed end to end | OK |
| 8 | Technical | Customisations and reports retested on the new version | Development lead | Yes | Met | Regression pack run on the rehearsal copy | OK |
| 9 | Technical | The ten most-used transactions respond as fast as today or faster | Technical lead | No | Pending | Load test reruns tonight after an index fix | Condition |
| 10 | Technical | Vendor support arranged for the weekend | Vendor manager | Yes | Met | Named contact and an open case number | OK |
| 11 | Data | A restore from backup proven on this system, with its time measured | Database admin | Yes | Met | Restore took 2h 10m in rehearsal 2 | OK |
| 12 | Data | Before and after reconciliation reports agreed: balances, open items, record counts | Data lead | Yes | Met | Report list signed by the finance lead | OK |
| 13 | Support | Rollback rehearsed end to end, with a latest decision time that leaves room to restore | Technical lead | Yes | Waived | Restore proven in rehearsal 2; switching the interfaces back was walked through on paper only. Sponsor accepts; decision time Sunday 08:00 | Condition |
| 14 | Support | Service desk briefed with known issues and workarounds | Support lead | Yes | Met | Briefing held; knowledge articles published | OK |
| 15 | Support | Hypercare rota covers the first week, early shifts included | Support lead | Yes | Met | Rota published with named roles per shift | OK |
| 16 | Operations | Change approved by the change board; no other change in the window | Change manager | Yes | Met | Approval recorded; freeze notice sent | OK |
| 17 | Operations | Monitoring and scheduled jobs checked against the new version | Operations lead | Yes | Met | Job schedule and alerts tested on the rehearsal copy | OK |
| 18 | Operations | Outside parties that connect to the system told about the outage | Service owner | No | Met | Notices sent to the partner contact list | OK |

[Open these rows in the free Go / no-go decision builder](https://masterinvictus.com/products/go-no-go-builder/?utm_source=github&utm_campaign=core-system-upgrade-go-no-go-checklist#log=v1.eyJrIjoiZ29ub2dvIiwicCI6IkNvcmUgc3lzdGVtIHVwZ3JhZGUiLCJyIjpbWyJCdXNpbmVzcyIsIlVBVCBzaWduZWQgb2ZmIGJ5IGVhY2ggYnVzaW5lc3Mgb3duZXIiLCJCdXNpbmVzcyBvd25lcnMiLCJZZXMiLCJNZXQiLCJTaWduLW9mZiByZWNvcmQgZGF0ZWQgdGhlIEZyaWRheSBiZWZvcmUiXSxbIkJ1c2luZXNzIiwiTm8gcGVyaW9kIGVuZCwgcGF5cm9sbCBydW4gb3IgcGVhayBkYXkgaW4gdGhlIHdpbmRvdyBvciB0aGUgdHdvIHdvcmtpbmcgZGF5cyBhZnRlciIsIkZpbmFuY2UgbGVhZCIsIlllcyIsIk1ldCIsIkNhbGVuZGFyIGNoZWNrZWQgd2l0aCBmaW5hbmNlLCBwYXlyb2xsIGFuZCBvcGVyYXRpb25zIl0sWyJCdXNpbmVzcyIsIlVzZXJzIHRvbGQgdGhlIG91dGFnZSB0aW1lcyBhbmQgd2hhdCBjaGFuZ2VzIG9uIE1vbmRheSIsIkNvbW1zIGxlYWQiLCJObyIsIk1ldCIsIk5vdGljZSBzZW50OyByZW1pbmRlciBzY2hlZHVsZWQgZm9yIEZyaWRheSJdLFsiQnVzaW5lc3MiLCJUcmFpbmluZyBvbiB0aGUgY2hhbmdlZCBzY3JlZW5zIGdpdmVuIHRvIGV2ZXJ5IHRlYW0iLCJDaGFuZ2UgbGVhZCIsIk5vIiwiTm90IG1ldCIsIlR3byB3YXJlaG91c2Ugc2hpZnRzIHN0aWxsIHRvIGRvOyBzZXNzaW9ucyBib29rZWQgZm9yIE1vbmRheSAwNjowMCJdLFsiVGVjaG5pY2FsIiwiVXBncmFkZSByZWhlYXJzZWQgZW5kIHRvIGVuZCBvbiBhIGNvcHkgb2YgcHJvZHVjdGlvbiwgaW5zaWRlIHRoZSB3aW5kb3ciLCJUZWNobmljYWwgbGVhZCIsIlllcyIsIk1ldCIsIlJlaGVhcnNhbCAyIHRvb2sgOWggNDBtIGFnYWluc3QgYSAxNGggd2luZG93Il0sWyJUZWNobmljYWwiLCJObyBvcGVuIGNyaXRpY2FsIG9yIGhpZ2ggZGVmZWN0cyIsIlRlc3QgbGVhZCIsIlllcyIsIk1ldCIsIkRlZmVjdCBsb2cgYXQgMTY6MDAgdG9kYXkiXSxbIlRlY2huaWNhbCIsIkV2ZXJ5IGludGVyZmFjZSB0ZXN0ZWQgYWdhaW5zdCB0aGUgdXBncmFkZWQgdmVyc2lvbiIsIkludGVncmF0aW9uIGxlYWQiLCJZZXMiLCJNZXQiLCIxNCBvZiAxNCBwYXNzZWQgZW5kIHRvIGVuZCJdLFsiVGVjaG5pY2FsIiwiQ3VzdG9taXNhdGlvbnMgYW5kIHJlcG9ydHMgcmV0ZXN0ZWQgb24gdGhlIG5ldyB2ZXJzaW9uIiwiRGV2ZWxvcG1lbnQgbGVhZCIsIlllcyIsIk1ldCIsIlJlZ3Jlc3Npb24gcGFjayBydW4gb24gdGhlIHJlaGVhcnNhbCBjb3B5Il0sWyJUZWNobmljYWwiLCJUaGUgdGVuIG1vc3QtdXNlZCB0cmFuc2FjdGlvbnMgcmVzcG9uZCBhcyBmYXN0IGFzIHRvZGF5IG9yIGZhc3RlciIsIlRlY2huaWNhbCBsZWFkIiwiTm8iLCJQZW5kaW5nIiwiTG9hZCB0ZXN0IHJlcnVucyB0b25pZ2h0IGFmdGVyIGFuIGluZGV4IGZpeCJdLFsiVGVjaG5pY2FsIiwiVmVuZG9yIHN1cHBvcnQgYXJyYW5nZWQgZm9yIHRoZSB3ZWVrZW5kIiwiVmVuZG9yIG1hbmFnZXIiLCJZZXMiLCJNZXQiLCJOYW1lZCBjb250YWN0IGFuZCBhbiBvcGVuIGNhc2UgbnVtYmVyIl0sWyJEYXRhIiwiQSByZXN0b3JlIGZyb20gYmFja3VwIHByb3ZlbiBvbiB0aGlzIHN5c3RlbSwgd2l0aCBpdHMgdGltZSBtZWFzdXJlZCIsIkRhdGFiYXNlIGFkbWluIiwiWWVzIiwiTWV0IiwiUmVzdG9yZSB0b29rIDJoIDEwbSBpbiByZWhlYXJzYWwgMiJdLFsiRGF0YSIsIkJlZm9yZSBhbmQgYWZ0ZXIgcmVjb25jaWxpYXRpb24gcmVwb3J0cyBhZ3JlZWQ6IGJhbGFuY2VzLCBvcGVuIGl0ZW1zLCByZWNvcmQgY291bnRzIiwiRGF0YSBsZWFkIiwiWWVzIiwiTWV0IiwiUmVwb3J0IGxpc3Qgc2lnbmVkIGJ5IHRoZSBmaW5hbmNlIGxlYWQiXSxbIlN1cHBvcnQiLCJSb2xsYmFjayByZWhlYXJzZWQgZW5kIHRvIGVuZCwgd2l0aCBhIGxhdGVzdCBkZWNpc2lvbiB0aW1lIHRoYXQgbGVhdmVzIHJvb20gdG8gcmVzdG9yZSIsIlRlY2huaWNhbCBsZWFkIiwiWWVzIiwiV2FpdmVkIiwiUmVzdG9yZSBwcm92ZW4gaW4gcmVoZWFyc2FsIDI7IHN3aXRjaGluZyB0aGUgaW50ZXJmYWNlcyBiYWNrIHdhcyB3YWxrZWQgdGhyb3VnaCBvbiBwYXBlciBvbmx5LiBTcG9uc29yIGFjY2VwdHM7IGRlY2lzaW9uIHRpbWUgU3VuZGF5IDA4OjAwIl0sWyJTdXBwb3J0IiwiU2VydmljZSBkZXNrIGJyaWVmZWQgd2l0aCBrbm93biBpc3N1ZXMgYW5kIHdvcmthcm91bmRzIiwiU3VwcG9ydCBsZWFkIiwiWWVzIiwiTWV0IiwiQnJpZWZpbmcgaGVsZDsga25vd2xlZGdlIGFydGljbGVzIHB1Ymxpc2hlZCJdLFsiU3VwcG9ydCIsIkh5cGVyY2FyZSByb3RhIGNvdmVycyB0aGUgZmlyc3Qgd2VlaywgZWFybHkgc2hpZnRzIGluY2x1ZGVkIiwiU3VwcG9ydCBsZWFkIiwiWWVzIiwiTWV0IiwiUm90YSBwdWJsaXNoZWQgd2l0aCBuYW1lZCByb2xlcyBwZXIgc2hpZnQiXSxbIk9wZXJhdGlvbnMiLCJDaGFuZ2UgYXBwcm92ZWQgYnkgdGhlIGNoYW5nZSBib2FyZDsgbm8gb3RoZXIgY2hhbmdlIGluIHRoZSB3aW5kb3ciLCJDaGFuZ2UgbWFuYWdlciIsIlllcyIsIk1ldCIsIkFwcHJvdmFsIHJlY29yZGVkOyBmcmVlemUgbm90aWNlIHNlbnQiXSxbIk9wZXJhdGlvbnMiLCJNb25pdG9yaW5nIGFuZCBzY2hlZHVsZWQgam9icyBjaGVja2VkIGFnYWluc3QgdGhlIG5ldyB2ZXJzaW9uIiwiT3BlcmF0aW9ucyBsZWFkIiwiWWVzIiwiTWV0IiwiSm9iIHNjaGVkdWxlIGFuZCBhbGVydHMgdGVzdGVkIG9uIHRoZSByZWhlYXJzYWwgY29weSJdLFsiT3BlcmF0aW9ucyIsIk91dHNpZGUgcGFydGllcyB0aGF0IGNvbm5lY3QgdG8gdGhlIHN5c3RlbSB0b2xkIGFib3V0IHRoZSBvdXRhZ2UiLCJTZXJ2aWNlIG93bmVyIiwiTm8iLCJNZXQiLCJOb3RpY2VzIHNlbnQgdG8gdGhlIHBhcnRuZXIgY29udGFjdCBsaXN0Il1dfQ) to change them and export your own copy. The same rows as a spreadsheet: [core-system-upgrade-go-no-go-checklist.csv](core-system-upgrade-go-no-go-checklist.csv).

## What usually goes wrong

### The criteria are written in the meeting

If the list is first agreed on decision day, every criterion is negotiable and the answer is always go. Agree the criteria, which are mandatory, and what counts as evidence weeks earlier at the steering group. On the day the meeting then only reads statuses, and it can be short.

### A waiver with no reason

Rollback rehearsal is the criterion most often waived, usually because time ran out. A waiver can be a sound decision, as in this example, where the restore itself was proven and the sponsor accepted the rest in writing. A waiver nobody wrote down is a risk nobody accepted, and this builder counts it as not met.

### Go with conditions, and nobody owns the conditions

The honest answer at most go-lives is go with conditions. That is fine if each condition has an owner and a time: here the performance retest reports before the upgrade starts, and the two training sessions are booked for Monday 06:00. Conditions without owners are how known gaps become first-week incidents.

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/core-system-upgrade-go-no-go-checklist/?utm_source=github&utm_campaign=core-system-upgrade-go-no-go-checklist). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
