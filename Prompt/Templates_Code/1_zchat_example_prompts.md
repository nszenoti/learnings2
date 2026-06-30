
Here is a comprehensive list of specific prompt templates. The key to "Agent-speak" is being **imperative (commanding), specific, and structured**.

Notice how the vocabulary shifts from conversational ("Please can you...") to architectural ("Implement...", "Refactor...", "Ensure...").

### 1. Creation & Scaffolding (Starting New Code)

**The "Skeleton" Prompt**
> "Create a skeleton class for `[ClassName]` with method definitions only. Include type hints and docstrings describing what each method *should* do, but leave the implementation body empty with a `TODO` comment."

**The "Boilerplate" Prompt**
> "Generate a boilerplate for a `[Design Pattern]` pattern. Name the main class `[Name]` and the interface `I[Name]`. Include standard dependency injection in the constructor."

**The "API Client" Prompt**
> "Write a service class to handle API calls for `[Feature]`. Use the `Singleton` pattern. Include a generic error handler wrapper that catches exceptions and returns a standardized `Result` object."

**The "Data Model" Prompt**
> "Create a data model class for `[Entity]`. Include fields for `[Field1]`, `[Field2]`. Generate a factory method `fromMap` and a `toMap` method for serialization. Make the class immutable."

### 2. Refactoring & Cleanup (Fixing Existing Code)

**The "Extraction" Prompt**
> "Identify the logic handling `[Specific Task]` in this function. Extract it into a new private method named `_[Verb][Noun]`. Pass necessary parameters and return the result."

**The "Parameter Object" Prompt**
> "This function has more than 4 arguments. Create a `Params` data class to hold these arguments. Update the function signature to accept this single object instead."

**The "Guard Clause" Prompt**
> "Refactor this function to use Guard Clauses. Invert conditional logic to return early if conditions are not met, reducing nested `if-else` blocks."

**The "Hardcode Removal" Prompt**
> "Scan this file for hardcoded strings and numbers. Extract them into constant variables at the top of the file (or a separate constants file) with descriptive names."

**The "Naming" Prompt**
> "Rename variables `x`, `y`, and `temp` to semantic names reflecting their business purpose. Update all references in the file."

### 3. Logic & Complexity (Making It Work Better)

**The "Edge Case" Prompt**
> "Analyze this function for edge cases (null inputs, empty lists, zero division). Add explicit checks at the start of the function and throw specific exceptions for invalid states."

**The "Optimization" Prompt**
> "Review the selected loop logic. Optimize for time complexity. If a nested loop exists, suggest a more efficient approach (e.g., using a hash map) and implement it."

**The "Immutable" Prompt**
> "Convert this class to be fully immutable. Remove all setters. Return new instances of objects for any state-changing methods."

**The "Switch to Map" Prompt**
> "Replace the large switch statement with a dictionary/map lookup strategy. Create a map constant to handle the mapping logic."

### 4. Architecture & Structure (The Big Picture)

**The "Interface Segregation" Prompt**
> "This interface is too broad. Split it into `[InterfaceA]` and `[InterfaceB]` based on method groupings. Update the implementation class to implement both interfaces."

**The "Dependency Injection" Prompt**
> "Remove the direct instantiation of `[ServiceClass]` inside this method. Inject it via the constructor instead to allow for testing and mocking."

**The "Layer Separation" Prompt**
> "This file contains UI logic and business logic. Move the business logic into a separate `Controller`/`Service` file. Ensure the UI file only handles presentation."

### 5. Debugging & Fixing (When Things Break)

**The "Hypothesis" Prompt**
> "I am seeing `[Error Message]`. Hypothesize 3 potential causes based on the code context. Do not fix yet; just explain the reasoning."

**The "Trace" Prompt**
> "Trace the data flow for the variable `[VariableName]`. Show me exactly where it is initialized, modified, and consumed. Highlight any potential mutation points."

**The "Fix Specifics" Prompt**
> "Fix the null pointer exception in `[MethodName]`. Ensure the fix handles the null case gracefully rather than just adding a non-null assertion."

### 6. Testing & Quality Assurance

**The "Unit Test" Prompt**
> "Write unit tests for `[MethodName]`. Cover cases: success state, failure state, and boundary conditions. Use standard testing library mocks."

**The "Mock Data" Prompt**
> "Generate a factory method `createMockInstance` that returns a populated instance of this class with dummy data for testing purposes."

---

### Vocabulary Cheat Sheet (Keywords to Use)

To make your prompts sound "engineered," swap conversational words for these structural keywords:

| Instead of... | Use these Engineering Terms... |
| :--- | :--- |
| "Make it better" | **"Refactor for readability"** / **"Optimize for performance"** |
| "Put this over there" | **"Extract into..."** / **"Move to..."** |
| "Fix the error" | **"Handle the exception"** / **"Resolve the null safety issue"** |
| "Clean up" | **"Remove dead code"** / **"Sanitize inputs"** |
| "Use a variable" | **"Inject dependency"** / **"Encapsulate state"** |
| "Change the name" | **"Rename to reflect semantic intent"** |
| "Add a check" | **"Implement validation logic"** |

### The "Golden Template" Structure
If you ever get stuck, just fill in this blank structure:

> **[Action Verb]** the **[Target Code/Function]** to **[Desired Outcome]**.
> Ensure you **[Constraint 1]** and **[Constraint 2]**.
> Reference **[@File or Context]** for existing patterns.

**Example:**
> **Refactor** the **UserValidator** to **use a chain of responsibility pattern**.
> Ensure you **inject the logger dependency** and **handle null inputs**.
> Reference **@validation_utils.dart** for existing patterns.