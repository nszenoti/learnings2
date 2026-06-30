
https://chat.z.ai/c/9ecbaf58-321c-46d1-a4a1-8e6ac543239b

### Repo vs. Service: Are they the same?

**No, they are not the same.** They have different jobs.

*   **Service:** A "doer" of a specific technical task. It's a low-level class.
    *   **Examples:** `ApiService` (knows how to make HTTP requests), `StorageService` (knows how to write to disk).
    *   **Location:** `infra/services/`

*   **Repository:** A "gatekeeper" for a type of data (e.g., Users, Products). It *uses* services to get raw data and then converts it into your clean business objects (Entities). It hides the data source.
    *   **Examples:** `UserRepository`, `ProductRepository`.
    *   **Location:** The interface is in `core/repositories/`, the implementation is in `infra/repositories/`.

**Analogy:** The `ApiService` is the delivery truck driver. The `UserRepository` is the warehouse manager who receives the packages, checks their contents, and hands off the final, clean product.

---

### Where are API calls placed?

**Yes, the class that *uses* the API client is in `infra`.**

Here is the flow:

1.  **`ApiService` (in `infra/services/`)**: The low-level client that just knows how to make an HTTP request and return a raw response.
2.  **Repository Implementation** (e.g., `UserRepositoryImpl` in `infra/repositories/`): This is the class that **calls the `ApiService`**. It gets the raw data, maps it to a `UserModel`, then converts that model into a clean `User` entity and returns it.

So, the **business logic of "fetching a user"** lives inside the `UserRepositoryImpl` in the `infra` layer.