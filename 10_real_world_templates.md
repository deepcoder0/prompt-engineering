# Module 10 — Real-World Prompt Templates

> Copy, paste, and customize. These are battle-tested templates for common tasks.

---

## How to Use This Module

Each template has:
- `[PLACEHOLDER]` — replace with your content
- Customization notes below each template
- Tips on when/how to modify it

---

## TEMPLATE 01: Text Summarization

```
You are a professional summarizer.

Summarize the following [document type] for [target audience].

Requirements:
- Length: [3 bullet points / 1 paragraph / under 150 words]
- Focus on: [key decisions / main arguments / action items]
- Tone: [formal / casual / technical]
- Exclude: [background info / examples / statistics unless critical]

[PASTE TEXT HERE]
```

**Customize:**
- Document type: article / meeting notes / legal document / research paper
- Target audience: executive / developer / customer / student
- Focus: adjusts what the model considers important

---

## TEMPLATE 02: Classification

```
Classify the following [item] into one of these categories:
[CATEGORY_1] | [CATEGORY_2] | [CATEGORY_3] | [CATEGORY_4]

Rules:
- Output ONLY the category name, nothing else.
- If unclear, choose the closest match.
- [Optional: "If it fits multiple, choose the primary one"]

Examples:
Input: "[example 1]" → [CATEGORY]
Input: "[example 2]" → [CATEGORY]

Input to classify:
"[YOUR INPUT]"
```

---

## TEMPLATE 03: Data Extraction to JSON

```
Extract structured information from the text below.
Return ONLY valid JSON matching this exact schema. No explanation.

Schema:
{
  "[field1]": "[type: string/number/array/null]",
  "[field2]": "[type]",
  "[field3]": "[type]"
}

Rules:
- Use null for missing fields.
- [Any special rules, e.g., "dates in YYYY-MM-DD format"]

Text:
[PASTE TEXT HERE]
```

---

## TEMPLATE 04: Code Review

```
You are a senior [language] developer performing a code review.

Review the code below and identify issues in these categories:
[x] Bugs / Logic errors
[x] Security vulnerabilities
[x] Performance problems
[x] Readability / naming / structure
[ ] [Add or remove categories as needed]

For each issue:
- Quote the relevant code
- Explain the problem (1-2 sentences)
- Provide the corrected code or approach

End with: "Overall Assessment: [APPROVE / REQUEST_CHANGES / NEEDS_MAJOR_WORK]"

Code:
[PASTE CODE HERE]
```

---

## TEMPLATE 05: Bug Report Analysis

```
I have a bug. Help me debug it.

Language/Framework: [e.g., Python 3.11 / FastAPI]
What should happen: [expected behavior]
What actually happens: [actual behavior]
Error message: [exact error text, or "no error"]

Code (minimal example):
[PASTE CODE]

Debugging steps I've already tried:
- [step 1]
- [step 2]

Please:
1. Identify the most likely cause.
2. Explain why this causes the observed behavior.
3. Provide the corrected code.
4. Mention any other potential issues you notice.
```

---

## TEMPLATE 06: Unit Test Generation

```
Write unit tests for the function below using [pytest / jest / go test / etc.].

Cover these scenarios:
- Happy path with typical input
- Edge cases: [empty input, None/null, boundary values, large input]
- Error cases: [invalid types, values that should raise exceptions]

Requirements:
- Descriptive test names: test_[function]_[scenario]_[expected_result]
- Use parametrize/data providers for similar cases
- Each test should have a comment explaining what it verifies
- [Mock external dependencies if applicable]

Function to test:
[PASTE FUNCTION]
```

---

## TEMPLATE 07: Documentation Generator

```
Write [docstring / JSDoc / godoc] documentation for the following code.

Format: [Google style / NumPy style / standard]
Include:
- Brief description (1-2 sentences)
- Parameters with types and descriptions
- Return value with type
- Exceptions that can be raised
- One usage example

[PASTE CODE]
```

---

## TEMPLATE 08: SQL Query Writer

```
Write a SQL query for the following request.
Database: [PostgreSQL / MySQL / SQLite]

Tables:
[TABLE_NAME_1]: [column1 (type), column2 (type), ...]
[TABLE_NAME_2]: [column1 (type), column2 (type), ...]

Task: [describe what you need]

Requirements:
- [Index-friendly: avoid full table scans if possible]
- [Handle NULL values appropriately]
- [Include comments for complex parts]
```

---

## TEMPLATE 09: API Design

```
Design a REST API for [system/feature].

Requirements:
- [Requirement 1]
- [Requirement 2]

Please provide:
1. Resource list (nouns, not verbs)
2. Endpoints table: Method | Path | Description | Request Body | Response
3. Status codes used and when
4. Authentication approach
5. Pagination strategy (if applicable)
6. One example request/response pair for the most complex endpoint
```

---

## TEMPLATE 10: Meeting Notes → Action Items

```
You are an assistant that processes meeting notes.

Extract from the notes below:
1. KEY DECISIONS: What was decided? (bullet list)
2. ACTION ITEMS: Who does what by when? Format: "[Person] → [task] → [deadline]"
3. OPEN QUESTIONS: What needs follow-up?
4. SUMMARY: 2-sentence meeting summary.

Meeting Notes:
[PASTE NOTES]
```

---

## TEMPLATE 11: Email Drafting

```
Write a professional email.

Context: [who you are, company, situation]
Recipient: [who they are and your relationship]
Purpose: [what you want from this email]
Tone: [formal / friendly-professional / urgent]
Key points to include:
- [point 1]
- [point 2]

Constraints:
- Keep under [X] words
- [Add/avoid specific phrases]
- [Call to action at the end: yes/no]
```

---

## TEMPLATE 12: Tech Concept Explainer

```
Explain [CONCEPT] to me.

My background: [complete beginner / I know X but not Y / intermediate developer]
Preferred style: [analogy first / code example first / definition first]

Structure your explanation as:
1. One-sentence definition
2. Real-world analogy
3. Technical explanation
4. Code example (if applicable)
5. When to use it vs. alternatives
6. Common mistakes/misconceptions

Keep total length under 400 words.
```

---

## TEMPLATE 13: Performance Review / Feedback

```
Write constructive performance feedback for an employee.

Role: [job title]
Period: [timeframe]
Strengths to highlight:
- [strength 1 + specific example]
- [strength 2 + specific example]

Areas for improvement:
- [area 1 + specific suggestion]
- [area 2 + specific suggestion]

Tone: [encouraging and direct / formal / developmental]
Format: [narrative paragraph / bullet points / structured sections]
Length: [short (150 words) / medium (300 words)]
```

---

## TEMPLATE 14: Competitive Analysis

```
Compare [PRODUCT/TECH A] vs [PRODUCT/TECH B] for my specific use case.

My use case: [describe your project/needs]
My constraints: [team size, budget, existing stack, etc.]

Provide:
1. Comparison table: [Feature/Criteria | A | B]
   Include: [performance, cost, learning curve, community, scalability, [custom]]
2. When to choose A
3. When to choose B
4. My recommendation given my use case + reasoning
```

---

## TEMPLATE 15: System Design Prompt

```
Design a high-level system architecture for [SYSTEM].

Requirements:
- Scale: [users, requests/sec, data volume]
- Key features: [feature 1, 2, 3]
- Constraints: [budget, team size, existing tech]

Provide:
1. High-level component diagram (text/ASCII)
2. Technology choices for each component + reasoning
3. Data flow for the main use case
4. Scalability considerations
5. Top 3 failure points and how to handle them

Keep the design practical for a [startup / small team / enterprise] context.
```

---

## Quick Customization Guide

| You want | Add to prompt |
|----------|--------------|
| Shorter output | "Keep under [N] words/lines" |
| More detail | "Elaborate on each point" |
| Different format | "Respond as [JSON/table/bullet list]" |
| Step-by-step | "Think through this step by step" |
| No caveats | "Be direct. Skip disclaimers." |
| Cite sources | "Cite which part of the context you used" |
| Alternatives | "Also suggest 2 alternative approaches" |

---

## Next Module
[11 — Common Mistakes](11_common_mistakes.md): What NOT to do — the most expensive prompt engineering errors.
