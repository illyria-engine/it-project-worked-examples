# Cutover checklist for an SAP S/4HANA system conversion

A filled-in cutover checklist for the weekend an existing SAP ERP system is converted in place to SAP S/4HANA: 22 tasks from ramp-down through the downtime to the release to users, each with an owner role, a duration and how to undo it.

The example is a system conversion (the same system, converted), not a new implementation. The long task is the conversion tool's downtime phase; its 16 hours here are a stand-in for the time measured in your own last rehearsal. Times run from Friday 18:00.

Why this project has a date: SAP has said mainstream maintenance for SAP Business Suite 7, which includes SAP ERP 6.0, ends on 31 December 2027, with optional extended maintenance to the end of 2030. Check SAP's own pages for the terms that apply to your system.

**Planned: Fri 2027-06-04 18:00 to Sun 2027-06-06 03:15 (33h 15m). 2 go / no-go checkpoints.**

| # | Phase | Task | Owner | Duration | After | Planned start | Planned end | Rollback |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Preparation | Confirm the entry criteria: the last rehearsal on a production copy fitted the window, pre-checks clean, custom code fixes ready to import | Cutover lead | 30m | Start | Fri 2027-06-04 18:00 | Fri 2027-06-04 18:30 |  |
| 2 | Preparation | Finish open work: nothing parked, no unposted updates, queues empty | Finance lead | 1h 30m | 1 | Fri 2027-06-04 18:30 | Fri 2027-06-04 20:00 |  |
| 3 | Preparation | Lock business users and stop the scheduled jobs | Basis lead | 30m | 2 | Fri 2027-06-04 20:00 | Fri 2027-06-04 20:30 | Unlock the users and release the jobs |
| 4 | Preparation | Stop the interfaces; partner systems queue their messages | Integration lead | 30m | 3 | Fri 2027-06-04 20:30 | Fri 2027-06-04 21:00 | Restart the interfaces |
| 5 | Preparation | Run the before pictures: trial balance, open items, stock value, asset values, document counts | Finance lead | 1h | 4 | Fri 2027-06-04 21:00 | Fri 2027-06-04 22:00 |  |
| 6 | Preparation | Take a full backup and confirm it can be restored | Database admin | 2h | 4 | Fri 2027-06-04 21:00 | Fri 2027-06-04 23:00 | This is the restore point for the whole conversion |
| 7 | Go / no-go | Checkpoint 1, start the downtime: before pictures saved, backup confirmed | Cutover lead | 15m | 6 | Fri 2027-06-04 23:00 | Fri 2027-06-04 23:15 |  |
| 8 | Cutover | Run the conversion tool's downtime phase: software update, database move if there is one, data conversion | Basis lead | 16h | 7 | Fri 2027-06-04 23:15 | Sat 2027-06-05 15:15 | Restore the backup from task 6 |
| 9 | Cutover | Run the technical post-steps and the tool's follow-up activities | Basis lead | 2h | 8 | Sat 2027-06-05 15:15 | Sat 2027-06-05 17:15 |  |
| 10 | Cutover | Check the finance data conversion and clear its error log | Finance lead | 2h | 9 | Sat 2027-06-05 17:15 | Sat 2027-06-05 19:15 |  |
| 11 | Cutover | Import the custom code fixes and configuration transports in the rehearsed order | Development lead | 1h 30m | 9 | Sat 2027-06-05 17:15 | Sat 2027-06-05 18:45 |  |
| 12 | Cutover | Activate roles, the new launchpad apps and output forms | Security lead | 1h 30m | 11 | Sat 2027-06-05 18:45 | Sat 2027-06-05 20:15 |  |
| 13 | Validation | Run the after pictures and reconcile them to the before pictures | Finance lead | 2h | 10 | Sat 2027-06-05 19:15 | Sat 2027-06-05 21:15 |  |
| 14 | Validation | Technical checks: jobs, queues, printing, the system log, response of the most-used transactions | Basis lead | 1h | 12 | Sat 2027-06-05 20:15 | Sat 2027-06-05 21:15 |  |
| 15 | Validation | Business smoke test by process: order to cash, procure to pay, record to report, plan to produce | Key users | 3h | 13 | Sat 2027-06-05 21:15 | Sun 2027-06-06 00:15 |  |
| 16 | Validation | Test each interface with one real message in and one out | Integration lead | 1h 30m | 14 | Sat 2027-06-05 21:15 | Sat 2027-06-05 22:45 |  |
| 17 | Go / no-go | Checkpoint 2: release to the business, or restore. Once users post, a restore loses their work | Sponsor | 30m | 15 | Sun 2027-06-06 00:15 | Sun 2027-06-06 00:45 |  |
| 18 | Cutover | Restart the interfaces and release the held messages in order | Integration lead | 1h | 17 | Sun 2027-06-06 00:45 | Sun 2027-06-06 01:45 | Stop the interfaces again and hold the messages |
| 19 | Cutover | Release the scheduled jobs in the planned order | Basis lead | 30m | 18 | Sun 2027-06-06 01:45 | Sun 2027-06-06 02:15 |  |
| 20 | Cutover | Unlock the users | Basis lead | 15m | 19 | Sun 2027-06-06 02:15 | Sun 2027-06-06 02:30 |  |
| 21 | Hypercare | Open the bridge and the issue log; key users on the floor from Monday | Cutover lead | 30m | 20 | Sun 2027-06-06 02:30 | Sun 2027-06-06 03:00 |  |
| 22 | Hypercare | Put the first month-end close on the new system in the hypercare plan as an event of its own | Finance lead | 15m | 21 | Sun 2027-06-06 03:00 | Sun 2027-06-06 03:15 |  |

[Open these rows in the free Cutover checklist builder](https://masterinvictus.com/products/cutover-checklist-builder/?utm_source=github&utm_campaign=s4hana-conversion-cutover-checklist#log=v1.eyJrIjoiY3V0b3ZlciIsInAiOiJTLzRIQU5BIGNvbnZlcnNpb24iLCJyIjpbWyJQcmVwYXJhdGlvbiIsIkNvbmZpcm0gdGhlIGVudHJ5IGNyaXRlcmlhOiB0aGUgbGFzdCByZWhlYXJzYWwgb24gYSBwcm9kdWN0aW9uIGNvcHkgZml0dGVkIHRoZSB3aW5kb3csIHByZS1jaGVja3MgY2xlYW4sIGN1c3RvbSBjb2RlIGZpeGVzIHJlYWR5IHRvIGltcG9ydCIsIkN1dG92ZXIgbGVhZCIsIjMwIiwiIiwiIl0sWyJQcmVwYXJhdGlvbiIsIkZpbmlzaCBvcGVuIHdvcms6IG5vdGhpbmcgcGFya2VkLCBubyB1bnBvc3RlZCB1cGRhdGVzLCBxdWV1ZXMgZW1wdHkiLCJGaW5hbmNlIGxlYWQiLCI5MCIsIiIsIiJdLFsiUHJlcGFyYXRpb24iLCJMb2NrIGJ1c2luZXNzIHVzZXJzIGFuZCBzdG9wIHRoZSBzY2hlZHVsZWQgam9icyIsIkJhc2lzIGxlYWQiLCIzMCIsIiIsIlVubG9jayB0aGUgdXNlcnMgYW5kIHJlbGVhc2UgdGhlIGpvYnMiXSxbIlByZXBhcmF0aW9uIiwiU3RvcCB0aGUgaW50ZXJmYWNlczsgcGFydG5lciBzeXN0ZW1zIHF1ZXVlIHRoZWlyIG1lc3NhZ2VzIiwiSW50ZWdyYXRpb24gbGVhZCIsIjMwIiwiIiwiUmVzdGFydCB0aGUgaW50ZXJmYWNlcyJdLFsiUHJlcGFyYXRpb24iLCJSdW4gdGhlIGJlZm9yZSBwaWN0dXJlczogdHJpYWwgYmFsYW5jZSwgb3BlbiBpdGVtcywgc3RvY2sgdmFsdWUsIGFzc2V0IHZhbHVlcywgZG9jdW1lbnQgY291bnRzIiwiRmluYW5jZSBsZWFkIiwiNjAiLCIiLCIiXSxbIlByZXBhcmF0aW9uIiwiVGFrZSBhIGZ1bGwgYmFja3VwIGFuZCBjb25maXJtIGl0IGNhbiBiZSByZXN0b3JlZCIsIkRhdGFiYXNlIGFkbWluIiwiMTIwIiwiNCIsIlRoaXMgaXMgdGhlIHJlc3RvcmUgcG9pbnQgZm9yIHRoZSB3aG9sZSBjb252ZXJzaW9uIl0sWyJHbyAvIG5vLWdvIiwiQ2hlY2twb2ludCAxLCBzdGFydCB0aGUgZG93bnRpbWU6IGJlZm9yZSBwaWN0dXJlcyBzYXZlZCwgYmFja3VwIGNvbmZpcm1lZCIsIkN1dG92ZXIgbGVhZCIsIjE1IiwiIiwiIl0sWyJDdXRvdmVyIiwiUnVuIHRoZSBjb252ZXJzaW9uIHRvb2wncyBkb3dudGltZSBwaGFzZTogc29mdHdhcmUgdXBkYXRlLCBkYXRhYmFzZSBtb3ZlIGlmIHRoZXJlIGlzIG9uZSwgZGF0YSBjb252ZXJzaW9uIiwiQmFzaXMgbGVhZCIsIjk2MCIsIiIsIlJlc3RvcmUgdGhlIGJhY2t1cCBmcm9tIHRhc2sgNiJdLFsiQ3V0b3ZlciIsIlJ1biB0aGUgdGVjaG5pY2FsIHBvc3Qtc3RlcHMgYW5kIHRoZSB0b29sJ3MgZm9sbG93LXVwIGFjdGl2aXRpZXMiLCJCYXNpcyBsZWFkIiwiMTIwIiwiIiwiIl0sWyJDdXRvdmVyIiwiQ2hlY2sgdGhlIGZpbmFuY2UgZGF0YSBjb252ZXJzaW9uIGFuZCBjbGVhciBpdHMgZXJyb3IgbG9nIiwiRmluYW5jZSBsZWFkIiwiMTIwIiwiIiwiIl0sWyJDdXRvdmVyIiwiSW1wb3J0IHRoZSBjdXN0b20gY29kZSBmaXhlcyBhbmQgY29uZmlndXJhdGlvbiB0cmFuc3BvcnRzIGluIHRoZSByZWhlYXJzZWQgb3JkZXIiLCJEZXZlbG9wbWVudCBsZWFkIiwiOTAiLCI5IiwiIl0sWyJDdXRvdmVyIiwiQWN0aXZhdGUgcm9sZXMsIHRoZSBuZXcgbGF1bmNocGFkIGFwcHMgYW5kIG91dHB1dCBmb3JtcyIsIlNlY3VyaXR5IGxlYWQiLCI5MCIsIiIsIiJdLFsiVmFsaWRhdGlvbiIsIlJ1biB0aGUgYWZ0ZXIgcGljdHVyZXMgYW5kIHJlY29uY2lsZSB0aGVtIHRvIHRoZSBiZWZvcmUgcGljdHVyZXMiLCJGaW5hbmNlIGxlYWQiLCIxMjAiLCIxMCIsIiJdLFsiVmFsaWRhdGlvbiIsIlRlY2huaWNhbCBjaGVja3M6IGpvYnMsIHF1ZXVlcywgcHJpbnRpbmcsIHRoZSBzeXN0ZW0gbG9nLCByZXNwb25zZSBvZiB0aGUgbW9zdC11c2VkIHRyYW5zYWN0aW9ucyIsIkJhc2lzIGxlYWQiLCI2MCIsIjEyIiwiIl0sWyJWYWxpZGF0aW9uIiwiQnVzaW5lc3Mgc21va2UgdGVzdCBieSBwcm9jZXNzOiBvcmRlciB0byBjYXNoLCBwcm9jdXJlIHRvIHBheSwgcmVjb3JkIHRvIHJlcG9ydCwgcGxhbiB0byBwcm9kdWNlIiwiS2V5IHVzZXJzIiwiMTgwIiwiMTMiLCIiXSxbIlZhbGlkYXRpb24iLCJUZXN0IGVhY2ggaW50ZXJmYWNlIHdpdGggb25lIHJlYWwgbWVzc2FnZSBpbiBhbmQgb25lIG91dCIsIkludGVncmF0aW9uIGxlYWQiLCI5MCIsIjE0IiwiIl0sWyJHbyAvIG5vLWdvIiwiQ2hlY2twb2ludCAyOiByZWxlYXNlIHRvIHRoZSBidXNpbmVzcywgb3IgcmVzdG9yZS4gT25jZSB1c2VycyBwb3N0LCBhIHJlc3RvcmUgbG9zZXMgdGhlaXIgd29yayIsIlNwb25zb3IiLCIzMCIsIjE1IiwiIl0sWyJDdXRvdmVyIiwiUmVzdGFydCB0aGUgaW50ZXJmYWNlcyBhbmQgcmVsZWFzZSB0aGUgaGVsZCBtZXNzYWdlcyBpbiBvcmRlciIsIkludGVncmF0aW9uIGxlYWQiLCI2MCIsIiIsIlN0b3AgdGhlIGludGVyZmFjZXMgYWdhaW4gYW5kIGhvbGQgdGhlIG1lc3NhZ2VzIl0sWyJDdXRvdmVyIiwiUmVsZWFzZSB0aGUgc2NoZWR1bGVkIGpvYnMgaW4gdGhlIHBsYW5uZWQgb3JkZXIiLCJCYXNpcyBsZWFkIiwiMzAiLCIiLCIiXSxbIkN1dG92ZXIiLCJVbmxvY2sgdGhlIHVzZXJzIiwiQmFzaXMgbGVhZCIsIjE1IiwiIiwiIl0sWyJIeXBlcmNhcmUiLCJPcGVuIHRoZSBicmlkZ2UgYW5kIHRoZSBpc3N1ZSBsb2c7IGtleSB1c2VycyBvbiB0aGUgZmxvb3IgZnJvbSBNb25kYXkiLCJDdXRvdmVyIGxlYWQiLCIzMCIsIiIsIiJdLFsiSHlwZXJjYXJlIiwiUHV0IHRoZSBmaXJzdCBtb250aC1lbmQgY2xvc2Ugb24gdGhlIG5ldyBzeXN0ZW0gaW4gdGhlIGh5cGVyY2FyZSBwbGFuIGFzIGFuIGV2ZW50IG9mIGl0cyBvd24iLCJGaW5hbmNlIGxlYWQiLCIxNSIsIiIsIiJdXSwicyI6IjIwMjctMDYtMDRUMTg6MDAifQ) to change them and export your own copy. The same rows as a spreadsheet: [s4hana-conversion-cutover-checklist.csv](s4hana-conversion-cutover-checklist.csv).

## What usually goes wrong

### The downtime does not fit the weekend

The length of task 8 depends on your data volume and hardware, and only a rehearsal on a full copy of production measures it. Teams that rehearse on a small system learn the real number on the night. If the measured time is too long, the levers are before the weekend: archive old data, tune the tool's settings with your technical partner, or agree a longer outage.

### Finance data that was never clean

The conversion checks finance data that the old system tolerated for years, and inconsistencies that nobody knew about stop it or fill the error log in task 10. Run the consistency checks in every rehearsal and correct the data in production well before the cutover. An error first seen on the night has no owner awake to judge it.

### The point of no return is passed without anyone saying so

Until users post, the way back is a restore of task 6. After the first real posting, a restore throws that work away, and after the interfaces release their queues, partner systems are out of step too. Put the decision in the table (task 17), give it one named owner, and set a latest time for it that still leaves room to restore before Monday.

## Checked against

- [SAP Support: maintenance strategy for SAP S/4HANA and SAP Business Suite 7](https://support.sap.com/en/release-upgrade-maintenance/maintenance-information/maintenance-strategy/s4hana-business-suite7.html)
- [SAP News, October 2026: beyond 2030 for SAP Business Suite 7 customers](https://news.sap.com/2026/10/beyond-2030-sap-business-suite-7-sap-netweaver-customers-third-party-databases-java/)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/s4hana-conversion-cutover-checklist/?utm_source=github&utm_campaign=s4hana-conversion-cutover-checklist). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
