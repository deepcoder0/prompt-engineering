# Module 04 — Chain of Thought (CoT) Prompting

> Make the AI show its work. Better reasoning = better answers.

---

## The Problem with Direct Answers

For simple questions, direct answers work fine:
```
Q: What is the capital of France?
A: Paris  ✓
```

But for complex reasoning, direct answers fail:
```
Q: If a train travels at 60mph and needs to cover 150 miles,
   but stops for 20 minutes halfway, what's the total time?

Without CoT: "2.5 hours"  ✗  (wrong — ignores the stop)
```

Chain of Thought fixes this by making the model **think out loud**.

---

## What is Chain of Thought?

**Chain of Thought (CoT)** is a prompting technique that encourages the model
to produce intermediate reasoning steps before giving a final answer.

Instead of: `Question → Answer`
It becomes: `Question → Step 1 → Step 2 → Step 3 → Answer`

---

## Technique 1: Zero-Shot CoT ("Let's think step by step")

Just add the magic phrase: **"Let's think step by step"** or **"Think through this carefully"**

```
WITHOUT COT:
Q: A store sells apples for $1.50 each and bananas for $0.75 each.
   If I buy 4 apples and 6 bananas, how much do I spend?
A: $9.00  ← often wrong

WITH COT:
Q: A store sells apples for $1.50 each and bananas for $0.75 each.
   If I buy 4 apples and 6 bananas, how much do I spend?
   Let's think step by step.

A: Step 1: Cost of apples = 4 × $1.50 = $6.00
   Step 2: Cost of bananas = 6 × $0.75 = $4.50
   Step 3: Total = $6.00 + $4.50 = $10.50
   Answer: $10.50  ✓
```

This ONE phrase significantly improves accuracy on reasoning tasks.

---

## Technique 2: Few-Shot CoT (Teach it how to reason)

Show the model examples of step-by-step reasoning:

```
Solve each problem by showing your work.

Problem: A box has 3 layers, each layer has 4 rows, each row has 5 items.
         How many items total?
Solution:
- Layer count: 3
- Items per layer: 4 rows × 5 items = 20 items
- Total: 3 × 20 = 60 items
Answer: 60

---
Problem: A car uses 8 liters per 100km. How much fuel is needed for 350km?
Solution:
- Rate: 8L per 100km
- Distance: 350km = 3.5 × 100km
- Fuel needed: 3.5 × 8 = 28 liters
Answer: 28 liters

---
Problem: I have $200. I spend 30% on food, 25% on transport. How much is left?
Solution:
```

The model learns to break down problems the same way you showed it.

---

## Technique 3: Structured Reasoning Format

Force the model into a specific reasoning structure:

```
Analyze whether we should use PostgreSQL or MongoDB for this project.

Use this format:
REQUIREMENTS: [list what the project needs]
POSTGRESQL PROS: [pros for this project]
POSTGRESQL CONS: [cons for this project]
MONGODB PROS: [pros for this project]
MONGODB CONS: [cons for this project]
RECOMMENDATION: [final answer with justification]

Project: A social media app with flexible user profiles, need for fast reads,
         and relationships between users (followers, friends).
```

---

## Technique 4: Self-Consistency

Run the same prompt multiple times and take the most common answer.
Useful when accuracy is critical.

```
# Programmatic approach
answers = []
for _ in range(5):
    response = llm.ask("Solve this: ...")
    answers.append(extract_answer(response))

final_answer = most_common(answers)
```

Why it works: Even if the model makes different reasoning errors each time,
the correct answer tends to appear most often.

---

## Technique 5: Self-Critique (Ask the AI to check itself)

```
Step 1 - Get initial answer:
"Solve this bug: [code]"

Step 2 - Ask it to verify:
"Review your solution above. Are there any edge cases you missed?
 Any bugs in your fix? If yes, provide a corrected version."

Step 3 - Ask it to explain its confidence:
"How confident are you in this solution? What assumptions did you make?"
```

---

## When Chain of Thought Helps

| Use CoT | Skip CoT |
|---------|----------|
| Math / calculations | Simple factual Q&A |
| Multi-step logic problems | Single-step tasks |
| Debugging complex code | Translations |
| Architecture decisions | Basic classification |
| Planning tasks | Simple format conversions |

CoT adds tokens (cost and latency). Only use it when you need deeper reasoning.

---

## Real Developer Examples

### Debugging with CoT

```
I have a bug in my code. Think through it step by step.

1. First, explain what the code is supposed to do.
2. Trace through the code line by line with the input I give.
3. Identify where the behavior diverges from expected.
4. Suggest a fix.

Code: [your code]
Input: [sample input]
Expected output: [what you expected]
Actual output: [what you got]
```

### Architecture Decision with CoT

```
We need to decide on a caching strategy. Think through this step by step.

Context: E-commerce app, 100k daily users, product catalog (10k items),
         prices update every hour, user sessions last ~30 minutes.

1. Identify what data to cache.
2. Evaluate: in-memory cache vs Redis vs CDN for each data type.
3. Consider cache invalidation strategy.
4. Give a final recommendation with reasoning.
```

---

## The "Reason Then Answer" Pattern

Always put reasoning BEFORE the final answer:

```
Analyze this, then give your recommendation.

Reasoning: [model explains its thinking]
Recommendation: [final answer]
```

If you put the answer first, the model might stick to a wrong answer even when
reasoning reveals it's wrong. Reasoning first = more accurate.

---

## Next Module
[05 — Roles and System Prompts](05_roles_and_system_prompts.md): How to set up the AI's persona and behavior.
