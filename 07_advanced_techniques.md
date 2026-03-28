# Module 07 — Advanced Techniques

> Level up: prompt chaining, ReAct, self-critique, and meta-prompting.

---

## 1. Prompt Chaining

**Definition:** Break a complex task into smaller prompts, where the output of one
becomes the input of the next.

Think of it like an assembly line:
```
Prompt 1 → Output 1 → Prompt 2 (uses Output 1) → Output 2 → Prompt 3 ...
```

### Why chain prompts?

- A single prompt can't handle highly complex multi-step tasks well.
- Smaller, focused prompts are more reliable than one giant prompt.
- You can inspect/modify intermediate results.
- Easier to debug when something goes wrong.

### Example: Article Generation Pipeline

```
STEP 1 — Research
Prompt: "List 5 key points about [topic] that would be valuable
         to a software developer audience."
Output: [5 bullet points]

STEP 2 — Outline
Prompt: "Using these key points: [output from step 1]
         Create a structured article outline with intro, 3 sections, conclusion."
Output: [outline]

STEP 3 — Draft
Prompt: "Write a full article based on this outline: [output from step 2]
         Target audience: mid-level developers. Tone: technical but approachable."
Output: [draft article]

STEP 4 — Edit
Prompt: "Edit this article for clarity and conciseness. Cut anything redundant.
         Ensure each section flows naturally into the next: [output from step 3]"
Output: [final article]
```

### Code Pattern for Chaining

```python
def generate_article(topic: str) -> str:
    # Step 1: Research
    key_points = ask_llm(f"List 5 key insights about '{topic}' for developers.")

    # Step 2: Outline
    outline = ask_llm(f"Create an article outline using these points:\n{key_points}")

    # Step 3: Draft
    draft = ask_llm(f"Write a full article based on:\n{outline}")

    # Step 4: Polish
    final = ask_llm(f"Edit for clarity and conciseness:\n{draft}")

    return final
```

---

## 2. ReAct (Reason + Act)

**Definition:** The model reasons about what to do, takes an action (e.g., calls a tool),
observes the result, and repeats until the task is done.

```
Thought → Action → Observation → Thought → Action → Observation → Final Answer
```

### Example Pattern

```
You have access to these tools:
- search(query): Returns top web search results
- calculate(expression): Evaluates a math expression
- get_weather(city): Returns current weather

Solve tasks by thinking step by step, using tools when needed.

Format:
Thought: [your reasoning]
Action: [tool name and input]
Observation: [tool result]
... (repeat as needed)
Answer: [final answer]

Task: What is the current temperature in Tokyo, and what would that be in Fahrenheit?
```

Model response:
```
Thought: I need to get the current temperature in Tokyo, then convert to Fahrenheit.
Action: get_weather("Tokyo")
Observation: {"city": "Tokyo", "temp_celsius": 8, "condition": "cloudy"}

Thought: Now I need to convert 8°C to °F using formula F = (C × 9/5) + 32
Action: calculate("(8 * 9/5) + 32")
Observation: 46.4

Answer: Tokyo is currently 8°C (46.4°F), cloudy.
```

This is the foundation of how AI agents work.

---

## 3. Self-Critique and Refinement

**Definition:** After getting an initial response, ask the AI to critique its own work
and improve it.

### Two-Pass Pattern

```
PASS 1:
"Write a Python function to validate email addresses."

PASS 2:
"Here is the function you wrote: [output]

Review it critically:
1. Does it handle edge cases? (empty string, no @, multiple @, unicode)
2. Is the error message helpful?
3. Is the code readable and well-named?
4. Any security concerns?

Then write an improved version based on your critique."
```

### Three-Pass Pattern (for critical work)

```python
def generate_with_critique(task: str) -> str:
    # First draft
    draft = ask_llm(f"Complete this task: {task}")

    # Self-critique
    critique = ask_llm(f"""
        Here is a draft solution to this task: '{task}'
        Draft: {draft}

        Critique it rigorously. Find:
        - Logical errors or wrong assumptions
        - Missing edge cases
        - Inefficiencies
        - Unclear parts
    """)

    # Improved version
    final = ask_llm(f"""
        Task: {task}
        Original draft: {draft}
        Critique: {critique}

        Write an improved version that addresses all the issues in the critique.
    """)

    return final
```

---

## 4. Meta-Prompting (Ask AI to Write the Prompt)

**Definition:** Ask the AI to generate or improve prompts for you.

### Generate a Prompt

```
I want to use an AI to automatically categorize customer support tickets
into: BUG, FEATURE_REQUEST, BILLING, ACCOUNT, GENERAL.

Write me a high-quality prompt I can use for this task. Include:
- A clear system prompt
- 3 few-shot examples
- Output format specification
```

### Improve a Prompt

```
Here is my current prompt:
"Summarize this text"

Improve this prompt so it:
- Gets more structured output
- Targets a technical audience
- Controls length
- Maintains key technical details
```

### Prompt Debugging

```
This prompt is not giving me what I want:

PROMPT: [your failing prompt]
EXPECTED OUTPUT: [what you wanted]
ACTUAL OUTPUT: [what you got]

Diagnose why the prompt is failing and rewrite it to fix the issues.
```

---

## 5. Tree of Thought (ToT)

**Definition:** Explore multiple reasoning paths simultaneously before converging on
the best answer. Useful for creative or complex problems.

```
Problem: Design a database schema for a ride-sharing app.

Explore 3 different approaches:
APPROACH A: Normalized relational schema
APPROACH B: Denormalized for read performance
APPROACH C: Hybrid with separate read/write models

For each approach:
- Sketch the main tables/collections
- State the main tradeoff
- Rate suitability for scale (1-10)

Then recommend the best approach for 1M daily rides with strong consistency needs.
```

---

## 6. Prompt Decomposition

**Definition:** When a task is ambiguous or large, decompose it before solving.

```
Before solving the following problem, first:
1. List any ambiguities or assumptions you need to clarify.
2. Break the problem into 3-5 sub-problems.
3. State which sub-problem you'll tackle first and why.

Problem: Build a system to detect fraudulent transactions.
```

---

## 7. Analogical Reasoning

Make the AI draw from a known domain to solve in an unknown one:

```
Explain how to design a good REST API, using the analogy of
designing a restaurant menu. Map each API design principle to
a corresponding menu design principle.
```

Or for problem solving:
```
I'm trying to solve [new problem]. Think of a similar, well-known
problem that has an elegant solution. Describe the analogy and
then apply the same solution pattern to my problem.
```

---

## Choosing the Right Technique

| Problem Type | Technique to Use |
|---|---|
| Complex multi-step task | Prompt Chaining |
| Needs external data/tools | ReAct |
| Quality matters, accuracy critical | Self-Critique |
| Need a better prompt | Meta-Prompting |
| Many valid approaches | Tree of Thought |
| Simple tasks | Zero/Few-Shot |
| Reasoning problems | Chain of Thought |

---

## Next Module
[08 — Prompt Engineering for Developers](08_for_developers.md): Code generation, debugging, review, and testing with AI.
