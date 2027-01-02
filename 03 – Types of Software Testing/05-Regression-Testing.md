
# Regression Testing

## 1. What is Regression Testing?

Regression Testing is a type of software testing performed to verify that recent code changes, bug fixes or enhancements have not adversely affected the existing functionality of an application.

It ensures that previously working features continue to work as expected after modifications.

## 2. Objectives of Regression Testing

- Identify unintended side effects of code changes.
- Ensure existing functionality remains stable.
- Verify that bug fixes do not introduce new defects.
- Maintain application quality.
- Reduce the risk of software releases.

## 3. When is Regression Testing Performed?

Regression Testing is generally performed:
- After bug fixes.
- After adding new features.
- After modifying existing functionality.
- After code refactoring.
- After integration of new modules.
- Before major software releases.

## 4. Regression Testing Process

1. Identify the changes made to the application.
2. Analyze the affected modules.
3. Identify existing test cases that need to be executed.
4. Prioritize test cases based on risk and impact.
5. Prepare the testing environment.
6. Execute selected regression test cases.
7. Compare actual and expected results.
8. Report newly identified defects.
9. Prepare regression testing results.

## 5. Types of Regression Testing

### 1. Corrective Regression Testing

Performed when there are no significant changes in existing requirements and previously written test cases can be reused.

**Example:** Re-executing existing login test cases after a minor maintenance update.

### 2. Progressive Regression Testing

Performed when new requirements or specifications are introduced and existing test cases need to be updated or new test cases need to be created.

**Example:** Adding a new payment option and updating relevant regression scenarios.

### 3. Selective Regression Testing

Only selected test cases related to the changed areas and potentially affected functionality are executed.

**Example:** Testing checkout and payment functionality after changes to the payment module.

### 4. Complete Regression Testing

The entire relevant test suite is executed to verify the overall application after significant changes.

**Example:** Running the complete application regression suite before a major release.

## 6. Real-World Example: E-Commerce Website

Consider an e-commerce website where developers introduce a new discount coupon feature.

After implementation, QA performs regression testing.

**Existing functionality to verify:**

- User login.
- Product search.
- Product details.
- Add to cart.
- Cart quantity updates.
- Existing payment methods.
- Order placement.
- Order confirmation.

**Objective:**

Ensure that the new discount feature has not affected previously working functionality.

## 7. Regression Testing vs Retesting

| Regression Testing | Retesting |
|---|---|
| Checks existing functionality after changes | Checks whether a specific defect has been fixed |
| Identifies unintended side effects | Verifies the reported defect |
| May cover multiple modules | Focuses on the failed test scenario |
| Uses existing and relevant test cases | Reuses the failed test case |

## 8. Regression Testing Best Practices

- Maintain reusable test cases.
- Prioritize critical business functionality.
- Identify impacted modules.
- Execute high-risk test cases first.
- Update test cases when requirements change.
- Maintain clear execution records.
- Automate repetitive regression tests where appropriate.

## 9. Interview Questions

**Q1. What is Regression Testing?**

Answer: Regression Testing verifies that recent changes have not negatively affected existing software functionality.

**Q2. When should Regression Testing be performed?**

Answer: After bug fixes, enhancements, code changes, integrations and before software releases.

**Q3. What is the difference between Retesting and Regression Testing?**

Answer: Retesting verifies that a specific reported defect has been fixed, while Regression Testing checks whether changes have affected existing functionality.

**Q4. What is Selective Regression Testing?**

Answer: It involves executing selected test cases related to modified functionality and potentially impacted areas.

**Q5. Why is Regression Testing important?**

Answer: It helps prevent existing functionality from breaking after software modifications and reduces release risks.

---

**Next Topic:** Retesting
