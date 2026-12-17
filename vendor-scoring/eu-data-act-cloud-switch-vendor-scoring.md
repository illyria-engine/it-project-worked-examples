# Vendor scoring matrix for a cloud switch under the EU Data Act

A filled-in vendor scoring matrix for a retailer choosing where its workloads go when it leaves its current cloud provider, now that the EU Data Act ends switching charges from 12 January 2027: 16 requirements marked Must, Should or Could, three options scored from 0 to 5, weighted totals and a rank, with one option knocked out by a Must.

The three options are invented and stand for another large public cloud, a regional European cloud provider, and moving back to the company's own servers in a rented data centre. The company is an online retailer in the EU with about 40 applications on one public cloud: virtual machines, a managed database, containers and object storage of about 300 terabytes. Leaving was priced in 2025 and set aside because of the cost of taking the data out; with switching charges gone, the board asked for the choice again. Must counts 5, Should 3 and Could 1; five-year cost is a Should weighted 5. It is an example of how to compare options, not legal advice: confirm what the Data Act requires of your contracts with your lawyer.

Why this project has a date: the EU Data Act, Regulation (EU) 2023/2854 on EUR-Lex, read on 12 December 2026, applies from 12 September 2025. Its Article 29 says that from 11 January 2024 to 12 January 2027 providers of data processing services may impose only reduced switching charges, at most their costs directly linked to the switch, and that from 12 January 2027 they shall not impose any switching charges. Article 2 counts data egress charges as switching charges. Article 25 limits the notice period to two months and the transitional period to 30 calendar days. This page is an example of comparing options, not advice. Check the page again before you plan.

**Option A leads with 84.6%, 0.7 points ahead of Option B. That is close: score the deciding requirements again together before you choose. Option C fails a Must.**

| # | Requirement | Priority | Weight | Option A | Option B | Option C |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Runs our managed database and container workloads without rebuilding the applications | Must | 5 | 5 | 4 | 0 |
| 2 | Data stored and run in the EU, with the locations named in the contract | Must | 5 | 4 | 5 | 5 |
| 3 | Takes in 300 terabytes of object storage and the database within the 30-day transition our current provider must allow | Must | 5 | 4 | 4 | 3 |
| 4 | Its own contract lets us leave it later on the same terms: at most two months' notice and no switching charges | Must | 5 | 5 | 5 | 4 |
| 5 | Availability and support we can show to the board for the web shop and the warehouse systems | Must | 5 | 5 | 4 | 3 |
| 6 | Five-year cost: run costs, data moved out of it later, staff time, the move itself | Should | 5 | 3 | 4 | 3 |
| 7 | Our infrastructure code moves with small changes | Should | 3 | 4 | 3 | 2 |
| 8 | Identity and sign-in for staff tie into our directory | Should | 3 | 5 | 4 | 4 |
| 9 | Backups and recovery tested across two sites | Should | 3 | 5 | 4 | 3 |
| 10 | Prices and fees published, with the information on switching the Data Act asks providers to give | Should | 3 | 3 | 5 | 4 |
| 11 | Exit data in open formats: object storage, database dumps, virtual machine images | Should | 3 | 4 | 5 | 5 |
| 12 | Help with the move from the provider's own people | Should | 3 | 3 | 5 | 2 |
| 13 | Capacity for the November and December peak without long commitments | Should | 3 | 5 | 3 | 1 |
| 14 | Security tooling and logs feed our monitoring | Should | 3 | 4 | 4 | 4 |
| 15 | Lower carbon figures published per region | Could | 1 | 3 | 4 | 2 |
| 16 | Machine learning services for the product search | Could | 1 | 5 | 2 | 1 |
|  | Weighted score |  |  | 84.6% | 83.9% | 60% |
|  | Rank |  |  | 1 | 2 | 3 (fails a Must) |

[Open these rows in the free Vendor scoring matrix builder](https://masterinvictus.com/products/vendor-scoring-builder/?utm_source=github&utm_campaign=eu-data-act-cloud-switch-vendor-scoring#log=v1.eyJrIjoidmVuZG9yIiwicCI6IkNsb3VkIHN3aXRjaCBkZXN0aW5hdGlvbiBzZWxlY3Rpb24iLCJyIjpbWyJSdW5zIG91ciBtYW5hZ2VkIGRhdGFiYXNlIGFuZCBjb250YWluZXIgd29ya2xvYWRzIHdpdGhvdXQgcmVidWlsZGluZyB0aGUgYXBwbGljYXRpb25zIiwiTXVzdCIsIiIsIjUiLCI0IiwiMCIsIiJdLFsiRGF0YSBzdG9yZWQgYW5kIHJ1biBpbiB0aGUgRVUsIHdpdGggdGhlIGxvY2F0aW9ucyBuYW1lZCBpbiB0aGUgY29udHJhY3QiLCJNdXN0IiwiIiwiNCIsIjUiLCI1IiwiIl0sWyJUYWtlcyBpbiAzMDAgdGVyYWJ5dGVzIG9mIG9iamVjdCBzdG9yYWdlIGFuZCB0aGUgZGF0YWJhc2Ugd2l0aGluIHRoZSAzMC1kYXkgdHJhbnNpdGlvbiBvdXIgY3VycmVudCBwcm92aWRlciBtdXN0IGFsbG93IiwiTXVzdCIsIiIsIjQiLCI0IiwiMyIsIiJdLFsiSXRzIG93biBjb250cmFjdCBsZXRzIHVzIGxlYXZlIGl0IGxhdGVyIG9uIHRoZSBzYW1lIHRlcm1zOiBhdCBtb3N0IHR3byBtb250aHMnIG5vdGljZSBhbmQgbm8gc3dpdGNoaW5nIGNoYXJnZXMiLCJNdXN0IiwiIiwiNSIsIjUiLCI0IiwiIl0sWyJBdmFpbGFiaWxpdHkgYW5kIHN1cHBvcnQgd2UgY2FuIHNob3cgdG8gdGhlIGJvYXJkIGZvciB0aGUgd2ViIHNob3AgYW5kIHRoZSB3YXJlaG91c2Ugc3lzdGVtcyIsIk11c3QiLCIiLCI1IiwiNCIsIjMiLCIiXSxbIkZpdmUteWVhciBjb3N0OiBydW4gY29zdHMsIGRhdGEgbW92ZWQgb3V0IG9mIGl0IGxhdGVyLCBzdGFmZiB0aW1lLCB0aGUgbW92ZSBpdHNlbGYiLCJTaG91bGQiLCI1IiwiMyIsIjQiLCIzIiwiIl0sWyJPdXIgaW5mcmFzdHJ1Y3R1cmUgY29kZSBtb3ZlcyB3aXRoIHNtYWxsIGNoYW5nZXMiLCJTaG91bGQiLCIiLCI0IiwiMyIsIjIiLCIiXSxbIklkZW50aXR5IGFuZCBzaWduLWluIGZvciBzdGFmZiB0aWUgaW50byBvdXIgZGlyZWN0b3J5IiwiU2hvdWxkIiwiIiwiNSIsIjQiLCI0IiwiIl0sWyJCYWNrdXBzIGFuZCByZWNvdmVyeSB0ZXN0ZWQgYWNyb3NzIHR3byBzaXRlcyIsIlNob3VsZCIsIiIsIjUiLCI0IiwiMyIsIiJdLFsiUHJpY2VzIGFuZCBmZWVzIHB1Ymxpc2hlZCwgd2l0aCB0aGUgaW5mb3JtYXRpb24gb24gc3dpdGNoaW5nIHRoZSBEYXRhIEFjdCBhc2tzIHByb3ZpZGVycyB0byBnaXZlIiwiU2hvdWxkIiwiIiwiMyIsIjUiLCI0IiwiIl0sWyJFeGl0IGRhdGEgaW4gb3BlbiBmb3JtYXRzOiBvYmplY3Qgc3RvcmFnZSwgZGF0YWJhc2UgZHVtcHMsIHZpcnR1YWwgbWFjaGluZSBpbWFnZXMiLCJTaG91bGQiLCIiLCI0IiwiNSIsIjUiLCIiXSxbIkhlbHAgd2l0aCB0aGUgbW92ZSBmcm9tIHRoZSBwcm92aWRlcidzIG93biBwZW9wbGUiLCJTaG91bGQiLCIiLCIzIiwiNSIsIjIiLCIiXSxbIkNhcGFjaXR5IGZvciB0aGUgTm92ZW1iZXIgYW5kIERlY2VtYmVyIHBlYWsgd2l0aG91dCBsb25nIGNvbW1pdG1lbnRzIiwiU2hvdWxkIiwiIiwiNSIsIjMiLCIxIiwiIl0sWyJTZWN1cml0eSB0b29saW5nIGFuZCBsb2dzIGZlZWQgb3VyIG1vbml0b3JpbmciLCJTaG91bGQiLCIiLCI0IiwiNCIsIjQiLCIiXSxbIkxvd2VyIGNhcmJvbiBmaWd1cmVzIHB1Ymxpc2hlZCBwZXIgcmVnaW9uIiwiQ291bGQiLCIiLCIzIiwiNCIsIjIiLCIiXSxbIk1hY2hpbmUgbGVhcm5pbmcgc2VydmljZXMgZm9yIHRoZSBwcm9kdWN0IHNlYXJjaCIsIkNvdWxkIiwiIiwiNSIsIjIiLCIxIiwiIl1dLCJ4IjpbIk9wdGlvbiBBIiwiT3B0aW9uIEIiLCJPcHRpb24gQyIsIiJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [eu-data-act-cloud-switch-vendor-scoring.csv](eu-data-act-cloud-switch-vendor-scoring.csv).

## What usually goes wrong

### Assuming the move itself is free

From 12 January 2027 a provider may not charge for the switching process, and the Data Act counts data egress charges among switching charges. The work is still yours: rebuilding the platform, testing, running two estates for a while and the people who do it. Price the whole move, not only the line the old provider used to bill, and score five-year cost on that.

### Reading only the old contract

The Data Act sets the notice to start a switch at two months at most and the transition after it at 30 calendar days, unless the provider shows that is not technically possible. Teams check the contract they are leaving and forget the one they sign next. Score the new provider's exit terms too, as a Must, so the next move is as open as this one.

### Leaving the plan for the notice period

Thirty days is short for 300 terabytes and 40 applications. The notice clock is the wrong place to start planning. Build the target, move the first applications and test a data copy before giving notice, so the transition is the last step and not the first.

## Checked against

- [EUR-Lex: Regulation (EU) 2023/2854 (Data Act)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R2854)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/eu-data-act-cloud-switch-vendor-scoring/?utm_source=github&utm_campaign=eu-data-act-cloud-switch-vendor-scoring). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
