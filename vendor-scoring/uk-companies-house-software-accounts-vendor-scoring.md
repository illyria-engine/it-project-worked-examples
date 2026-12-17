# Vendor scoring matrix for Companies House software-only accounts

A filled-in vendor scoring matrix for a small UK accountancy practice choosing the software it will use to file its clients' company accounts once Companies House accepts accounts only through commercial software from 1 April 2028: 15 requirements marked Must, Should or Could, three made-up products scored from 0 to 5, weighted totals and a rank, with one product knocked out by a Must.

The example is an accountancy practice in Leeds with eight staff that prepares and files the accounts of about 180 client companies, most of them micro-entities and small companies. Today it files most of them through Companies House's web service by hand, and a few on paper. From 1 April 2028 that is closed for accounts, with no transition period, so every set of accounts, revised accounts included, must go through software in iXBRL. The options are invented: Product A is the accounts module of the tax software the practice already uses, Product B a stand-alone accounts production package, and Product C a low-cost tool that tags a finished PDF and leaves the filing to the user. Must counts 5, Should 3 and Could 1; three-year cost is a Should weighted 5. It is an example of how to compare products, not advice.

Why this project has a date: Companies House's guidance 'Using software to file your company's information', last updated on 25 September 2026 and read on 12 December 2026, says that from 1 April 2028 all companies must file their accounts using commercial software, that its web and paper services will be closed for accounts filings with no transition period, and that this includes revised accounts. Companies House said in January 2026 that the change would not come in April 2027. Check the page again before you plan. This page is an example of comparing products, not advice.

**Product A leads with 83.1%, 5.1 points ahead of Product B. Product C fails a Must.**

| # | Requirement | Priority | Weight | Product A | Product B | Product C |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Files accounts straight to Companies House through its software filing service, with the filing receipt kept | Must | 5 | 5 | 5 | 0 |
| 2 | Produces accounts in iXBRL that pass Companies House's checks for micro-entity and small company accounts | Must | 5 | 4 | 5 | 3 |
| 3 | Files revised accounts as well as first accounts | Must | 5 | 4 | 4 | 2 |
| 4 | Uses the practice's presenter account and each client's authentication code without them being typed for every filing | Must | 5 | 5 | 4 | 2 |
| 5 | Live and tested with our own clients well before 1 April 2028 | Must | 5 | 4 | 4 | 5 |
| 6 | Three-year cost: licences for eight users and per-filing fees, for about 180 companies a year | Should | 5 | 4 | 3 | 5 |
| 7 | Takes the trial balance from our bookkeeping and tax software without rekeying | Should | 3 | 5 | 3 | 1 |
| 8 | The same figures feed the corporation tax return, so the accounts and the return agree | Should | 3 | 5 | 3 | 0 |
| 9 | A client can approve the accounts online before they are filed | Should | 3 | 3 | 4 | 0 |
| 10 | Shows each client's filing deadline and the status of each filing on one screen | Should | 3 | 4 | 4 | 1 |
| 11 | Handles group companies' package accounts in the ZIP format Companies House accepts | Should | 3 | 2 | 4 | 0 |
| 12 | Support by phone in UK working hours, with help in the busy weeks before deadlines | Should | 3 | 4 | 3 | 2 |
| 13 | Templates for dormant company accounts | Could | 1 | 4 | 4 | 3 |
| 14 | Imports last year's accounts for the comparatives | Could | 1 | 4 | 5 | 1 |
| 15 | Works in a browser, so staff can file from home | Could | 1 | 5 | 2 | 4 |
|  | Weighted score |  |  | 83.1% | 78% | 41.2% |
|  | Rank |  |  | 1 | 2 | 3 (fails a Must) |

[Open these rows in the free Vendor scoring matrix builder](https://masterinvictus.com/products/vendor-scoring-builder/?utm_source=github&utm_campaign=uk-companies-house-software-accounts-vendor-scoring#log=v1.eyJrIjoidmVuZG9yIiwicCI6IkFjY291bnRzIGZpbGluZyBzb2Z0d2FyZSwgQ29tcGFuaWVzIEhvdXNlIHNvZnR3YXJlLW9ubHkgZmlsaW5nIiwiciI6W1siRmlsZXMgYWNjb3VudHMgc3RyYWlnaHQgdG8gQ29tcGFuaWVzIEhvdXNlIHRocm91Z2ggaXRzIHNvZnR3YXJlIGZpbGluZyBzZXJ2aWNlLCB3aXRoIHRoZSBmaWxpbmcgcmVjZWlwdCBrZXB0IiwiTXVzdCIsIiIsIjUiLCI1IiwiMCIsIiJdLFsiUHJvZHVjZXMgYWNjb3VudHMgaW4gaVhCUkwgdGhhdCBwYXNzIENvbXBhbmllcyBIb3VzZSdzIGNoZWNrcyBmb3IgbWljcm8tZW50aXR5IGFuZCBzbWFsbCBjb21wYW55IGFjY291bnRzIiwiTXVzdCIsIiIsIjQiLCI1IiwiMyIsIiJdLFsiRmlsZXMgcmV2aXNlZCBhY2NvdW50cyBhcyB3ZWxsIGFzIGZpcnN0IGFjY291bnRzIiwiTXVzdCIsIiIsIjQiLCI0IiwiMiIsIiJdLFsiVXNlcyB0aGUgcHJhY3RpY2UncyBwcmVzZW50ZXIgYWNjb3VudCBhbmQgZWFjaCBjbGllbnQncyBhdXRoZW50aWNhdGlvbiBjb2RlIHdpdGhvdXQgdGhlbSBiZWluZyB0eXBlZCBmb3IgZXZlcnkgZmlsaW5nIiwiTXVzdCIsIiIsIjUiLCI0IiwiMiIsIiJdLFsiTGl2ZSBhbmQgdGVzdGVkIHdpdGggb3VyIG93biBjbGllbnRzIHdlbGwgYmVmb3JlIDEgQXByaWwgMjAyOCIsIk11c3QiLCIiLCI0IiwiNCIsIjUiLCIiXSxbIlRocmVlLXllYXIgY29zdDogbGljZW5jZXMgZm9yIGVpZ2h0IHVzZXJzIGFuZCBwZXItZmlsaW5nIGZlZXMsIGZvciBhYm91dCAxODAgY29tcGFuaWVzIGEgeWVhciIsIlNob3VsZCIsIjUiLCI0IiwiMyIsIjUiLCIiXSxbIlRha2VzIHRoZSB0cmlhbCBiYWxhbmNlIGZyb20gb3VyIGJvb2trZWVwaW5nIGFuZCB0YXggc29mdHdhcmUgd2l0aG91dCByZWtleWluZyIsIlNob3VsZCIsIiIsIjUiLCIzIiwiMSIsIiJdLFsiVGhlIHNhbWUgZmlndXJlcyBmZWVkIHRoZSBjb3Jwb3JhdGlvbiB0YXggcmV0dXJuLCBzbyB0aGUgYWNjb3VudHMgYW5kIHRoZSByZXR1cm4gYWdyZWUiLCJTaG91bGQiLCIiLCI1IiwiMyIsIjAiLCIiXSxbIkEgY2xpZW50IGNhbiBhcHByb3ZlIHRoZSBhY2NvdW50cyBvbmxpbmUgYmVmb3JlIHRoZXkgYXJlIGZpbGVkIiwiU2hvdWxkIiwiIiwiMyIsIjQiLCIwIiwiIl0sWyJTaG93cyBlYWNoIGNsaWVudCdzIGZpbGluZyBkZWFkbGluZSBhbmQgdGhlIHN0YXR1cyBvZiBlYWNoIGZpbGluZyBvbiBvbmUgc2NyZWVuIiwiU2hvdWxkIiwiIiwiNCIsIjQiLCIxIiwiIl0sWyJIYW5kbGVzIGdyb3VwIGNvbXBhbmllcycgcGFja2FnZSBhY2NvdW50cyBpbiB0aGUgWklQIGZvcm1hdCBDb21wYW5pZXMgSG91c2UgYWNjZXB0cyIsIlNob3VsZCIsIiIsIjIiLCI0IiwiMCIsIiJdLFsiU3VwcG9ydCBieSBwaG9uZSBpbiBVSyB3b3JraW5nIGhvdXJzLCB3aXRoIGhlbHAgaW4gdGhlIGJ1c3kgd2Vla3MgYmVmb3JlIGRlYWRsaW5lcyIsIlNob3VsZCIsIiIsIjQiLCIzIiwiMiIsIiJdLFsiVGVtcGxhdGVzIGZvciBkb3JtYW50IGNvbXBhbnkgYWNjb3VudHMiLCJDb3VsZCIsIiIsIjQiLCI0IiwiMyIsIiJdLFsiSW1wb3J0cyBsYXN0IHllYXIncyBhY2NvdW50cyBmb3IgdGhlIGNvbXBhcmF0aXZlcyIsIkNvdWxkIiwiIiwiNCIsIjUiLCIxIiwiIl0sWyJXb3JrcyBpbiBhIGJyb3dzZXIsIHNvIHN0YWZmIGNhbiBmaWxlIGZyb20gaG9tZSIsIkNvdWxkIiwiIiwiNSIsIjIiLCI0IiwiIl1dLCJ4IjpbIlByb2R1Y3QgQSIsIlByb2R1Y3QgQiIsIlByb2R1Y3QgQyIsIiJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [uk-companies-house-software-accounts-vendor-scoring.csv](uk-companies-house-software-accounts-vendor-scoring.csv).

## What usually goes wrong

### Choosing a tagging tool instead of a filing tool

Software that turns a finished set of accounts into iXBRL looks like an answer, and it is cheap. But Companies House wants the accounts filed through software, and a tool that leaves the filing, the receipt and the revised accounts to you meets only half of it. Make filing straight to Companies House a Must, which is the row that knocks out Product C here.

### Testing with one easy client

The first filings through new software are usually a dormant company or a simple micro-entity. The hard ones, revised accounts, groups filing package accounts and clients whose codes nobody can find, show up in the busy weeks. Test one of each kind well before April 2028, not after.

### Forgetting the authentication codes

Filing through software needs each company's authentication code and a presenter account. A practice that has filed through the web service may not hold the codes for all its clients. Collect them now and store them in the software, so the first deadline after 1 April 2028 does not wait on a letter from Companies House.

## Checked against

- [GOV.UK, Companies House: Using software to file your company's information](https://www.gov.uk/guidance/using-software-to-file-your-companys-information)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/uk-companies-house-software-accounts-vendor-scoring/?utm_source=github&utm_campaign=uk-companies-house-software-accounts-vendor-scoring). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
