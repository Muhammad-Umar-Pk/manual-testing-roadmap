
# Test Cases

## 1. What is a Test Case?

A Test Case is a set of predefined steps, conditions, test data, and expected results used to verify whether a particular functionality of an application works as expected.

Test cases help QA Engineers validate application behavior against business and functional requirements.

A test case defines what to test, how to test it, and what result is expected.

## 2. Why Do We Write Test Cases?

Test cases help QA Engineers:

- Verify application functionality systematically.
- Identify defects and unexpected behavior.
- Ensure requirement coverage.
- Maintain consistency during test execution.
- Support regression testing.
- Share testing knowledge with team members.
- Maintain proper testing documentation.

## 3. Components of a Test Case

A professional test case generally contains the following fields:

| Field | Description |
|---|---|
| Test Case ID | Unique identifier of the test case. |
| Test Scenario | High-level functionality being tested. |
| Test Case Title | Short description of the test case. |
| Preconditions | Conditions that must be satisfied before execution. |
| Test Steps | Actions performed by the tester. |
| Test Data | Input values required for execution. |
| Expected Result | Expected behavior of the application. |
| Actual Result | Actual behavior observed during execution. |
| Status | Pass, Fail, Blocked, or Not Executed. |
| Priority | Importance of the test case. |
| Severity | Impact level of a defect, if applicable. |
| Environment | Environment where the test is executed. |

## 4. Real-World Example: Login Test Cases

Consider an application with an email and password login feature.

### Test Case 01: Login with Valid Credentials

| Field | Details |
|---|---|
| Test Case ID | TC_LOGIN_001 |
| Test Scenario | Verify login functionality. |
| Test Case Title | Verify login with valid credentials. |
| Preconditions | User must have an active registered account. |
| Test Data | Email: user@example.com Password: ValidPassword123 |
| Steps | 1. Open the application. 2. Navigate to the login page. 3. Enter a valid email. 4. Enter a valid password. 5. Click the Login button. |
| Expected Result | User should log in successfully and be redirected to the dashboard. |
| Priority | High |
| Status | Not Executed |

### Test Case 02: Login with Invalid Password

| Field | Details |
|---|---|
| Test Case ID | TC_LOGIN_002 |
| Test Scenario | Verify login validation. |
| Test Case Title | Verify login with an incorrect password. |
| Preconditions | User must have a registered account. |
| Test Data | Email: user@example.com Password: WrongPassword123 |
| Steps | 1. Open the login page. 2. Enter a valid email. 3. Enter an incorrect password. 4. Click Login. |
| Expected Result | Application should display an appropriate authentication error message. |
| Priority | High |
| Status | Not Executed |

### Test Case 03: Login with Empty Fields

| Field | Details |
|---|---|
| Test Case ID | TC_LOGIN_003 |
| Test Scenario | Verify mandatory field validation. |
| Test Case Title | Verify login with empty email and password. |
| Preconditions | Login page should be accessible. |
| Test Data | Email: Blank Password: Blank |
| Steps | 1. Open the login page. 2. Leave email and password empty. 3. Click Login. |
| Expected Result | Required field validation messages should be displayed. |
| Priority | High |
| Status | Not Executed |

## 5. Types of Test Cases

### A. Positive Test Cases

Positive test cases verify that the application works correctly when valid inputs and expected user actions are provided.

Example:
- Login with valid credentials.
- Register with valid information.
- Complete checkout with valid details.

### B. Negative Test Cases

Negative test cases verify how the application behaves when invalid inputs or unexpected actions are provided.

Example:
- Login with an incorrect password.
- Submit a form with mandatory fields empty.
- Enter an invalid email address.

### C. Functional Test Cases

These verify that application features work according to functional requirements.

Example:
- Verify Add to Cart functionality.
- Verify password reset functionality.

### D. Non-Functional Test Cases

These verify quality attributes such as performance, usability, security, and compatibility.

Example:
- Verify page response time under expected load.
- Verify application behavior across supported browsers.

## 6. Best Practices for Writing Test Cases

1. Use clear and understandable language.
2. Assign a unique Test Case ID.
3. Write one specific objective per test case.
4. Define clear preconditions.
5. Include realistic test data.
6. Write steps in a logical sequence.
7. Define measurable expected results.
8. Avoid unnecessary or duplicate steps.
9. Link test cases to requirements.
10. Keep test cases updated when requirements change.

## 7. Test Case Writing Example: E-commerce Application

| Test Case ID | Test Case Title | Expected Result | Priority |
|---|---|---|---|
| TC_CART_001 | Add an available product to cart. | Product should be added successfully. | High |
| TC_CART_002 | Remove a product from cart. | Product should be removed. | High |
| TC_CART_003 | Update product quantity. | Cart total should update correctly. | High |
| TC_CART_004 | Add an out-of-stock product. | Application should prevent adding unavailable stock. | High |
| TC_CART_005 | Apply a valid coupon code. | Discount should be applied. | Medium |
| TC_CART_006 | Apply an invalid coupon code. | Appropriate error message should appear. | Medium |

## 8. Test Case Execution Status

| Status | Meaning |
|---|---|
| Pass | Actual result matches expected result. |
| Fail | Actual result does not match expected result. |
| Blocked | Test execution cannot proceed due to a dependency or issue. |
| Not Executed | Test case has not yet been executed. |
| Not Applicable | Test case does not apply to the current scope. |

## 9. Test Case vs Test Scenario

| Test Scenario | Test Case |
|---|---|
| High-level description of what to test. | Detailed instructions for testing. |
| Focuses on a feature or workflow. | Focuses on a specific test condition. |
| Can contain multiple test cases. | Contains steps, data, and expected results. |
| Example: Verify login functionality. | Example: Login using valid credentials. |

## 10. Important Interview Questions

**Q1. What is a Test Case?**

A test case is a documented set of steps, test data, preconditions, and expected results used to verify a particular application behavior.

**Q2. What are the main components of a Test Case?**

Test Case ID, title, preconditions, test steps, test data, expected result, actual result, and execution status are common components.

**Q3. What is the difference between Positive and Negative Test Cases?**

Positive test cases verify valid inputs and expected behavior, while negative test cases verify how the application handles invalid inputs or unexpected conditions.

**Q4. What makes a good Test Case?**

A good test case is clear, independent where possible, repeatable, traceable, and contains specific expected results.

**Q5. What is the difference between Severity and Priority?**

Severity describes the impact of a defect on the application, while Priority describes how urgently the defect should be fixed.

**Q6. Why is Requirement Traceability important in Test Cases?**

It helps ensure that requirements are covered by test cases and supports impact analysis when requirements change.

**Q7. Can a Test Case fail without a defect?**

Yes. Environment problems, incorrect test data, configuration issues, or external dependencies can cause failures. The tester should investigate before reporting a product defect.

## 11. Key Takeaway

Test Cases provide a structured and repeatable way to verify application functionality. Well-written test cases improve testing coverage, consistency, defect identification, and overall software quality.
