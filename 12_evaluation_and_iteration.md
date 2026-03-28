# Module 12 — Evaluation and Iteration

> A prompt is never "done". The best prompt engineers test, measure, and improve constantly.

---

## Why Evaluation Matters

Writing a prompt that works once isn't enough.
You need prompts that work:
- **Consistently** — same quality every run
- **Reliably** — on edge cases and unexpected inputs
- **At scale** — when used by real users with diverse inputs

---

## The Prompt Lifecycle

```
Write → Test → Evaluate → Identify Failures → Improve → Repeat
  ↑                                                         │
  └─────────────────────────────────────────────────────────┘
```

---

## Step 1: Build a Test Set

Create a set of test inputs that cover:

| Category | Example |
|----------|---------|
| Happy path | Typical, clean input |
| Edge cases | Empty, very short, very long |
| Tricky inputs | Ambiguous, off-topic, adversarial |
| Domain variations | Different styles, formats, topics |
| Real failures | Inputs that broke previous versions |

```python
# Example test set for a sentiment classifier prompt
test_cases = [
    # (input, expected_output)
    ("I love this product!", "positive"),
    ("Terrible experience, never again.", "negative"),
    ("It's okay, nothing special.", "neutral"),
    ("The product is great but shipping was slow.", "mixed"),  # edge case
    ("", "error"),                                              # empty input
    ("REFUND NOW!!!", "negative"),                             # caps/aggressive
    ("5 stars", "positive"),                                   # no full sentence
]
```

---

## Step 2: Define Evaluation Criteria

What does "good output" mean for your task?

| Task | Evaluation Criteria |
|------|---------------------|
| Classification | Accuracy, precision, recall |
| Summarization | Coverage of key points, brevity, no hallucination |
| Code generation | Passes tests, no bugs, follows style guide |
| Data extraction | All fields present, correct types, no made-up data |
| Q&A | Answers the actual question, cites source, admits uncertainty |

---

## Step 3: Evaluate — LLM as Judge

A powerful technique: use another LLM call to evaluate the output.

```python
EVALUATION_PROMPT = """
You are evaluating an AI response. Score it on each criterion from 1-5.

TASK: {task}
EXPECTED BEHAVIOR: {expected}
ACTUAL RESPONSE: {actual_response}

Score each criterion:
1. ACCURACY (1-5): Is the information correct?
2. FORMAT (1-5): Does it follow the requested format?
3. COMPLETENESS (1-5): Does it cover all required points?
4. CONCISENESS (1-5): Is it appropriately brief, not padded?

Return ONLY JSON:
{{"accuracy": N, "format": N, "completeness": N, "conciseness": N, "overall": N, "notes": "..."}}
"""

def evaluate_response(task, expected, actual_response):
    prompt = EVALUATION_PROMPT.format(
        task=task,
        expected=expected,
        actual_response=actual_response
    )
    result = ask_llm(prompt)
    return json.loads(result)
```

---

## Step 4: A/B Testing Prompts

When you have two competing prompts, test them head to head:

```python
def ab_test(prompt_a: str, prompt_b: str, test_inputs: list, n_runs: int = 3):
    """Run both prompts on all test inputs multiple times."""
    results = {"A": [], "B": []}

    for test_input in test_inputs:
        for _ in range(n_runs):
            output_a = ask_llm(prompt_a.format(input=test_input))
            output_b = ask_llm(prompt_b.format(input=test_input))

            score_a = evaluate_response(test_input, output_a)
            score_b = evaluate_response(test_input, output_b)

            results["A"].append(score_a["overall"])
            results["B"].append(score_b["overall"])

    avg_a = sum(results["A"]) / len(results["A"])
    avg_b = sum(results["B"]) / len(results["B"])

    winner = "A" if avg_a > avg_b else "B"
    print(f"Prompt A avg: {avg_a:.2f} | Prompt B avg: {avg_b:.2f} | Winner: {winner}")
```

---

## Step 5: Failure Analysis

When your prompt fails, categorize the failure:

| Failure Type | Cause | Fix |
|---|---|---|
| Wrong format | No format instruction | Add format spec |
| Too long/short | No length constraint | Add word limit |
| Off-topic | Weak instruction | Strengthen instruction + negative constraints |
| Missing info | Insufficient context | Add more context |
| Hallucination | No grounding | Provide source text, add "only use provided info" |
| Inconsistent | Temperature too high | Lower temperature or add examples |
| Ignores constraints | Conflicting instructions | Simplify, remove conflicts |

---

## Step 6: Versioning Your Prompts

Treat prompts like code. Version control them.

### Simple Version File

```python
# prompts/sentiment_classifier.py

SENTIMENT_V1 = """
Classify the sentiment: positive, negative, or neutral.
Text: {text}
"""

SENTIMENT_V2 = """
Classify the sentiment of the following text.
Return ONLY one word: positive, negative, neutral, or mixed.

Text: {text}
"""

SENTIMENT_V3 = """
You are a sentiment analysis expert.
Classify the sentiment of the text below.

Rules:
- Return ONLY one of: positive | negative | neutral | mixed
- mixed = has both positive and negative elements
- No explanation, just the label

Text: {text}
Sentiment:
"""

CURRENT = SENTIMENT_V3
```

### Track Changes

```
v1 → v2: Added "mixed" category, specified output format
v2 → v3: Added role, added rules section, added label prompt ("Sentiment:")
         Reason: v2 was sometimes returning explanations despite format instruction
```

---

## Step 7: Building a Prompt Library

As a team or solo developer, maintain a shared prompt library:

```
prompts/
├── classification/
│   ├── sentiment.py
│   ├── intent_detection.py
│   └── topic_classifier.py
├── extraction/
│   ├── entity_extraction.py
│   └── invoice_parser.py
├── generation/
│   ├── email_drafts.py
│   └── commit_messages.py
└── code/
    ├── code_review.py
    ├── test_generation.py
    └── bug_analysis.py
```

Each file should contain:
- The prompt template
- Version history
- Test cases
- Known failure modes

---

## Quick Iteration Checklist

When a prompt isn't working:

```
1. What specifically is wrong?
   → Too long? Wrong format? Missing info? Incorrect? Inconsistent?

2. Is the instruction clear to a human?
   → If a human would misunderstand it, the AI will too.

3. Do I need an example?
   → If description isn't enough, add a few-shot example.

4. Are there conflicting instructions?
   → "Be concise" + "Be thorough" = confusion.

5. Is the context sufficient?
   → Would the AI need more background to answer correctly?

6. Is the output format specified?
   → Always specify exactly what format you expect.

7. Does temperature make sense?
   → Factual tasks: low (0.0-0.3). Creative: higher (0.7-1.0).
```

---

## Summary: The 5 Principles of Good Prompt Engineering

1. **Clarity over cleverness** — Simple, explicit instructions beat clever tricks.
2. **Specificity over generality** — The more specific, the more predictable.
3. **Examples over descriptions** — Showing beats telling.
4. **Iteration over perfection** — Ship the first version, improve based on real failures.
5. **Test before trusting** — Every prompt needs a test set, especially in production.

---

## You've Completed the Course!

Here's your learning path summary:

| Module | Key Takeaway |
|--------|-------------|
| 01 Foundations | LLMs are autocomplete. Context = better output. |
| 02 Anatomy | Every prompt: Role + Context + Instruction + Format |
| 03 Core Techniques | Zero/few-shot: more examples = more reliable output |
| 04 Chain of Thought | "Step by step" = better reasoning |
| 05 Roles & System | System prompts set behavior for the whole session |
| 06 Output Formatting | Always specify format. JSON, tables, lists. |
| 07 Advanced | Chain prompts. ReAct. Self-critique. Meta-prompting. |
| 08 For Developers | Specific templates for code, debug, review, test |
| 09 Context & RAG | Right context > more context. Ground your prompts. |
| 10 Templates | Copy-paste prompts for 15 common tasks |
| 11 Mistakes | Vague, unformatted, untested prompts fail. |
| 12 Evaluation | Test → Fail → Analyze → Fix → Version → Repeat |

**Next Steps:**
- Practice with the templates in Module 10
- Pick one real problem you have and craft a prompt for it
- Build your own prompt library as you create prompts that work
