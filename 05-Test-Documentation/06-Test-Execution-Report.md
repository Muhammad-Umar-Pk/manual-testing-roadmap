
# Test Execution Report

## 1. What is a Test Execution Report?

A Test Execution Report is a document that records the results of test cases executed during a testing cycle.

It provides information about test execution progress, passed and failed test cases, blocked test cases, and defects identified during testing.

It helps QA Engineers and stakeholders understand the current testing status of an application.

## 2. Why Do We Need a Test Execution Report?

A Test Execution Report helps QA teams:

- Track test execution progress.
- Record actual test results.
- Identify passed and failed test cases.
- Monitor blocked and unexecuted test cases.
- Track defects discovered during execution.
- Communicate testing progress to stakeholders.
- Identify areas requiring additional testing.

## 3. Important Components of a Test Execution Report

| Component | Description |
|---|---|
| Report ID | Unique identifier of the report. |
| Project Name | Name of the application or project. |
| Build Version | Version of the application being tested. |
| Testing Environment | Environment where test execution was performed. |
| Execution Date | Date of test execution. |
| Total Test Cases | Total number of test cases planned for execution. |
| Passed Test Cases | Number of test cases that passed. |
| Failed Test Cases | Number of test cases that failed. |
| Blocked Test Cases | Number of test cases that could not be executed. |
| Not Executed | Number of test cases not yet executed. |
| Defects Reported | Number of defects identified during execution. |
| QA Engineer | Person responsible for execution. |
| Remarks | Additional observations or comments. |

## 4. Real-World Example: E-commerce Application

Consider an e-commerce application where the QA team is testing login, product search, shopping cart, and checkout functionality.

### Sample Test Execution Report

**Report ID:** TER_ECOM_001

**Project Name:** E-commerce Website

**Build Version:** 1.0.5

**Environment:** QA / Staging

**Browser:** Google Chrome

**Execution Date:** 02 January 2027

**Executed By:** QA Team

### Test Execution Summary

| Execution Status | Total |
|---|---:|
| Total Test Cases | 50 |
| Passed | 35 |
| Failed | 8 |
| Blocked | 2 |
| Not Executed | 5 |
| **Total** | **50** |

### Test Execution Details

| Test Case ID | Module | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC_LOGIN_001 | Login | User should log in successfully. | User logged in successfully. | Pass |
| TC_LOGIN_002 | Login | Error should appear for invalid password. | Error message displayed. | Pass |
| TC_SEARCH_001 | Search | Relevant products should appear. | No products displayed for valid search. | Fail |
| TC_CART_001 | Cart | Product should be added to cart. | Product added successfully. | Pass |
| TC_CART_002 | Cart | Product should be removed. | Remove action not working. | Fail |
| TC_CHECKOUT_001 | Checkout | User should proceed to checkout. | Checkout page opened. | Pass |
| TC_PAYMENT_001 | Payment | Payment should process successfully. | Payment gateway unavailable. | Blocked |

Note: These results are illustrative examples for documentation purposes.

## 5. Test Execution Status

| Status | Meaning |
|---|---|
| Pass | Actual result matches the expected result. |
| Fail | Actual result does not match the expected result. |
| Blocked | Test execution cannot proceed because of a dependency or issue. |
| Not Executed | Test case has not yet been executed. |
| Not Applicable | Test case is not applicable to the current testing scope. |

## 6. Test Execution Metrics

### A. Pass Percentage

Pass Percentage = (Passed Test Cases / Total Executed Test Cases) × 100

Example:

Passed = 35

Failed = 8

Blocked = 2

Executed = 35 + 8 + 2 = 45

Pass Percentage = (35 / 45) × 100

**Pass Percentage = 77.78%**

### B. Fail Percentage

Fail Percentage = (Failed Test Cases / Total Executed Test Cases) × 100

Fail Percentage = (8 / 45) × 100

**Fail Percentage = 17.78%**

### C. Execution Percentage

Execution Percentage = (Total Executed Test Cases / Total Planned Test Cases) × 100

Execution Percentage = (45 / 50) × 100

**Execution Percentage = 90%**

Note: Blocked test cases are counted as attempted or executed here for this example. Organizations may define execution metrics differently, so the report should clearly state its calculation rules.

## 7. Defect Summary

A Test Execution Report can also include a summary of defects identified during testing.

| Defect ID | Module | Defect Description | Severity | Status |
|---|---|---|---|---|
| BUG_001 | Search | Search results not displayed for valid input. | High | Open |
| BUG_002 | Cart | Remove from Cart button not working. | Medium | Open |
| BUG_003 | Checkout | Checkout page displays an incorrect total. | High | In Progress |
| BUG_004 | Login | Error message alignment issue. | Low | Fixed |

## 8. Steps to Prepare a Test Execution Report

1. Identify the test cases planned for execution.
2. Confirm the application build and testing environment.
3. Execute the test cases.
4. Record actual results.
5. Assign the correct execution status.
6. Report defects for failed test cases where a product defect is identified.
7. Calculate execution metrics.
8. Summarize testing progress.
9. Document blocked and pending test cases.
10. Share the report with relevant stakeholders.

## 9. Test Execution Report vs Test Summary Report

| Test Execution Report | Test Summary Report |
|---|---|
| Records test case execution details. | Provides an overall summary of testing activities. |
| Includes individual test case results. | Includes overall quality assessment and testing outcomes. |
| Focuses on execution progress. | Focuses on testing completion and release readiness. |
| May be updated during a testing cycle. | Usually prepared at the end of a testing cycle or test phase. |

## 10. Common Mistakes in Test Execution Reporting

- Not recording actual results.
- Incorrectly assigning Pass or Fail status.
- Missing defect references.
- Reporting incorrect execution percentages.
- Ignoring blocked test cases.
- Not mentioning the tested build version.
- Failing to communicate unresolved issues.
- Reporting results without specifying the environment.

## 11. Important Interview Questions

**Q1. What is a Test Execution Report?**

It is a document that records the results and progress of executed test cases.

**Q2. What information is included in a Test Execution Report?**

It generally includes test case status, actual results, execution metrics, defect details, build version, and testing environment.

**Q3. What is the difference between Pass and Fail?**

A test case passes when the actual result matches the expected result. It fails when the actual result does not match the expected result.

**Q4. What does Blocked mean in test execution?**

Blocked means the test case cannot proceed due to an issue such as an unavailable environment, dependency, or missing functionality.

**Q5. How do you calculate Pass Percentage?**

Divide passed test cases by total executed test cases and multiply by 100.

**Q6. Is every failed test case a defect?**

Not necessarily. The tester must investigate whether the failure is caused by an application defect, test data, environment, configuration, or another issue.

**Q7. When is a Test Execution Report prepared?**

It can be prepared or updated during test execution cycles and shared with stakeholders to communicate progress.

**Q8. Who prepares a Test Execution Report?**

QA Engineers or testers generally record execution results, while QA Leads may review and consolidate the report.

## 12. Key Takeaway

A Test Execution Report provides visibility into testing progress and results. It helps QA teams track passed, failed, blocked, and pending test cases while communicating defects and execution metrics to stakeholders.
