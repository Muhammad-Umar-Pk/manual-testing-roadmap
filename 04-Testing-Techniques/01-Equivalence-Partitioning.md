
# Equivalence Partitioning (EP)

## 1. What is Equivalence Partitioning?

Equivalence Partitioning is a Black-Box Test Design Technique in which input data is divided into groups or partitions that are expected to be processed in the same way by the application.

Instead of testing every possible input value, testers select representative values from each partition.

It helps reduce the number of test cases while maintaining effective test coverage.

## 2. Objectives of Equivalence Partitioning

- Reduce the number of test cases.
- Improve test coverage.
- Identify invalid input conditions.
- Avoid unnecessary duplicate testing.
- Test representative values from different partitions.
- Make test case design more efficient.

## 3. Types of Equivalence Partitions

### 1. Valid Equivalence Partition

A group of input values that the application is expected to accept.

**Example:**

If an age field accepts values from 18 to 60:

Valid Partition = 18 to 60.

### 2. Invalid Equivalence Partition

A group of input values that the application is expected to reject.

**Example:**

For the same age field:

- Values below 18.
- Values above 60.
- Invalid data types such as alphabetic characters, if the field only accepts numbers.

## 4. Real-World Example: Age Validation

Consider a registration form where users must enter an age between 18 and 60.

**Requirement:**
Minimum Age = 18

Maximum Age = 60

### Equivalence Partitions

| Partition | Input Range | Expected Result |
|---|---|---|
| Invalid | Below 18 | Rejected |
| Valid | 18 to 60 | Accepted |
| Invalid | Above 60 | Rejected |
| Invalid | Non-numeric input | Rejected, if numeric input is required |

### Sample Test Cases

| Test Case | Input | Expected Result |
|---|---:|---|
| TC01 | 15 | Rejected |
| TC02 | 30 | Accepted |
| TC03 | 65 | Rejected |
| TC04 | ABC | Rejected |

Only representative values are selected from each partition.

## 5. Another Example: Login Password Validation

**Requirement:**
Password must contain between 8 and 16 characters.

| Partition | Input Length | Expected Result |
|---|---|---|
| Invalid | Less than 8 | Rejected |
| Valid | 8 to 16 | Accepted |
| Invalid | More than 16 | Rejected |

Sample values:
- 5 characters → Invalid.
- 10 characters → Valid.
- 20 characters → Invalid.

## 6. Equivalence Partitioning Process

1. Understand the input requirements.
2. Identify valid input ranges.
3. Identify invalid input ranges.
4. Divide inputs into equivalence partitions.
5. Select representative values from each partition.
6. Create test cases.
7. Execute test cases.
8. Compare actual and expected results.

## 7. Advantages of Equivalence Partitioning

- Reduces test case count.
- Saves testing time.
- Improves test design efficiency.
- Covers valid and invalid inputs.
- Helps identify input validation defects.

## 8. Limitations of Equivalence Partitioning

- May miss defects within a partition.
- Depends on correctly identifying partitions.
- Does not always cover boundary-related defects.
- Should be combined with other testing techniques when appropriate.

## 9. Equivalence Partitioning vs Boundary Value Analysis

| Equivalence Partitioning | Boundary Value Analysis |
|---|---|
| Divides input into groups | Focuses on boundary values |
| Selects representative values | Selects values around boundaries |
| Reduces duplicate test cases | Detects boundary-related defects |
| Example: Age 18–60 | Example: 17, 18, 19, 59, 60, 61 |

## 10. Interview Questions

**Q1. What is Equivalence Partitioning?**

Answer: It is a Black-Box Test Design Technique that divides input data into groups expected to behave similarly.

**Q2. What are valid and invalid partitions?**

Answer: Valid partitions contain acceptable inputs, whereas invalid partitions contain inputs that should be rejected.

**Q3. Why is Equivalence Partitioning used?**

Answer: It reduces the number of test cases while providing representative coverage of different input groups.

**Q4. Can Equivalence Partitioning be used for negative testing?**

Answer: Yes. Invalid equivalence partitions are used to test negative input conditions.

**Q5. What is the difference between EP and BVA?**

Answer: EP divides input data into groups, whereas BVA focuses on values at and around the boundaries of input ranges.

---

**Next Topic:** Boundary Value Analysis (BVA)
