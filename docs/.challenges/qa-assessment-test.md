# QA Assessment Test

## 1. Test Case Design Task
Time: 30 minutes recommended.

### Task Description

Write detailed test cases for the following feature:

---

**Feature: Login Page**

The login page includes:
- Email input field
- Password input field
- "Remember Me" checkbox
- Login button
- "Forgot Password?" link

---

### Instructions
 1. Write at least 10–15 test cases.
 2. Include both positive and negative test scenarios.
 3. For each test case, include:
    - Test Case ID
    - Title
    - Pre-conditions (if any)
    - Test Steps
    - Expected Result
    - Severity / Priority (optional)

---
## 2. Bug Finding Task
Time: 30 minutes recommended.

### Task Description

Use the sample testing website below and identify at least 5 bugs.

Test Site:
https://amano-qa-test-mock.vercel.app/en
https://amano-qa-test-mock.vercel.app/en/signin

---

### Instructions

For each bug, provide:
- Bug ID
- Bug Title
- Environment (browser, OS, device)
- Steps to Reproduce
- Expected Result
- Actual Result
- Screenshot (optional)
- Severity (Critical / Major / Minor)
- Priority (High / Medium / Low)

---
## 3. SQL Exam Questions (Bonus)
Time: -

### Task Description

Write SQL query command followed instruction. You can use any text editor to write down the SQL command.
e.g. 
1. SELECT ....
2. UPDATE ....

#### Test
1. Write a query to select all columns from the `users` table.
2. Get all `users` created after 2024-01-01.
3. Show all `orders` including `users` who have never ordered (LEFT JOIN).
4. Write a query to find duplicate emails in the `users` table.
5. Write a query to detect `orders` with missing foreign keys (orphaned data) (e.g. table `users`, `products`).
6. Join `users`, `orders`, `order_items`, and `products` to get order summaries.
7. Find orders with total price mismatch, Sum(`order_items.price`) vs `orders.total_amount`.
8. A user reports they were charged twice. How would you write SQL to verify this?
9. Find inconsistent timestamps (e.g., updated_at < created_at).
10. How do you test pagination using SQL?