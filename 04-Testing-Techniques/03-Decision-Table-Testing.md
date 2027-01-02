
# Decision Table Testing

## 1. What is Decision Table Testing?

Decision Table Testing is a black-box test design technique used to test different combinations of input conditions and their corresponding actions or outcomes.

It is especially useful when an application's business rules depend on multiple conditions.

A decision table represents these conditions and actions in a structured tabular format.

## 2. Why Do We Use Decision Table Testing?

Decision Table Testing helps testers:

- Identify different combinations of conditions.
- Verify complex business rules.
- Ensure that all important combinations are tested.
- Identify missing or conflicting business requirements.
- Reduce the chances of missing important test scenarios.

## 3. Real-World Example

Consider an e-commerce application where a customer can receive free delivery if:

- The customer is a premium member.
- OR the order amount is equal to or greater than $100.

Otherwise, delivery charges will apply.

### Conditions

1. Is the customer a premium member?
2. Is the order amount $100 or more?

### Decision Table

| Rules | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|
| Premium Member? | Yes | Yes | No | No |
| Order ≥ $100? | Yes | No | Yes | No |
| Free Delivery | Yes | Yes | Yes | No |
| Delivery Charges | No | No | No | Yes |

### Test Scenarios

| Test Case | Premium Member | Order Amount | Expected Result |
|---|---|---|---|
| TC01 | Yes | $150 | Free Delivery |
| TC02 | Yes | $80 | Free Delivery |
| TC03 | No | $150 | Free Delivery |
| TC04 | No | $80 | Delivery Charges Applied |

## 4. Steps to Perform Decision Table Testing

1. Identify all relevant input conditions.
2. Identify possible values for each condition.
3. Identify the expected actions or outcomes.
4. Create a decision table.
5. List all valid combinations of conditions.
6. Design test cases for each rule.
7. Execute the test cases.
8. Compare actual results with expected results.

## 5. Another Example: Login Functionality

Consider a login page with two conditions:

- Is the username valid?
- Is the password valid?

| Rules | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|
| Valid Username? | Yes | Yes | No | No |
| Valid Password? | Yes | No | Yes | No |
| Login Result | Success | Error | Error | Error |

This table helps ensure that all four combinations are tested.

## 6. Advantages of Decision Table Testing

- Useful for testing complex business logic.
- Covers combinations of multiple conditions.
- Helps identify missing requirements.
- Provides clear and structured test scenarios.
- Improves test coverage.

## 7. Limitations of Decision Table Testing

- The number of combinations can increase rapidly.
- Large decision tables can become difficult to maintain.
- It may require additional techniques when conditions are numerous.
- It is less useful for testing simple functionality with very few conditions.

## 8. Decision Table Testing vs Equivalence Partitioning

| Decision Table Testing | Equivalence Partitioning |
|---|---|
| Tests combinations of conditions. | Divides input data into groups. |
| Focuses on business rules. | Focuses on input data classes. |
| Useful for complex logical conditions. | Useful for reducing test data. |
| Uses decision tables. | Uses equivalence classes. |

## 9. Important Interview Questions

**Q1. What is Decision Table Testing?**

Decision Table Testing is a black-box testing technique used to verify different combinations of conditions and their expected outcomes.

**Q2. When should we use Decision Table Testing?**

It is useful when application behavior depends on multiple business conditions or rules.

**Q3. What are conditions and actions in a decision table?**

Conditions represent input situations or business rules, while actions represent the expected outcomes.

**Q4. What is the main benefit of Decision Table Testing?**

It helps ensure that important combinations of business conditions are covered by test cases.

**Q5. Can Decision Table Testing be used for login functionality?**

Yes. It can test combinations such as valid or invalid usernames and passwords.

## 10. Key Takeaway

Decision Table Testing is an effective black-box test design technique for validating business rules involving multiple conditions. It helps testers systematically identify combinations and verify the expected application behavior.
