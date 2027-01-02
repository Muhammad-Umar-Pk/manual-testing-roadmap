
# Boundary Value Analysis (BVA)

## 1. What is Boundary Value Analysis?

Boundary Value Analysis (BVA) is a Black-Box Test Design Technique in which test cases are designed using values at and around the boundaries of an input range.

It is based on the observation that defects frequently occur near the minimum and maximum limits of input ranges.

BVA is commonly used together with Equivalence Partitioning.

## 2. Objectives of BVA

- Identify boundary-related defects.
- Verify minimum and maximum input values.
- Test values immediately inside and outside boundaries.
- Improve test coverage.
- Reduce unnecessary test cases.
- Validate input restrictions.

## 3. Types of Boundary Values

For a valid input range:

Minimum = 18

Maximum = 60

Important boundary values include:

- Minimum - 1 = 17
- Minimum = 18
- Minimum + 1 = 19
- Maximum - 1 = 59
- Maximum = 60
- Maximum + 1 = 61

## 4. Real-World Example: Age Validation

**Requirement:**

A registration form accepts ages between 18 and 60.

### Boundary Test Cases

| Test Case | Input | Expected Result |
|---|---:|---|
| TC01 | 17 | Rejected |
| TC02 | 18 | Accepted |
| TC03 | 19 | Accepted |
| TC04 | 59 | Accepted |
| TC05 | 60 | Accepted |
| TC06 | 61 | Rejected |

These six values represent the boundaries and their adjacent values.

## 5. Two-Value and Three-Value BVA

### Two-Value BVA

Two-value BVA selects the boundary value and its nearest adjacent value outside the boundary.

For the age range 18–60:

- 17
- 18
- 60
- 61

### Three-Value BVA

Three-value BVA selects the boundary value and its immediate neighboring values.

For the age range 18–60:

- 17, 18, 19
- 59, 60, 61

## 6. Another Example: Password Length Validation

**Requirement:**

Password must contain between 8 and 16 characters.

### Boundary Test Cases

| Test Case | Password Length | Expected Result |
|---|---:|---|
| TC01 | 7 | Rejected |
| TC02 | 8 | Accepted |
| TC03 | 9 | Accepted |
| TC04 | 15 | Accepted |
| TC05 | 16 | Accepted |
| TC06 | 17 | Rejected |

## 7. BVA Process

1. Understand input requirements.
2. Identify minimum and maximum limits.
3. Determine boundary values.
4. Select values immediately below and above boundaries.
5. Create test cases.
6. Execute test cases.
7. Compare actual and expected results.
8. Report identified defects.

## 8. Advantages of BVA

- Identifies boundary-related defects.
- Provides effective input validation coverage.
- Reduces unnecessary testing.
- Helps design focused test cases.
- Works well with Equivalence Partitioning.

## 9. Limitations of BVA

- Focuses mainly on boundary conditions.
- May miss defects in the middle of input ranges.
- Requires clearly defined boundaries.
- Does not cover every possible input combination.

## 10. Equivalence Partitioning vs BVA

| Equivalence Partitioning | Boundary Value Analysis |
|---|---|
| Divides inputs into partitions | Focuses on boundaries |
| Selects representative values | Selects boundary-adjacent values |
| Covers valid and invalid groups | Detects boundary-related defects |
| Example: 18–60 as a valid group | Example: 17, 18, 19, 59, 60, 61 |

## 11. Interview Questions

**Q1. What is Boundary Value Analysis?**

Answer: BVA is a Black-Box Test Design Technique that tests values at and around input boundaries.

**Q2. Why is BVA important?**

Answer: It helps identify defects that commonly occur near minimum and maximum input limits.

**Q3. What is the difference between Two-Value and Three-Value BVA?**

Answer: Two-value BVA selects two values around each boundary, while three-value BVA selects the boundary value and its immediate neighboring values.

**Q4. What values would you test for an age field accepting 18 to 60 using Three-Value BVA?**

Answer: 17, 18, 19, 59, 60 and 61.

**Q5. Can BVA be combined with Equivalence Partitioning?**

Answer: Yes. Both techniques complement each other and help improve test coverage.

---

**Next Topic:** Decision Table Testing
