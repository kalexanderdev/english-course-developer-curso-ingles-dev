# Exercises — English for Developers
# Ejercicios — Inglés para Desarrolladores

> **Instructions:** Complete all exercises before checking the answers. Write your answers on paper or in a separate file. The goal is real-world practice, not memorization.

---

## Module 1 — Technical Vocabulary

### Exercise 1.1 — Match the term
Match each English term with its Spanish translation:

| # | English | Spanish options |
|---|---|---|
| 1 | loop | a) desplegar |
| 2 | deploy | b) argumento |
| 3 | argument | c) bucle |
| 4 | merge | d) fusionar |
| 5 | deprecated | e) obsoleto |

**Answers:** 1-c, 2-a, 3-b, 4-d, 5-e

---

### Exercise 1.2 — Fill in the blank
Complete these sentences with the correct technical word:

1. "The function ________ an array of user objects." *(returns / deploys / loops)*
2. "Don't use that method — it's ________." *(required / deprecated / optional)*
3. "We need to ________ the branch into main before the release." *(push / merge / clone)*
4. "This ________ accepts two parameters." *(loop / method / branch)*
5. "Install the ________ before running the app." *(dependencies / deployments / commits)*

**Answers:** 1-returns, 2-deprecated, 3-merge, 4-method, 5-dependencies

---

## Module 2 — Reading Documentation

### Exercise 2.1 — Identify the pattern
Label each sentence with its documentation pattern:
`(A) Imperative` / `(B) Third-person description` / `(C) Passive voice` / `(D) Conditional`

1. "Install the package using npm."
2. "Returns the user object or null if not found."
3. "The token is automatically refreshed every hour."
4. "If no timeout is specified, the default is 5000ms."
5. "Configure the database connection in `.env`."
6. "All errors are logged to the console in development mode."

**Answers:** 1-A, 2-B, 3-C, 4-D, 5-A, 6-C

---

### Exercise 2.2 — Translate these doc lines
Translate to Spanish:

1. "Accepts an optional object with configuration options."
2. "Throws a `ValidationError` if the email is invalid."
3. "Ensure the API key is stored in an environment variable, not hardcoded."
4. "This method is deprecated — use `createSession()` instead."
5. "Returns a Promise that resolves with the updated user."

*(Write your own translations, then compare with a classmate or language tool.)*

---

## Module 3 — Comments and Commit Messages

### Exercise 3.1 — Write the comment
Write a code comment for each situation:

1. A function that checks if a user's session has expired.
2. A variable that stores the maximum number of login attempts allowed.
3. A TODO for adding input validation to a form.
4. A warning that the order of these operations matters.

**Suggested answers:**
1. `// Check if the user's session token has expired`
2. `const MAX_LOGIN_ATTEMPTS = 5; // Limit to prevent brute force attacks`
3. `// TODO: add validation to reject empty or invalid inputs`
4. `// Important: do not change the order — step 2 depends on step 1`

---

### Exercise 3.2 — Fix the commit messages

Rewrite each commit message using the correct format and imperative mood:

1. `fixed a bug`
2. `i added the dark mode feature to the settings page`
3. `updating the readme and some other stuff`
4. `new feature`
5. `changes in the auth module because it was broken`

**Suggested answers:**
1. `fix: resolve [describe the bug]` *(too vague — add detail)*
2. `feat: add dark mode toggle to settings page`
3. `docs: update README installation guide` *(split vague changes into separate commits)*
4. `feat: add [describe what feature]` *(too vague)*
5. `fix: resolve authentication failure in login flow`

---

### Exercise 3.3 — Choose the correct commit type
Choose `feat`, `fix`, `docs`, `refactor`, `chore`, or `test`:

1. You added a forgot-password page.
2. You wrote unit tests for the shopping cart.
3. You upgraded Node.js from v18 to v20.
4. You rewrote a database query to be more readable (no behavior change).
5. You fixed a bug where prices rounded incorrectly.
6. You added JSDoc comments to the API functions.

**Answers:** 1-feat, 2-test, 3-chore, 4-refactor, 5-fix, 6-docs

---

## Module 4 — Technical Communication

### Exercise 4.1 — Choose the right phrase
Choose the best phrase for each situation:

1. You want to warn your team about a planned API change.
   - a) "I want to talk about something."
   - b) "Heads up: the API response format is changing on Thursday."
   - c) "The API is bad."

2. You finished a pull request and want someone to review it.
   - a) "Look at my code please."
   - b) "PR is up — would love a review when you have a moment."
   - c) "I made a PR."

3. A teammate suggested a good solution to your problem.
   - a) "Okay."
   - b) "Yes, I see."
   - c) "Thanks — that worked perfectly! Great suggestion."

**Answers:** 1-b, 2-b, 3-c

---

### Exercise 4.2 — Write a Slack message
Write a short Slack message for this situation:

> You deployed a hotfix to production because there was a bug causing users to be logged out randomly. The fix is live. You want to tell your team.

**Suggested answer:**
> "Hey team — just deployed a hotfix to production. Users were being randomly logged out due to a session expiry bug in the middleware. Fix is live and I've tested it — let me know if you see anything else. Will write a proper post-mortem tomorrow."

---

## Module 5 — Error Messages and Debugging

### Exercise 5.1 — Diagnose the error
For each error, answer: (a) What went wrong? (b) What should you check?

**Error 1:**
```
TypeError: user.getAddress is not a function
    at checkout (cart.js:55:14)
```

**Error 2:**
```
ReferenceError: token is not defined
    at authenticate (auth.js:12:5)
```

**Error 3:**
```
Failed to fetch
(No additional details)
```

**Answers:**
1. `user.getAddress` doesn't exist as a function. Check if `user` is the expected object type and if the method name is correct.
2. The variable `token` was used before being declared. Check the scope and imports.
3. An HTTP request failed. Possible causes: server is down, wrong URL, CORS issue, or no internet.

---

### Exercise 5.2 — Google search strategy
You see this error: `Cannot set properties of null (setting 'innerHTML')`.

Write a Google search query that would help you find the solution.

**Suggested answer:**
`Cannot set properties of null setting innerHTML javascript fix`

---

## Module 6 — Interview English

### Exercise 6.1 — Clarifying questions
You're asked: *"Write a function that finds the missing number in an array."*

Write three clarifying questions you should ask before coding.

**Suggested questions:**
1. "What is the expected range of numbers? For example, is it always 1 to n?"
2. "Can the array be empty, or is it guaranteed to have at least one element?"
3. "Is there only one missing number, or could there be multiple?"

---

### Exercise 6.2 — Think out loud
Describe in English how you would solve this problem:

> "Given an array of integers, return true if any two numbers add up to a target value."

Write 4–6 sentences explaining your approach out loud.

**Suggested answer:**
> "Okay, so the problem is asking me to check if any two numbers in the array sum to the target.
> My first thought is a brute force approach — loop through every pair, which is O(n²).
> But I think we can do better. I'll use a hash set to store the numbers I've seen.
> For each element, I check if `target minus that element` is already in the set.
> If it is, I return true. If not, I add the current element to the set.
> This gives us O(n) time and O(n) space, which is a big improvement."

---

## Final Challenge — Mixed Practice

Write in English:

1. A commit message for adding search functionality to a user dashboard.
2. A code comment explaining that a timeout is set to avoid blocking the main thread.
3. A Slack message telling your team you are blocked because you need database access.
4. One clarifying question for this interview prompt: *"Implement a stack."*

**Suggested answers:**
1. `feat: add search functionality to user dashboard`
2. `// Set a 5-second timeout to avoid blocking the main thread on slow connections`
3. `Hey team — I'm blocked on the reporting feature. I need read access to the analytics database. @DevOps, could you help with that?`
4. `"Should the stack support a maximum size, or should it be unbounded?"`

---

*End of English for Developers exercises. Review the lessons for anything that was challenging.*
