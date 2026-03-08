# Lesson 5 — Understanding Error Messages and Debugging in English
# Lección 5 — Mensajes de Error y Depuración en Inglés

> **Level / Nivel:** A2–B1
> **Goal:** Read and understand error messages, stack traces, and debug confidently using English resources.

---

## 1. Anatomy of an Error Message

Every error message has a predictable structure. Let's break one down:

```
TypeError: Cannot read properties of undefined (reading 'name')
    at getUserName (app.js:24:15)
    at renderProfile (app.js:47:10)
    at HTMLButtonElement.onclick (index.html:1:1)
```

| Part | What it means |
|---|---|
| `TypeError` | **The type of error** — what category it falls into |
| `Cannot read properties of undefined` | **The message** — what went wrong |
| `(reading 'name')` | **The detail** — which property caused the issue |
| `at getUserName (app.js:24:15)` | **Stack trace** — where it happened: function, file, line:column |

---

## 2. Common Error Types — What They Mean

| Error name | When it happens | Example |
|---|---|---|
| **TypeError** | Wrong data type used | Calling `.map()` on a number |
| **ReferenceError** | Variable doesn't exist | Using `username` before declaring it |
| **SyntaxError** | Invalid code syntax | Missing `)` or `}` |
| **RangeError** | Value out of allowed range | `new Array(-1)` |
| **NetworkError** | HTTP request failed | Server is down |
| **404 Not Found** | Resource doesn't exist | Wrong URL |
| **401 Unauthorized** | Not authenticated | Missing or expired token |
| **403 Forbidden** | Authenticated but no permission | User can't access admin page |
| **500 Internal Server Error** | Server crashed | Bug in backend code |
| **CORS Error** | Cross-origin request blocked | Backend not allowing your domain |
| **TimeoutError** | Request took too long | Slow network or server |

---

## 3. Reading Common Error Messages

### JavaScript / TypeScript

```
Cannot read properties of null (reading 'id')
```
**Translation:** Intentaste acceder a `.id` en un valor que es `null`.
**Fix:** Check if the value exists before accessing it.

---

```
is not a function
```
**Example:** `TypeError: user.getName is not a function`
**Translation:** Llamaste a algo como función, pero no es una función.
**Fix:** Check the type of the variable — it may be `undefined` or a different type.

---

```
is not defined
```
**Example:** `ReferenceError: userId is not defined`
**Translation:** Usaste una variable que no existe en ese ámbito.
**Fix:** Check spelling, imports, or scope.

---

```
Unexpected token '<'
```
**Translation:** El código recibió HTML donde esperaba JavaScript (respuesta 404 en formato HTML).
**Fix:** Check the API URL — the server returned an HTML error page instead of JSON.

---

```
Maximum call stack size exceeded
```
**Translation:** Recursión infinita — una función se llama a sí misma sin parar.
**Fix:** Find the missing base case in your recursive function.

---

### Git Errors

```
error: failed to push some refs to 'origin/main'
hint: Updates were rejected because the remote contains work that you do not have locally.
```
**Translation:** Alguien más hizo push antes que tú — tu rama está desactualizada.
**Fix:** Run `git pull --rebase origin main` then push again.

---

```
CONFLICT (content): Merge conflict in src/App.js
Automatic merge failed; fix conflicts and then commit the result.
```
**Translation:** Git no puede fusionar automáticamente — hay cambios contradictorios.
**Fix:** Open the file, resolve `<<<<<<< HEAD` / `=======` / `>>>>>>>` markers, then commit.

---

```
Your local changes would be overwritten by merge.
Please commit your changes or stash them before you merge.
```
**Translation:** Tienes cambios sin commitear que serían sobreescritos.
**Fix:** `git stash` to save your work, pull, then `git stash pop`.

---

### npm / Package Manager Errors

```
ENOENT: no such file or directory
```
**Translation:** El archivo o directorio no existe. Probablemente estás en el directorio incorrecto.

```
EACCES: permission denied
```
**Translation:** No tienes permisos para escribir en ese directorio.

```
npm ERR! peer dep missing
```
**Translation:** Falta una dependencia requerida por un paquete.

```
Cannot find module 'express'
```
**Translation:** El paquete no está instalado. Corre `npm install`.

---

## 4. Stack Trace — Reading It Top to Bottom

The stack trace shows the chain of function calls that led to the error.
**Read from top to bottom — the top line is where the error occurred.**

```
Error: Invalid user ID
    at validateUser (auth.js:15:9)      ← Error happened here
    at loginHandler (routes.js:42:5)    ← Called by this
    at Layer.handle (express.js:95:5)   ← Called by this (framework code)
    at next (express.js:137:13)         ← Framework code
```

**Strategy:** Ignore framework code (Express, React internals). Focus on **your own files**.
In this example: the bug is in `auth.js` line 15, called from `routes.js` line 42.

---

## 5. Debugging Vocabulary

| Term | Español | Meaning |
|---|---|---|
| **breakpoint** | punto de ruptura | A pause in the debugger to inspect code |
| **step over** | siguiente línea | Execute the next line without entering functions |
| **step into** | entrar en función | Go inside the next function call |
| **step out** | salir de función | Finish current function and go back to caller |
| **watch** | vigilar variable | Monitor a variable's value in real time |
| **scope** | alcance | Where a variable is accessible |
| **call stack** | pila de llamadas | The list of active function calls |
| **breakpoint hit** | punto alcanzado | The debugger stopped at your breakpoint |
| **inspect** | inspeccionar | Look at the current value of a variable |
| **console.log** | imprimir en consola | Quick debug tool (you already know this!) |
| **trace** | rastrear | Follow the execution path |

---

## 6. Searching for Solutions in English

### Google Search Patterns

When searching for an error solution, use these patterns:

```
[error message] [language/framework] fix
TypeError cannot read property undefined javascript fix
CORS error express nodejs solution
git merge conflict how to resolve
npm EACCES permission denied fix macOS
```

**Tips:**
- Copy the exact error message (without file-specific paths)
- Add the technology name: `javascript`, `react`, `express`, `python`
- Add "fix", "solution", or "how to" to find actionable results

---

### Reading a Stack Overflow Answer

Stack Overflow answers have a structure. Learn to navigate it:

| Element | What to read |
|---|---|
| **Question title** | Is this the same problem? |
| **Question body** | Check the code example — is it similar to yours? |
| **Accepted answer** (green checkmark ✓) | Usually the best solution |
| **Highest voted answer** | Sometimes better than the accepted one |
| **Comments on answers** | May contain corrections or caveats |
| **"This worked for me" comments** | Confirmation that the solution works |

**Key phrases to look for in answers:**

```
The issue is...         → The root cause
The fix is...           → The solution
You need to...          → Action required
Make sure that...       → Prerequisite to check
In your case...         → Personalized advice
Note that...            → Important caveat
This is because...      → Explanation
```

---

## 7. Asking a Question on Stack Overflow (or to AI)

A good question has four parts:

**1. What you are trying to do:**
> "I'm trying to fetch data from an API when the component mounts in React."

**2. What you expected to happen:**
> "I expected the data to appear in the component after the API call."

**3. What actually happened (include the error):**
> "Instead, I get: `TypeError: Cannot read properties of undefined (reading 'map')`"

**4. What you already tried:**
> "I tried wrapping the `.map()` call with an `if` check but the error still appears."

---

## 8. Error Message Vocabulary

| Word in error | Español | Common context |
|---|---|---|
| **unexpected** | inesperado | `Unexpected token` |
| **cannot** | no puede | `Cannot read property` |
| **undefined** | indefinido | Value that was never set |
| **null** | nulo | Value explicitly set to nothing |
| **missing** | faltante | `Missing required field` |
| **invalid** | inválido | `Invalid argument` |
| **failed** | falló | `Failed to fetch` |
| **rejected** | rechazado | `Promise rejected` |
| **exceeded** | excedido | `Call stack exceeded` |
| **not found** | no encontrado | `Module not found` |
| **denied** | denegado | `Permission denied` |
| **forbidden** | prohibido | `403 Forbidden` |
| **timed out** | expiró por tiempo | `Request timed out` |
| **deprecated** | obsoleto | `This method is deprecated` |

---

## 9. Practice — Diagnose These Errors

Read each error and answer: What happened? Where? What should you check?

**Error 1:**
```
ReferenceError: products is not defined
    at renderList (shop.js:31:5)
```
- What happened?
- Where?
- What to check?

**Answer:** The variable `products` doesn't exist in scope at `shop.js` line 31. Check if it was declared, if the import is correct, or if it's available at that point in the code.

---

**Error 2:**
```
Failed to fetch
```
- What are three possible causes?

**Answer:** 1) The server is down. 2) The URL is wrong. 3) CORS is blocking the request.

---

**Error 3:**
```
git error: failed to push some refs to 'origin/main'
```
- What happened? What should you do?

**Answer:** Someone else pushed to `main` before you. Run `git pull --rebase origin main` to update your local branch, then push again.

---

> **Next lesson →** `06_entrevistas_tecnicas.md` — Technical Interview English: Questions, Explanations, and Thinking Out Loud
