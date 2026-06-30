
| Pattern            | Contains Logic?           | Mimics Collection?             | Example                          |
| ------------------ | ------------------------- | ------------------------------ | -------------------------------- |
| **Repository**     | Only data mapping         | Yes (`getAll()`, `findById()`) | `UserRepo`, `OrderRepo`          |
| **Service/Client** | Yes (business rules)      | No                             | `PaymentService`, `ApiClient`    |
| **Manager**        | Yes (state orchestration) | No                             | `SessionManager`, `TokenManager` |
