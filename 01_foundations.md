# Module 01 — Foundations of Prompt Engineering

---

## What is Prompt Engineering?

**Prompt Engineering** is the practice of designing and refining the text you give
to an AI model to get the best possible output.

Think of it like this:
- Talking to a **genie** that grants wishes LITERALLY — you need to be precise.
- Writing a **good Google search** — specific queries give better results.
- Giving **instructions to a new intern** — the more context you give, the better they perform.

---

## Why Does It Matter?

The same AI model can give you **completely different quality** based on how you ask.

```
Prompt A: "Write code"
→ AI: "What kind of code? In what language?"

Prompt B: "Write a Python function that takes a list of integers and
           returns the top 3 largest numbers, with docstring and type hints."
→ AI: Returns exactly what you need.
```

Prompt engineering is what separates people who say "AI is useless" from people
who say "AI 10x'd my productivity."

---

## Mental Model: How LLMs Actually Work

You don't need to understand the math. Just understand this:

> An LLM (Large Language Model) is a **very sophisticated autocomplete**.
> It predicts: "Given everything I've seen, what text comes next?"

This means:
1. **More context = better predictions** — tell it what role to play, what you need, why.
2. **Examples help** — showing it what you want is better than describing it.
3. **It doesn't "know" anything** — it patterns matches from training data.
4. **It's not always right** — always verify critical outputs.

---

## The 3 Levels of Prompt Quality

### Level 1 — Lazy Prompt (Bad)
```
"Tell me about databases"
```
Output: A generic Wikipedia-style essay. Probably not what you wanted.

### Level 2 — Specific Prompt (Better)
```
"Explain the difference between SQL and NoSQL databases"
```
Output: A comparison. Better, but still generic.

### Level 3 — Engineered Prompt (Best)
```
"You are a senior software engineer mentoring a junior developer.
Explain the difference between SQL and NoSQL databases.
Use a real-world analogy, then a table comparing 5 key differences.
Keep it under 300 words."
```
Output: Exactly what you need, in the format you need it.

---

## Key Terminology

### Token
- LLMs don't read words, they read **tokens** (chunks of ~4 characters).
- "ChatGPT" = 3 tokens. "Hello world" = 2 tokens.
- **Why it matters:** Models have a token limit. Long prompts + long responses = cost.

### Context Window
- The total tokens a model can process in one go (prompt + response combined).
- Claude Sonnet 4.6: ~200,000 tokens (~150,000 words!)
- **Why it matters:** Determines how much text/code/data you can pass at once.

### Temperature
- Controls how **creative vs. predictable** the output is.
- `temperature=0` → Very focused, deterministic, same answer every time.
- `temperature=1` → Creative, varied, sometimes surprising.
- **Rule of thumb:** Use low temp for code/facts, high temp for creative writing.

### System Prompt
- Instructions given to the model **before** the conversation starts.
- Sets the "personality" and rules for the entire conversation.
- Example: "You are a helpful assistant that only answers in bullet points."

### Hallucination
- When the AI confidently states something **wrong or made up**.
- LLMs don't "know" — they predict. Sometimes predictions are wrong.
- **How to reduce it:** Ask it to say "I don't know" when unsure. Provide facts yourself.

---

## The Prompt Engineering Mindset

1. **Be specific** — vague in, vague out.
2. **Iterate** — your first prompt is rarely your best. Refine it.
3. **Give examples** — showing is better than telling.
4. **Set the stage** — tell it who it is, what the context is, what you need.
5. **Control the output** — tell it how to format the answer.
6. **Verify** — don't blindly trust AI output, especially for facts and code.

---

## Next Module
[02 — Anatomy of a Prompt](02_anatomy_of_a_prompt.md): The 4 building blocks every prompt should have.
