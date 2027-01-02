
# Smoke Testing

## 1. What is Smoke Testing?

Smoke Testing is a type of software testing performed on a new build to verify that the critical functionalities of an application are working properly.

It helps determine whether the build is stable enough for further testing.

Smoke Testing is also known as Build Verification Testing (BVT).

## 2. Objectives of Smoke Testing

- Verify basic application functionality.
- Check whether the new build is stable.
- Identify major issues early.
- Prevent wasting time on an unstable build.
- Ensure critical features are accessible.
- Decide whether further testing can proceed.

## 3. When is Smoke Testing Performed?

Smoke Testing is generally performed:
- After receiving a new software build.
- After a successful deployment to a test environment.
- After major code changes.
- Before detailed functional and regression testing.

## 4. Smoke Testing Process

1. Receive the new software build.
2. Deploy or access the build in the test environment.
3. Identify critical functionalities.
4. Prepare basic smoke test cases.
5. Execute the selected test cases.
6. Verify actual results against expected results.
7. Report critical defects.
8. Decide whether the build is suitable for further testing.

## 5. Real-World Example: E-Commerce Website

Consider a newly deployed e-commerce application.

Smoke Testing scenarios:

- Verify that the website opens successfully.
- Verify that the login page loads.
- Verify that users can log in.
- Verify that product listings are displayed.
- Verify that products can be added to the cart.
- Verify that the checkout page opens.

If these critical functionalities work, the QA team can proceed with detailed testing.

If major functionalities fail, the build may be rejected and returned to the development team.

## 6. Smoke Testing vs Sanity Testing

| Smoke Testing | Sanity Testing |
|---|---|
| Checks overall critical functionality | Checks specific functionality after changes |
| Broad and shallow testing | Narrow and focused testing |
| Usually performed on a new build | Usually performed after minor changes or bug fixes |
| Determines build stability | Determines whether the specific change works |
| Covers major application areas | Covers the affected area |

## 7. Advantages of Smoke Testing

- Detects major defects early.
- Saves testing time.
- Helps identify unstable builds.
- Supports early build validation.
- Reduces unnecessary detailed testing.

## 8. Limitations of Smoke Testing

- Does not provide detailed functional coverage.
- Cannot identify every defect.
- Focuses mainly on critical functionality.
- Does not guarantee complete application quality.

## 9. Interview Questions

**Q1. What is Smoke Testing?**

Answer: Smoke Testing verifies the critical functionalities of a new build to determine whether it is stable enough for further testing.

**Q2. Why is Smoke Testing important?**

Answer: It identifies major build issues early and prevents testers from wasting time testing an unstable application.

**Q3. What is another name for Smoke Testing?**

Answer: Build Verification Testing (BVT).

**Q4. When is Smoke Testing performed?**

Answer: Generally after receiving a new build or deploying an application to the testing environment.

**Q5. What happens if Smoke Testing fails?**

Answer: The build is generally rejected for further testing and the identified critical defects are reported to the development team.

---

**Next Topic:** Sanity Testing
