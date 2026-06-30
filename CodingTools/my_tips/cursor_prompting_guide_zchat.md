https://chat.z.ai/c/3bf2888d-cf4d-4891-bf76-3da39238799f

"Vibe coding" with Cursor is a shift from traditional coding. You act less like a mechanic writing every bolt and more like an **architect directing a builder**.

To get effective results, you need to control the **Context** (what the AI knows) and the **Process** (how the AI works).

Here are the best practices and strategies for effective Cursor AI usage:

### 1. Context Management: "Feed the Beast"
The AI is only as good as the context it can see. If you rely solely on the code currently open in your editor, the Agent will hallucinate or write generic code.

*   **The `@Codebase` Strategy:** When starting a new task in Chat or Composer (Ctrl+I / Cmd+I), always start by referencing the relevant files.
    *   *Bad Prompt:* "Create a login screen."
    *   *Good Prompt:* "Look at `@lib/screens/login_screen.dart` and `@lib/services/auth_service.dart`. Refactor the login screen to use the new auth service methods."
    *   **Tip:** Use `@Folders` to include entire directories if you are doing a large refactor.
*   **Index External Docs (`@Docs`):** If you are using a specific library (like Riverpod, Firebase, or a custom internal API), don't let the AI guess the syntax.
    *   Go to `Cursor Settings` -> `Features` -> `Docs`.
    *   Add the documentation link (e.g., `https://docs.page/firebase/flutter`).
    *   **In your prompt:** "Use `@FirebaseDocs` to set up the authentication flow." This ensures the AI uses the latest syntax, not outdated training data.

### 2. The `.cursorrules` "Project Bible"
You already know about rules, but treat the `.cursorrules` file as a "Project Bible" rather than just a linting config.

*   **Define the "Where":** Tell the AI where things go.
    *   *Rule Example:* "All new API calls go in `lib/services`. All new widgets go in `lib/widgets`. Do not create files in the root lib folder."
*   **Define the "Stack":**
    *   *Rule Example:* "We use Riverpod for state management, Dio for HTTP, and Freezed for data classes. Do not suggest using Provider or http package."
*   **Define the "Style":**
    *   *Rule Example:* "Write verbose documentation comments for public functions. Use trailing commas in Dart."

### 3. The "Plan, Then Code" Workflow
Agent mode tends to start writing code immediately, which can lead to "spaghetti" logic. Force it to plan first.

**Step 1: The Planning Prompt**
> "I need to implement a user profile editing feature. Analyze `@user_model.dart` and `@profile_screen.dart`. **Do not write code yet.** Outline the steps required and which files need to be changed."

**Step 2: Review the Plan**
The AI will give you a list. You can correct it: *"Don't create a new service, use the existing `UserService`."*

**Step 3: The Execution Prompt**
> "Proceed with the plan. Ensure you follow the modularity rules defined in `.cursorrules`."

### 4. Prompt Templates for "Vibe Coding"
Here are specific templates you can use for common scenarios.

#### A. The "New Feature" Template
> "I am adding a [Feature Name] feature.
> 1. Context: Use `@Codebase` to understand our current architecture.
> 2. Requirement: [Describe what it should do].
> 3. Constraints: Follow our existing file structure. Extract reusable widgets. Use `const` constructors."

#### B. The "Debug/Fix" Template
> "I am getting this error: [Paste Error].
> Here is the relevant code `@filename.dart`.
> Analyze why this is happening and propose a fix. **Explain the reasoning before providing the code.**"

#### C. The "Refactor" Template
> "The file `@filename.dart` is getting too large and hard to read.
> Please refactor it:
> 1. Extract logic into separate helper functions.
> 2. Move widgets into their own files in the `/widgets` folder.
> 3. Ensure the public API remains the same."

### 5. Git as a Safety Net (The "Undo" Button)
Vibe coding moves fast. The AI might change 5 files in 10 seconds.
*   **The Golden Rule:** Commit your working code *before* asking the AI to do something complex.
*   **Workflow:**
    1.  `git commit -m "Stable state before refactor"`
    2.  Ask Cursor Agent to perform the refactor.
    3.  Test the app.
    4.  If it breaks: `git checkout .` (Reset instantly) and refine the prompt.
    5.  If it works: `git add .` and commit.

### 6. Iterate, Don't Perfect
Don't try to get the perfect prompt. It is often faster to get a "rough draft" from the AI and then ask for corrections.

*   *Prompt 1:* "Make a button that uploads a photo." (AI writes basic code)
*   *Prompt 2:* "Add a loading spinner while it uploads." (AI adds state)
*   *Prompt 3:* "Handle errors if the internet cuts out." (AI adds try/catch)
*   *Prompt 4:* "Extract this logic into a separate provider." (AI cleans up)

This conversational approach ("Chain of Thought") often yields better code than one massive prompt because the AI retains the context of the previous steps.

### Summary Checklist for your Desk
1.  **Context is King:** Use `@Files` and `@Docs`.
2.  **Rules are the Law:** Maintain a `.cursorrules` file.
3.  **Plan First:** Ask for plans before asking for code.
4.  **Commit Often:** Git is your undo button for AI mistakes.