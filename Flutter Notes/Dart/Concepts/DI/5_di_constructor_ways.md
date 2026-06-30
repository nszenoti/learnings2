
| Pattern                                      | When to Use                                                                 | Pros                                                              | Cons                                                               |
| -------------------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------ |
| **1. Parameter at Registration**             | The parameter is a fixed, app-wide configuration known at startup.          | Simple, clean, no extra methods needed.                           | Inflexible; cannot change the parameter after registration.        |
| **2. Initializer/Configurator Method**       | The parameter is dynamic and comes from user action or runtime events.      | Very flexible, clear intent, easy to understand and debug.        | Requires an extra initialization step and checks inside the class. |
| **3. Factory Method with Dependencies**      | The service's configuration depends directly on another service's state.    | Explicitly defines dependencies, great for complex architectures. | Can be more complex to set up; creates tight coupling between services. |

