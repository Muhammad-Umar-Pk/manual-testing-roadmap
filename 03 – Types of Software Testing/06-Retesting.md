
# Retesting

## 1. What is Retesting?

Retesting is a type of software testing performed to verify whether a previously reported defect has been successfully fixed by the development team.

It involves executing the same test cases that previously failed to confirm that the reported issue no longer exists.

Retesting is also known as Confirmation Testing.

## 2. Objectives of Retesting

- Verify that reported defects are fixed.
- Confirm that the expected functionality works correctly.
- Ensure that previously failed test cases now pass.
- Validate developer bug fixes.
- Prevent unresolved defects from moving forward.

## 3. When is Retesting Performed?

Retesting is generally performed:
- After developers fix reported defects.
- After receiving an updated software build.
- When a previously failed test case needs verification.
- After a defect is marked as fixed or ready for QA verification.

## 4. Retesting Process

1. Identify the previously reported defect.
2. Review the original bug report.
3. Understand the developer's fix.
4. Obtain the updated build.
5. Reproduce the original testing conditions.
6. Execute the previously failed test case.
7. Compare actual results with expected results.
8. Mark the defect as verified or reopen it if the issue persists.

## 5. Real-World Example: Login Functionality

Consider an e-commerce website.

**Reported Bug:**

Users cannot log in using valid credentials because the application displays an incorrect error message.

**Expected Result:**
Users should successfully log in using valid credentials.

**Actual Result:**
The application displays an error message despite valid credentials.

**After Developer Fix:**

The developer resolves the login issue and provides an updated build.

**Retesting Activities:**
- Open the login page.
- Enter valid username.
- Enter valid password.
- Click the Login button.
- Verify successful login.
- Confirm that the previously reported issue is resolved.

If the issue is fixed, the defect can be marked as verified and closed according to the team's workflow.

If the issue still exists, the defect should be reopened.

## 6. Retesting vs Regression Testing

| Retesting | Regression Testing |
|---|---|
| Verifies a specific defect fix | Checks existing functionality after changes |
| Focuses on previously failed test cases | Focuses on potentially affected functionality |
| Uses the original failed test scenario | Uses relevant existing test cases |
| Confirms whether a defect is fixed | Identifies unintended side effects |
| Usually has a narrow scope | Can have a broader scope |

## 7. Important Points About Retesting

- Previously failed test cases are executed again.
- The original test conditions should be maintained where possible.
- Expected results should remain clear.
- Supporting evidence should be updated.
- Defects that persist should be reopened.
- Retesting does not replace regression testing.

## 8. Interview Questions

**Q1. What is Retesting?**

Answer: Retesting verifies whether a previously reported defect has been successfully fixed.

**Q2. What is another name for Retesting?**

Answer: Confirmation Testing.

**Q3. Which test cases are executed during Retesting?**

Answer: The previously failed test cases associated with the reported defect.

**Q4. What happens if a bug still exists after Retesting?**

Answer: The defect is generally reopened and returned to the development team.

**Q5. Can Retesting and Regression Testing be performed together?**

Answer: Yes. After verifying a defect fix through retesting, testers may perform regression testing to check for unintended side effects.

---

**Next Topic:** Integration Testing
