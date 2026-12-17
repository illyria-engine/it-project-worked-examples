# Cutover checklist for moving off Azure Av2, B, F and G VM series

A filled-in cutover checklist for one maintenance window in which a small business application's virtual machines move off the Av2, B (v1), F or G series to a current series: 16 tasks from the last checks to the handover, each with an owner role, a duration and how to undo it.

The example is the second of five windows in a programme that moves about 60 virtual machines. This window covers one application: a web server on a burstable B series size, a job server on an F series size and a search server on a G series size. The target sizes were tested on copies, and the region has capacity for them. Times run from Saturday 20:00.

Why this project has a date: Microsoft's list of retired Azure virtual machine sizes, read on 11 December 2026, gives 15 November 2028 as the retirement date of the Av2, Amv2, B (v1), F, Fs, Fsv2, G, Gs and Lsv2 series. Other series on the same list retire on other dates. Check the list again before you plan, in case the dates have moved.

**Planned: Sat 2028-06-10 20:00 to Sun 2028-06-11 01:00 (5h). 2 go / no-go checkpoints.**

| # | Phase | Task | Owner | Duration | After | Planned start | Planned end | Rollback |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Preparation | Confirm the entry criteria: the target sizes were tested with this application, the region shows capacity for them, last night's backups of all three machines completed | Cutover lead | 15m | Start | Sat 2028-06-10 20:00 | Sat 2028-06-10 20:15 |  |
| 2 | Preparation | Tell users and the service desk the window has started; put monitoring into maintenance mode | Service desk lead | 10m | 1 | Sat 2028-06-10 20:15 | Sat 2028-06-10 20:25 | Take monitoring out of maintenance mode |
| 3 | Preparation | Record the before pictures: size, disks, network settings, CPU credits on the B series machine and the response time of the main page | Platform engineer | 20m | 2 | Sat 2028-06-10 20:25 | Sat 2028-06-10 20:45 |  |
| 4 | Preparation | Check each target size supports the machine's disks, network settings and image, including any temporary disk the application relies on | Platform engineer | 20m | 3 | Sat 2028-06-10 20:45 | Sat 2028-06-10 21:05 |  |
| 5 | Go / no-go | Checkpoint 1, start the resize: backups good, the target sizes checked for every machine | Cutover lead | 10m | 4 | Sat 2028-06-10 21:05 | Sat 2028-06-10 21:15 |  |
| 6 | Cutover | Stop the application service, then resize the job server from the F series size | Application owner | 30m | 5 | Sat 2028-06-10 21:15 | Sat 2028-06-10 21:45 | Resize back to the old size and start the service |
| 7 | Cutover | Stop the search service cleanly, then resize the search server from the G series size | Platform engineer | 40m | 6 | Sat 2028-06-10 21:45 | Sat 2028-06-10 22:25 | Resize back to the old size and start the service |
| 8 | Cutover | Take the web server out of use and resize it from the B series size | Platform engineer | 30m | 7 | Sat 2028-06-10 22:25 | Sat 2028-06-10 22:55 | Resize back to the old size and return it to use |
| 9 | Cutover | Start the search service, then the job server, then the web server | Platform engineer | 20m | 8 | Sat 2028-06-10 22:55 | Sat 2028-06-10 23:15 |  |
| 10 | Validation | Compare every machine with the before pictures: size changed, disks, network and settings the same | Platform engineer | 20m | 9 | Sat 2028-06-10 23:15 | Sat 2028-06-10 23:35 |  |
| 11 | Validation | Application test: sign in, one read and one write per main function, one search, the slowest scheduled job | Key users | 30m | 10 | Sat 2028-06-10 23:35 | Sun 2028-06-11 00:05 |  |
| 12 | Go / no-go | Checkpoint 2: keep the new sizes, or resize back the machines that misbehave | Application owner | 10m | 11 | Sun 2028-06-11 00:05 | Sun 2028-06-11 00:15 |  |
| 13 | Hypercare | Take monitoring out of maintenance mode; tell users and the service desk | Service desk lead | 10m | 12 | Sun 2028-06-11 00:15 | Sun 2028-06-11 00:25 |  |
| 14 | Hypercare | Update the inventory: these three machines off the retiring series, with the date | Platform engineer | 10m | 13 | Sun 2028-06-11 00:25 | Sun 2028-06-11 00:35 |  |
| 15 | Hypercare | Check the reservations and savings plans still cover the new sizes; raise a change where they do not | Cloud cost lead | 15m | 14 | Sun 2028-06-11 00:35 | Sun 2028-06-11 00:50 |  |
| 16 | Hypercare | Hand over to the on-call engineer and confirm the next window's group | Cutover lead | 10m | 15 | Sun 2028-06-11 00:50 | Sun 2028-06-11 01:00 |  |

[Open these rows in the free Cutover checklist builder](https://masterinvictus.com/products/cutover-checklist-builder/?utm_source=github&utm_campaign=azure-vm-av2-b-f-g#log=v1.eyJrIjoiY3V0b3ZlciIsInAiOiJSZXRpcmluZyBWTSBzZXJpZXMgcmVzaXplIiwiciI6W1siUHJlcGFyYXRpb24iLCJDb25maXJtIHRoZSBlbnRyeSBjcml0ZXJpYTogdGhlIHRhcmdldCBzaXplcyB3ZXJlIHRlc3RlZCB3aXRoIHRoaXMgYXBwbGljYXRpb24sIHRoZSByZWdpb24gc2hvd3MgY2FwYWNpdHkgZm9yIHRoZW0sIGxhc3QgbmlnaHQncyBiYWNrdXBzIG9mIGFsbCB0aHJlZSBtYWNoaW5lcyBjb21wbGV0ZWQiLCJDdXRvdmVyIGxlYWQiLCIxNSIsIiIsIiJdLFsiUHJlcGFyYXRpb24iLCJUZWxsIHVzZXJzIGFuZCB0aGUgc2VydmljZSBkZXNrIHRoZSB3aW5kb3cgaGFzIHN0YXJ0ZWQ7IHB1dCBtb25pdG9yaW5nIGludG8gbWFpbnRlbmFuY2UgbW9kZSIsIlNlcnZpY2UgZGVzayBsZWFkIiwiMTAiLCIiLCJUYWtlIG1vbml0b3Jpbmcgb3V0IG9mIG1haW50ZW5hbmNlIG1vZGUiXSxbIlByZXBhcmF0aW9uIiwiUmVjb3JkIHRoZSBiZWZvcmUgcGljdHVyZXM6IHNpemUsIGRpc2tzLCBuZXR3b3JrIHNldHRpbmdzLCBDUFUgY3JlZGl0cyBvbiB0aGUgQiBzZXJpZXMgbWFjaGluZSBhbmQgdGhlIHJlc3BvbnNlIHRpbWUgb2YgdGhlIG1haW4gcGFnZSIsIlBsYXRmb3JtIGVuZ2luZWVyIiwiMjAiLCIiLCIiXSxbIlByZXBhcmF0aW9uIiwiQ2hlY2sgZWFjaCB0YXJnZXQgc2l6ZSBzdXBwb3J0cyB0aGUgbWFjaGluZSdzIGRpc2tzLCBuZXR3b3JrIHNldHRpbmdzIGFuZCBpbWFnZSwgaW5jbHVkaW5nIGFueSB0ZW1wb3JhcnkgZGlzayB0aGUgYXBwbGljYXRpb24gcmVsaWVzIG9uIiwiUGxhdGZvcm0gZW5naW5lZXIiLCIyMCIsIiIsIiJdLFsiR28gLyBuby1nbyIsIkNoZWNrcG9pbnQgMSwgc3RhcnQgdGhlIHJlc2l6ZTogYmFja3VwcyBnb29kLCB0aGUgdGFyZ2V0IHNpemVzIGNoZWNrZWQgZm9yIGV2ZXJ5IG1hY2hpbmUiLCJDdXRvdmVyIGxlYWQiLCIxMCIsIiIsIiJdLFsiQ3V0b3ZlciIsIlN0b3AgdGhlIGFwcGxpY2F0aW9uIHNlcnZpY2UsIHRoZW4gcmVzaXplIHRoZSBqb2Igc2VydmVyIGZyb20gdGhlIEYgc2VyaWVzIHNpemUiLCJBcHBsaWNhdGlvbiBvd25lciIsIjMwIiwiIiwiUmVzaXplIGJhY2sgdG8gdGhlIG9sZCBzaXplIGFuZCBzdGFydCB0aGUgc2VydmljZSJdLFsiQ3V0b3ZlciIsIlN0b3AgdGhlIHNlYXJjaCBzZXJ2aWNlIGNsZWFubHksIHRoZW4gcmVzaXplIHRoZSBzZWFyY2ggc2VydmVyIGZyb20gdGhlIEcgc2VyaWVzIHNpemUiLCJQbGF0Zm9ybSBlbmdpbmVlciIsIjQwIiwiIiwiUmVzaXplIGJhY2sgdG8gdGhlIG9sZCBzaXplIGFuZCBzdGFydCB0aGUgc2VydmljZSJdLFsiQ3V0b3ZlciIsIlRha2UgdGhlIHdlYiBzZXJ2ZXIgb3V0IG9mIHVzZSBhbmQgcmVzaXplIGl0IGZyb20gdGhlIEIgc2VyaWVzIHNpemUiLCJQbGF0Zm9ybSBlbmdpbmVlciIsIjMwIiwiIiwiUmVzaXplIGJhY2sgdG8gdGhlIG9sZCBzaXplIGFuZCByZXR1cm4gaXQgdG8gdXNlIl0sWyJDdXRvdmVyIiwiU3RhcnQgdGhlIHNlYXJjaCBzZXJ2aWNlLCB0aGVuIHRoZSBqb2Igc2VydmVyLCB0aGVuIHRoZSB3ZWIgc2VydmVyIiwiUGxhdGZvcm0gZW5naW5lZXIiLCIyMCIsIiIsIiJdLFsiVmFsaWRhdGlvbiIsIkNvbXBhcmUgZXZlcnkgbWFjaGluZSB3aXRoIHRoZSBiZWZvcmUgcGljdHVyZXM6IHNpemUgY2hhbmdlZCwgZGlza3MsIG5ldHdvcmsgYW5kIHNldHRpbmdzIHRoZSBzYW1lIiwiUGxhdGZvcm0gZW5naW5lZXIiLCIyMCIsIiIsIiJdLFsiVmFsaWRhdGlvbiIsIkFwcGxpY2F0aW9uIHRlc3Q6IHNpZ24gaW4sIG9uZSByZWFkIGFuZCBvbmUgd3JpdGUgcGVyIG1haW4gZnVuY3Rpb24sIG9uZSBzZWFyY2gsIHRoZSBzbG93ZXN0IHNjaGVkdWxlZCBqb2IiLCJLZXkgdXNlcnMiLCIzMCIsIiIsIiJdLFsiR28gLyBuby1nbyIsIkNoZWNrcG9pbnQgMjoga2VlcCB0aGUgbmV3IHNpemVzLCBvciByZXNpemUgYmFjayB0aGUgbWFjaGluZXMgdGhhdCBtaXNiZWhhdmUiLCJBcHBsaWNhdGlvbiBvd25lciIsIjEwIiwiIiwiIl0sWyJIeXBlcmNhcmUiLCJUYWtlIG1vbml0b3Jpbmcgb3V0IG9mIG1haW50ZW5hbmNlIG1vZGU7IHRlbGwgdXNlcnMgYW5kIHRoZSBzZXJ2aWNlIGRlc2siLCJTZXJ2aWNlIGRlc2sgbGVhZCIsIjEwIiwiIiwiIl0sWyJIeXBlcmNhcmUiLCJVcGRhdGUgdGhlIGludmVudG9yeTogdGhlc2UgdGhyZWUgbWFjaGluZXMgb2ZmIHRoZSByZXRpcmluZyBzZXJpZXMsIHdpdGggdGhlIGRhdGUiLCJQbGF0Zm9ybSBlbmdpbmVlciIsIjEwIiwiIiwiIl0sWyJIeXBlcmNhcmUiLCJDaGVjayB0aGUgcmVzZXJ2YXRpb25zIGFuZCBzYXZpbmdzIHBsYW5zIHN0aWxsIGNvdmVyIHRoZSBuZXcgc2l6ZXM7IHJhaXNlIGEgY2hhbmdlIHdoZXJlIHRoZXkgZG8gbm90IiwiQ2xvdWQgY29zdCBsZWFkIiwiMTUiLCIiLCIiXSxbIkh5cGVyY2FyZSIsIkhhbmQgb3ZlciB0byB0aGUgb24tY2FsbCBlbmdpbmVlciBhbmQgY29uZmlybSB0aGUgbmV4dCB3aW5kb3cncyBncm91cCIsIkN1dG92ZXIgbGVhZCIsIjEwIiwiIiwiIl1dLCJzIjoiMjAyOC0wNi0xMFQyMDowMCJ9) to change them and export your own copy. The same rows as a spreadsheet: [azure-vm-av2-b-f-g.csv](azure-vm-av2-b-f-g.csv).

## What usually goes wrong

### A burstable machine is resized like a steady one

A B series machine runs well below its limit most of the time and spends credits when it bursts. Its replacement may behave differently under the same load. Record the credit use before the window, as task 3 does, and compare the new size under the same load before you keep it.

### The temporary disk is forgotten

Some older sizes have a local temporary disk and some newer sizes have none. An application that writes scratch files there can fail after the resize with no error from Azure. Check for it before the window, as task 4 does, and move the files to a data disk first.

### The dates are read from one series

Microsoft's list gives the same date for these series but other series on it retire earlier or later, and capacity growth for the old sizes is restricted before the date. Build the programme from your own inventory against the whole list, and start with the machines on the series you cannot get more of.

## Checked against

- [Microsoft Learn: list of retired Azure virtual machine sizes](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/retirement/retired-sizes-list)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/azure-vm-av2-b-f-g/?utm_source=github&utm_campaign=azure-vm-av2-b-f-g). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
