# Vendor scoring matrix for replacing Azure Lab Services

A filled-in vendor scoring matrix for choosing what replaces Azure Lab Services for a university's classroom labs before the service is retired on 28 June 2027: 16 requirements marked Must, Should or Could, three options scored from 0 to 5, weighted totals and a rank, with one option knocked out by a Must.

The three options are invented and stand for a hosted virtual desktop service run by the university's own IT team, a cloud PC per student from the same cloud, and a lab platform built for teaching from a third party. The university runs about 40 labs a term for computing, engineering and data courses, from 15 to 200 students each, on custom images with heavy software, and schedules them around lectures. Must counts 5, Should 3 and Could 1; cost per student hour is a Should weighted 5.

Why this project has a date: Microsoft's retirement guide for Azure Lab Services, read on 12 December 2026, says the service will be retired on June 28, 2027, after which lab accounts, lab plans and labs cannot be reached, while images in the compute gallery stay. It says new customers could not sign up from July 15, 2024, and names Azure Virtual Desktop and Windows 365 Cloud PC among the ways forward, alongside lab platforms from other companies. Moving to one of those is one option on a sheet like this one, scored like the others. Check the page again before you plan.

**Option C leads with 81%, 5.5 points ahead of Option A. Option B fails a Must.**

| # | Requirement | Priority | Weight | Option A | Option B | Option C |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | A lab for a course is set up from our own custom image by the lecturer's support staff, without a ticket to central IT | Must | 5 | 2 | 3 | 5 |
| 2 | Machines start on the timetable for each class and shut down when idle, so nobody pays for empty hours | Must | 5 | 4 | 2 | 5 |
| 3 | Students sign in with their university account, from their own laptops and from the library | Must | 5 | 5 | 5 | 4 |
| 4 | Machines with graphics cards for the engineering and data courses | Must | 5 | 4 | 0 | 4 |
| 5 | Lecturers see who is connected and can reset a student's machine during class | Must | 5 | 3 | 3 | 5 |
| 6 | The images in our compute gallery are reused, not rebuilt | Must | 5 | 5 | 4 | 3 |
| 7 | Cost per student hour across a term, with the idle hours of last term's usage | Should | 5 | 4 | 2 | 3 |
| 8 | A quota of hours per student outside class, set per course | Should | 3 | 3 | 2 | 5 |
| 9 | Linux labs as well as Windows | Should | 3 | 3 | 2 | 4 |
| 10 | Our IT team can run it with the skills it has today | Should | 3 | 3 | 5 | 4 |
| 11 | Student data stays in our region and the contract meets our data protection terms | Should | 3 | 5 | 5 | 4 |
| 12 | Moved course by course over the summer, with references from universities of our size | Should | 3 | 4 | 3 | 4 |
| 13 | Accessibility: screen readers and keyboard use work in the student's session | Should | 3 | 4 | 4 | 3 |
| 14 | All our images and usage records exportable when we leave | Should | 3 | 5 | 4 | 3 |
| 15 | Lab use reports by course and department for recharging | Could | 1 | 2 | 3 | 5 |
| 16 | Lecturers schedule labs from the learning platform's course page | Could | 1 | 1 | 1 | 4 |
|  | Weighted score |  |  | 75.5% | 60% | 81% |
|  | Rank |  |  | 2 | 3 (fails a Must) | 1 |

[Open these rows in the free Vendor scoring matrix builder](https://masterinvictus.com/products/vendor-scoring-builder/?utm_source=github&utm_campaign=azure-lab-services-replacement-vendor-scoring#log=v1.eyJrIjoidmVuZG9yIiwicCI6IkF6dXJlIExhYiBTZXJ2aWNlcyByZXBsYWNlbWVudCIsInIiOltbIkEgbGFiIGZvciBhIGNvdXJzZSBpcyBzZXQgdXAgZnJvbSBvdXIgb3duIGN1c3RvbSBpbWFnZSBieSB0aGUgbGVjdHVyZXIncyBzdXBwb3J0IHN0YWZmLCB3aXRob3V0IGEgdGlja2V0IHRvIGNlbnRyYWwgSVQiLCJNdXN0IiwiIiwiMiIsIjMiLCI1IiwiIl0sWyJNYWNoaW5lcyBzdGFydCBvbiB0aGUgdGltZXRhYmxlIGZvciBlYWNoIGNsYXNzIGFuZCBzaHV0IGRvd24gd2hlbiBpZGxlLCBzbyBub2JvZHkgcGF5cyBmb3IgZW1wdHkgaG91cnMiLCJNdXN0IiwiIiwiNCIsIjIiLCI1IiwiIl0sWyJTdHVkZW50cyBzaWduIGluIHdpdGggdGhlaXIgdW5pdmVyc2l0eSBhY2NvdW50LCBmcm9tIHRoZWlyIG93biBsYXB0b3BzIGFuZCBmcm9tIHRoZSBsaWJyYXJ5IiwiTXVzdCIsIiIsIjUiLCI1IiwiNCIsIiJdLFsiTWFjaGluZXMgd2l0aCBncmFwaGljcyBjYXJkcyBmb3IgdGhlIGVuZ2luZWVyaW5nIGFuZCBkYXRhIGNvdXJzZXMiLCJNdXN0IiwiIiwiNCIsIjAiLCI0IiwiIl0sWyJMZWN0dXJlcnMgc2VlIHdobyBpcyBjb25uZWN0ZWQgYW5kIGNhbiByZXNldCBhIHN0dWRlbnQncyBtYWNoaW5lIGR1cmluZyBjbGFzcyIsIk11c3QiLCIiLCIzIiwiMyIsIjUiLCIiXSxbIlRoZSBpbWFnZXMgaW4gb3VyIGNvbXB1dGUgZ2FsbGVyeSBhcmUgcmV1c2VkLCBub3QgcmVidWlsdCIsIk11c3QiLCIiLCI1IiwiNCIsIjMiLCIiXSxbIkNvc3QgcGVyIHN0dWRlbnQgaG91ciBhY3Jvc3MgYSB0ZXJtLCB3aXRoIHRoZSBpZGxlIGhvdXJzIG9mIGxhc3QgdGVybSdzIHVzYWdlIiwiU2hvdWxkIiwiNSIsIjQiLCIyIiwiMyIsIiJdLFsiQSBxdW90YSBvZiBob3VycyBwZXIgc3R1ZGVudCBvdXRzaWRlIGNsYXNzLCBzZXQgcGVyIGNvdXJzZSIsIlNob3VsZCIsIiIsIjMiLCIyIiwiNSIsIiJdLFsiTGludXggbGFicyBhcyB3ZWxsIGFzIFdpbmRvd3MiLCJTaG91bGQiLCIiLCIzIiwiMiIsIjQiLCIiXSxbIk91ciBJVCB0ZWFtIGNhbiBydW4gaXQgd2l0aCB0aGUgc2tpbGxzIGl0IGhhcyB0b2RheSIsIlNob3VsZCIsIiIsIjMiLCI1IiwiNCIsIiJdLFsiU3R1ZGVudCBkYXRhIHN0YXlzIGluIG91ciByZWdpb24gYW5kIHRoZSBjb250cmFjdCBtZWV0cyBvdXIgZGF0YSBwcm90ZWN0aW9uIHRlcm1zIiwiU2hvdWxkIiwiIiwiNSIsIjUiLCI0IiwiIl0sWyJNb3ZlZCBjb3Vyc2UgYnkgY291cnNlIG92ZXIgdGhlIHN1bW1lciwgd2l0aCByZWZlcmVuY2VzIGZyb20gdW5pdmVyc2l0aWVzIG9mIG91ciBzaXplIiwiU2hvdWxkIiwiIiwiNCIsIjMiLCI0IiwiIl0sWyJBY2Nlc3NpYmlsaXR5OiBzY3JlZW4gcmVhZGVycyBhbmQga2V5Ym9hcmQgdXNlIHdvcmsgaW4gdGhlIHN0dWRlbnQncyBzZXNzaW9uIiwiU2hvdWxkIiwiIiwiNCIsIjQiLCIzIiwiIl0sWyJBbGwgb3VyIGltYWdlcyBhbmQgdXNhZ2UgcmVjb3JkcyBleHBvcnRhYmxlIHdoZW4gd2UgbGVhdmUiLCJTaG91bGQiLCIiLCI1IiwiNCIsIjMiLCIiXSxbIkxhYiB1c2UgcmVwb3J0cyBieSBjb3Vyc2UgYW5kIGRlcGFydG1lbnQgZm9yIHJlY2hhcmdpbmciLCJDb3VsZCIsIiIsIjIiLCIzIiwiNSIsIiJdLFsiTGVjdHVyZXJzIHNjaGVkdWxlIGxhYnMgZnJvbSB0aGUgbGVhcm5pbmcgcGxhdGZvcm0ncyBjb3Vyc2UgcGFnZSIsIkNvdWxkIiwiIiwiMSIsIjEiLCI0IiwiIl1dLCJ4IjpbIk9wdGlvbiBBIiwiT3B0aW9uIEIiLCJPcHRpb24gQyIsIiJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [azure-lab-services-replacement-vendor-scoring.csv](azure-lab-services-replacement-vendor-scoring.csv).

## What usually goes wrong

### Scored on a demo, not on a term

A demo lab with ten machines looks fine on every option. What decides the choice is a real week of a big course: 200 students signing in in the same five minutes, the graphics machines, the idle hours between classes. Ask each option to run one real course for a week in the spring term and score the rows from what happened.

### Cost per machine, not per student hour

Lab cost is driven by hours, not by the number of machines: how fast they start, whether they stop when a student walks away, and how many hours a student may use outside class. Take last term's usage from the current labs, price each option on it, and compare the cost per student hour.

### Leaving the move to the summer before the date

The service is retired at the end of June, when the spring term has just ended, and after that the labs cannot be reached. A university that picks in the spring has only weeks to move 40 labs. Choose by the end of the winter, move the summer and autumn courses first, and keep the old labs only for courses still running.

## Checked against

- [Microsoft Learn: Azure Lab Services retirement guide](https://learn.microsoft.com/en-us/azure/lab-services/retirement-guide)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/azure-lab-services-replacement-vendor-scoring/?utm_source=github&utm_campaign=azure-lab-services-replacement-vendor-scoring). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
