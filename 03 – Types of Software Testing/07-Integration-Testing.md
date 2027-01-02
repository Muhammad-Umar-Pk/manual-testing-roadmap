
# Integration Testing

## 1. What is Integration Testing?

Integration Testing is a type of software testing in which two or more software modules or components are combined and tested to verify that they communicate and work correctly together.

It focuses on identifying defects in the interaction, communication and data exchange between integrated modules.

## 2. Objectives of Integration Testing

- Verify communication between modules.
- Identify interface defects.
- Validate data exchange between components.
- Ensure integrated components work correctly.
- Identify integration-related issues.
- Verify interactions between APIs and services.

## 3. When is Integration Testing Performed?

Integration Testing is generally performed:
- After unit testing.
- When individual modules are integrated.
- After changes to module interfaces.
- When APIs or external services are connected.
- During integration of frontend and backend components.

## 4. Types of Integration Testing

### 1. Big Bang Integration Testing

All or most modules are integrated together and tested as a complete group.

**Example:**
Integrating login, product search, cart and payment modules together and testing their interactions.

**Advantages:**
- Simple approach for small systems.
- All integrated modules can be tested together.

**Disadvantages:**
- Defects can be difficult to isolate.
- Testing starts after multiple modules are integrated.

### 2. Top-Down Integration Testing

Testing starts with higher-level modules and gradually integrates lower-level modules.

Stubs may be used when lower-level modules are not yet available.

**Example:**
Testing the checkout module first while using stubs for payment and order services.

### 3. Bottom-Up Integration Testing

Testing starts with lower-level modules and gradually integrates higher-level modules.

Drivers may be used when higher-level modules are not yet available.

**Example:**
Testing database and payment services before integrating them with the checkout interface.

### 4. Sandwich / Hybrid Integration Testing

Combines Top-Down and Bottom-Up approaches.

Testing proceeds from higher-level and lower-level modules toward the middle layer.

## 5. Important Integration Testing Terminology

**Stub:**
A temporary component used to simulate a lower-level module during Top-Down Integration Testing.

**Driver:**
A temporary component used to call or control a lower-level module during Bottom-Up Integration Testing.

**Interface:**
A communication point through which different software components exchange information.

## 6. Real-World Example: E-Commerce Website

Consider an e-commerce application with the following modules:

1. User Login Module
2. Product Module
3. Shopping Cart Module
4. Payment Module
5. Order Management Module

Integration Testing scenarios:

- Verify that login information is correctly processed.
- Verify that selected products are transferred to the cart.
- Verify that cart totals are correctly sent to the payment module.
- Verify that successful payment creates an order.
- Verify that order details are correctly displayed to the user.

**Example Workflow:**

User Login → Product Selection → Shopping Cart → Payment → Order Confirmation

The objective is to verify that all connected modules exchange the correct information.

## 7. Integration Testing vs System Testing

| Integration Testing | System Testing |
|---|---|
| Tests interactions between modules | Tests the complete integrated system |
| Focuses on interfaces and data exchange | Focuses on end-to-end system behavior |
| Performed after unit testing | Performed after integration testing |
| Tests connected components | Tests the entire application |

## 8. Integration Testing Best Practices

- Understand module dependencies.
- Review interface specifications.
- Prepare valid and invalid test data.
- Test API communication.
- Verify data consistency.
- Test error handling between modules.
- Maintain integration test scenarios.

## 9. Interview Questions

**Q1. What is Integration Testing?**

Answer: Integration Testing verifies that multiple software modules work correctly together and exchange information as expected.

**Q2. What are the main types of Integration Testing?**

Answer: Big Bang, Top-Down, Bottom-Up and Sandwich Integration Testing.

**Q3. What is a Stub?**

Answer: A Stub is a temporary component that simulates a lower-level module during Top-Down Integration Testing.

**Q4. What is a Driver?**

Answer: A Driver is a temporary component used to call a lower-level module during Bottom-Up Integration Testing.

**Q5. What is the difference between Integration Testing and System Testing?**

Answer: Integration Testing checks interactions between modules, while System Testing evaluates the complete integrated application.

---

**Next Topic:** System Testing
