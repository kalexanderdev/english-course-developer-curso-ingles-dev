# Lesson 2 — Reading Technical Documentation in English
# Lección 2 — Cómo Leer Documentación Técnica en Inglés

> **Level / Nivel:** A2–B1
> **Goal:** Understand the structure and language patterns of technical docs, README files, and API references.

---

## 1. Why Docs Are Written the Way They Are

Technical documentation uses a specific register (style) that is:
- **Imperative** — commands without "please": `Run the server.` not `You should run the server.`
- **Concise** — short, direct sentences
- **Impersonal** — often no subject: `Returns a string.` not `This function returns a string.`
- **Present tense** — describes what things *do*, not what they *did*

---

## 2. Most Common Sentence Patterns in Docs

### Pattern 1 — Imperative (instruction)
The most common pattern. Tells you what to do.

```
Run the development server:
Install the package:
Add the following to your config:
Import the module at the top of the file:
```

> **Grammar tip:** Imperative = base verb, no subject.
> `Install` / `Run` / `Add` / `Configure`

---

### Pattern 2 — Third-person description (what something does)
```
Returns the user object if found, or null if not.
Accepts an optional callback function.
Throws an error if the connection fails.
Takes two arguments: a string and a number.
```

> **Grammar tip:** Third-person singular verb (no "s" after modal verbs like "will", "can").
> `Returns` / `Accepts` / `Throws` / `Takes`

---

### Pattern 3 — Passive voice (what happens)
Passive is very common in docs to describe system behavior:

```
The token is generated automatically.
All requests are logged to the console.
The cache is cleared on startup.
Users are redirected to the login page.
```

> **Grammar tip:** `is/are + past participle`
> `is generated` / `are logged` / `is cleared`

---

### Pattern 4 — Conditionals (when something happens)
```
If no value is provided, the default is used.
If the request fails, an error is thrown.
When the component mounts, the data is fetched.
```

---

## 3. Key Phrases in README Files

Every README follows a predictable structure. Learn these section headers:

| Section Header | What it means |
|---|---|
| **Getting Started** | How to begin using the project |
| **Prerequisites** | What you need before installing |
| **Installation** | How to install |
| **Usage** | How to use it with examples |
| **Configuration** | Options you can customize |
| **API Reference** | List of functions/endpoints |
| **Contributing** | How to contribute to the project |
| **License** | Legal terms |
| **Changelog** | What changed in each version |
| **Troubleshooting** | Common problems and solutions |

---

## 4. Reading an API Reference — Key Words

When reading API documentation (like MDN, Stripe, or any library):

| Term | Meaning | Example |
|---|---|---|
| **Parameters** | Inputs the function accepts | `Parameters: id (string), options (object)` |
| **Returns** | What the function gives back | `Returns: Promise<User>` |
| **Optional** | Not required | `limit (optional) — default: 10` |
| **Required** | Must be provided | `id (required)` |
| **Deprecated** | Old, will be removed | `⚠️ Deprecated: use newMethod() instead` |
| **Throws** | Errors it can produce | `Throws: TypeError if id is not a string` |
| **Example** | Code you can copy and run | `// Example:` section |
| **Note** | Important extra information | `Note: This method is async.` |
| **See also** | Related docs | `See also: deleteUser()` |

---

## 5. Numbers and Types in Documentation

You will often see type annotations and signatures:

```
getUser(id: string): Promise<User>
```

Read it as:
> "The function `getUser` takes an `id` of type **string** and returns a **Promise** of type **User**."

```
createPost(title: string, body: string, tags?: string[]): Post
```

Read it as:
> "The function `createPost` takes a `title` (string), a `body` (string), and optional `tags` (array of strings), and returns a **Post**."

The `?` means **optional**.

---

## 6. Warning and Note Boxes — Vocabulary

Docs use highlighted boxes with specific words:

| Box type | Words used | What it signals |
|---|---|---|
| ⚠️ Warning | `Warning:`, `Caution:`, `Important:` | Risk of breaking something |
| ℹ️ Info | `Note:`, `Tip:`, `Info:` | Helpful extra info |
| 🚫 Danger | `Danger:`, `Do not:`, `Never:` | Could cause data loss or security issue |
| ✅ Success | `Recommendation:`, `Best practice:` | Suggested approach |

---

## 7. Real Example — Reading a README Paragraph

Read this excerpt and answer the questions:

> **Installation**
>
> Before you begin, ensure you have **Node.js 18+** installed on your machine. Clone the repository and install the dependencies:
>
> ```bash
> git clone https://github.com/example/myapp.git
> cd myapp
> npm install
> ```
>
> **Note:** If you encounter permission errors on Linux or macOS, prefix the command with `sudo`.

**Questions:**
1. What do you need before installing?
2. What are the three commands you must run?
3. When should you use `sudo`?
4. What does "encounter" mean? (hint: it's a verb)

**Answers:**
1. Node.js version 18 or higher
2. `git clone`, `cd myapp`, `npm install`
3. If you have permission errors on Linux or macOS
4. "Encounter" = encontrar / encontrarse con (unexpectedly)

---

## 8. Vocabulary — Verbs Specific to Documentation

| Verb | Español | Example in docs |
|---|---|---|
| **ensure** | asegurar / verificar | "Ensure the port is open." |
| **specify** | especificar | "Specify the path in the config." |
| **refer to** | referirse a | "Refer to the API Reference below." |
| **replace** | reemplazar | "Replace `YOUR_API_KEY` with your actual key." |
| **omit** | omitir | "You can omit this field if not needed." |
| **enable** | habilitar | "Enable debug mode in development." |
| **disable** | deshabilitar | "Disable caching in the test environment." |
| **provide** | proporcionar | "Provide a valid callback URL." |
| **expose** | exponer | "This module exposes three methods." |
| **wrap** | envolver | "Wrap the component in a Provider." |

---

## 9. Practice — Translate These Doc Lines

Translate these documentation sentences to Spanish:

1. "Accepts an optional array of strings."
2. "Returns `null` if the user is not found."
3. "Throws a `TypeError` if the argument is not a function."
4. "All API keys are stored securely and never exposed to the client."
5. "Ensure that the environment variable `DATABASE_URL` is set before running."

**Suggested translations:**
1. "Acepta un arreglo opcional de cadenas de texto."
2. "Devuelve `null` si el usuario no se encuentra."
3. "Lanza un `TypeError` si el argumento no es una función."
4. "Todas las claves de API se almacenan de forma segura y nunca se exponen al cliente."
5. "Asegúrate de que la variable de entorno `DATABASE_URL` esté configurada antes de ejecutar."

---

> **Next lesson →** `03_comentarios_y_commits.md` — Writing Code Comments and Git Commit Messages in English
