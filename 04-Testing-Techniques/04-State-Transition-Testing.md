
# State Transition Testing

## 1. What is State Transition Testing?

State Transition Testing is a black-box test design technique used to test how a system behaves when it moves from one state to another due to specific events or actions.

It verifies whether the system transitions correctly between different states according to defined business rules.

A state represents the current condition of a system, while a transition represents a change from one state to another.

## 2. Why Do We Use State Transition Testing?

State Transition Testing helps testers:

- Verify system behavior in different states.
- Test transitions triggered by user actions or events.
- Identify invalid or unexpected state changes.
- Verify business rules related to system states.
- Ensure that the system handles valid and invalid transitions correctly.

## 3. Important Terminologies

| Term | Definition |
|---|---|
| State | The current condition of a system. |
| Event | An action or occurrence that triggers a transition. |
| Transition | Movement from one state to another. |
| Initial State | The starting state of the system. |
| Final State | The state in which a process ends. |
| Transition Rule | A rule defining how the system moves between states. |

## 4. Real-World Example: ATM PIN Validation

Consider an ATM system where a user gets three attempts to enter the correct PIN.

- Initially, the account is in the Active state.
- If the user enters the correct PIN, access is granted.
- If the user enters an incorrect PIN, the remaining attempts decrease.
- After three incorrect attempts, the account is temporarily Locked.

### State Transition Table

| Current State | Event | Next State | Expected Result |
|---|---|---|---|
| Active | Correct PIN | Authenticated | Access Granted |
| Active | Incorrect PIN (1st attempt) | Active | Error Message |
| Active | Incorrect PIN (2nd attempt) | Active | Error Message |
| Active | Incorrect PIN (3rd attempt) | Locked | Account Locked |
| Authenticated | Logout | Active | Session Ended |
| Locked | Attempt Login | Locked | Access Denied |

## 5. State Transition Diagram

Example of an ATM login process:

```text
              Correct PIN
       +------------------------+
       |                        v
   +--------+              +---------------+
   | Active |              | Authenticated |
   +--------+              +---------------+
       |
       | Incorrect PIN
       | (3rd attempt)
       v
   +--------+
   | Locked |
   +--------+
```

## 6. Another Example: Order Status

Consider an e-commerce application with the following order states:

1. Pending
2. Confirmed
3. Shipped
4. Delivered
5. Cancelled

### Order State Transition Table

| Current State | Event | Next State |
|---|---|---|
| Pending | Confirm Order | Confirmed |
| Pending | Cancel Order | Cancelled |
| Confirmed | Dispatch Order | Shipped |
| Confirmed | Cancel Order | Cancelled |
| Shipped | Delivery Completed | Delivered |

A tester should also verify that invalid transitions are rejected, such as moving an order directly from Pending to Delivered.

## 7. Types of State Transition Testing

### A. Valid State Transition Testing

This verifies that the system moves correctly between states when valid events occur.

Example:
- Pending → Confirmed
- Confirmed → Shipped
- Shipped → Delivered

### B. Invalid State Transition Testing

This verifies that the system does not allow unauthorized or invalid state changes.

Example:
- Pending → Delivered directly.
- Delivered → Shipped.
- Cancelled → Confirmed.

## 8. Steps to Perform State Transition Testing

1. Identify all possible states of the system.
2. Identify events that trigger state changes.
3. Define valid transitions between states.
4. Identify invalid transitions.
5. Create a state transition diagram or table.
6. Design test cases for valid and invalid transitions.
7. Execute the test cases.
8. Verify the actual state against the expected state.

## 9. Advantages of State Transition Testing

- Useful for applications with multiple states.
- Helps identify invalid state changes.
- Improves coverage of state-based business rules.
- Verifies system behavior after different events.
- Useful for workflows and transaction-based applications.

## 10. Limitations of State Transition Testing

- Complex systems may contain many states and transitions.
- State diagrams can become difficult to maintain.
- It may require detailed knowledge of application workflows.
- Testing every possible sequence can be time-consuming.

## 11. State Transition Testing vs Decision Table Testing

| State Transition Testing | Decision Table Testing |
|---|---|
| Focuses on changes between states. | Focuses on combinations of conditions. |
| Tests events and state changes. | Tests business rules and outcomes. |
| Uses state diagrams and transition tables. | Uses decision tables. |
| Useful for workflows and status-based systems. | Useful for complex business logic. |

## 12. Important Interview Questions

**Q1. What is State Transition Testing?**

It is a black-box testing technique used to verify how a system changes from one state to another based on events.

**Q2. What is a state?**

A state represents the current condition or status of a system.

**Q3. What is a transition?**

A transition is a movement from one state to another triggered by an event.

**Q4. What is the difference between valid and invalid transitions?**

Valid transitions follow defined business rules, while invalid transitions are not allowed by the system.

**Q5. Where can State Transition Testing be used?**

It can be used in ATM systems, e-commerce order workflows, login systems, booking applications, and account management systems.

**Q6. What is a state transition diagram?**

It is a visual representation of system states and the transitions between them.

## 13. Key Takeaway

State Transition Testing helps testers verify that an application moves correctly between different states based on user actions and system events. It is especially useful for workflows, authentication systems, order management, and other state-based applications.
