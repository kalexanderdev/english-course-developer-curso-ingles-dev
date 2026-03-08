# Lesson 3 — Writing Code Comments and Git Commit Messages
# Lección 3 — Comentarios de Código y Mensajes de Git en Inglés

> **Level / Nivel:** A2–B1
> **Goal:** Write clear, professional comments and commit messages in English.

---

## 1. Why Write in English?

Even if your team speaks Spanish:
- Open source projects require English
- Future teammates may not speak Spanish
- Stack Overflow, GitHub, and most tools are in English
- It builds your technical English naturally

---

## 2. Code Comments — Types and Rules

### Type 1 — Inline comment (single line)
Explains *what* or *why* for a specific line.

```javascript
const MAX_RETRIES = 3; // Maximum number of retry attempts
let isLoading = false; // Track loading state to prevent duplicate requests
```

**Rules:**
- Start with a capital letter
- No period at the end (optional)
- Be brief — one phrase is enough

---

### Type 2 — Block comment (multiple lines)
Explains a section of code.

```javascript
// Fetch user data from the API and store it in state.
// If the request fails, show an error message.
// This runs once when the component mounts.
const fetchUser = async (id) => { ... }
```

---

### Type 3 — JSDoc / Documentation comment
Used to document functions formally.

```javascript
/**
 * Calculates the total price including tax.
 * @param {number} price - The base price of the item.
 * @param {number} taxRate - The tax rate as a decimal (e.g., 0.1 for 10%).
 * @returns {number} The total price after tax.
 */
function calculateTotal(price, taxRate) {
  return price * (1 + taxRate);
}
```

---

## 3. Comment Vocabulary — What to Write

### Explaining what the code does:
```javascript
// Check if the user is authenticated
// Filter out inactive users
// Sort the results by date (newest first)
// Map over the array and return only the names
// Convert the timestamp to a readable date string
```

### Explaining why (the most valuable comments):
```javascript
// Using index 0 because the API always returns at least one item
// Storing in localStorage to persist between sessions
// Debounce to avoid making too many API calls while typing
// Cast to string — the API expects a string, not a number
```

### TODO and special markers:
```javascript
// TODO: Add error handling for network failures
// FIXME: This breaks when the array is empty
// HACK: Temporary fix — remove after API v2 is released
// NOTE: This value comes from an environment variable
// REVIEW: Is this the most efficient approach?
```

---

## 4. Common Phrases for Comments

| Situation | Comment pattern | Example |
|---|---|---|
| Explaining a condition | "Check if..." | `// Check if the token has expired` |
| Explaining a loop | "Loop through..." | `// Loop through each user and send an email` |
| Explaining a return | "Return..." | `// Return null if not found` |
| Explaining a transform | "Convert..." / "Map..." | `// Convert dates to ISO format` |
| Explaining a side effect | "Update..." / "Set..." | `// Update the state with the new data` |
| Warning future self | "Note:" / "Important:" | `// Note: order matters here` |
| Marking incomplete work | "TODO:" | `// TODO: implement pagination` |

---

## 5. Git Commit Messages

A good commit message is short, clear, and uses the **imperative mood**.

### The Golden Rule
Write the commit message as if completing the sentence:
> **"If applied, this commit will ___________"**

So you write: `Fix login bug` — not ~~"Fixed login bug"~~ or ~~"Fixing login bug"~~

---

### The Standard Format

```
<type>: <short description>          ← required (max 72 chars)

<body>                               ← optional, explains WHY
```

---

### Commit Types (Conventional Commits)

| Type | When to use | Example |
|---|---|---|
| `feat` | New feature | `feat: add user profile page` |
| `fix` | Bug fix | `fix: correct email validation regex` |
| `docs` | Documentation only | `docs: update README installation steps` |
| `style` | Formatting, no logic change | `style: format with prettier` |
| `refactor` | Code restructure, no new feature/fix | `refactor: extract auth logic to service` |
| `test` | Adding or updating tests | `test: add unit tests for Cart component` |
| `chore` | Build, dependencies, config | `chore: upgrade React to v19` |
| `perf` | Performance improvement | `perf: memoize expensive calculation` |
| `revert` | Reverts a previous commit | `revert: revert "feat: add dark mode"` |

---

### 20 Real Commit Message Examples

**Features:**
```
feat: add dark mode toggle to settings page
feat: implement JWT authentication
feat: add pagination to user list
feat: send confirmation email after registration
```

**Bug fixes:**
```
fix: prevent duplicate form submissions
fix: handle null value in user.name
fix: correct calculation of discount amount
fix: resolve memory leak in useEffect
```

**Refactors:**
```
refactor: split UserCard into smaller components
refactor: replace forEach with map for clarity
refactor: move API calls to dedicated service layer
```

**Chores / Config:**
```
chore: add eslint and prettier configuration
chore: update dependencies to latest versions
chore: remove unused imports across codebase
```

**Docs:**
```
docs: add JSDoc comments to utility functions
docs: document environment variables in README
```

---

## 6. Grammar — Imperative Mood Review

Commit messages use the **imperative mood** — the same form as commands.

| ❌ Don't write | ✅ Write instead |
|---|---|
| Added login feature | Add login feature |
| Fixed the bug | Fix the bug |
| Updating dependencies | Update dependencies |
| I changed the color | Change the color |
| This commit adds validation | Add input validation |

**Verbs commonly used in commits:**

`Add` / `Remove` / `Fix` / `Update` / `Refactor` / `Rename` / `Move` / `Delete` / `Implement` / `Improve` / `Revert` / `Replace` / `Extract` / `Simplify` / `Enable` / `Disable` / `Configure` / `Handle` / `Prevent` / `Resolve`

---

## 7. Writing a Commit Body (When Needed)

For complex changes, add a body paragraph after a blank line:

```
fix: prevent crash when user list is empty

Previously, the app crashed if the API returned an empty array
because we called `.map()` without checking the length first.

Now we check if the array has items before rendering.
Fixes #142.
```

**Useful phrases for commit bodies:**

- `Previously, ...` — describe the old behavior
- `Now we ...` — describe the new behavior
- `This changes ...` — explain the impact
- `Fixes #123` — link to a GitHub issue
- `Closes #123` — closes the issue on merge
- `Breaking change:` — warn about API changes

---

## 8. Practice

### Exercise A — Fix these commit messages:
1. `i fixed the bug where login wasnt working`
2. `updating the readme file`
3. `Added new feature for users`
4. `changes`

**Answers:**
1. `fix: resolve login failure when credentials are correct`
2. `docs: update README with setup instructions`
3. `feat: add user profile editing`
4. (Too vague — write a specific description of what changed)

### Exercise B — Write a commit message for each situation:
1. You added a search bar to the homepage.
2. You fixed a bug where prices showed negative numbers.
3. You updated the version of a library.
4. You rewrote a function to be easier to read.

**Suggested answers:**
1. `feat: add search bar to homepage`
2. `fix: prevent negative values in price display`
3. `chore: upgrade lodash to v4.17.21`
4. `refactor: simplify price calculation function`

---

> **Next lesson →** `04_comunicacion_tecnica.md` — Technical Communication: Slack, Emails, and GitHub Issues
