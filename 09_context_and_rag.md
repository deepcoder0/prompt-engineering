# Module 09 — Context Management and RAG

> How to feed the AI the right information at the right time.

---

## The Context Window Problem

Every LLM has a **context window** — the maximum amount of text it can process at once
(prompt + conversation history + response).

```
Claude Sonnet 4.6:  ~200,000 tokens  (~150,000 words)
GPT-4o:             ~128,000 tokens  (~96,000 words)
```

This seems huge, but in practice:
- Large codebases have millions of tokens.
- Documents like books or legal contracts exceed the limit.
- API costs scale with tokens — stuffing everything is expensive.

**The skill:** Give the model exactly the right context — not too much, not too little.

---

## Context Window Do's and Don'ts

### DO: Include relevant context
```
GOOD:
"Here is the error I'm seeing: [error]
Here is the relevant function: [30-line function]
Here is the model it uses: [model class]"

BAD:
"Here is my entire codebase: [10,000 lines]"
→ Buries the relevant code, costs more, may confuse the model.
```

### DO: Put the most important content at the beginning or end
Research shows LLMs perform best when key information is at the **start or end**
of the context, not buried in the middle ("lost in the middle" problem).

```
GOOD structure:
[Instruction]
[Most relevant context]
[Other supporting context]
[Instruction repeated for long prompts]
```

### DON'T: Repeat irrelevant history
In multi-turn conversations, summarize old exchanges instead of keeping raw history:

```python
# Instead of keeping every message:
messages = [all 50 previous messages]  # expensive

# Summarize old context:
summary = "We established: 1) Using PostgreSQL 2) FastAPI framework 3) Auth via JWT"
messages = [{"role": "system", "content": summary}, latest_3_messages]
```

---

## What is RAG?

**RAG = Retrieval Augmented Generation**

The idea: Instead of expecting the AI to "know" everything from training,
you **retrieve relevant documents** and feed them into the prompt.

```
Without RAG:
User: "What does clause 4.2 of our contract say?"
AI: "I don't have access to your contract." (or hallucinates!)

With RAG:
1. User asks question.
2. System retrieves clause 4.2 from the contract database.
3. Retrieved text is injected into the prompt.
4. AI answers based on the actual text.
→ Accurate, grounded answer.
```

---

## RAG Architecture (Conceptual)

```
┌──────────────┐     ┌──────────────────┐     ┌────────────────┐
│  Documents   │────>│  Chunking &      │────>│  Vector Store  │
│  (PDFs, docs │     │  Embedding       │     │  (Pinecone,    │
│   code, etc) │     │  (text → vector) │     │   Chroma, etc) │
└──────────────┘     └──────────────────┘     └────────────────┘
                                                       │
User Query ─────────────────────────────────>  Similarity Search
                                                       │
                                               Top K relevant chunks
                                                       │
                                               ┌───────────────┐
                                               │  LLM Prompt   │
                                               │  Context +    │
                                               │  Retrieved    │
                                               │  chunks       │
                                               └───────────────┘
                                                       │
                                                  Answer grounded
                                                  in your data
```

---

## RAG Prompt Pattern

When you have retrieved documents, structure the prompt like this:

```
You are a helpful assistant. Answer the user's question using ONLY
the information provided in the context below.

If the answer is not in the context, say: "I don't have enough
information to answer this based on the provided documents."

Do NOT use any outside knowledge.

---
CONTEXT:
[Document 1 - retrieved chunk]
Source: company_handbook.pdf, page 12

[Document 2 - retrieved chunk]
Source: policy_update_2025.pdf, page 3
---

USER QUESTION: [user's question]
```

Why this works:
- Grounds the model to your data (reduces hallucination)
- Forces citations
- Explicitly handles the "don't know" case

---

## Chunking Strategy (For Building RAG Systems)

When splitting documents into chunks for a vector database:

| Strategy | Best For | Chunk Size |
|----------|----------|------------|
| Fixed size | General text | 256-512 tokens |
| Sentence-based | Q&A, search | 1-5 sentences |
| Paragraph-based | Narrative text | 1-3 paragraphs |
| Semantic | Complex docs | Variable |
| By section (headers) | Manuals, docs | 1 section |

**Overlap:** Add 10-20% overlap between chunks to avoid cutting off context.

```python
def chunk_text(text: str, chunk_size: int = 500, overlap: int = 50) -> list[str]:
    words = text.split()
    chunks = []
    start = 0
    while start < len(words):
        end = start + chunk_size
        chunk = " ".join(words[start:end])
        chunks.append(chunk)
        start = end - overlap  # overlap for context continuity
    return chunks
```

---

## Context Injection Patterns

### Pattern 1: Document Q&A

```python
def answer_from_docs(question: str, retrieved_chunks: list[str]) -> str:
    context = "\n\n".join(f"[Chunk {i+1}]: {chunk}"
                          for i, chunk in enumerate(retrieved_chunks))

    prompt = f"""Answer the question using only the context provided.
If not found in context, say "Not found in provided documents."

CONTEXT:
{context}

QUESTION: {question}
ANSWER:"""

    return ask_llm(prompt)
```

### Pattern 2: Conversational RAG

```python
def chat_with_docs(conversation_history: list, new_message: str, retrieved_docs: list) -> str:
    system = """You are a document assistant. Answer questions based on
    the provided documents. Always cite which document your answer comes from."""

    # Inject retrieved docs as context
    context_message = {
        "role": "user",
        "content": f"Relevant documents for this question:\n{format_docs(retrieved_docs)}"
    }

    messages = conversation_history + [context_message,
                                        {"role": "user", "content": new_message}]
    return ask_llm(system=system, messages=messages)
```

---

## Managing Long Conversations

### Summarization Strategy

When conversation history gets long, summarize it:

```python
SUMMARIZE_PROMPT = """
Summarize this conversation into key decisions, facts established, and
open questions. Be concise. This summary will replace the full history.

Conversation:
{history}
"""

def trim_history(messages: list, max_tokens: int = 3000) -> list:
    if count_tokens(messages) > max_tokens:
        old_messages = messages[:-4]  # keep last 4 messages intact
        summary = ask_llm(SUMMARIZE_PROMPT.format(history=format(old_messages)))
        return [{"role": "system", "content": f"Previous context: {summary}"}] + messages[-4:]
    return messages
```

---

## Key Principles

1. **Don't stuff everything** — relevance > volume. Find the right context.
2. **Ground your prompts** — for factual tasks, always provide the source text.
3. **Handle "don't know"** — explicitly tell the model to admit when it lacks info.
4. **Cite sources** — ask the model to cite which part of the context it used.
5. **Chunk with overlap** — don't lose context at chunk boundaries.

---

## Next Module
[10 — Real-World Templates](10_real_world_templates.md): Copy-paste ready prompts for common tasks.
