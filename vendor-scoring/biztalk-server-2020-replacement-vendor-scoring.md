# Vendor scoring matrix for replacing BizTalk Server 2020

A filled-in vendor scoring matrix for choosing the platform that replaces BizTalk Server 2020: 17 requirements marked Must, Should or Could, three options scored from 0 to 5, weighted totals and a rank, with one option knocked out by a Must.

The three options are invented and stand for a cloud integration service from the same publisher, a general-purpose integration platform from another vendor, and a managed service built for trading-partner exchange. The company is a distributor whose BizTalk group carries order, invoice and shipping messages between its ERP, its warehouse system and 40 trading partners. Must counts 5, Should 3 and Could 1; three-year cost is a Should weighted 5.

Why this project has a date: Microsoft's lifecycle page for BizTalk Server 2020, read on 12 December 2026, gives April 11, 2028 as the end of mainstream support and April 9, 2030 as the end of extended support. Staying on the product until extended support ends is one option on a sheet like this one, scored like the others. Check the page again before you plan.

**Option A leads with 75.9%, 5.4 points ahead of Option B. Option C fails a Must.**

| # | Requirement | Priority | Weight | Option A | Option B | Option C |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Every live interface on the BizTalk group is listed with an owner, a volume and a replacement path before anything is scored | Must | 5 | 4 | 4 | 3 |
| 2 | Messages keep their order, are not lost and are not delivered twice when a step fails and restarts | Must | 5 | 4 | 4 | 5 |
| 3 | The formats our partners send and expect (EDI X12 and EDIFACT, flat files, XML, JSON) are handled without custom code | Must | 5 | 4 | 3 | 5 |
| 4 | Our existing maps and orchestrations are converted by a tested method, or rebuilt, or retired by decision | Must | 5 | 3 | 3 | 2 |
| 5 | Connections to our ERP, warehouse system and file servers that sit on our own network | Must | 5 | 4 | 4 | 0 |
| 6 | Each partner can be moved over on its own date, with both platforms running side by side until it is | Must | 5 | 4 | 3 | 4 |
| 7 | Tracking that shows where one named message is, and an audit trail our auditors accept | Should | 3 | 4 | 4 | 5 |
| 8 | Alerts and retries our support team can handle without a developer | Should | 3 | 4 | 3 | 4 |
| 9 | Capacity for our peak days at the volumes we measured, with the limits written down | Should | 3 | 4 | 4 | 3 |
| 10 | Three-year cost: licences or usage, the move itself, rebuilding maps, partner testing, training | Should | 5 | 3 | 3 | 4 |
| 11 | An implementation partner with references from BizTalk replacements of our size and partner count | Should | 3 | 4 | 3 | 3 |
| 12 | Security: secrets held in a vault, access by role, data location we accept | Should | 3 | 4 | 4 | 4 |
| 13 | Our own integration staff can learn it in a quarter | Should | 3 | 4 | 3 | 3 |
| 14 | Source control and automated deployment for interfaces | Should | 3 | 4 | 5 | 2 |
| 15 | New API and event-based integrations beside the message exchange | Could | 1 | 5 | 5 | 2 |
| 16 | A partner onboarding portal | Could | 1 | 2 | 2 | 5 |
| 17 | Dashboards the business can read without help | Could | 1 | 3 | 3 | 4 |
|  | Weighted score |  |  | 75.9% | 70.5% | 67.1% |
|  | Rank |  |  | 1 | 2 | 3 (fails a Must) |

[Open these rows in the free Vendor scoring matrix builder](https://masterinvictus.com/products/vendor-scoring-builder/?utm_source=github&utm_campaign=biztalk-server-2020-replacement-vendor-scoring#log=v1.eyJrIjoidmVuZG9yIiwicCI6IkJpelRhbGsgU2VydmVyIDIwMjAgcmVwbGFjZW1lbnQiLCJyIjpbWyJFdmVyeSBsaXZlIGludGVyZmFjZSBvbiB0aGUgQml6VGFsayBncm91cCBpcyBsaXN0ZWQgd2l0aCBhbiBvd25lciwgYSB2b2x1bWUgYW5kIGEgcmVwbGFjZW1lbnQgcGF0aCBiZWZvcmUgYW55dGhpbmcgaXMgc2NvcmVkIiwiTXVzdCIsIiIsIjQiLCI0IiwiMyIsIiJdLFsiTWVzc2FnZXMga2VlcCB0aGVpciBvcmRlciwgYXJlIG5vdCBsb3N0IGFuZCBhcmUgbm90IGRlbGl2ZXJlZCB0d2ljZSB3aGVuIGEgc3RlcCBmYWlscyBhbmQgcmVzdGFydHMiLCJNdXN0IiwiIiwiNCIsIjQiLCI1IiwiIl0sWyJUaGUgZm9ybWF0cyBvdXIgcGFydG5lcnMgc2VuZCBhbmQgZXhwZWN0IChFREkgWDEyIGFuZCBFRElGQUNULCBmbGF0IGZpbGVzLCBYTUwsIEpTT04pIGFyZSBoYW5kbGVkIHdpdGhvdXQgY3VzdG9tIGNvZGUiLCJNdXN0IiwiIiwiNCIsIjMiLCI1IiwiIl0sWyJPdXIgZXhpc3RpbmcgbWFwcyBhbmQgb3JjaGVzdHJhdGlvbnMgYXJlIGNvbnZlcnRlZCBieSBhIHRlc3RlZCBtZXRob2QsIG9yIHJlYnVpbHQsIG9yIHJldGlyZWQgYnkgZGVjaXNpb24iLCJNdXN0IiwiIiwiMyIsIjMiLCIyIiwiIl0sWyJDb25uZWN0aW9ucyB0byBvdXIgRVJQLCB3YXJlaG91c2Ugc3lzdGVtIGFuZCBmaWxlIHNlcnZlcnMgdGhhdCBzaXQgb24gb3VyIG93biBuZXR3b3JrIiwiTXVzdCIsIiIsIjQiLCI0IiwiMCIsIiJdLFsiRWFjaCBwYXJ0bmVyIGNhbiBiZSBtb3ZlZCBvdmVyIG9uIGl0cyBvd24gZGF0ZSwgd2l0aCBib3RoIHBsYXRmb3JtcyBydW5uaW5nIHNpZGUgYnkgc2lkZSB1bnRpbCBpdCBpcyIsIk11c3QiLCIiLCI0IiwiMyIsIjQiLCIiXSxbIlRyYWNraW5nIHRoYXQgc2hvd3Mgd2hlcmUgb25lIG5hbWVkIG1lc3NhZ2UgaXMsIGFuZCBhbiBhdWRpdCB0cmFpbCBvdXIgYXVkaXRvcnMgYWNjZXB0IiwiU2hvdWxkIiwiIiwiNCIsIjQiLCI1IiwiIl0sWyJBbGVydHMgYW5kIHJldHJpZXMgb3VyIHN1cHBvcnQgdGVhbSBjYW4gaGFuZGxlIHdpdGhvdXQgYSBkZXZlbG9wZXIiLCJTaG91bGQiLCIiLCI0IiwiMyIsIjQiLCIiXSxbIkNhcGFjaXR5IGZvciBvdXIgcGVhayBkYXlzIGF0IHRoZSB2b2x1bWVzIHdlIG1lYXN1cmVkLCB3aXRoIHRoZSBsaW1pdHMgd3JpdHRlbiBkb3duIiwiU2hvdWxkIiwiIiwiNCIsIjQiLCIzIiwiIl0sWyJUaHJlZS15ZWFyIGNvc3Q6IGxpY2VuY2VzIG9yIHVzYWdlLCB0aGUgbW92ZSBpdHNlbGYsIHJlYnVpbGRpbmcgbWFwcywgcGFydG5lciB0ZXN0aW5nLCB0cmFpbmluZyIsIlNob3VsZCIsIjUiLCIzIiwiMyIsIjQiLCIiXSxbIkFuIGltcGxlbWVudGF0aW9uIHBhcnRuZXIgd2l0aCByZWZlcmVuY2VzIGZyb20gQml6VGFsayByZXBsYWNlbWVudHMgb2Ygb3VyIHNpemUgYW5kIHBhcnRuZXIgY291bnQiLCJTaG91bGQiLCIiLCI0IiwiMyIsIjMiLCIiXSxbIlNlY3VyaXR5OiBzZWNyZXRzIGhlbGQgaW4gYSB2YXVsdCwgYWNjZXNzIGJ5IHJvbGUsIGRhdGEgbG9jYXRpb24gd2UgYWNjZXB0IiwiU2hvdWxkIiwiIiwiNCIsIjQiLCI0IiwiIl0sWyJPdXIgb3duIGludGVncmF0aW9uIHN0YWZmIGNhbiBsZWFybiBpdCBpbiBhIHF1YXJ0ZXIiLCJTaG91bGQiLCIiLCI0IiwiMyIsIjMiLCIiXSxbIlNvdXJjZSBjb250cm9sIGFuZCBhdXRvbWF0ZWQgZGVwbG95bWVudCBmb3IgaW50ZXJmYWNlcyIsIlNob3VsZCIsIiIsIjQiLCI1IiwiMiIsIiJdLFsiTmV3IEFQSSBhbmQgZXZlbnQtYmFzZWQgaW50ZWdyYXRpb25zIGJlc2lkZSB0aGUgbWVzc2FnZSBleGNoYW5nZSIsIkNvdWxkIiwiIiwiNSIsIjUiLCIyIiwiIl0sWyJBIHBhcnRuZXIgb25ib2FyZGluZyBwb3J0YWwiLCJDb3VsZCIsIiIsIjIiLCIyIiwiNSIsIiJdLFsiRGFzaGJvYXJkcyB0aGUgYnVzaW5lc3MgY2FuIHJlYWQgd2l0aG91dCBoZWxwIiwiQ291bGQiLCIiLCIzIiwiMyIsIjQiLCIiXV0sIngiOlsiT3B0aW9uIEEiLCJPcHRpb24gQiIsIk9wdGlvbiBDIiwiIl19) to change them and export your own copy. The same rows as a spreadsheet: [biztalk-server-2020-replacement-vendor-scoring.csv](biztalk-server-2020-replacement-vendor-scoring.csv).

## What usually goes wrong

### The interfaces nobody listed

A BizTalk group that has run for years often carries interfaces no current team remembers: a nightly file for a finance system, a message a partner still expects. Read the receive locations, send ports and orchestrations from the group itself, ask each owner whether the interface is still used, and score the options against that list instead of against the ones people recalled in a workshop.

### Maps are counted as if they were equal

Moving a hundred maps sounds like one task, but a simple field-to-field map and a map with years of partner-specific rules are different jobs. Sort them by how much logic they hold and who last changed them, then ask each option to convert or rebuild a sample of the hard ones before you score the row.

### Partners are told too late

Every trading partner has its own connection details, certificates and test window, and some need weeks of notice. Plan the order in which partners move, keep BizTalk running beside the new platform until each one has passed testing, and score how well each option supports that overlap.

## Checked against

- [Microsoft Learn: BizTalk Server 2020 lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/biztalk-server-2020)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/biztalk-server-2020-replacement-vendor-scoring/?utm_source=github&utm_campaign=biztalk-server-2020-replacement-vendor-scoring). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
