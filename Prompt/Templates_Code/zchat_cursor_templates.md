
Here is a collection of short, structural prompt templates designed to bypass "fluff" and trigger specific engineering behaviors in Cursor Agent.

### 🏗️ Modularity & Refactoring (Cleaning Up)

1.  **The Extraction Prompt**
    > "Analyze `[file_name]`. Extract logic related to `[specific_task]` into a separate helper function. Ensure the original function calls this new helper."

2.  **The Simplification Prompt**
    > "This function is too complex. Break it down into smaller sub-functions. Each sub-function should handle one specific responsibility. Keep the main function clean."

3.  **The "God Class" Fixer**
    > "This class handles too many concerns. Split it into two separate classes: one for `[concern_A]` and one for `[concern_B]`. Update the imports accordingly."

4.  **The DRY (Don't Repeat Yourself) Prompt**
    > "Scan the selected code for duplicate logic. Create a single reusable utility function for the duplicates and replace all instances with calls to this new function."

5.  **The Interface Extractor**
    > "Create an interface (abstract class) based on the public methods of `[class_name]`. Name it `I[ClassName]`. Update the class to implement this interface."

---

### 🛡️ Reliability & Error Handling

6.  **The Defensive Coder**
    > "Review this function. Add necessary null checks, type validation, and edge case handling. Throw specific exceptions rather than generic ones."

7.  **The Happy Path vs. Sad Path**
    > "Implement the happy path for `[feature]`. Then, explicitly handle the top 3 failure scenarios (e.g., network timeout, invalid data, empty state) with user-friendly error messages."

8.  **The Safe Refactor**
    > "Refactor this code to improve readability without changing any external behavior. Ensure all existing edge cases remain handled."

---

### 🧠 Logic & Architecture

9.  **The "Plan First" Prompt**
    > "Do not write code yet. List the step-by-step architectural changes needed to implement `[feature]`. Wait for my approval before proceeding."

10. **The Context Awareness Prompt**
    > "Before writing code for `[new_feature]`, scan `@Codebase` for existing patterns or utilities we already have. Reuse existing code where possible."

11. **The Dependency Check**
    > "Check if the libraries used in this snippet are compatible with each other. Suggest stable versions if there are conflicts."

12. **The State Management Prompt**
    > "Identify where state is being mutated in this UI code. Move that logic into a controller/service layer to separate concerns."

---

### 📝 Readability & Documentation

13. **The "Why" Comment Prompt**
    > "Add comments explaining *why* complex logic decisions were made, not *what* the code is doing. Use JSDoc/DartDoc format for function headers."

14. **The Naming Critique**
    > "Review the variable and function names in this file. Suggest more semantic and descriptive names that reflect the business logic. Apply the changes."

15. **The Readability Audit**
    > "Scan this file. Identify deeply nested conditions (>3 levels) and refactor them using guard clauses or early returns to flatten the structure."

---

### 🚀 Performance & Optimization

16. **The Perf Check**
    > "Analyze this code for performance bottlenecks (e.g., unnecessary loops, memory leaks, heavy re-renders). Suggest optimized alternatives."

17. **The Async Optimizer**
    > "Identify sequential `await` calls that can be run in parallel. Refactor to use `Promise.all` / `Future.wait` where appropriate."

18. **The Lazy Loader**
    > "Implement lazy loading for `[resource]` so it is only initialized when actually accessed, reducing startup time."

---

### 🧪 Testing & Verification

19. **The TDD Prompt**
    > "Write a failing unit test for `[function_name]` that verifies `[specific_behavior]`. Then, write the minimum code necessary to make it pass."

20. **The Mocking Prompt**
    > "Write a unit test for `[class_name]`. Mock all external dependencies (databases, APIs) using the standard testing library."

21. **The "Explain Like I'm 5"**
    > "Explain the logic of this code block in plain English. Break it down into bullet points. (Useful for verifying the AI actually understands complex code)."

---

### ⚡ Quick "Vibe Coding" Shortcuts

22. **The "Fix It" Loop**
    > "Run the linter/formatter. Fix all warnings and errors automatically."

23. **The "Cleanup"**
    > "Remove all unused imports, commented-out code, and debug print statements from this file."

24. **The Type Safety Check**
    > "Replace all `var` and `dynamic` types with explicit, strong types. Ensure null safety is strictly enforced."

25. **The Setup Prompt**
    > "Create a boilerplate file for `[feature]` following the structure: Imports -> Constants -> Main Class -> Helper Functions -> Exports."

### How to use these efficiently:
You don't need to type these out every time.
1.  **Copy/Paste:** Keep a text file open with your favorites.
2.  **Cursor Rules:** Put the generic ones (like #3, #6, #15) into your `.cursorrules` so the AI does them automatically without being asked.