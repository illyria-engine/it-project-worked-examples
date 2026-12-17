# Weekly status report for a Windows Server 2016 upgrade programme

A filled-in weekly status report for a programme that moves an estate of servers off Windows Server 2016, one month before the end of extended support: 12 workstreams, each with a red, amber or green rating, a trend, what was done, what is next and what the steering group is asked to decide.

The example is the report for the week ending Friday 11 December 2026, for an estate of about 200 servers. Most of the estate is done. One workstream is red, so the programme is red, and the asks are about the servers that will not make the date: which get new hardware, which get extended updates, and who pays. One amber row has no ask, and the check flags it.

Why this project has a date: Microsoft's lifecycle page gives 12 January 2027 as the last day of extended support for Windows Server 2016 and lists Extended Security Update years to January 2030. Microsoft's own advice is to upgrade to Windows Server 2025, and says the updates can be bought for up to three years by those who cannot upgrade in time.

**Week ending 2026-12-11. Overall RED: 1 red, 4 amber, 7 green. 4 asks for the steering group. 1 workstream flagged.**

| Workstream | RAG | Trend | Done this week | Next week | Ask | Check |
| --- | --- | --- | --- | --- | --- | --- |
| Virtualisation cluster | Red | Worsening | The rolling upgrade stopped: two hosts fail the hardware check for the target version | Quote for two replacement hosts, with delivery dates | Sponsor approves the purchase this week, or accepts the cluster on extended updates for one year | OK |
| Application servers | Amber | Improving | 38 of 61 upgraded; 4 were rolled back because one application's agent failed | The maker's fix is due on the 15th; the remaining 23 over two weekends | Change board approves an extra weekend window on 2 and 3 January | OK |
| Database servers | Amber | Steady | 9 of 15 done; three hold a database version the target system does not support | Size the database upgrade for those three | Decide by Friday the 18th: upgrade those databases too, or buy extended updates for the three servers | OK |
| Supplier-managed systems | Amber | Worsening | Five systems run the old version inside; two suppliers have given no date | Escalate to the two suppliers' account managers |  | Amber with no ask |
| Extended security updates | Amber | Steady | The count of servers that need cover stands at 11; quote received | Order as soon as the count is approved | Budget owner approves the first-year quote by the 18th, so the cover is in place before 12 January | OK |
| Inventory and owners | Green | Steady | Every server has an owner and a decision: upgrade, replace, retire or extend | Weekly discovery scan for servers nobody listed |  | OK |
| File and print servers | Green | Steady | All 14 moved to new servers; old ones switched off | Delete the old servers after the retention period |  | OK |
| Domain controllers | Green | Improving | New domain controllers on the target version are in service at both sites | Remove the last two old ones on 5 January, after the freeze |  | OK |
| Backup and recovery | Green | Steady | A restore test passed for each type of upgraded server | Restore test for the first upgraded database server |  | OK |
| Monitoring and patching | Green | Improving | Patch baselines for the target version are live; monitoring applied to every upgraded server | Remove the old baselines as each group finishes |  | OK |
| Security exceptions | Green | Steady | Draft exception written for servers that will run past the date, with the isolation steps | Review with the security lead; list is final on the 18th |  | OK |
| Change and communications | Green | Steady | Holiday freeze agreed for 19 December to 1 January; owners told their dates | Reminder to owners of the January windows |  | OK |

[Open these rows in the free Weekly status report builder](https://masterinvictus.com/products/status-report-builder/?utm_source=github&utm_campaign=windows-server-2016-upgrade-programme-status-report#log=v1.eyJrIjoic3RhdHVzIiwicCI6IldpbmRvd3MgU2VydmVyIDIwMTYgdXBncmFkZSBwcm9ncmFtbWUiLCJyIjpbWyJJbnZlbnRvcnkgYW5kIG93bmVycyIsIkdyZWVuIiwiU3RlYWR5IiwiRXZlcnkgc2VydmVyIGhhcyBhbiBvd25lciBhbmQgYSBkZWNpc2lvbjogdXBncmFkZSwgcmVwbGFjZSwgcmV0aXJlIG9yIGV4dGVuZCIsIldlZWtseSBkaXNjb3Zlcnkgc2NhbiBmb3Igc2VydmVycyBub2JvZHkgbGlzdGVkIiwiIl0sWyJBcHBsaWNhdGlvbiBzZXJ2ZXJzIiwiQW1iZXIiLCJJbXByb3ZpbmciLCIzOCBvZiA2MSB1cGdyYWRlZDsgNCB3ZXJlIHJvbGxlZCBiYWNrIGJlY2F1c2Ugb25lIGFwcGxpY2F0aW9uJ3MgYWdlbnQgZmFpbGVkIiwiVGhlIG1ha2VyJ3MgZml4IGlzIGR1ZSBvbiB0aGUgMTV0aDsgdGhlIHJlbWFpbmluZyAyMyBvdmVyIHR3byB3ZWVrZW5kcyIsIkNoYW5nZSBib2FyZCBhcHByb3ZlcyBhbiBleHRyYSB3ZWVrZW5kIHdpbmRvdyBvbiAyIGFuZCAzIEphbnVhcnkiXSxbIkZpbGUgYW5kIHByaW50IHNlcnZlcnMiLCJHcmVlbiIsIlN0ZWFkeSIsIkFsbCAxNCBtb3ZlZCB0byBuZXcgc2VydmVyczsgb2xkIG9uZXMgc3dpdGNoZWQgb2ZmIiwiRGVsZXRlIHRoZSBvbGQgc2VydmVycyBhZnRlciB0aGUgcmV0ZW50aW9uIHBlcmlvZCIsIiJdLFsiRG9tYWluIGNvbnRyb2xsZXJzIiwiR3JlZW4iLCJJbXByb3ZpbmciLCJOZXcgZG9tYWluIGNvbnRyb2xsZXJzIG9uIHRoZSB0YXJnZXQgdmVyc2lvbiBhcmUgaW4gc2VydmljZSBhdCBib3RoIHNpdGVzIiwiUmVtb3ZlIHRoZSBsYXN0IHR3byBvbGQgb25lcyBvbiA1IEphbnVhcnksIGFmdGVyIHRoZSBmcmVlemUiLCIiXSxbIkRhdGFiYXNlIHNlcnZlcnMiLCJBbWJlciIsIlN0ZWFkeSIsIjkgb2YgMTUgZG9uZTsgdGhyZWUgaG9sZCBhIGRhdGFiYXNlIHZlcnNpb24gdGhlIHRhcmdldCBzeXN0ZW0gZG9lcyBub3Qgc3VwcG9ydCIsIlNpemUgdGhlIGRhdGFiYXNlIHVwZ3JhZGUgZm9yIHRob3NlIHRocmVlIiwiRGVjaWRlIGJ5IEZyaWRheSB0aGUgMTh0aDogdXBncmFkZSB0aG9zZSBkYXRhYmFzZXMgdG9vLCBvciBidXkgZXh0ZW5kZWQgdXBkYXRlcyBmb3IgdGhlIHRocmVlIHNlcnZlcnMiXSxbIlZpcnR1YWxpc2F0aW9uIGNsdXN0ZXIiLCJSZWQiLCJXb3JzZW5pbmciLCJUaGUgcm9sbGluZyB1cGdyYWRlIHN0b3BwZWQ6IHR3byBob3N0cyBmYWlsIHRoZSBoYXJkd2FyZSBjaGVjayBmb3IgdGhlIHRhcmdldCB2ZXJzaW9uIiwiUXVvdGUgZm9yIHR3byByZXBsYWNlbWVudCBob3N0cywgd2l0aCBkZWxpdmVyeSBkYXRlcyIsIlNwb25zb3IgYXBwcm92ZXMgdGhlIHB1cmNoYXNlIHRoaXMgd2Vlaywgb3IgYWNjZXB0cyB0aGUgY2x1c3RlciBvbiBleHRlbmRlZCB1cGRhdGVzIGZvciBvbmUgeWVhciJdLFsiU3VwcGxpZXItbWFuYWdlZCBzeXN0ZW1zIiwiQW1iZXIiLCJXb3JzZW5pbmciLCJGaXZlIHN5c3RlbXMgcnVuIHRoZSBvbGQgdmVyc2lvbiBpbnNpZGU7IHR3byBzdXBwbGllcnMgaGF2ZSBnaXZlbiBubyBkYXRlIiwiRXNjYWxhdGUgdG8gdGhlIHR3byBzdXBwbGllcnMnIGFjY291bnQgbWFuYWdlcnMiLCIiXSxbIkV4dGVuZGVkIHNlY3VyaXR5IHVwZGF0ZXMiLCJBbWJlciIsIlN0ZWFkeSIsIlRoZSBjb3VudCBvZiBzZXJ2ZXJzIHRoYXQgbmVlZCBjb3ZlciBzdGFuZHMgYXQgMTE7IHF1b3RlIHJlY2VpdmVkIiwiT3JkZXIgYXMgc29vbiBhcyB0aGUgY291bnQgaXMgYXBwcm92ZWQiLCJCdWRnZXQgb3duZXIgYXBwcm92ZXMgdGhlIGZpcnN0LXllYXIgcXVvdGUgYnkgdGhlIDE4dGgsIHNvIHRoZSBjb3ZlciBpcyBpbiBwbGFjZSBiZWZvcmUgMTIgSmFudWFyeSJdLFsiQmFja3VwIGFuZCByZWNvdmVyeSIsIkdyZWVuIiwiU3RlYWR5IiwiQSByZXN0b3JlIHRlc3QgcGFzc2VkIGZvciBlYWNoIHR5cGUgb2YgdXBncmFkZWQgc2VydmVyIiwiUmVzdG9yZSB0ZXN0IGZvciB0aGUgZmlyc3QgdXBncmFkZWQgZGF0YWJhc2Ugc2VydmVyIiwiIl0sWyJNb25pdG9yaW5nIGFuZCBwYXRjaGluZyIsIkdyZWVuIiwiSW1wcm92aW5nIiwiUGF0Y2ggYmFzZWxpbmVzIGZvciB0aGUgdGFyZ2V0IHZlcnNpb24gYXJlIGxpdmU7IG1vbml0b3JpbmcgYXBwbGllZCB0byBldmVyeSB1cGdyYWRlZCBzZXJ2ZXIiLCJSZW1vdmUgdGhlIG9sZCBiYXNlbGluZXMgYXMgZWFjaCBncm91cCBmaW5pc2hlcyIsIiJdLFsiU2VjdXJpdHkgZXhjZXB0aW9ucyIsIkdyZWVuIiwiU3RlYWR5IiwiRHJhZnQgZXhjZXB0aW9uIHdyaXR0ZW4gZm9yIHNlcnZlcnMgdGhhdCB3aWxsIHJ1biBwYXN0IHRoZSBkYXRlLCB3aXRoIHRoZSBpc29sYXRpb24gc3RlcHMiLCJSZXZpZXcgd2l0aCB0aGUgc2VjdXJpdHkgbGVhZDsgbGlzdCBpcyBmaW5hbCBvbiB0aGUgMTh0aCIsIiJdLFsiQ2hhbmdlIGFuZCBjb21tdW5pY2F0aW9ucyIsIkdyZWVuIiwiU3RlYWR5IiwiSG9saWRheSBmcmVlemUgYWdyZWVkIGZvciAxOSBEZWNlbWJlciB0byAxIEphbnVhcnk7IG93bmVycyB0b2xkIHRoZWlyIGRhdGVzIiwiUmVtaW5kZXIgdG8gb3duZXJzIG9mIHRoZSBKYW51YXJ5IHdpbmRvd3MiLCIiXV0sIngiOlsiMjAyNi0xMi0xMSJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [windows-server-2016-upgrade-programme-status-report.csv](windows-server-2016-upgrade-programme-status-report.csv).

## What usually goes wrong

### Ninety percent done, and the hard ten percent left

A programme like this reports by server count, and the count looks good for months because the easy servers go first. What remains in the last month is the cluster, the databases and the systems a supplier controls: the ones with the most depending on them. Report by workstream as here, so a red cluster cannot hide behind a green total.

### Extended updates are decided too late to buy

Paying for extended security updates on a few servers is a sound bridge, and Microsoft sells them for this version. They still have to be counted, approved, bought and put in place before the date, and each step has an owner who may be on holiday. Start the count in the month you first doubt the plan, and put the approval in the report as an ask.

### An amber row with nothing to decide

The supplier-managed systems are amber and worsening, and the row asks for nothing, so the check flags it. A colour without an ask gives the steering group nothing to do except worry. Either the workstream needs a decision, such as the sponsor calling the two suppliers, and the row should say so, or it is under control and should be green.

## Checked against

- [Microsoft Lifecycle: Windows Server 2016](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2016)
- [Windows IT Pro Blog: plan for Windows Server 2016 end of support](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/plan-for-windows-server-2016-and-windows-10-2016-ltsb-end-of/ba-p/4496136)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/windows-server-2016-upgrade-programme-status-report/?utm_source=github&utm_campaign=windows-server-2016-upgrade-programme-status-report). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
