# Lesson 4 — Technical Communication: Slack, GitHub Issues & Pull Requests
# Lección 4 — Comunicación Técnica: Slack, Issues y Pull Requests

> **Level / Nivel:** B1
> **Goal:** Communicate professionally with your team in English — ask for help, report bugs, review code, and collaborate effectively.

---

## 1. Asking for Help (Without Sounding Rude)

In English, directness is fine — but there are polite patterns that make you sound professional.

### Patterns for asking questions:

| Pattern | Example |
|---|---|
| "Does anyone know how to...?" | "Does anyone know how to configure CORS in Express?" |
| "I'm having trouble with..." | "I'm having trouble with the Docker setup on Mac." |
| "Could someone help me with...?" | "Could someone help me with this TypeScript error?" |
| "I'm not sure why... — any ideas?" | "I'm not sure why this test is failing — any ideas?" |
| "Has anyone seen this before?" | "Has anyone seen this Webpack warning before?" |
| "Quick question about..." | "Quick question about the API authentication." |
| "Any thoughts on...?" | "Any thoughts on the best approach here?" |

---

## 2. Reporting a Bug — Slack Message Template

A good bug report answers: **What happened? What was expected? How to reproduce?**

```
Hey team 👋

I found a bug in the checkout flow.

**What happens:** The total price shows $0 after applying a discount code.
**Expected:** The price should update to the discounted amount.
**Steps to reproduce:**
1. Add any item to the cart
2. Apply the code "SAVE10"
3. The total shows $0 instead of the discounted price

**Environment:** Chrome 121, production
**Relevant file:** `src/components/Cart.tsx`, line 87

I'll open a GitHub issue for this. Let me know if you need more info.
```

---

## 3. Key Phrases for Slack / Team Chat

### Sharing an update:
```
Just pushed a fix for the login issue — deployed to staging.
FYI, I'm working on the search feature this week.
Heads up: the API will be down for maintenance on Friday from 2–4pm.
Quick update: the PR is ready for review.
```

### Blocking / asking for unblock:
```
I'm blocked on the payment integration — waiting for API keys.
Could you review my PR when you have a minute? I'm blocked on it.
I need the design specs before I can continue with the dashboard.
```

### Acknowledging:
```
Got it. / Understood. / Makes sense.
Will do. / On it. / I'll take a look.
Thanks for the heads up.
Good catch! / Nice find.
LGTM (Looks good to me).
```

### Wrapping up:
```
Let me know if you have any questions.
Feel free to ping me if you need anything.
I'll follow up once I have more info.
```

---

## 4. Writing a GitHub Issue

A GitHub issue needs three things: **title**, **description**, **reproduction steps**.

### Bug Issue Template:

```markdown
## Description
The login button does nothing when the user has a slow connection.

## Steps to Reproduce
1. Open the app on a throttled connection (e.g., "Slow 3G" in DevTools)
2. Enter valid credentials
3. Click "Login"
4. The button does nothing — no spinner, no error, no redirect

## Expected Behavior
The button should show a loading spinner and either log in or display an error.

## Actual Behavior
The button becomes unresponsive. No feedback is given to the user.

## Environment
- Browser: Chrome 121
- OS: macOS 14
- App version: 2.3.1

## Additional Context
This may be related to the async handler not catching the timeout error.
See the fetch call in `src/api/auth.ts`, line 34.
```

### Feature Request Template:

```markdown
## Summary
Add the ability to export data as a CSV file from the dashboard.

## Motivation
Users frequently ask for this feature to import data into Excel or Google Sheets.

## Proposed Solution
Add an "Export as CSV" button to the data table header. When clicked:
1. Format the current table data as CSV
2. Download the file as `export-YYYY-MM-DD.csv`

## Alternatives Considered
- Export as JSON (simpler, but less useful for non-technical users)
- Export via email (adds unnecessary complexity)

## Additional Notes
See similar implementation in `src/components/ReportsTable.tsx`.
```

---

## 5. Writing a Pull Request Description

A PR description should explain **what** changed and **why**.

```markdown
## What
Adds email verification step to the registration flow.

## Why
Currently, users can register with any email address, including fake ones.
This leads to dead accounts and delivery failures. Verification ensures
we have a valid contact method for each user.

## Changes
- Added `sendVerificationEmail()` utility in `src/utils/email.ts`
- Added verification token generation on user creation
- Added `/verify/:token` route to handle email clicks
- Updated registration form to show "Check your email" message

## Testing
- [ ] Unit tests pass: `npm test`
- [ ] Tested manually: register with a real email and verify link
- [ ] Tested edge case: expired token shows correct error

## Screenshots
(Attach before/after screenshots if UI changed)

## Related Issues
Closes #89
```

---

## 6. Doing a Code Review — What to Write

### Approving:
```
LGTM! Nice work.
Looks good. Left one minor comment below.
Great approach — clean and readable.
Approved. Ship it! 🚀
```

### Requesting changes (be kind but clear):
```
Could we add error handling here in case the API is down?
I think this could be simplified — see my suggestion below.
This might cause a re-render on every keystroke. Consider using useCallback.
Nit: variable name could be more descriptive (e.g., `userId` instead of `id`).
```

> **"Nit"** = "nitpick" — a very small, non-blocking suggestion.

### Asking a question (not requesting a change):
```
Question: why did we choose this approach over using a Set?
Just curious — is there a reason we're not using the existing helper here?
```

### Explaining your comment:
```
This is a blocking issue — the app will crash if this is null.
This is just a suggestion, not required for this PR.
Minor style preference, feel free to ignore.
```

---

## 7. Professional Email — Asking for Access or Help

```
Subject: Request: Access to staging environment

Hi [Name],

I hope you're doing well.

I'm working on the new reporting feature and I need access to the
staging database to run some tests. Could you grant me read-only access?

I'll only need it for this sprint (until March 14).

Please let me know if you need any additional information.

Best,
[Your name]
```

---

## 8. Vocabulary Summary

| Word / Phrase | Español | Context |
|---|---|---|
| **heads up** | aviso previo | "Heads up: the API changes on Monday." |
| **FYI** | Para tu información | "FYI, I changed the branch name." |
| **blocked** | bloqueado | "I'm blocked on this — need your input." |
| **ping** | contactar | "Ping me when it's ready." |
| **nit / nitpick** | detalle menor | "Nit: rename this variable." |
| **LGTM** | Se ve bien | Approval in code reviews |
| **ship it** | lanzarlo | "Approved — ship it!" |
| **spike** | investigación rápida | "Let's do a spike on this approach." |
| **standup** | reunión diaria | "Mention it in standup." |
| **sync** | reunirse / alinear | "Let's sync on this tomorrow." |
| **loop in** | incluir en la conversación | "Loop in Maria on this." |
| **follow up** | dar seguimiento | "I'll follow up after the meeting." |
| **raise a flag** | alertar sobre algo | "Raise a flag if anything blocks you." |
| **take it offline** | discutirlo fuera de la reunión | "Let's take this offline." |

---

## 9. Practice — Write These Messages

Write a short Slack message for each situation:

1. You found a bug in the login page and want to warn your team.
2. You finished a task and want to tell your team it's ready for review.
3. You're blocked because you're waiting for a design file.
4. A teammate just gave you a good solution to a problem.

**Suggested answers:**
1. `Hey team, heads up — I found a bug on the login page. Users can't sign in if their email has a capital letter. I'll open an issue now.`
2. `Just finished the user profile page — PR is open and ready for review when you have a moment!`
3. `I'm blocked on the dashboard UI — waiting for the Figma designs. @Maria, any ETA on those?`
4. `Thanks! That worked perfectly — great suggestion.`

---

> **Next lesson →** `05_errores_y_debugging.md` — Understanding Error Messages and Debugging in English
