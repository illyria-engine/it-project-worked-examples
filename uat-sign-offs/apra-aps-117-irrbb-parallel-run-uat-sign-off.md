# UAT sign-off for APRA's revised APS 117 on IRRBB

A filled-in UAT sign-off for an Australian bank changing its interest rate risk in the banking book calculation for APRA's revised APS 117, which commences on 1 January 2027: 20 test cases across data, behavioural assumptions, scenarios, capital, reporting and controls, run in parallel with the current model, with testers by role, results, defects and the exit criteria applied.

The example is an Australian bank that holds APRA's approval to use an internal model for its interest rate risk in the banking book capital charge. The revised calculation ran in parallel with the current one for the August, September and October 2026 month-ends, against a 95% pass rate. Nineteen cases passed and one failed with a Medium defect, so every exit criterion is met and the sign-off lists the defect as a known issue. It is an example of testing the change, not legal advice.

Why this project has a date: APRA's page for APS 117 Capital Adequacy: Interest Rate Risk in the Banking Book, read on 12 December 2026, shows the revised standard as final but not yet in force, commencing on 1 January 2027, and says some or all of its parts apply to most authorised deposit-taking institutions. Check the page again before you plan. This page is an example of testing the change, not legal advice.

**Ready for sign-off: every exit criterion is met. 19 passed, 1 failed, 0 blocked, 0 not run. 1 medium or low defect still open: list it as a known issue in the sign-off. Every test case run: 20 of 20 run. Pass rate at or above 95%: 95% passed (19 of 20). No open Critical or High defect: 0 critical, 0 high open.**

| ID | Area | Test case | Tester | Result | Defect severity | Defect status | Note | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Data | Every loan, deposit and hedge in the general ledger appears in the model's input, reconciled by product | Treasury analyst | Pass |  |  |  | OK |
| TC-02 | Data | Repricing dates of fixed-rate home loans match the loan system on a sample of 100 | Treasury analyst | Pass |  |  |  | OK |
| TC-03 | Data | Interest rate swaps carry their notional, fixed rate and dates from the treasury system | Treasury analyst | Pass |  |  |  | OK |
| TC-04 | Assumptions | Savings and transaction accounts with no maturity are spread over time by the approved behavioural assumption | Balance sheet manager | Pass |  |  |  | OK |
| TC-05 | Assumptions | Prepayment of fixed-rate home loans follows the approved rate | Balance sheet manager | Pass |  |  |  | OK |
| TC-06 | Assumptions | Each assumption has an owner, a last review date and the evidence behind it | Model risk manager | Pass |  |  |  | OK |
| TC-07 | Scenarios | Parallel up and down rate shocks are applied to the whole yield curve | Market risk analyst | Pass |  |  |  | OK |
| TC-08 | Scenarios | Steepening and flattening scenarios move short and long rates the way the policy describes | Market risk analyst | Pass |  |  |  | OK |
| TC-09 | Scenarios | A rate floor stops modelled rates falling below the level the policy sets | Market risk analyst | Pass |  |  |  | OK |
| TC-10 | Measures | Economic value and earnings at risk are both computed for every scenario | Market risk analyst | Pass |  |  |  | OK |
| TC-11 | Measures | The stress test scenarios run and their results are kept with the month-end | Market risk analyst | Pass |  |  |  | OK |
| TC-12 | Capital | The capital charge is computed for each quarter-end of the parallel run | Capital manager | Pass |  |  |  | OK |
| TC-13 | Capital | The difference between the current and revised capital charge is explained line by line | Capital manager | Pass |  |  |  | OK |
| TC-14 | Reporting | The return to APRA is produced from the revised run and ties to the model output | Regulatory reporting analyst | Pass |  |  |  | OK |
| TC-15 | Reporting | The board report shows limits, use against limits and the trend over the parallel run | Balance sheet manager | Fail | Medium | Open | The trend chart shows two months, not three | OK |
| TC-16 | Operations | The month-end run finishes by the second working day | Risk systems lead | Pass |  |  |  | OK |
| TC-17 | Operations | A rerun of the same month gives the same numbers | Risk systems lead | Pass |  |  |  | OK |
| TC-18 | Controls | Changes to assumptions and scenarios need a second person's approval in the model | Model risk manager | Pass |  |  |  | OK |
| TC-19 | Controls | Independent validation of the revised model has been completed and its findings closed or accepted | Model risk manager | Pass |  |  |  | OK |
| TC-20 | Controls | The current model is kept running until the first revised quarter-end is reported | Chief risk officer | Pass |  |  |  | OK |

[Open these rows in the free UAT sign-off builder](https://masterinvictus.com/products/uat-sign-off-builder/?utm_source=github&utm_campaign=apra-aps-117-irrbb-parallel-run-uat-sign-off#log=v1.eyJrIjoidWF0IiwicCI6IkFQUyAxMTcgSVJSQkIgcGFyYWxsZWwgcnVuIiwiciI6W1siRGF0YSIsIkV2ZXJ5IGxvYW4sIGRlcG9zaXQgYW5kIGhlZGdlIGluIHRoZSBnZW5lcmFsIGxlZGdlciBhcHBlYXJzIGluIHRoZSBtb2RlbCdzIGlucHV0LCByZWNvbmNpbGVkIGJ5IHByb2R1Y3QiLCJUcmVhc3VyeSBhbmFseXN0IiwiUGFzcyIsIiIsIiIsIiJdLFsiRGF0YSIsIlJlcHJpY2luZyBkYXRlcyBvZiBmaXhlZC1yYXRlIGhvbWUgbG9hbnMgbWF0Y2ggdGhlIGxvYW4gc3lzdGVtIG9uIGEgc2FtcGxlIG9mIDEwMCIsIlRyZWFzdXJ5IGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJEYXRhIiwiSW50ZXJlc3QgcmF0ZSBzd2FwcyBjYXJyeSB0aGVpciBub3Rpb25hbCwgZml4ZWQgcmF0ZSBhbmQgZGF0ZXMgZnJvbSB0aGUgdHJlYXN1cnkgc3lzdGVtIiwiVHJlYXN1cnkgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIkFzc3VtcHRpb25zIiwiU2F2aW5ncyBhbmQgdHJhbnNhY3Rpb24gYWNjb3VudHMgd2l0aCBubyBtYXR1cml0eSBhcmUgc3ByZWFkIG92ZXIgdGltZSBieSB0aGUgYXBwcm92ZWQgYmVoYXZpb3VyYWwgYXNzdW1wdGlvbiIsIkJhbGFuY2Ugc2hlZXQgbWFuYWdlciIsIlBhc3MiLCIiLCIiLCIiXSxbIkFzc3VtcHRpb25zIiwiUHJlcGF5bWVudCBvZiBmaXhlZC1yYXRlIGhvbWUgbG9hbnMgZm9sbG93cyB0aGUgYXBwcm92ZWQgcmF0ZSIsIkJhbGFuY2Ugc2hlZXQgbWFuYWdlciIsIlBhc3MiLCIiLCIiLCIiXSxbIkFzc3VtcHRpb25zIiwiRWFjaCBhc3N1bXB0aW9uIGhhcyBhbiBvd25lciwgYSBsYXN0IHJldmlldyBkYXRlIGFuZCB0aGUgZXZpZGVuY2UgYmVoaW5kIGl0IiwiTW9kZWwgcmlzayBtYW5hZ2VyIiwiUGFzcyIsIiIsIiIsIiJdLFsiU2NlbmFyaW9zIiwiUGFyYWxsZWwgdXAgYW5kIGRvd24gcmF0ZSBzaG9ja3MgYXJlIGFwcGxpZWQgdG8gdGhlIHdob2xlIHlpZWxkIGN1cnZlIiwiTWFya2V0IHJpc2sgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIlNjZW5hcmlvcyIsIlN0ZWVwZW5pbmcgYW5kIGZsYXR0ZW5pbmcgc2NlbmFyaW9zIG1vdmUgc2hvcnQgYW5kIGxvbmcgcmF0ZXMgdGhlIHdheSB0aGUgcG9saWN5IGRlc2NyaWJlcyIsIk1hcmtldCByaXNrIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJTY2VuYXJpb3MiLCJBIHJhdGUgZmxvb3Igc3RvcHMgbW9kZWxsZWQgcmF0ZXMgZmFsbGluZyBiZWxvdyB0aGUgbGV2ZWwgdGhlIHBvbGljeSBzZXRzIiwiTWFya2V0IHJpc2sgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIk1lYXN1cmVzIiwiRWNvbm9taWMgdmFsdWUgYW5kIGVhcm5pbmdzIGF0IHJpc2sgYXJlIGJvdGggY29tcHV0ZWQgZm9yIGV2ZXJ5IHNjZW5hcmlvIiwiTWFya2V0IHJpc2sgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIk1lYXN1cmVzIiwiVGhlIHN0cmVzcyB0ZXN0IHNjZW5hcmlvcyBydW4gYW5kIHRoZWlyIHJlc3VsdHMgYXJlIGtlcHQgd2l0aCB0aGUgbW9udGgtZW5kIiwiTWFya2V0IHJpc2sgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIkNhcGl0YWwiLCJUaGUgY2FwaXRhbCBjaGFyZ2UgaXMgY29tcHV0ZWQgZm9yIGVhY2ggcXVhcnRlci1lbmQgb2YgdGhlIHBhcmFsbGVsIHJ1biIsIkNhcGl0YWwgbWFuYWdlciIsIlBhc3MiLCIiLCIiLCIiXSxbIkNhcGl0YWwiLCJUaGUgZGlmZmVyZW5jZSBiZXR3ZWVuIHRoZSBjdXJyZW50IGFuZCByZXZpc2VkIGNhcGl0YWwgY2hhcmdlIGlzIGV4cGxhaW5lZCBsaW5lIGJ5IGxpbmUiLCJDYXBpdGFsIG1hbmFnZXIiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZXBvcnRpbmciLCJUaGUgcmV0dXJuIHRvIEFQUkEgaXMgcHJvZHVjZWQgZnJvbSB0aGUgcmV2aXNlZCBydW4gYW5kIHRpZXMgdG8gdGhlIG1vZGVsIG91dHB1dCIsIlJlZ3VsYXRvcnkgcmVwb3J0aW5nIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZXBvcnRpbmciLCJUaGUgYm9hcmQgcmVwb3J0IHNob3dzIGxpbWl0cywgdXNlIGFnYWluc3QgbGltaXRzIGFuZCB0aGUgdHJlbmQgb3ZlciB0aGUgcGFyYWxsZWwgcnVuIiwiQmFsYW5jZSBzaGVldCBtYW5hZ2VyIiwiRmFpbCIsIk1lZGl1bSIsIk9wZW4iLCJUaGUgdHJlbmQgY2hhcnQgc2hvd3MgdHdvIG1vbnRocywgbm90IHRocmVlIl0sWyJPcGVyYXRpb25zIiwiVGhlIG1vbnRoLWVuZCBydW4gZmluaXNoZXMgYnkgdGhlIHNlY29uZCB3b3JraW5nIGRheSIsIlJpc2sgc3lzdGVtcyBsZWFkIiwiUGFzcyIsIiIsIiIsIiJdLFsiT3BlcmF0aW9ucyIsIkEgcmVydW4gb2YgdGhlIHNhbWUgbW9udGggZ2l2ZXMgdGhlIHNhbWUgbnVtYmVycyIsIlJpc2sgc3lzdGVtcyBsZWFkIiwiUGFzcyIsIiIsIiIsIiJdLFsiQ29udHJvbHMiLCJDaGFuZ2VzIHRvIGFzc3VtcHRpb25zIGFuZCBzY2VuYXJpb3MgbmVlZCBhIHNlY29uZCBwZXJzb24ncyBhcHByb3ZhbCBpbiB0aGUgbW9kZWwiLCJNb2RlbCByaXNrIG1hbmFnZXIiLCJQYXNzIiwiIiwiIiwiIl0sWyJDb250cm9scyIsIkluZGVwZW5kZW50IHZhbGlkYXRpb24gb2YgdGhlIHJldmlzZWQgbW9kZWwgaGFzIGJlZW4gY29tcGxldGVkIGFuZCBpdHMgZmluZGluZ3MgY2xvc2VkIG9yIGFjY2VwdGVkIiwiTW9kZWwgcmlzayBtYW5hZ2VyIiwiUGFzcyIsIiIsIiIsIiJdLFsiQ29udHJvbHMiLCJUaGUgY3VycmVudCBtb2RlbCBpcyBrZXB0IHJ1bm5pbmcgdW50aWwgdGhlIGZpcnN0IHJldmlzZWQgcXVhcnRlci1lbmQgaXMgcmVwb3J0ZWQiLCJDaGllZiByaXNrIG9mZmljZXIiLCJQYXNzIiwiIiwiIiwiIl1dLCJ4IjpbIjk1Il19) to change them and export your own copy. The same rows as a spreadsheet: [apra-aps-117-irrbb-parallel-run-uat-sign-off.csv](apra-aps-117-irrbb-parallel-run-uat-sign-off.csv).

## What usually goes wrong

### The parallel run is too short

One month of parallel results shows that the new calculation runs, not that it behaves. Rates, balances and hedges move from month to month, and differences appear only when they do. Run at least a quarter in parallel, explain each difference between the old and new results line by line, and keep the old model running until the first revised quarter-end is reported.

### Assumptions are tested as code, not as decisions

How long deposits with no maturity stay, and how fast fixed-rate loans are repaid early, drive the result more than any formula. A test that only checks the model applies the assumption misses whether the assumption is still right. Give each one an owner, a review date and its evidence, and test that the record exists.

### The board report is an afterthought

The board sees the limits and the use against them, not the model. A chart that drops a month or a limit shown against the wrong measure misleads the people who set the appetite. Test the board report as a case of its own with the person who presents it, and list any open defect in it as a known issue in the sign-off, as here.

## Checked against

- [APRA: APS 117 Capital Adequacy: Interest Rate Risk in the Banking Book (final, not yet in force)](https://www.apra.gov.au/standards/aps-117-final-not-force)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/apra-aps-117-irrbb-parallel-run-uat-sign-off/?utm_source=github&utm_campaign=apra-aps-117-irrbb-parallel-run-uat-sign-off). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
