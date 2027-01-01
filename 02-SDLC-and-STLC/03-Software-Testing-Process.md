
# Software Testing Process

## 1. What is the Software Testing Process?

The Software Testing Process is a systematic approach followed by QA Engineers to verify software functionality, identify defects and ensure that the application meets business and user requirements.

It includes analyzing requirements, planning tests, designing test cases, executing tests, reporting defects and communicating testing results.

## 2. Objectives of the Testing Process

- Verify software requirements.
- Identify defects before release.
- Ensure functional correctness.
- Improve product quality.
- Reduce business and technical risks.
- Provide confidence in software releases.

## 3. Steps in the Software Testing Process

### Step 1: Understand Requirements

The QA Engineer reviews business requirements, functional specifications and user stories.

**Activities:**
- Understand application functionality.
- Review acceptance criteria.
- Identify missing requirements.
- Clarify ambiguous information.
- Identify testable requirements.

**Example:**

For a login page, understand:
- Username and password requirements.
- Password validation rules.
- Error messages.
- Account lockout rules.

### Step 2: Identify Test Scenarios

Test scenarios describe the functionalities or situations that need to be tested.

**Activities:**
- Identify positive scenarios.
- Identify negative scenarios.
- Consider boundary conditions.
- Identify end-to-end workflows.

**Example:**
- Verify login with valid credentials.
- Verify login with invalid credentials.
- Verify login with empty fields.
- Verify password masking.

### Step 3: Write Test Cases

Test cases provide detailed steps, test data and expected results for testing specific functionality.

**A Test Case Usually Includes:**
- Test Case ID.
- Test Scenario.
- Preconditions.
- Test Steps.
- Test Data.
- Expected Result.
- Actual Result.
- Status.

### Step 4: Prepare Test Environment

The QA Engineer ensures that the required testing environment is available.

**Activities:**
- Access the application.
- Configure browsers and devices.
- Prepare test accounts.
- Verify test environment.
- Check required integrations.

### Step 5: Execute Test Cases

Test cases are executed to verify actual application behavior against expected results.

**Activities:**
- Follow test steps.
- Enter test data.
- Observe application behavior.
- Compare actual and expected results.
- Record execution status.

**Common Test Statuses:**
- Pass
- Fail
- Blocked
- Not Run
- Not Applicable

### Step 6: Report Defects

When actual results differ from expected results, a defect is documented.

**A Bug Report Includes:**
- Bug ID.
- Bug Title.
- Description.
- Steps to Reproduce.
- Expected Result.
- Actual Result.
- Severity.
- Priority.
- Environment.
- Screenshots or Evidence.

### Step 7: Retesting and Regression Testing

After a developer fixes a reported defect, the QA Engineer verifies the fix.

**Retesting:**
Checks whether a previously reported defect has been fixed.

**Regression Testing:**
Checks whether existing functionality still works after code changes.

### Step 8: Prepare Test Reports

The QA Engineer communicates testing progress and results.

**Reports May Include:**
- Total test cases.
- Passed test cases.
- Failed test cases.
- Blocked test cases.
- Defects identified.
- Defects resolved.
- Outstanding risks.

## 4. Practical Example: Login Page Testing

| Step | Testing Activity |
|---|---|
| 1 | Review login requirements |
| 2 | Identify login scenarios |
| 3 | Create login test cases |
| 4 | Prepare test environment |
| 5 | Execute login test cases |
| 6 | Report identified defects |
| 7 | Retest fixes and perform regression |
| 8 | Prepare testing summary |

## 5. Difference Between Test Scenario and Test Case

| Test Scenario | Test Case |
|---|---|
| Describes what to test | Describes how to test |
| High-level description | Detailed instructions |
| Covers a functionality | Covers a specific condition |
| Example: Verify login | Example: Login using valid credentials |

## 6. Important Testing Terminology

**Test Coverage:** Measures how much of the defined testing scope or requirements have been tested.

**Test Execution:** The process of running test cases and recording their results.

**Test Data:** Input values used during testing.

**Test Environment:** The hardware, software, configurations and infrastructure used for testing.

**Test Evidence:** Information such as screenshots, logs or recordings that support testing results.

## 7. Interview Questions

**Q1. What are the main steps in the software testing process?**

Answer: Requirement analysis, scenario identification, test case design, environment setup, test execution, defect reporting, retesting, regression testing and test reporting.

**Q2. What is the difference between a test scenario and a test case?**

Answer: A test scenario describes what needs to be tested, whereas a test case provides detailed steps on how to test it.

**Q3. What happens when a test case fails?**

Answer: The tester documents the actual result, compares it with the expected result and reports a defect with supporting evidence when appropriate.

**Q4. Why is regression testing performed?**

Answer: Regression testing ensures that software changes have not negatively affected existing functionality.

**Q5. What is test evidence?**

Answer: Test evidence includes screenshots, logs, videos or other records that demonstrate the results of testing.

---

## Phase 02 Completed!

You have completed the SDLC & STLC learning section.

**Next Phase:** Types of Software Testing
