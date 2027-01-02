
# Requirements Traceability Matrix (RTM)

## 1. What is a Requirements Traceability Matrix (RTM)?

A Requirements Traceability Matrix (RTM) is a document used to map and track requirements throughout the software testing lifecycle.

It establishes a relationship between business requirements, functional requirements, test scenarios, and test cases.

RTM helps QA Engineers ensure that every requirement is covered by appropriate test cases and that no important functionality is missed during testing.

## 2. Why Do We Use RTM?

RTM helps QA teams:

- Ensure complete requirement coverage.
- Map requirements with corresponding test cases.
- Identify missing test cases.
- Track testing progress against requirements.
- Support impact analysis when requirements change.
- Identify requirements that are not tested.
- Provide visibility into testing coverage.

## 3. Types of Requirements Traceability

### A. Forward Traceability

Forward Traceability maps requirements to test cases.

It ensures that every requirement has corresponding test coverage.

**Example:**

Requirement → Test Scenario → Test Case

### B. Backward Traceability

Backward Traceability maps test cases back to their original requirements.

It ensures that test cases are linked to valid requirements and unnecessary test cases can be identified.

**Example:**

Test Case → Test Scenario → Requirement

### C. Bidirectional Traceability

Bidirectional Traceability combines forward and backward traceability.

It ensures that:
- Every requirement has test coverage.
- Every test case is linked to a requirement.

## 4. Real-World Example: E-commerce Application

Consider an e-commerce application with the following requirements:

| Requirement ID | Requirement Description |
|---|---|
| REQ001 | Users should be able to register. |
| REQ002 | Users should be able to log in. |
| REQ003 | Users should be able to search for products. |
| REQ004 | Users should be able to add products to the cart. |
| REQ005 | Users should be able to complete checkout. |

### Sample Requirements Traceability Matrix

| Requirement ID | Requirement | Test Scenario ID | Test Case ID | Test Status |
|---|---|---|---|---|
| REQ001 | User Registration | TS01 | TC_REG_001 | Pass |
| REQ001 | User Registration | TS01 | TC_REG_002 | Pass |
| REQ002 | User Login | TS02 | TC_LOGIN_001 | Pass |
| REQ002 | User Login | TS02 | TC_LOGIN_002 | Fail |
| REQ003 | Product Search | TS03 | TC_SEARCH_001 | Pass |
| REQ004 | Add to Cart | TS04 | TC_CART_001 | Not Executed |
| REQ005 | Checkout | TS05 | TC_CHECKOUT_001 | Not Executed |

## 5. Important RTM Fields

| Field | Description |
|---|---|
| Requirement ID | Unique requirement identifier. |
| Requirement Description | Details of the requirement. |
| Test Scenario ID | Related test scenario identifier. |
| Test Case ID | Related test case identifier. |
| Test Case Status | Current execution status. |
| Defect ID | Related defect identifier, if applicable. |
| Comments | Additional information or remarks. |

## 6. How to Prepare an RTM

1. Collect all approved project requirements.
2. Assign or identify unique Requirement IDs.
3. Review each requirement carefully.
4. Create test scenarios for the requirements.
5. Design test cases for each scenario.
6. Map requirements to their corresponding test cases.
7. Update execution status during testing.
8. Identify requirements without test coverage.
9. Review and maintain the RTM whenever requirements change.

## 7. Requirement Coverage Calculation

Requirement coverage helps determine how many requirements have at least one mapped test case.

**Formula:**

Requirement Coverage (%) =

(Number of Requirements Covered by Test Cases / Total Number of Requirements) × 100

### Example

Total Requirements = 10

Requirements Covered by Test Cases = 8

Requirement Coverage = (8 / 10) × 100

**Requirement Coverage = 80%**

This means 80% of the identified requirements have test case coverage.

Note: Requirement coverage does not necessarily mean that all mapped test cases have passed.

## 8. RTM Example: Coverage Analysis

| Requirement ID | Test Case Available? | Coverage |
|---|---|---|
| REQ001 | Yes | Covered |
| REQ002 | Yes | Covered |
| REQ003 | Yes | Covered |
| REQ004 | No | Not Covered |
| REQ005 | Yes | Covered |

Total Requirements = 5

Covered Requirements = 4

Requirement Coverage = (4 / 5) × 100 = **80%**

## 9. Advantages of RTM

- Ensures requirement coverage.
- Helps identify missing test cases.
- Supports change impact analysis.
- Improves testing transparency.
- Helps track requirement validation.
- Provides useful testing evidence for audits.
- Reduces the risk of missing important requirements.

## 10. Limitations of RTM

- Requires regular maintenance.
- Can become large in complex projects.
- Manual updates can be time-consuming.
- Incorrect mappings can provide misleading coverage information.
- Requires clear and uniquely identified requirements.

## 11. RTM vs Test Plan

| RTM | Test Plan |
|---|---|
| Maps requirements to test cases. | Defines the overall testing approach. |
| Tracks requirement coverage. | Defines testing scope and objectives. |
| Helps identify missing test coverage. | Helps organize testing activities. |
| Updated as requirements and test cases change. | Updated when the testing approach or project details change. |

## 12. Important Interview Questions

**Q1. What is RTM?**

RTM is a document that maps requirements to their corresponding test scenarios and test cases to ensure requirement coverage.

**Q2. Why is RTM important in software testing?**

It helps ensure that all requirements are tested and identifies requirements that do not have corresponding test cases.

**Q3. What are the types of traceability?**

Forward Traceability, Backward Traceability, and Bidirectional Traceability.

**Q4. What is Forward Traceability?**

It maps requirements to test cases to ensure that every requirement is covered by testing.

**Q5. What is Backward Traceability?**

It maps test cases back to requirements to ensure that all test cases are related to approved requirements.

**Q6. What is Bidirectional Traceability?**

It combines forward and backward traceability to establish a two-way relationship between requirements and test cases.

**Q7. How do you calculate requirement coverage?**

Divide the number of requirements covered by test cases by the total number of requirements and multiply by 100.

**Q8. What happens when a requirement changes?**

The QA team reviews the RTM, identifies affected test scenarios and test cases, and updates the testing documentation accordingly.

**Q9. Can one requirement have multiple test cases?**

Yes. A single requirement can have multiple test cases covering positive, negative, and boundary conditions.

**Q10. Can multiple requirements map to one test case?**

Yes, when a test case validates behavior associated with multiple requirements. The mapping should be clearly documented.

## 13. Key Takeaway

RTM is an essential testing document that establishes traceability between requirements and test cases. It helps QA Engineers maintain requirement coverage, identify gaps, and track testing progress throughout the software development lifecycle.
