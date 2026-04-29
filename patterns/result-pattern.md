# Result Pattern & Error Governance

Standardized way to handle errors without using exceptions for expected failures.

## 🔄 Result<T> Pattern

Instead of throwing exceptions, return a wrapper object:
- `IsSuccess`: Boolean flag.
- `Value`: The data (if success).
- `Error`: Error metadata (if failure).

## 🏷️ Error Taxonomy

Standardized Error Code format: `{SERVICE}-{CATEGORY}-{NUMBER}`
Example: `AUTH-VAL-001` (Authentication Validation Error 1).

### Categories:
- `VAL`: Validation errors.
- `SEC`: Security/Permission errors.
- `BIZ`: Business rule violations.
- `SYS`: System/Infrastructure failures.

## 🛡️ Best Practices

- **Fail Fast**: Use Guard Clauses at the beginning of methods.
- **No Technical Leaks**: Never return stack traces or raw DB errors to the client.
- **Centralized Mapping**: Handle `Result` to HTTP Status mapping in the API layer.
