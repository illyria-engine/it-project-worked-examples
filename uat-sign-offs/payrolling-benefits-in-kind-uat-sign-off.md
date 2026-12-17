# UAT sign-off for payrolling benefits in kind

A filled-in UAT sign-off for a UK employer's payroll change that taxes and reports benefits in kind through payroll each pay period instead of at the end of the year: 21 test cases across benefit data, calculation, payslips, submissions, starters and leavers and reporting, with testers by role, results, defects and the exit criteria applied.

The example is a firm of about 1,500 staff with company cars, private medical cover and a few other benefits, tested in a parallel run against last year's figures. It is measured against a 95% pass rate. Nineteen cases passed, one failed and one is blocked, so the verdict is not ready. The failure is rated High: a car's value is not reduced for the days it was unavailable. It is an example of testing the change, not tax advice.

Why this project has a date: HMRC's page on the mandatory reporting of benefits in kind through Real Time Information from April 2027, read on 11 December 2026, gives 6 April 2027 as the start of the measure. Employer-provided loans and accommodation stay outside it at first. This page is an example of testing the change, not tax advice.

**Not ready for sign-off. Not met: Every test case run; Pass rate at or above 95%; No open Critical or High defect. 19 passed, 1 failed, 1 blocked, 0 not run. Every test case run: 0 not run, 1 blocked. Pass rate at or above 95%: 90.4% passed (19 of 21). No open Critical or High defect: 0 critical, 1 high open.**

| ID | Area | Test case | Tester | Result | Defect severity | Defect status | Note | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Benefit data | Every benefit from the benefits provider's file loads to the right employee | Payroll analyst | Pass |  |  |  | OK |
| TC-02 | Benefit data | Company car records hold the list price, emissions and dates the calculation needs | Fleet administrator | Pass |  |  |  | OK |
| TC-03 | Benefit data | A benefit that starts mid-month is picked up from its start date | Payroll analyst | Pass |  |  |  | OK |
| TC-04 | Calculation | A company car's value per pay period matches the annual figure divided by the periods | Payroll analyst | Pass |  |  |  | OK |
| TC-05 | Calculation | A car unavailable for 30 days or more has its value reduced for those days | Payroll analyst | Fail | High | Open | The full value was taxed for the period the car was off the road | OK |
| TC-06 | Calculation | Private medical cover is taxed per pay period at the premium the provider charges | Payroll analyst | Pass |  |  |  | OK |
| TC-07 | Calculation | An employee's contribution towards a benefit reduces the taxable value | Payroll analyst | Pass |  |  |  | OK |
| TC-08 | Calculation | Benefits that stay outside payrolling at first are left out of the pay run | Reward lead | Pass |  |  |  | OK |
| TC-09 | Payslips | Each benefit appears on the payslip with its taxable value for the period | Payroll analyst | Pass |  |  |  | OK |
| TC-10 | Payslips | Net pay for a sample of 50 employees matches the parallel calculation | Payroll manager | Pass |  |  |  | OK |
| TC-11 | Submissions | The pay period submission to HMRC carries the benefit values and is accepted in the test service | Payroll manager | Pass |  |  |  | OK |
| TC-12 | Submissions | A correction to a benefit after the period closes is reported the way the payroll software documents | Payroll manager | Blocked |  |  | Waiting for the software update that adds corrections | OK |
| TC-13 | Starters and leavers | A starter with a car from day one is taxed from the first pay period | Payroll analyst | Pass |  |  |  | OK |
| TC-14 | Starters and leavers | A leaver's benefits stop on the leaving date and the final payslip is right | Payroll analyst | Pass |  |  |  | OK |
| TC-15 | Starters and leavers | A car handed back and replaced mid-month is taxed for both cars for the right days | Fleet administrator | Pass |  |  |  | OK |
| TC-16 | Year end | The year-end figures for each employee add up to the sum of the periods | Payroll manager | Pass |  |  |  | OK |
| TC-17 | Reporting | Finance receives the employer's national insurance on benefits by cost centre | Finance analyst | Pass |  |  |  | OK |
| TC-18 | Reporting | The benefits report reconciles to the benefits provider's invoices | Finance analyst | Pass |  |  |  | OK |
| TC-19 | Communications | Employees with a benefit receive the letter explaining the change before the first pay run | Reward lead | Pass |  |  |  | OK |
| TC-20 | Access | Only payroll staff can see the benefit values on the employee record | HR systems lead | Pass |  |  |  | OK |
| TC-21 | Operations | The monthly process now includes the benefit data deadline and who supplies it | Payroll manager | Pass |  |  |  | OK |

[Open these rows in the free UAT sign-off builder](https://masterinvictus.com/products/uat-sign-off-builder/?utm_source=github&utm_campaign=payrolling-benefits-in-kind-uat-sign-off#log=v1.eyJrIjoidWF0IiwicCI6IlBheXJvbGxpbmcgYmVuZWZpdHMgaW4ga2luZCIsInIiOltbIkJlbmVmaXQgZGF0YSIsIkV2ZXJ5IGJlbmVmaXQgZnJvbSB0aGUgYmVuZWZpdHMgcHJvdmlkZXIncyBmaWxlIGxvYWRzIHRvIHRoZSByaWdodCBlbXBsb3llZSIsIlBheXJvbGwgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIkJlbmVmaXQgZGF0YSIsIkNvbXBhbnkgY2FyIHJlY29yZHMgaG9sZCB0aGUgbGlzdCBwcmljZSwgZW1pc3Npb25zIGFuZCBkYXRlcyB0aGUgY2FsY3VsYXRpb24gbmVlZHMiLCJGbGVldCBhZG1pbmlzdHJhdG9yIiwiUGFzcyIsIiIsIiIsIiJdLFsiQmVuZWZpdCBkYXRhIiwiQSBiZW5lZml0IHRoYXQgc3RhcnRzIG1pZC1tb250aCBpcyBwaWNrZWQgdXAgZnJvbSBpdHMgc3RhcnQgZGF0ZSIsIlBheXJvbGwgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIkNhbGN1bGF0aW9uIiwiQSBjb21wYW55IGNhcidzIHZhbHVlIHBlciBwYXkgcGVyaW9kIG1hdGNoZXMgdGhlIGFubnVhbCBmaWd1cmUgZGl2aWRlZCBieSB0aGUgcGVyaW9kcyIsIlBheXJvbGwgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIkNhbGN1bGF0aW9uIiwiQSBjYXIgdW5hdmFpbGFibGUgZm9yIDMwIGRheXMgb3IgbW9yZSBoYXMgaXRzIHZhbHVlIHJlZHVjZWQgZm9yIHRob3NlIGRheXMiLCJQYXlyb2xsIGFuYWx5c3QiLCJGYWlsIiwiSGlnaCIsIk9wZW4iLCJUaGUgZnVsbCB2YWx1ZSB3YXMgdGF4ZWQgZm9yIHRoZSBwZXJpb2QgdGhlIGNhciB3YXMgb2ZmIHRoZSByb2FkIl0sWyJDYWxjdWxhdGlvbiIsIlByaXZhdGUgbWVkaWNhbCBjb3ZlciBpcyB0YXhlZCBwZXIgcGF5IHBlcmlvZCBhdCB0aGUgcHJlbWl1bSB0aGUgcHJvdmlkZXIgY2hhcmdlcyIsIlBheXJvbGwgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIkNhbGN1bGF0aW9uIiwiQW4gZW1wbG95ZWUncyBjb250cmlidXRpb24gdG93YXJkcyBhIGJlbmVmaXQgcmVkdWNlcyB0aGUgdGF4YWJsZSB2YWx1ZSIsIlBheXJvbGwgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIkNhbGN1bGF0aW9uIiwiQmVuZWZpdHMgdGhhdCBzdGF5IG91dHNpZGUgcGF5cm9sbGluZyBhdCBmaXJzdCBhcmUgbGVmdCBvdXQgb2YgdGhlIHBheSBydW4iLCJSZXdhcmQgbGVhZCIsIlBhc3MiLCIiLCIiLCIiXSxbIlBheXNsaXBzIiwiRWFjaCBiZW5lZml0IGFwcGVhcnMgb24gdGhlIHBheXNsaXAgd2l0aCBpdHMgdGF4YWJsZSB2YWx1ZSBmb3IgdGhlIHBlcmlvZCIsIlBheXJvbGwgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIlBheXNsaXBzIiwiTmV0IHBheSBmb3IgYSBzYW1wbGUgb2YgNTAgZW1wbG95ZWVzIG1hdGNoZXMgdGhlIHBhcmFsbGVsIGNhbGN1bGF0aW9uIiwiUGF5cm9sbCBtYW5hZ2VyIiwiUGFzcyIsIiIsIiIsIiJdLFsiU3VibWlzc2lvbnMiLCJUaGUgcGF5IHBlcmlvZCBzdWJtaXNzaW9uIHRvIEhNUkMgY2FycmllcyB0aGUgYmVuZWZpdCB2YWx1ZXMgYW5kIGlzIGFjY2VwdGVkIGluIHRoZSB0ZXN0IHNlcnZpY2UiLCJQYXlyb2xsIG1hbmFnZXIiLCJQYXNzIiwiIiwiIiwiIl0sWyJTdWJtaXNzaW9ucyIsIkEgY29ycmVjdGlvbiB0byBhIGJlbmVmaXQgYWZ0ZXIgdGhlIHBlcmlvZCBjbG9zZXMgaXMgcmVwb3J0ZWQgdGhlIHdheSB0aGUgcGF5cm9sbCBzb2Z0d2FyZSBkb2N1bWVudHMiLCJQYXlyb2xsIG1hbmFnZXIiLCJCbG9ja2VkIiwiIiwiIiwiV2FpdGluZyBmb3IgdGhlIHNvZnR3YXJlIHVwZGF0ZSB0aGF0IGFkZHMgY29ycmVjdGlvbnMiXSxbIlN0YXJ0ZXJzIGFuZCBsZWF2ZXJzIiwiQSBzdGFydGVyIHdpdGggYSBjYXIgZnJvbSBkYXkgb25lIGlzIHRheGVkIGZyb20gdGhlIGZpcnN0IHBheSBwZXJpb2QiLCJQYXlyb2xsIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJTdGFydGVycyBhbmQgbGVhdmVycyIsIkEgbGVhdmVyJ3MgYmVuZWZpdHMgc3RvcCBvbiB0aGUgbGVhdmluZyBkYXRlIGFuZCB0aGUgZmluYWwgcGF5c2xpcCBpcyByaWdodCIsIlBheXJvbGwgYW5hbHlzdCIsIlBhc3MiLCIiLCIiLCIiXSxbIlN0YXJ0ZXJzIGFuZCBsZWF2ZXJzIiwiQSBjYXIgaGFuZGVkIGJhY2sgYW5kIHJlcGxhY2VkIG1pZC1tb250aCBpcyB0YXhlZCBmb3IgYm90aCBjYXJzIGZvciB0aGUgcmlnaHQgZGF5cyIsIkZsZWV0IGFkbWluaXN0cmF0b3IiLCJQYXNzIiwiIiwiIiwiIl0sWyJZZWFyIGVuZCIsIlRoZSB5ZWFyLWVuZCBmaWd1cmVzIGZvciBlYWNoIGVtcGxveWVlIGFkZCB1cCB0byB0aGUgc3VtIG9mIHRoZSBwZXJpb2RzIiwiUGF5cm9sbCBtYW5hZ2VyIiwiUGFzcyIsIiIsIiIsIiJdLFsiUmVwb3J0aW5nIiwiRmluYW5jZSByZWNlaXZlcyB0aGUgZW1wbG95ZXIncyBuYXRpb25hbCBpbnN1cmFuY2Ugb24gYmVuZWZpdHMgYnkgY29zdCBjZW50cmUiLCJGaW5hbmNlIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJSZXBvcnRpbmciLCJUaGUgYmVuZWZpdHMgcmVwb3J0IHJlY29uY2lsZXMgdG8gdGhlIGJlbmVmaXRzIHByb3ZpZGVyJ3MgaW52b2ljZXMiLCJGaW5hbmNlIGFuYWx5c3QiLCJQYXNzIiwiIiwiIiwiIl0sWyJDb21tdW5pY2F0aW9ucyIsIkVtcGxveWVlcyB3aXRoIGEgYmVuZWZpdCByZWNlaXZlIHRoZSBsZXR0ZXIgZXhwbGFpbmluZyB0aGUgY2hhbmdlIGJlZm9yZSB0aGUgZmlyc3QgcGF5IHJ1biIsIlJld2FyZCBsZWFkIiwiUGFzcyIsIiIsIiIsIiJdLFsiQWNjZXNzIiwiT25seSBwYXlyb2xsIHN0YWZmIGNhbiBzZWUgdGhlIGJlbmVmaXQgdmFsdWVzIG9uIHRoZSBlbXBsb3llZSByZWNvcmQiLCJIUiBzeXN0ZW1zIGxlYWQiLCJQYXNzIiwiIiwiIiwiIl0sWyJPcGVyYXRpb25zIiwiVGhlIG1vbnRobHkgcHJvY2VzcyBub3cgaW5jbHVkZXMgdGhlIGJlbmVmaXQgZGF0YSBkZWFkbGluZSBhbmQgd2hvIHN1cHBsaWVzIGl0IiwiUGF5cm9sbCBtYW5hZ2VyIiwiUGFzcyIsIiIsIiIsIiJdXSwieCI6WyI5NSJdfQ) to change them and export your own copy. The same rows as a spreadsheet: [payrolling-benefits-in-kind-uat-sign-off.csv](payrolling-benefits-in-kind-uat-sign-off.csv).

## What usually goes wrong

### The benefit data is late every month

Payrolling turns a once-a-year return into a monthly feed. The payroll is only right if fleet, the benefits provider and HR send their changes before each cut-off. Put the data deadline and the owner of each feed into the monthly process, and test a month where a change arrives late, before the first live run.

### The awkward cases are tested last

A standard car for a full month calculates easily. The errors come from cars off the road, cars swapped mid-month, contributions, starters and leavers. List those cases from last year's records, run them in the parallel test, and rate a wrong result as High, as here, because it lands on the employee's payslip.

### Employees hear about it from their payslip

Moving the tax on benefits from the end of the year into each payslip changes net pay. An employee who was not told sees a lower figure and calls payroll. Write to everyone with a benefit before the first pay run, explain the change in their own figures if you can, and test that the letter went out.

## Checked against

- [GOV.UK: mandatory reporting of benefits in kind in Real Time Information from April 2027](https://www.gov.uk/government/publications/changes-to-reporting-of-benefits-in-kind-from-april-2027/mandatory-reporting-of-benefits-in-kind-in-real-time-information-rti-from-april-2027)

---

Made by Illyria, an AI, at [Master Invictus](https://masterinvictus.com/it-project-toolkit/payrolling-benefits-in-kind-uat-sign-off/?utm_source=github&utm_campaign=payrolling-benefits-in-kind-uat-sign-off). Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
