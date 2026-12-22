# Test Plan: Shopping Cart and Checkout (saucedemo.com)

*Sample test plan written by Allan Kamau Muthiora on a public demo application.*

## 1. Objective
Verify that a logged-in user can add products, review the cart, complete checkout and receive an order confirmation, with correct cart contents and totals.

## 2. Scope
**In scope:** add/remove products, cart contents and badge, checkout form validation, order overview totals, order completion.
**Out of scope:** performance, security testing, payment processing (not available on the demo site).

## 3. Approach
- Manual functional and exploratory testing
- Automated end-to-end test in Playwright (TypeScript)
- Browsers: Chrome and Firefox

## 4. Test Cases
| ID | Scenario | Expected result |
|----|----------|-----------------|
| TC01 | Add one product | Badge shows 1; item in cart |
| TC02 | Add three products | Badge shows 3; cart lists all three |
| TC03 | Remove an item from the cart | List and badge update |
| TC04 | Checkout with first name empty | Error shown; cannot continue |
| TC05 | Checkout with postal code empty | Error shown; cannot continue |
| TC06 | Overview totals for two items | Item total = sum of prices; total = item total + tax |
| TC07 | Complete an order | Confirmation shown; cart empty |

## 5. Entry / Exit Criteria
**Entry:** site reachable; test user available.
**Exit:** all test cases executed; no open critical defects.

## 6. Risks
Demo site behaviour can change without notice; special test users show intentional faults.
