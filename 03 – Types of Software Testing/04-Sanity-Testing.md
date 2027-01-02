
# Sanity Testing

## 1. What is Sanity Testing?

Sanity Testing is a type of software testing performed after receiving a software build with minor changes or bug fixes to verify that the specific functionality is working as expected.

It helps determine whether the particular changes are working correctly and whether further testing is worthwhile.

## 2. Objectives of Sanity Testing

- Verify specific functionality after changes.
- Check whether a bug fix works correctly.
- Identify obvious issues in modified areas.
- Ensure related functionality is working.
- Avoid unnecessary detailed testing when changes are not working.

## 3. When is Sanity Testing Performed?

Sanity Testing is generally performed:
- After minor code changes.
- After receiving a build containing bug fixes.
- After small enhancements.
- When a specific functionality has been modified.

## 4. Sanity Testing Process

1. Receive the updated software build.
2. Understand the changes made.
3. Identify the affected functionality.
4. Select relevant test scenarios.
5. Execute focused test cases.
6. Verify actual results.
7. Report defects if identified.
8. Decide whether further testing can proceed.

## 5. Real-World Example: E-Commerce Website

Consider an e-commerce application where a developer fixes a discount coupon issue.

Previous issue:
Users were unable to apply valid discount coupons.

After receiving the updated build, QA performs sanity testing.

**Testing Scenarios:**
- Verify that a valid coupon is applied.
- Verify the discount amount.
- Verify the updated cart total.
- Verify that invalid coupons display appropriate errors.
- Verify that removing a coupon restores the original total.

If the specific functionality works correctly, the QA team can proceed with further testing.

## 6. Smoke Testing vs Sanity Testing

| Smoke Testing | Sanity Testing |
|---|---|
| Checks critical application functionality | Checks specific modified functionality |
| Broad and shallow | Narrow and focused |
| Usually performed on a new build | Usually performed after minor changes or bug fixes |
| Checks build stability | Checks the correctness of a particular change |
| Covers major application areas | Covers affected functionality and related areas |

## 7. Advantages of Sanity Testing

- Saves testing time.
- Helps verify bug fixes quickly.
- Identifies issues in modified functionality.
- Prevents unnecessary detailed testing.
- Supports efficient build validation.

## 8. Limitations of Sanity Testing

- Does not cover the complete application.
- Provides limited test coverage.
- May not identify unrelated defects.
- Does not replace comprehensive regression testing.

## 9. Interview Questions

**Q1. What is Sanity Testing?**

Answer: Sanity Testing verifies specific functionality after minor changes or bug fixes to ensure that the changes work correctly.

**Q2. When is Sanity Testing performed?**

Answer: It is generally performed after receiving a build containing minor changes, enhancements or bug fixes.

**Q3. What is the main difference between Smoke and Sanity Testing?**

Answer: Smoke Testing checks critical application functionality across the build, while Sanity Testing focuses on specific modified functionality.

**Q4. Is Sanity Testing a subset of Regression Testing?**

Answer: In common testing practice, Sanity Testing is considered a focused form of testing, whereas Regression Testing checks whether changes have adversely affected existing functionality.

**Q5. Can Sanity Testing replace Regression Testing?**

Answer: No. Sanity Testing has limited scope and cannot replace broader regression testing.

---

**Next Topic:** Regression Testing
