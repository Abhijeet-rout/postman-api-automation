# Postman API Automation

## Objective
Automate API test cases for valid (happy path) and invalid (negative flow) transactions using Postman.

Base URL: `https://template.postman-echo.com`

---

## Use Cases

### 1. Valid Transaction
- Validate 200 OK status
- Ensure `transactionId` is present
- Ensure `status` is `SUCCESS`

### 2. Invalid Transaction
- Validate 400 Bad Request
- Ensure `error` field is present
- Ensure error message is `Invalid transaction`

---

## How to Run

### Using Postman
1. Import the `AutomationTestingEnd-to-End_Tests.postman_collection.json` collection.
2. Set `baseUrl` variable to `https://template.postman-echo.com`.
3. Run the collection using **Collection Runner**.

### Using Newman (CLI)
```bash
newman run AutomationTestingEnd-to-End_Tests.postman_collection.json
```

---

## Files Included
- `AutomationTestingEnd-to-End_Tests.postman_collection.json` – Postman collection with test scripts.
- `README.md` – Documentation and usage instructions.
