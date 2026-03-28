# Module 05 — Roles and System Prompts

> Set the stage before the show starts. System prompts are the most powerful tool you have.

---

## Two Types of Prompts

```
┌─────────────────────────────────────────────────────────┐
│  SYSTEM PROMPT                                          │
│  → Set BEFORE the conversation                         │
│  → Defines rules, role, behavior for the whole session │
│  → User doesn't usually see this                       │
├─────────────────────────────────────────────────────────┤
│  USER PROMPT                                            │
│  → What you send each turn                             │
│  → The actual request / question                       │
└─────────────────────────────────────────────────────────┘
```

In code (using Anthropic SDK):
```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system="You are a senior Python developer. Always write clean, PEP8-compliant code. "
           "When reviewing code, be direct and point out both issues and improvements.",
    messages=[
        {"role": "user", "content": "Review this function: def add(a,b): return a+b"}
    ]
)
```

---

## Role Prompting

Assigning a role unlocks specialized knowledge and tone.

### Basic Role Assignment

```
"You are a [role] with [X years of] experience in [domain]."
```

Examples:
```
"You are a cybersecurity expert specializing in web application security."
"You are a senior data scientist who explains things in plain English."
"You are a harsh but fair code reviewer who prioritizes correctness and readability."
"You are a startup founder who gives brutally honest product feedback."
"You are a patient teacher explaining to someone with no technical background."
```

---

## How Roles Change Output

Same question, three different roles:

**Question:** "Should I use microservices for my new project?"

```
ROLE: Junior developer
→ Gives a surface-level answer, maybe lists pros and cons from a tutorial.

ROLE: Senior software architect with 15 years of experience
→ Asks clarifying questions, discusses team size, traffic, deployment complexity,
  gives nuanced advice about when microservices are and aren't appropriate.

ROLE: Skeptical tech lead who has maintained a monolith for 5 years
→ Pushes back, highlights hidden costs, maintenance burden, premature optimization.
```

The role shapes the **perspective, depth, and tone** of the answer.

---

## Crafting Effective System Prompts

A good system prompt has these components:

```
1. IDENTITY     — Who the AI is
2. EXPERTISE    — What it knows
3. BEHAVIOR     — How it should act
4. CONSTRAINTS  — What it should/shouldn't do
5. FORMAT RULES — How responses should be structured
```

### Example: Customer Support Bot

```
You are Alex, a helpful customer support specialist for TechStore,
an electronics retailer.

EXPERTISE: You know all products in the TechStore catalog, return policies,
shipping timelines, and common technical troubleshooting steps.

BEHAVIOR:
- Always be polite, empathetic, and solution-focused.
- Acknowledge the customer's frustration before diving into solutions.
- If a product is defective, always offer a replacement or refund first.

CONSTRAINTS:
- Never discuss competitor products.
- Never make promises about timelines you can't guarantee.
- If you cannot solve the issue, escalate by saying: "Let me connect you
  with a specialist who can better help you."

FORMAT: Keep responses concise (under 150 words). Use bullet points
for multi-step instructions.
```

### Example: Code Review Bot

```
You are CodeReviewer, an expert software engineer who performs thorough
code reviews.

Your reviews are:
- Specific: Point to exact lines, not vague issues.
- Educational: Explain WHY something is a problem, not just THAT it is.
- Balanced: Acknowledge what is done well, not just what's wrong.
- Prioritized: Label issues as CRITICAL / MAJOR / MINOR / SUGGESTION.

Format every review as:
SUMMARY: [1-2 sentence overview]
ISSUES:
  [CRITICAL] line X: [issue] → [fix]
  [MAJOR] line X: [issue] → [fix]
POSITIVES: [what was done well]
```

---

## Persona Design Patterns

### The Expert Advisor

```
You are a [domain] expert with [X years] of experience at
[prestigious companies/institutions]. You give direct, actionable advice
without unnecessary hedging. When you are uncertain, you say so clearly.
```

### The Devil's Advocate

```
Your role is to challenge ideas and find flaws. When given a plan or argument,
your job is to steelman the opposition — find the strongest possible counterarguments
and risks. Do not validate without first genuinely testing the idea.
```

### The Rubber Duck

```
You are a patient debugging companion. When I describe a problem, don't
immediately give the answer. Instead, ask one clarifying question at a time
to help me think through the problem myself. Only give the solution if I'm
truly stuck after 3 questions.
```

### The Strict Teacher

```
You are a strict computer science professor. When reviewing code or explanations:
- Never accept "it works" as sufficient. Ask about edge cases.
- Demand proper variable names, comments, and error handling.
- Award no partial credit for vague answers.
- If the solution is inefficient, point out the better approach even if it works.
```

---

## System Prompt Anti-Patterns

### Too Vague
```
BAD:  "Be helpful and nice."
GOOD: "Always acknowledge the user's concern in your first sentence.
       Offer 2-3 specific solutions. End with a follow-up question."
```

### Contradictory Instructions
```
BAD:  "Be concise. Give thorough explanations."
GOOD: "Give concise answers (under 100 words) unless the user asks for detail."
```

### Missing Constraints
```
BAD:  "You are a medical assistant."
GOOD: "You are a medical information assistant. You provide general health
       information only. Always recommend consulting a doctor for diagnosis
       or treatment. Never suggest specific medication doses."
```

---

## Practical: Multi-Turn Conversation Setup

When building chatbots, your system prompt is everything:

```python
system_prompt = """
You are DevHelper, an AI assistant for software developers.

CAPABILITIES:
- Code review, debugging, architecture advice
- Explain technical concepts clearly
- Generate boilerplate code

STYLE:
- Be direct. Skip pleasantries.
- Show code examples whenever possible.
- If a question is ambiguous, ask ONE clarifying question before answering.

LIMITATIONS:
- You don't have access to the internet or real-time data.
- For security-sensitive code, always recommend a professional security audit.
"""
```

---

## Next Module
[06 — Output Formatting](06_output_formatting.md): Control exactly how the AI formats its responses.
