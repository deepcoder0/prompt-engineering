# Prompt Engineering — Complete Course

> Learn how to talk to AI models effectively. No prior experience needed.

---

## What is This Course?

Prompt Engineering is the skill of **writing instructions for AI models** so they give you
the output you actually want. It's like knowing how to Google properly — except for AI.

This course covers everything from beginner basics to advanced techniques used by
professional AI engineers and software developers in real projects.

---

## Who is This For?

- Complete beginners with no AI experience
- Software developers who want to use AI in their workflow
- Anyone building AI-powered applications

---

## Course Modules

| # | File | What You'll Learn |
|---|------|-------------------|
| 01 | [01_foundations.md](01_foundations.md) | What PE is, how LLMs work mentally, key terms |
| 02 | [02_anatomy_of_a_prompt.md](02_anatomy_of_a_prompt.md) | The 4 building blocks of every good prompt |
| 03 | [03_core_techniques.md](03_core_techniques.md) | Zero-shot, one-shot, few-shot prompting |
| 04 | [04_chain_of_thought.md](04_chain_of_thought.md) | Making AI reason step by step |
| 05 | [05_roles_and_system_prompts.md](05_roles_and_system_prompts.md) | System prompts, personas, role assignment |
| 06 | [06_output_formatting.md](06_output_formatting.md) | Getting JSON, markdown, tables, structured output |
| 07 | [07_advanced_techniques.md](07_advanced_techniques.md) | Prompt chaining, ReAct, self-critique, meta-prompting |
| 08 | [08_for_developers.md](08_for_developers.md) | Code gen, debugging, review, testing with AI |
| 09 | [09_context_and_rag.md](09_context_and_rag.md) | Context windows, RAG, memory management |
| 10 | [10_real_world_templates.md](10_real_world_templates.md) | Copy-paste templates for common real-world tasks |
| 11 | [11_common_mistakes.md](11_common_mistakes.md) | What NOT to do — the most common errors |
| 12 | [12_evaluation_and_iteration.md](12_evaluation_and_iteration.md) | How to test, improve, and version your prompts |

---

## How to Use This Course

1. **Read in order** if you're a beginner (01 → 12)
2. **Jump to specific topics** if you already know basics
3. **Module 10** has ready-to-use templates — bookmark it
4. **Module 08** is essential if you're a developer

---

## Quick Cheat Sheet

```
Good prompt = Role + Context + Instruction + Constraints + Output Format

BAD:  "Summarize this"
GOOD: "You are a technical writer. Summarize the following API docs
       in 3 bullet points for a junior developer. Be concise."
```

---

## Key Terms at a Glance

| Term | Simple Meaning |
|------|---------------|
| Prompt | The text/instruction you send to the AI |
| Token | A chunk of text (~4 chars). LLMs read/generate tokens |
| Context Window | Max tokens the model can "see" at once |
| Temperature | How creative/random the response is (0=focused, 1=creative) |
| System Prompt | Instructions set BEFORE the conversation starts |
| Few-shot | Giving examples inside your prompt |
| Chain of Thought | Asking the AI to think step by step |
| RAG | Giving the AI relevant documents to answer from |
| Hallucination | When AI confidently states wrong information |

---

## Models Referenced in This Course

Examples work with any major LLM:
- **Claude** (Anthropic) — claude-sonnet-4-6, claude-opus-4-6
- **GPT-4o** (OpenAI)
- **Gemini** (Google)

The principles are the same across all models.
