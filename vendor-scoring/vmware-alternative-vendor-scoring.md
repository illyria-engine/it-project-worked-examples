# Vendor scoring matrix for choosing a VMware alternative

A filled-in vendor scoring matrix for deciding what a VMware estate runs on next: 18 requirements marked Must, Should or Could, four options scored from 0 to 5 (staying and upgrading, two other platforms, the public cloud), weighted totals and a rank.

The options are invented. Staying on the current maker's newer release is scored as a real option beside the others, because the honest comparison includes it. Must counts 5, Should 3 and Could 1; five-year cost is a Should weighted 10, about a seventh of the whole. The two leaders finish close together, which is the usual result and the reason to score the deciding rows again. The public cloud option is knocked out by a Must: two systems on the list have to stay on site.

Why this project has a date: Broadcom's notice gives 11 October 2027 as the end of general support for vSphere 8.0. A date like that forces a decision either way, since upgrading and leaving are both projects.

**Platform B leads with 81.5%, 2.4 points ahead of Stay and upgrade. That is close: score the deciding requirements again together before you choose. Public cloud fails a Must.**

| # | Requirement | Priority | Weight | Stay and upgrade | Platform B | Platform C | Public cloud |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Runs every workload on our list, including the two that must stay on site | Must | 5 | 5 | 5 | 4 | 0 |
| 2 | Each software maker on our list supports its product on this platform, in writing | Must | 5 | 5 | 4 | 3 | 4 |
| 3 | Moves running machines between hosts and restarts them when a host fails | Must | 5 | 5 | 5 | 4 | 4 |
| 4 | Our backup product protects it, and a restore of each workload type has been tested | Must | 5 | 5 | 5 | 3 | 4 |
| 5 | Our recovery design works on it: replication to the second site and a tested failover | Must | 5 | 5 | 4 | 3 | 4 |
| 6 | A tested way to convert our existing machines, with a way back for each | Must | 5 | 5 | 4 | 3 | 3 |
| 7 | Five-year cost: licences by the maker's own measure, support, hardware changes, migration effort, running two platforms during the move | Should | 10 | 1 | 4 | 5 | 2 |
| 8 | Supported on the servers and storage we planned to keep for four more years | Should | 3 | 3 | 3 | 4 | 5 |
| 9 | Skills: what the team knows today, training time, people we could hire | Should | 3 | 5 | 3 | 2 | 3 |
| 10 | Works with the monitoring, automation and configuration tools we run | Should | 3 | 5 | 4 | 3 | 4 |
| 11 | Network features we rely on: virtual switching, segmentation, load balancing | Should | 3 | 5 | 4 | 3 | 4 |
| 12 | Security: access by role, encrypted machines, audit logs, a steady flow of patches | Should | 3 | 4 | 4 | 4 | 5 |
| 13 | Support with agreed response times, and reference customers of our size we can call | Should | 3 | 3 | 4 | 3 | 4 |
| 14 | Contract limits what the price can do at renewal | Should | 3 | 1 | 4 | 4 | 3 |
| 15 | The move can finish before support for our current version ends, at the pace measured in a pilot | Should | 3 | 5 | 3 | 3 | 2 |
| 16 | Runs containers beside virtual machines | Could | 1 | 4 | 4 | 3 | 5 |
| 17 | Self-service for teams to request and resize machines | Could | 1 | 4 | 3 | 3 | 5 |
| 18 | Machines can be exported in an open format if we leave | Could | 1 | 4 | 4 | 5 | 3 |
|  | Weighted score |  |  | 79.1% | 81.5% | 71.3% | 65.1% |
|  | Rank |  |  | 2 | 1 | 3 | 4 (fails a Must) |

[Open these rows in the free Vendor scoring matrix builder](https://masterinvictus.com/products/vendor-scoring-builder/?utm_source=github&utm_campaign=vmware-alternative-vendor-scoring#log=v1.eyJrIjoidmVuZG9yIiwicCI6IlZpcnR1YWxpc2F0aW9uIHBsYXRmb3JtIGNob2ljZSIsInIiOltbIlJ1bnMgZXZlcnkgd29ya2xvYWQgb24gb3VyIGxpc3QsIGluY2x1ZGluZyB0aGUgdHdvIHRoYXQgbXVzdCBzdGF5IG9uIHNpdGUiLCJNdXN0IiwiIiwiNSIsIjUiLCI0IiwiMCJdLFsiRWFjaCBzb2Z0d2FyZSBtYWtlciBvbiBvdXIgbGlzdCBzdXBwb3J0cyBpdHMgcHJvZHVjdCBvbiB0aGlzIHBsYXRmb3JtLCBpbiB3cml0aW5nIiwiTXVzdCIsIiIsIjUiLCI0IiwiMyIsIjQiXSxbIk1vdmVzIHJ1bm5pbmcgbWFjaGluZXMgYmV0d2VlbiBob3N0cyBhbmQgcmVzdGFydHMgdGhlbSB3aGVuIGEgaG9zdCBmYWlscyIsIk11c3QiLCIiLCI1IiwiNSIsIjQiLCI0Il0sWyJPdXIgYmFja3VwIHByb2R1Y3QgcHJvdGVjdHMgaXQsIGFuZCBhIHJlc3RvcmUgb2YgZWFjaCB3b3JrbG9hZCB0eXBlIGhhcyBiZWVuIHRlc3RlZCIsIk11c3QiLCIiLCI1IiwiNSIsIjMiLCI0Il0sWyJPdXIgcmVjb3ZlcnkgZGVzaWduIHdvcmtzIG9uIGl0OiByZXBsaWNhdGlvbiB0byB0aGUgc2Vjb25kIHNpdGUgYW5kIGEgdGVzdGVkIGZhaWxvdmVyIiwiTXVzdCIsIiIsIjUiLCI0IiwiMyIsIjQiXSxbIkEgdGVzdGVkIHdheSB0byBjb252ZXJ0IG91ciBleGlzdGluZyBtYWNoaW5lcywgd2l0aCBhIHdheSBiYWNrIGZvciBlYWNoIiwiTXVzdCIsIiIsIjUiLCI0IiwiMyIsIjMiXSxbIkZpdmUteWVhciBjb3N0OiBsaWNlbmNlcyBieSB0aGUgbWFrZXIncyBvd24gbWVhc3VyZSwgc3VwcG9ydCwgaGFyZHdhcmUgY2hhbmdlcywgbWlncmF0aW9uIGVmZm9ydCwgcnVubmluZyB0d28gcGxhdGZvcm1zIGR1cmluZyB0aGUgbW92ZSIsIlNob3VsZCIsIjEwIiwiMSIsIjQiLCI1IiwiMiJdLFsiU3VwcG9ydGVkIG9uIHRoZSBzZXJ2ZXJzIGFuZCBzdG9yYWdlIHdlIHBsYW5uZWQgdG8ga2VlcCBmb3IgZm91ciBtb3JlIHllYXJzIiwiU2hvdWxkIiwiIiwiMyIsIjMiLCI0IiwiNSJdLFsiU2tpbGxzOiB3aGF0IHRoZSB0ZWFtIGtub3dzIHRvZGF5LCB0cmFpbmluZyB0aW1lLCBwZW9wbGUgd2UgY291bGQgaGlyZSIsIlNob3VsZCIsIiIsIjUiLCIzIiwiMiIsIjMiXSxbIldvcmtzIHdpdGggdGhlIG1vbml0b3JpbmcsIGF1dG9tYXRpb24gYW5kIGNvbmZpZ3VyYXRpb24gdG9vbHMgd2UgcnVuIiwiU2hvdWxkIiwiIiwiNSIsIjQiLCIzIiwiNCJdLFsiTmV0d29yayBmZWF0dXJlcyB3ZSByZWx5IG9uOiB2aXJ0dWFsIHN3aXRjaGluZywgc2VnbWVudGF0aW9uLCBsb2FkIGJhbGFuY2luZyIsIlNob3VsZCIsIiIsIjUiLCI0IiwiMyIsIjQiXSxbIlNlY3VyaXR5OiBhY2Nlc3MgYnkgcm9sZSwgZW5jcnlwdGVkIG1hY2hpbmVzLCBhdWRpdCBsb2dzLCBhIHN0ZWFkeSBmbG93IG9mIHBhdGNoZXMiLCJTaG91bGQiLCIiLCI0IiwiNCIsIjQiLCI1Il0sWyJTdXBwb3J0IHdpdGggYWdyZWVkIHJlc3BvbnNlIHRpbWVzLCBhbmQgcmVmZXJlbmNlIGN1c3RvbWVycyBvZiBvdXIgc2l6ZSB3ZSBjYW4gY2FsbCIsIlNob3VsZCIsIiIsIjMiLCI0IiwiMyIsIjQiXSxbIkNvbnRyYWN0IGxpbWl0cyB3aGF0IHRoZSBwcmljZSBjYW4gZG8gYXQgcmVuZXdhbCIsIlNob3VsZCIsIiIsIjEiLCI0IiwiNCIsIjMiXSxbIlRoZSBtb3ZlIGNhbiBmaW5pc2ggYmVmb3JlIHN1cHBvcnQgZm9yIG91ciBjdXJyZW50IHZlcnNpb24gZW5kcywgYXQgdGhlIHBhY2UgbWVhc3VyZWQgaW4gYSBwaWxvdCIsIlNob3VsZCIsIiIsIjUiLCIzIiwiMyIsIjIiXSxbIlJ1bnMgY29udGFpbmVycyBiZXNpZGUgdmlydHVhbCBtYWNoaW5lcyIsIkNvdWxkIiwiIiwiNCIsIjQiLCIzIiwiNSJdLFsiU2VsZi1zZXJ2aWNlIGZvciB0ZWFtcyB0byByZXF1ZXN0IGFuZCByZXNpemUgbWFjaGluZXMiLCJDb3VsZCIsIiIsIjQiLCIzIiwiMyIsIjUiXSxbIk1hY2hpbmVzIGNhbiBiZSBleHBvcnRlZCBpbiBhbiBvcGVuIGZvcm1hdCBpZiB3ZSBsZWF2ZSIsIkNvdWxkIiwiIiwiNCIsIjQiLCI1IiwiMyJdXSwieCI6WyJTdGF5IGFuZCB1cGdyYWRlIiwiUGxhdGZvcm0gQiIsIlBsYXRmb3JtIEMiLCJQdWJsaWMgY2xvdWQiXX0) to change them and export your own copy. The same rows as a spreadsheet: [vmware-alternative-vendor-scoring.csv](vmware-alternative-vendor-scoring.csv).

## What usually goes wrong

### Staying is left off the sheet

A team that has already decided to leave scores only the alternatives, and a team that has decided to stay scores nothing at all. Put the current maker's upgrade on the same sheet with the same weights. It usually wins on skills and risk and loses on cost and contract terms, and the steering group can then see what the price difference buys or costs.

### The cost row compares licences and stops

The licence quote is the visible number. The larger ones sit beside it: hardware the new platform does not support, months of running two platforms with two sets of backup and monitoring, retraining, and the migration effort itself. Put all of them in one five-year figure per option and weight it heavily, as this example does.

### Nobody asked the software makers

A platform can run a system perfectly and still leave you unsupported, because that system's maker only supports named platforms. One refusal for a critical system outweighs every other row. Ask each maker in writing before scoring, and score the second row from the answers, never from an assumption.

## Checked against

- [Broadcom: end of general support for vSphere 8.0](https://knowledge.broadcom.com/external/article/459135/end-of-general-support-for-vsphere-80.html)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/vmware-alternative-vendor-scoring/?utm_source=github&utm_campaign=vmware-alternative-vendor-scoring). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
