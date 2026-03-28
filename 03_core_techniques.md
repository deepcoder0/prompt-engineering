# Module 03 — Core Techniques: Zero-Shot, One-Shot, Few-Shot

> These are the three foundational techniques. Everything else builds on them.

---

## The Big Idea: Examples Matter

LLMs learn from examples. You can either:
- Trust the model to figure it out (**zero-shot**)
- Give one example to guide it (**one-shot**)
- Give multiple examples to really nail the pattern (**few-shot**)

Think of it like training a new employee:
- Zero-shot: "Process this invoice" (no example given)
- One-shot: "Process this invoice like THIS one" (one example)
- Few-shot: "Process invoices — here are 3 examples of how we do it"

---

## 1. Zero-Shot Prompting

**Definition:** You give the instruction with NO examples. Just ask directly.

```
Classify the sentiment of this review:
"The product broke after 2 days. Terrible quality."
```

Output: `Negative`

### When to use:
- Simple, well-known tasks (classification, translation, summarization)
- When the task is clear enough without examples
- When you want to move fast

### When it fails:
- Unusual or domain-specific tasks
- When you need a specific output format
- When the model keeps misunderstanding what you want

---

## 2. One-Shot Prompting

**Definition:** You give ONE example of what you want.

```
Classify sentiment. Here's an example:

Review: "Amazing product, works perfectly!"
Sentiment: Positive

Now classify this:
Review: "The product broke after 2 days. Terrible quality."
Sentiment:
```

Output: `Negative`

The example shows the model the exact format and behavior you expect.

### When to use:
- When zero-shot keeps getting the format wrong
- When the task has a specific style you want to match
- Quick pattern demonstration

---

## 3. Few-Shot Prompting

**Definition:** You give MULTIPLE examples (typically 3–5) before your actual task.

```
Convert customer feedback into a one-word emotion.

Feedback: "I waited 2 hours for delivery and nobody called!"
Emotion: Frustrated

Feedback: "The app crashed every time I tried to check out."
Emotion: Annoyed

Feedback: "Your support team solved my issue in minutes!"
Emotion: Relieved

Feedback: "I can't believe they sent the wrong size again."
Emotion:
```

Output: `Frustrated`

### Why few-shot is powerful:
1. Teaches the model the **exact pattern** you want
2. Controls **output format** precisely
3. Sets the **tone and style**
4. Reduces misinterpretation

---

## Side-by-Side Comparison

| | Zero-Shot | One-Shot | Few-Shot |
|---|---|---|---|
| Examples | None | 1 | 3–5+ |
| Token cost | Lowest | Medium | Higher |
| Reliability | Good for simple tasks | Better | Best for complex/specific tasks |
| Setup time | None | Minimal | Some effort |
| Best for | Simple tasks | Format control | Consistency & complex patterns |

---

## Real-World Few-Shot Example: Data Extraction

Imagine you're parsing unstructured customer complaint emails and want to extract
structured data from them.

```
Extract the issue, product, and urgency from customer complaints.
Output as JSON.

---
Complaint: "My laptop screen is flickering constantly and I have a presentation tomorrow!"
Output: {"issue": "screen flickering", "product": "laptop", "urgency": "high"}

---
Complaint: "The headphones I bought last week have no sound from the left ear."
Output: {"issue": "no sound from left ear", "product": "headphones", "urgency": "medium"}

---
Complaint: "Just noticed my charger has a small crack in the cable."
Output: {"issue": "cracked cable", "product": "charger", "urgency": "low"}

---
Complaint: "The keyboard on my new tablet stopped working during my exam!"
Output:
```

Output: `{"issue": "keyboard not working", "product": "tablet", "urgency": "high"}`

The model learned: what fields to extract, how to judge urgency, and the JSON format —
all from examples, not explicit rules.

---

## Few-Shot for Code Style

```
Rewrite functions in a clean, readable style.

Original: def f(x,y): return x*x+y*y
Rewritten:
def sum_of_squares(x: int, y: int) -> int:
    return x**2 + y**2

---
Original: def chk(lst): return len(lst)>0
Rewritten:
def is_not_empty(lst: list) -> bool:
    return len(lst) > 0

---
Original: def calc(a,b,op): return a+b if op=='add' else a-b
Rewritten:
```

---

## Tips for Writing Good Examples

1. **Use diverse examples** — cover edge cases, not just the happy path
2. **Be consistent** — format must be exactly the same across all examples
3. **Order matters** — the last example is closest to the task, so make it relevant
4. **Quality > Quantity** — 3 good examples beat 10 mediocre ones
5. **Include hard cases** — show how to handle tricky inputs

---

## Common Pattern: Classification with Few-Shot

```
Label each support ticket as: BUG / FEATURE_REQUEST / BILLING / GENERAL

Ticket: "The login button doesn't work on Safari"
Label: BUG

Ticket: "Can you add dark mode to the app?"
Label: FEATURE_REQUEST

Ticket: "I was charged twice for my subscription"
Label: BILLING

Ticket: "How do I export my data?"
Label: GENERAL

Ticket: "Images are not loading on the dashboard"
Label:
```

---

## Next Module
[04 — Chain of Thought](04_chain_of_thought.md): How to make AI reason through complex problems step by step.
