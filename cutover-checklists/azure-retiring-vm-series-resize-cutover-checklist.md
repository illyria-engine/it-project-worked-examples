# Cutover checklist for resizing retiring Azure VM series

A filled-in cutover checklist for one maintenance window in which an application's virtual machines move from a retiring Azure series to a current one: 18 tasks from the last checks to the handover, each with an owner role, a duration and how to undo it.

The example is the third of eight windows in a programme that resizes about 120 virtual machines. This window covers one application: two web servers behind a load balancer, an application server and a database server. The target size was tested on a copy of the application server, and the region has capacity for it. Times run from Saturday 20:00.

Why this project has a date: Microsoft's list of retired Azure virtual machine sizes, read on 11 December 2026, gives 1 May 2028 as the retirement date of the D, Ds, Dv2, Dsv2 and Ls series. Other series on the same list retire on other dates. Check the list again before you plan, in case the dates have moved.

**Planned: Sat 2027-03-13 20:00 to Sun 2027-03-14 01:45 (5h 45m). 2 go / no-go checkpoints.**

| # | Phase | Task | Owner | Duration | After | Planned start | Planned end | Rollback |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Preparation | Confirm the entry criteria: the target size was tested with this application, the region shows capacity for it, the backups of all four machines completed last night | Cutover lead | 15m | Start | Sat 2027-03-13 20:00 | Sat 2027-03-13 20:15 |  |
| 2 | Preparation | Tell users and the service desk the window has started; put monitoring into maintenance mode | Service desk lead | 10m | 1 | Sat 2027-03-13 20:15 | Sat 2027-03-13 20:25 | Take monitoring out of maintenance mode |
| 3 | Preparation | Record the before pictures: size, disks, network settings and the response time of the main page for each machine | Platform engineer | 20m | 2 | Sat 2027-03-13 20:25 | Sat 2027-03-13 20:45 |  |
| 4 | Preparation | Check the target size supports each machine's disks, network settings and operating system image | Platform engineer | 20m | 3 | Sat 2027-03-13 20:45 | Sat 2027-03-13 21:05 |  |
| 5 | Go / no-go | Checkpoint 1, start the resize: backups good, the target size checked for every machine | Cutover lead | 10m | 4 | Sat 2027-03-13 21:05 | Sat 2027-03-13 21:15 |  |
| 6 | Cutover | Take the first web server out of the load balancer and resize it | Platform engineer | 30m | 5 | Sat 2027-03-13 21:15 | Sat 2027-03-13 21:45 | Resize back to the old size and return it to the load balancer |
| 7 | Validation | Check the first web server: it starts, its disks and network are as before, the site answers on it | Platform engineer | 15m | 6 | Sat 2027-03-13 21:45 | Sat 2027-03-13 22:00 |  |
| 8 | Cutover | Return it to the load balancer; take the second web server out and resize it | Platform engineer | 30m | 7 | Sat 2027-03-13 22:00 | Sat 2027-03-13 22:30 | Resize back to the old size and return it to the load balancer |
| 9 | Cutover | Stop the application service, then resize the application server | Application owner | 30m | 8 | Sat 2027-03-13 22:30 | Sat 2027-03-13 23:00 | Resize back to the old size and start the service |
| 10 | Cutover | Stop the database cleanly, then resize the database server | Database admin | 40m | 9 | Sat 2027-03-13 23:00 | Sat 2027-03-13 23:40 | Resize back to the old size and start the database |
| 11 | Cutover | Start the database, then the application service | Database admin | 20m | 10 | Sat 2027-03-13 23:40 | Sun 2027-03-14 00:00 |  |
| 12 | Validation | Compare every machine with the before pictures: size changed, disks, network and settings the same | Platform engineer | 20m | 11 | Sun 2027-03-14 00:00 | Sun 2027-03-14 00:20 |  |
| 13 | Validation | Application test: sign in, one read and one write per main function, the slowest known report | Key users | 30m | 12 | Sun 2027-03-14 00:20 | Sun 2027-03-14 00:50 |  |
| 14 | Go / no-go | Checkpoint 2: keep the new sizes, or resize back the machines that misbehave | Application owner | 10m | 13 | Sun 2027-03-14 00:50 | Sun 2027-03-14 01:00 |  |
| 15 | Hypercare | Take monitoring out of maintenance mode; tell users and the service desk | Service desk lead | 10m | 14 | Sun 2027-03-14 01:00 | Sun 2027-03-14 01:10 |  |
| 16 | Hypercare | Update the inventory: these four machines off the retiring series, with the date | Platform engineer | 10m | 15 | Sun 2027-03-14 01:10 | Sun 2027-03-14 01:20 |  |
| 17 | Hypercare | Check the reservations and savings plans still cover the new sizes; raise a change where they do not | Cloud cost lead | 15m | 16 | Sun 2027-03-14 01:20 | Sun 2027-03-14 01:35 |  |
| 18 | Hypercare | Hand over to the on-call engineer and confirm the next window's group | Cutover lead | 10m | 17 | Sun 2027-03-14 01:35 | Sun 2027-03-14 01:45 |  |

[Open these rows in the free Cutover checklist builder](https://masterinvictus.com/products/cutover-checklist-builder/?utm_source=github&utm_campaign=azure-retiring-vm-series-resize-cutover-checklist#log=v1.eyJrIjoiY3V0b3ZlciIsInAiOiJSZXRpcmluZyBWTSBzZXJpZXMgcmVzaXplIiwiciI6W1siUHJlcGFyYXRpb24iLCJDb25maXJtIHRoZSBlbnRyeSBjcml0ZXJpYTogdGhlIHRhcmdldCBzaXplIHdhcyB0ZXN0ZWQgd2l0aCB0aGlzIGFwcGxpY2F0aW9uLCB0aGUgcmVnaW9uIHNob3dzIGNhcGFjaXR5IGZvciBpdCwgdGhlIGJhY2t1cHMgb2YgYWxsIGZvdXIgbWFjaGluZXMgY29tcGxldGVkIGxhc3QgbmlnaHQiLCJDdXRvdmVyIGxlYWQiLCIxNSIsIiIsIiJdLFsiUHJlcGFyYXRpb24iLCJUZWxsIHVzZXJzIGFuZCB0aGUgc2VydmljZSBkZXNrIHRoZSB3aW5kb3cgaGFzIHN0YXJ0ZWQ7IHB1dCBtb25pdG9yaW5nIGludG8gbWFpbnRlbmFuY2UgbW9kZSIsIlNlcnZpY2UgZGVzayBsZWFkIiwiMTAiLCIiLCJUYWtlIG1vbml0b3Jpbmcgb3V0IG9mIG1haW50ZW5hbmNlIG1vZGUiXSxbIlByZXBhcmF0aW9uIiwiUmVjb3JkIHRoZSBiZWZvcmUgcGljdHVyZXM6IHNpemUsIGRpc2tzLCBuZXR3b3JrIHNldHRpbmdzIGFuZCB0aGUgcmVzcG9uc2UgdGltZSBvZiB0aGUgbWFpbiBwYWdlIGZvciBlYWNoIG1hY2hpbmUiLCJQbGF0Zm9ybSBlbmdpbmVlciIsIjIwIiwiIiwiIl0sWyJQcmVwYXJhdGlvbiIsIkNoZWNrIHRoZSB0YXJnZXQgc2l6ZSBzdXBwb3J0cyBlYWNoIG1hY2hpbmUncyBkaXNrcywgbmV0d29yayBzZXR0aW5ncyBhbmQgb3BlcmF0aW5nIHN5c3RlbSBpbWFnZSIsIlBsYXRmb3JtIGVuZ2luZWVyIiwiMjAiLCIiLCIiXSxbIkdvIC8gbm8tZ28iLCJDaGVja3BvaW50IDEsIHN0YXJ0IHRoZSByZXNpemU6IGJhY2t1cHMgZ29vZCwgdGhlIHRhcmdldCBzaXplIGNoZWNrZWQgZm9yIGV2ZXJ5IG1hY2hpbmUiLCJDdXRvdmVyIGxlYWQiLCIxMCIsIiIsIiJdLFsiQ3V0b3ZlciIsIlRha2UgdGhlIGZpcnN0IHdlYiBzZXJ2ZXIgb3V0IG9mIHRoZSBsb2FkIGJhbGFuY2VyIGFuZCByZXNpemUgaXQiLCJQbGF0Zm9ybSBlbmdpbmVlciIsIjMwIiwiIiwiUmVzaXplIGJhY2sgdG8gdGhlIG9sZCBzaXplIGFuZCByZXR1cm4gaXQgdG8gdGhlIGxvYWQgYmFsYW5jZXIiXSxbIlZhbGlkYXRpb24iLCJDaGVjayB0aGUgZmlyc3Qgd2ViIHNlcnZlcjogaXQgc3RhcnRzLCBpdHMgZGlza3MgYW5kIG5ldHdvcmsgYXJlIGFzIGJlZm9yZSwgdGhlIHNpdGUgYW5zd2VycyBvbiBpdCIsIlBsYXRmb3JtIGVuZ2luZWVyIiwiMTUiLCIiLCIiXSxbIkN1dG92ZXIiLCJSZXR1cm4gaXQgdG8gdGhlIGxvYWQgYmFsYW5jZXI7IHRha2UgdGhlIHNlY29uZCB3ZWIgc2VydmVyIG91dCBhbmQgcmVzaXplIGl0IiwiUGxhdGZvcm0gZW5naW5lZXIiLCIzMCIsIiIsIlJlc2l6ZSBiYWNrIHRvIHRoZSBvbGQgc2l6ZSBhbmQgcmV0dXJuIGl0IHRvIHRoZSBsb2FkIGJhbGFuY2VyIl0sWyJDdXRvdmVyIiwiU3RvcCB0aGUgYXBwbGljYXRpb24gc2VydmljZSwgdGhlbiByZXNpemUgdGhlIGFwcGxpY2F0aW9uIHNlcnZlciIsIkFwcGxpY2F0aW9uIG93bmVyIiwiMzAiLCIiLCJSZXNpemUgYmFjayB0byB0aGUgb2xkIHNpemUgYW5kIHN0YXJ0IHRoZSBzZXJ2aWNlIl0sWyJDdXRvdmVyIiwiU3RvcCB0aGUgZGF0YWJhc2UgY2xlYW5seSwgdGhlbiByZXNpemUgdGhlIGRhdGFiYXNlIHNlcnZlciIsIkRhdGFiYXNlIGFkbWluIiwiNDAiLCIiLCJSZXNpemUgYmFjayB0byB0aGUgb2xkIHNpemUgYW5kIHN0YXJ0IHRoZSBkYXRhYmFzZSJdLFsiQ3V0b3ZlciIsIlN0YXJ0IHRoZSBkYXRhYmFzZSwgdGhlbiB0aGUgYXBwbGljYXRpb24gc2VydmljZSIsIkRhdGFiYXNlIGFkbWluIiwiMjAiLCIiLCIiXSxbIlZhbGlkYXRpb24iLCJDb21wYXJlIGV2ZXJ5IG1hY2hpbmUgd2l0aCB0aGUgYmVmb3JlIHBpY3R1cmVzOiBzaXplIGNoYW5nZWQsIGRpc2tzLCBuZXR3b3JrIGFuZCBzZXR0aW5ncyB0aGUgc2FtZSIsIlBsYXRmb3JtIGVuZ2luZWVyIiwiMjAiLCIiLCIiXSxbIlZhbGlkYXRpb24iLCJBcHBsaWNhdGlvbiB0ZXN0OiBzaWduIGluLCBvbmUgcmVhZCBhbmQgb25lIHdyaXRlIHBlciBtYWluIGZ1bmN0aW9uLCB0aGUgc2xvd2VzdCBrbm93biByZXBvcnQiLCJLZXkgdXNlcnMiLCIzMCIsIiIsIiJdLFsiR28gLyBuby1nbyIsIkNoZWNrcG9pbnQgMjoga2VlcCB0aGUgbmV3IHNpemVzLCBvciByZXNpemUgYmFjayB0aGUgbWFjaGluZXMgdGhhdCBtaXNiZWhhdmUiLCJBcHBsaWNhdGlvbiBvd25lciIsIjEwIiwiIiwiIl0sWyJIeXBlcmNhcmUiLCJUYWtlIG1vbml0b3Jpbmcgb3V0IG9mIG1haW50ZW5hbmNlIG1vZGU7IHRlbGwgdXNlcnMgYW5kIHRoZSBzZXJ2aWNlIGRlc2siLCJTZXJ2aWNlIGRlc2sgbGVhZCIsIjEwIiwiIiwiIl0sWyJIeXBlcmNhcmUiLCJVcGRhdGUgdGhlIGludmVudG9yeTogdGhlc2UgZm91ciBtYWNoaW5lcyBvZmYgdGhlIHJldGlyaW5nIHNlcmllcywgd2l0aCB0aGUgZGF0ZSIsIlBsYXRmb3JtIGVuZ2luZWVyIiwiMTAiLCIiLCIiXSxbIkh5cGVyY2FyZSIsIkNoZWNrIHRoZSByZXNlcnZhdGlvbnMgYW5kIHNhdmluZ3MgcGxhbnMgc3RpbGwgY292ZXIgdGhlIG5ldyBzaXplczsgcmFpc2UgYSBjaGFuZ2Ugd2hlcmUgdGhleSBkbyBub3QiLCJDbG91ZCBjb3N0IGxlYWQiLCIxNSIsIiIsIiJdLFsiSHlwZXJjYXJlIiwiSGFuZCBvdmVyIHRvIHRoZSBvbi1jYWxsIGVuZ2luZWVyIGFuZCBjb25maXJtIHRoZSBuZXh0IHdpbmRvdydzIGdyb3VwIiwiQ3V0b3ZlciBsZWFkIiwiMTAiLCIiLCIiXV0sInMiOiIyMDI3LTAzLTEzVDIwOjAwIn0) to change them and export your own copy. The same rows as a spreadsheet: [azure-retiring-vm-series-resize-cutover-checklist.csv](azure-retiring-vm-series-resize-cutover-checklist.csv).

## What usually goes wrong

### A resize is treated as a setting change

Changing a virtual machine's size usually means a restart, and a move to a newer series can change what disks, network features or images it supports. Plan each group as a small cutover with its own window, its own checks and its own way back, as here, not as a bulk change run from a script on a Friday afternoon.

### Capacity is assumed

The newest sizes are not always available in every region or zone in the numbers you need, and a resize can fail halfway through a window. Check capacity for the target size before each window, make it an entry criterion in task 1, and keep the old size as the way back until the checks pass.

### The bill changes and nobody notices

Reservations and savings plans bought for the old series may not cover the new sizes. The resize works, and the next invoice is higher. Make a cost check part of every window, as task 17 does, and give it an owner from whoever holds the cloud budget.

## Checked against

- [Microsoft Learn: list of retired Azure virtual machine sizes](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/retirement/retired-sizes-list)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/azure-retiring-vm-series-resize-cutover-checklist/?utm_source=github&utm_campaign=azure-retiring-vm-series-resize-cutover-checklist). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
