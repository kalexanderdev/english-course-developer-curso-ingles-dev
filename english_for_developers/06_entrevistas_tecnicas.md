# Lesson 6 — Technical Interview English
# Lección 6 — Inglés para Entrevistas Técnicas

> **Level / Nivel:** B1
> **Goal:** Communicate clearly during technical interviews — explain your thinking, ask clarifying questions, and handle common interview situations.

---

## 1. The Most Important Skill: Thinking Out Loud

In technical interviews, silence is dangerous. Interviewers want to hear **how you think**, not just the final answer.

### Phrases to narrate your thinking:

**Starting:**
```
"Let me think about this for a second."
"Okay, so the problem is asking me to..."
"My first instinct is to..."
"Let me start by understanding the input and output."
```

**While working:**
```
"So I'm going to loop through the array and..."
"I'll use a hash map here because..."
"The edge case I'm thinking about is..."
"Let me check — what happens if the input is empty?"
"I could also approach this by..., but I think... is better because..."
```

**When stuck:**
```
"I'm not 100% sure, but I think the approach would be..."
"Could I have a hint on where to start?"
"Let me think out loud — I'm considering two approaches..."
"I know what I want to do, but I'm blanking on the exact syntax — that's okay, the logic is..."
```

**Finishing:**
```
"I think this solution works, but let me trace through it once."
"The time complexity here is O(n) because..."
"One thing I'd improve is..."
"Does this look right to you?"
```

---

## 2. Common Interview Questions — and How to Answer

### "Tell me about yourself."

**Structure:** Current role → Experience → What you're looking for.

```
"I'm a full-stack developer with about two years of experience.
I've mostly worked with React on the frontend and Node.js on the backend.
In my last role, I built an internal dashboard that reduced reporting
time by 40%. I'm now looking for a role where I can grow my skills
in system design and work on products with real user impact."
```

---

### "What is your greatest strength?"

**Structure:** State it → Give an example → Connect to the role.

```
"I think my greatest strength is debugging. I'm good at staying calm
when things break and working through problems systematically.
For example, last month I tracked down a memory leak in production that
had been causing crashes for weeks. I used the Chrome DevTools profiler,
found the issue in a third-party library, and implemented a workaround.
I think this would be useful in your team given the scale you operate at."
```

---

### "Tell me about a challenge you faced."

**Structure:** Situation → Problem → Action → Result (STAR method).

```
"In my last project, we had a deadline to launch a new feature,
but two days before the release, we discovered a critical bug in
the payment flow. I stayed focused, isolated the issue to a race
condition in our async logic, fixed it, and added tests to prevent
it from happening again. We launched on time. It taught me the
importance of testing async behavior thoroughly."
```

---

### "Why do you want to work here?"

```
"I've been following your product for a while — I actually use it
myself, and I'm impressed by the engineering quality. I read your
engineering blog posts about how you handle scale, and that's
exactly the kind of challenge I want to work on. I also think
my experience with distributed systems would be a good fit."
```

---

## 3. Clarifying Questions — Always Ask Before Coding

Never start coding without clarifying. It shows good engineering thinking.

**About the input:**
```
"What is the range of values for the input?"
"Can the input be null or empty?"
"Is the input always sorted, or should I assume it's not?"
"Can there be duplicates in the array?"
"Are the values always integers, or could they be floats?"
```

**About the output:**
```
"Should I return the index or the value?"
"If there are multiple valid answers, should I return any one of them?"
"What should I return if no solution exists — null, -1, or an empty array?"
```

**About constraints:**
```
"Are there memory constraints I should optimize for?"
"Should I prioritize time complexity or simplicity?"
"Is this expected to run on very large inputs?"
```

---

## 4. Explaining Your Solution — Language Patterns

### Explaining an algorithm:

```
"The idea is to iterate through the array once and store each element
in a hash map. Then, for each element, I check if its complement
exists in the map. This gives us O(n) time instead of O(n²)."
```

### Explaining a data structure choice:

```
"I'm using a Set here because lookup is O(1) and I don't need to
store the values — just whether they exist."

"I chose a queue over a stack because we need FIFO order — the first
item added should be the first processed."
```

### Explaining trade-offs:

```
"This approach is simpler, but it uses O(n) extra space.
If memory is a concern, we could do it in-place, but the code
would be more complex."

"The brute force solution is O(n²), which works for small inputs.
For larger inputs, we'd want the optimized version I described."
```

---

## 5. Explaining Complexity

| What to say | Example |
|---|---|
| "The time complexity is O(n)." | Linear — one pass through the data |
| "It's O(n log n)." | Sorting-based |
| "The space complexity is O(1)." | Constant — no extra memory used |
| "In the worst case, it's O(n²)." | Nested loops |
| "On average, it's O(log n)." | Binary search, balanced BST |

**Pronounce O notation:**
- O(1) → "O of one" / "constant time"
- O(n) → "O of n" / "linear time"
- O(n²) → "O of n squared"
- O(log n) → "O of log n"

---

## 6. Handling Difficult Moments

### When you don't know the answer:
```
"I'm not familiar with that specific concept, but I'd approach it by..."
"I haven't worked with that directly, but it sounds similar to [X],
which I do know. Could you tell me more about how it differs?"
"Honestly, I'm not sure — I'd look that up to confirm before using it."
```

### When you make a mistake:
```
"Wait — actually, that's not right. Let me rethink this."
"I made an error here — let me go back and fix that."
"Actually, if I trace through this, I see a bug — let me correct it."
```

### When you need more time:
```
"Give me a moment to think through this."
"I want to make sure I understand the problem correctly before I code."
"Let me trace through a small example first."
```

---

## 7. Questions to Ask at the End

Always ask 2–3 questions at the end. It shows genuine interest.

**About the team:**
```
"How does the engineering team handle code reviews?"
"What does the on-call rotation look like?"
"How do you balance feature development with technical debt?"
```

**About the role:**
```
"What would success look like in the first 90 days?"
"What are the biggest technical challenges the team is facing right now?"
"Is this a new role or am I replacing someone?"
```

**About the culture:**
```
"How does the team communicate — async or mostly synchronous?"
"How does the company support learning and professional development?"
```

---

## 8. Essential Interview Vocabulary

| Word / Phrase | Español | Example |
|---|---|---|
| **walk me through** | explícame paso a paso | "Walk me through your solution." |
| **trade-off** | compensación / equilibrio | "What are the trade-offs?" |
| **edge case** | caso borde | "Handle the edge case where input is empty." |
| **brute force** | fuerza bruta | "The brute force approach is O(n²)." |
| **optimize** | optimizar | "Can you optimize this further?" |
| **bottleneck** | cuello de botella | "The bottleneck is the database query." |
| **scalable** | escalable | "Is this solution scalable?" |
| **in-place** | en lugar / sin memoria extra | "Can you do this in-place?" |
| **iterate** | iterar | "Iterate over each element." |
| **pointer** | puntero | "Use two pointers — one from each end." |
| **overlap** | solaparse | "The intervals overlap here." |
| **constraint** | restricción | "What are the constraints?" |
| **assume** | asumir | "I'll assume the input is always valid." |
| **clarify** | aclarar | "Let me clarify — you want the index, right?" |

---

## 9. Practice — Answer These Questions

Practice saying your answers out loud in English:

1. "Tell me about a project you're proud of."
2. "Why are you leaving your current job?"
3. "What do you do when you disagree with a technical decision?"
4. "Describe how you would debug a slow API endpoint."

**Tips for answer 4 (debugging a slow API):**
> "First, I'd add logging to measure where the time is being spent — is it the database query, an external API call, or the processing logic? I'd use a profiler or APM tool if available. Once I find the bottleneck, I'd look at adding indexes, caching, or optimizing the query. I'd test the improvement and measure before and after."

---

> **Congratulations!** You've completed the English for Developers module.
> Go back to review any lesson that felt difficult, and apply what you've learned in your next PR, commit, or team message.
