# Cutover checklist for moving off Azure Cache for Redis

A filled-in cutover checklist for the evening an application's cache moves from an Azure Cache for Redis Premium instance to Azure Managed Redis: 18 tasks from freezing releases to the handover to on-call, each with an owner role, a duration and how to undo it.

The example is an online shop whose web servers keep sessions, shopping baskets and cached product data in one Premium instance. Product data can be rebuilt from the database; sessions and baskets cannot, so the plan accepts that some customers sign in again and keeps baskets by copying them. The new cache was built, sized and load-tested in advance. Times run from Monday 22:00, the quietest hour of the week.

Why this project has a date: Microsoft's frequently asked questions on the retirement of Azure Cache for Redis, read on 11 December 2026, give 30 September 2028 as the retirement date for the Basic, Standard and Premium tiers, with remaining instances disabled from 1 October 2028, and Azure Managed Redis as the way forward. The Enterprise tiers retire earlier, on 31 March 2027. Check the page again before you plan, in case the dates have moved.

**Planned: Mon 2027-06-07 22:00 to Tue 2027-06-08 03:00 (5h). 2 go / no-go checkpoints.**

| # | Phase | Task | Owner | Duration | After | Planned start | Planned end | Rollback |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Preparation | Confirm the entry criteria: the application ran its load test against the new cache, the client libraries and settings were tested with it, the rollback was rehearsed | Cutover lead | 20m | Start | Mon 2027-06-07 22:00 | Mon 2027-06-07 22:20 |  |
| 2 | Preparation | Freeze releases of the application | Release manager | 10m | 1 | Mon 2027-06-07 22:20 | Mon 2027-06-07 22:30 | Lift the freeze |
| 3 | Preparation | Check the new cache's network access, encryption settings and access keys or identities match what the application expects | Platform engineer | 30m | 2 | Mon 2027-06-07 22:30 | Mon 2027-06-07 23:00 |  |
| 4 | Preparation | Record the before pictures: cache hits and misses, memory used, connections, response times of the shop's main pages | Operations lead | 15m | 3 | Mon 2027-06-07 23:00 | Mon 2027-06-07 23:15 |  |
| 5 | Preparation | Put up the notice on the shop that customers may be asked to sign in again tonight | Ecommerce manager | 10m | 4 | Mon 2027-06-07 23:15 | Mon 2027-06-07 23:25 | Take the notice down |
| 6 | Go / no-go | Checkpoint 1, start the move: settings match, the notice is up, monitoring watches both caches | Cutover lead | 10m | 5 | Mon 2027-06-07 23:25 | Mon 2027-06-07 23:35 |  |
| 7 | Cutover | Copy the baskets from the old cache to the new one with the tested script | Platform engineer | 30m | 6 | Mon 2027-06-07 23:35 | Tue 2027-06-08 00:05 | Nothing to undo: the old cache is untouched |
| 8 | Cutover | Change the application's cache connection setting to the new cache and restart the web servers one at a time | Platform engineer | 30m | 7 | Tue 2027-06-08 00:05 | Tue 2027-06-08 00:35 | Set the connection back to the old cache and restart the web servers one at a time |
| 9 | Cutover | Copy the baskets changed during the switch, from the old cache to the new one | Platform engineer | 15m | 8 | Tue 2027-06-08 00:35 | Tue 2027-06-08 00:50 |  |
| 10 | Validation | Watch the new cache fill: misses fall, memory rises, the database load returns to normal | Operations lead | 30m | 9 | Tue 2027-06-08 00:50 | Tue 2027-06-08 01:20 |  |
| 11 | Validation | Test the shop end to end: browse, sign in, add to basket, pay, see the order | Key users | 30m | 10 | Tue 2027-06-08 01:20 | Tue 2027-06-08 01:50 |  |
| 12 | Validation | Check background jobs that use the cache: price updates, stock counts, the search index | Application owner | 20m | 10 | Tue 2027-06-08 01:20 | Tue 2027-06-08 01:40 |  |
| 13 | Validation | Compare with the before pictures: page response times, errors, connections | Operations lead | 15m | 11 | Tue 2027-06-08 01:50 | Tue 2027-06-08 02:05 |  |
| 14 | Go / no-go | Checkpoint 2: keep the new cache, or point the application back at the old one, which still holds the old data | Application owner | 15m | 13 | Tue 2027-06-08 02:05 | Tue 2027-06-08 02:20 |  |
| 15 | Hypercare | Take down the notice on the shop | Ecommerce manager | 5m | 14 | Tue 2027-06-08 02:20 | Tue 2027-06-08 02:25 |  |
| 16 | Hypercare | Keep the old cache running but unused for a week; set the date it is deleted and put it in the calendar | Platform engineer | 10m | 15 | Tue 2027-06-08 02:25 | Tue 2027-06-08 02:35 |  |
| 17 | Hypercare | Hand over to the on-call engineer: what to watch at the morning peak, the way back, and who decides to use it | Operations lead | 15m | 16 | Tue 2027-06-08 02:35 | Tue 2027-06-08 02:50 |  |
| 18 | Hypercare | Book the review of the first week: memory, evictions, connections and cost against the old cache | Application owner | 10m | 17 | Tue 2027-06-08 02:50 | Tue 2027-06-08 03:00 |  |

[Open these rows in the free Cutover checklist builder](https://masterinvictus.com/products/cutover-checklist-builder/?utm_source=github&utm_campaign=azure-cache-for-redis-migration-cutover-checklist#log=v1.eyJrIjoiY3V0b3ZlciIsInAiOiJBenVyZSBDYWNoZSBmb3IgUmVkaXMgbWlncmF0aW9uIiwiciI6W1siUHJlcGFyYXRpb24iLCJDb25maXJtIHRoZSBlbnRyeSBjcml0ZXJpYTogdGhlIGFwcGxpY2F0aW9uIHJhbiBpdHMgbG9hZCB0ZXN0IGFnYWluc3QgdGhlIG5ldyBjYWNoZSwgdGhlIGNsaWVudCBsaWJyYXJpZXMgYW5kIHNldHRpbmdzIHdlcmUgdGVzdGVkIHdpdGggaXQsIHRoZSByb2xsYmFjayB3YXMgcmVoZWFyc2VkIiwiQ3V0b3ZlciBsZWFkIiwiMjAiLCIiLCIiXSxbIlByZXBhcmF0aW9uIiwiRnJlZXplIHJlbGVhc2VzIG9mIHRoZSBhcHBsaWNhdGlvbiIsIlJlbGVhc2UgbWFuYWdlciIsIjEwIiwiIiwiTGlmdCB0aGUgZnJlZXplIl0sWyJQcmVwYXJhdGlvbiIsIkNoZWNrIHRoZSBuZXcgY2FjaGUncyBuZXR3b3JrIGFjY2VzcywgZW5jcnlwdGlvbiBzZXR0aW5ncyBhbmQgYWNjZXNzIGtleXMgb3IgaWRlbnRpdGllcyBtYXRjaCB3aGF0IHRoZSBhcHBsaWNhdGlvbiBleHBlY3RzIiwiUGxhdGZvcm0gZW5naW5lZXIiLCIzMCIsIiIsIiJdLFsiUHJlcGFyYXRpb24iLCJSZWNvcmQgdGhlIGJlZm9yZSBwaWN0dXJlczogY2FjaGUgaGl0cyBhbmQgbWlzc2VzLCBtZW1vcnkgdXNlZCwgY29ubmVjdGlvbnMsIHJlc3BvbnNlIHRpbWVzIG9mIHRoZSBzaG9wJ3MgbWFpbiBwYWdlcyIsIk9wZXJhdGlvbnMgbGVhZCIsIjE1IiwiIiwiIl0sWyJQcmVwYXJhdGlvbiIsIlB1dCB1cCB0aGUgbm90aWNlIG9uIHRoZSBzaG9wIHRoYXQgY3VzdG9tZXJzIG1heSBiZSBhc2tlZCB0byBzaWduIGluIGFnYWluIHRvbmlnaHQiLCJFY29tbWVyY2UgbWFuYWdlciIsIjEwIiwiIiwiVGFrZSB0aGUgbm90aWNlIGRvd24iXSxbIkdvIC8gbm8tZ28iLCJDaGVja3BvaW50IDEsIHN0YXJ0IHRoZSBtb3ZlOiBzZXR0aW5ncyBtYXRjaCwgdGhlIG5vdGljZSBpcyB1cCwgbW9uaXRvcmluZyB3YXRjaGVzIGJvdGggY2FjaGVzIiwiQ3V0b3ZlciBsZWFkIiwiMTAiLCIiLCIiXSxbIkN1dG92ZXIiLCJDb3B5IHRoZSBiYXNrZXRzIGZyb20gdGhlIG9sZCBjYWNoZSB0byB0aGUgbmV3IG9uZSB3aXRoIHRoZSB0ZXN0ZWQgc2NyaXB0IiwiUGxhdGZvcm0gZW5naW5lZXIiLCIzMCIsIiIsIk5vdGhpbmcgdG8gdW5kbzogdGhlIG9sZCBjYWNoZSBpcyB1bnRvdWNoZWQiXSxbIkN1dG92ZXIiLCJDaGFuZ2UgdGhlIGFwcGxpY2F0aW9uJ3MgY2FjaGUgY29ubmVjdGlvbiBzZXR0aW5nIHRvIHRoZSBuZXcgY2FjaGUgYW5kIHJlc3RhcnQgdGhlIHdlYiBzZXJ2ZXJzIG9uZSBhdCBhIHRpbWUiLCJQbGF0Zm9ybSBlbmdpbmVlciIsIjMwIiwiIiwiU2V0IHRoZSBjb25uZWN0aW9uIGJhY2sgdG8gdGhlIG9sZCBjYWNoZSBhbmQgcmVzdGFydCB0aGUgd2ViIHNlcnZlcnMgb25lIGF0IGEgdGltZSJdLFsiQ3V0b3ZlciIsIkNvcHkgdGhlIGJhc2tldHMgY2hhbmdlZCBkdXJpbmcgdGhlIHN3aXRjaCwgZnJvbSB0aGUgb2xkIGNhY2hlIHRvIHRoZSBuZXcgb25lIiwiUGxhdGZvcm0gZW5naW5lZXIiLCIxNSIsIiIsIiJdLFsiVmFsaWRhdGlvbiIsIldhdGNoIHRoZSBuZXcgY2FjaGUgZmlsbDogbWlzc2VzIGZhbGwsIG1lbW9yeSByaXNlcywgdGhlIGRhdGFiYXNlIGxvYWQgcmV0dXJucyB0byBub3JtYWwiLCJPcGVyYXRpb25zIGxlYWQiLCIzMCIsIiIsIiJdLFsiVmFsaWRhdGlvbiIsIlRlc3QgdGhlIHNob3AgZW5kIHRvIGVuZDogYnJvd3NlLCBzaWduIGluLCBhZGQgdG8gYmFza2V0LCBwYXksIHNlZSB0aGUgb3JkZXIiLCJLZXkgdXNlcnMiLCIzMCIsIiIsIiJdLFsiVmFsaWRhdGlvbiIsIkNoZWNrIGJhY2tncm91bmQgam9icyB0aGF0IHVzZSB0aGUgY2FjaGU6IHByaWNlIHVwZGF0ZXMsIHN0b2NrIGNvdW50cywgdGhlIHNlYXJjaCBpbmRleCIsIkFwcGxpY2F0aW9uIG93bmVyIiwiMjAiLCIxMCIsIiJdLFsiVmFsaWRhdGlvbiIsIkNvbXBhcmUgd2l0aCB0aGUgYmVmb3JlIHBpY3R1cmVzOiBwYWdlIHJlc3BvbnNlIHRpbWVzLCBlcnJvcnMsIGNvbm5lY3Rpb25zIiwiT3BlcmF0aW9ucyBsZWFkIiwiMTUiLCIxMSIsIiJdLFsiR28gLyBuby1nbyIsIkNoZWNrcG9pbnQgMjoga2VlcCB0aGUgbmV3IGNhY2hlLCBvciBwb2ludCB0aGUgYXBwbGljYXRpb24gYmFjayBhdCB0aGUgb2xkIG9uZSwgd2hpY2ggc3RpbGwgaG9sZHMgdGhlIG9sZCBkYXRhIiwiQXBwbGljYXRpb24gb3duZXIiLCIxNSIsIiIsIiJdLFsiSHlwZXJjYXJlIiwiVGFrZSBkb3duIHRoZSBub3RpY2Ugb24gdGhlIHNob3AiLCJFY29tbWVyY2UgbWFuYWdlciIsIjUiLCIiLCIiXSxbIkh5cGVyY2FyZSIsIktlZXAgdGhlIG9sZCBjYWNoZSBydW5uaW5nIGJ1dCB1bnVzZWQgZm9yIGEgd2Vlazsgc2V0IHRoZSBkYXRlIGl0IGlzIGRlbGV0ZWQgYW5kIHB1dCBpdCBpbiB0aGUgY2FsZW5kYXIiLCJQbGF0Zm9ybSBlbmdpbmVlciIsIjEwIiwiIiwiIl0sWyJIeXBlcmNhcmUiLCJIYW5kIG92ZXIgdG8gdGhlIG9uLWNhbGwgZW5naW5lZXI6IHdoYXQgdG8gd2F0Y2ggYXQgdGhlIG1vcm5pbmcgcGVhaywgdGhlIHdheSBiYWNrLCBhbmQgd2hvIGRlY2lkZXMgdG8gdXNlIGl0IiwiT3BlcmF0aW9ucyBsZWFkIiwiMTUiLCIiLCIiXSxbIkh5cGVyY2FyZSIsIkJvb2sgdGhlIHJldmlldyBvZiB0aGUgZmlyc3Qgd2VlazogbWVtb3J5LCBldmljdGlvbnMsIGNvbm5lY3Rpb25zIGFuZCBjb3N0IGFnYWluc3QgdGhlIG9sZCBjYWNoZSIsIkFwcGxpY2F0aW9uIG93bmVyIiwiMTAiLCIiLCIiXV0sInMiOiIyMDI3LTA2LTA3VDIyOjAwIn0) to change them and export your own copy. The same rows as a spreadsheet: [azure-cache-for-redis-migration-cutover-checklist.csv](azure-cache-for-redis-migration-cutover-checklist.csv).

## What usually goes wrong

### The cache is treated as disposable

A cache sounds like something that can be emptied without harm, and for cached product data that is true. Many applications also keep sessions, baskets or queues in the same instance, and losing those is visible to customers. List what each part of the cache holds before planning, decide per part whether to copy it or let it rebuild, and tell customers if they will notice.

### The database takes the load of an empty cache

A new, empty cache sends every request to the database until it fills. At a busy hour that can slow or stop the shop. Move at the quietest time, watch the database while the cache fills as task 10 does, and if the database is close to its limit, warm the cache with the most used data before the switch.

### Client settings were tuned for the old service

Connection settings, timeouts, retry rules and the client library version were often tuned years ago for the old service. Some will not suit the new one, and the first sign is a burst of timeouts under load. Test the application's own settings in the load test, not a sample program's, and keep the tested values in the release.

## Checked against

- [Microsoft Learn: Azure Cache for Redis retirement FAQ](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/azure-cache-for-redis-migration-cutover-checklist/?utm_source=github&utm_campaign=azure-cache-for-redis-migration-cutover-checklist). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
