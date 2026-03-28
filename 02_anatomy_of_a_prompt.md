# Module 02 — Anatomy of a Prompt

> Every great prompt is built from 4 ingredients. Master these and you master prompting.

---

## The 4 Building Blocks

```
┌─────────────────────────────────────────────┐
│  1. ROLE        — Who is the AI?            │
│  2. CONTEXT     — What's the situation?     │
│  3. INSTRUCTION — What do you want?         │
│  4. OUTPUT      — How should it respond?    │
└─────────────────────────────────────────────┘
```

Not every prompt needs all 4, but the more relevant ones you include, the better.

---

## Block 1: ROLE (Who is the AI?)

Setting a role makes the AI "activate" the right knowledge and tone.

```
"You are a senior Python developer with 10 years of experience."
"You are a patient teacher explaining to a 10-year-old."
"You are a harsh but fair code reviewer."
"You are a doctor summarizing medical research for patients."
```

**Why it works:** The model has seen millions of texts written by experts in each field.
Assigning a role makes it draw from that expert knowledge.

### Without Role vs. With Role

```
WITHOUT ROLE:
"Explain recursion"
→ A textbook definition, mediocre quality.

WITH ROLE:
"You are a CS professor who loves analogies. Explain recursion
to a first-year student using a real-world story."
→ A memorable, engaging explanation.
```

---

## Block 2: CONTEXT (What's the situation?)

Tell the AI the **background** it needs to understand your request properly.

```
BAD (no context):
"Fix this bug"

GOOD (with context):
"I'm building a REST API in FastAPI. This endpoint is supposed to
return user data but is throwing a 500 error when the user doesn't
exist. Here's the code: [code]"
```

Context includes:
- What project/domain you're working in
- Who the end user is
- Relevant constraints (tech stack, limitations, audience)
- Any prior decisions already made

---

## Block 3: INSTRUCTION (What exactly do you want?)

The most important part. Be **specific and action-oriented**.

### Weak Instructions
```
"Help me with this"          → vague
"Make it better"             → better HOW?
"Write something about X"    → what kind of something?
```

### Strong Instructions
```
"Rewrite this paragraph to be more concise, under 50 words, without losing key information."
"List 5 edge cases I should test for this login function."
"Translate this error message into plain English a non-technical user would understand."
```

### Instruction Tips
- Use **action verbs**: List, Explain, Compare, Rewrite, Summarize, Generate, Classify
- State the **quantity**: "Give me 3 examples", "in under 100 words"
- Add **constraints**: "only use standard library", "avoid jargon", "be concise"

---

## Block 4: OUTPUT FORMAT (How should it respond?)

Telling the AI how to format the response saves you editing time.

```
"Respond in bullet points"
"Return valid JSON only, no explanation"
"Use a markdown table with columns: Name, Pros, Cons"
"Give a one-sentence summary, then a detailed breakdown"
"Format your response as: ISSUE: ... CAUSE: ... FIX: ..."
```

---

## Putting It All Together

### Example 1: Code Review

```
[ROLE]
You are a senior software engineer and code reviewer.

[CONTEXT]
I'm a junior developer working on a Python web scraper. This is going
to production and needs to be reliable and readable.

[INSTRUCTION]
Review the following function and identify: security issues, performance
problems, and readability improvements.

[OUTPUT FORMAT]
Organize your response into 3 sections:
1. Security Issues (if any)
2. Performance Issues (if any)
3. Readability Suggestions
For each, state the issue and your recommended fix.

[CODE]
def get_data(url):
    import requests
    r = requests.get(url)
    data = eval(r.text)
    return data
```

### Example 2: Learning Explanation

```
[ROLE]
You are a patient teacher who loves simple analogies.

[CONTEXT]
I'm a college student learning about databases for the first time.
I come from a non-technical background.

[INSTRUCTION]
Explain what an index is in a database and why it matters.

[OUTPUT FORMAT]
Start with a real-world analogy (1 paragraph), then a technical
explanation (1 paragraph), then a one-liner summary.
```

---

## The Incremental Build Method

Don't try to write the perfect prompt in one shot. Build it up:

```
Step 1: "Explain Docker"
         → Too vague, generic output.

Step 2: "Explain Docker to a developer who knows Python but never used containers"
         → Better, but still no format control.

Step 3: "You are a DevOps engineer. Explain Docker to a Python developer
         who has never used containers. Use an analogy, then explain
         the 3 core concepts: Image, Container, Registry. Keep it under
         200 words."
         → Great output.
```

---

## Quick Reference Card

```
ROLE:        "You are a [expert/persona]..."
CONTEXT:     "I am working on [project/situation]. The audience is [who]..."
INSTRUCTION: "[Action verb] [specific thing] that [constraint]..."
OUTPUT:      "Respond as [format]. Include [X]. Avoid [Y]."
```

---

## Next Module
[03 — Core Techniques](03_core_techniques.md): Zero-shot, few-shot, and one-shot prompting explained.
