# Module 06 — Output Formatting

> Getting the right answer in the wrong format is half a failure. Control the output.

---

## Why Output Formatting Matters

If you're building an application, you need **consistent, parseable output**.
If you're using AI for work, you need **readable, structured responses**.

Without format control:
```
You: "What are the pros and cons of React vs Vue?"

AI: "Sure! React and Vue are both great frameworks. React, developed by
Facebook, has a large ecosystem... [800 word essay]"
→ Not useful for a quick comparison.
```

With format control:
```
You: "Compare React vs Vue. Use a markdown table with columns:
     Criteria, React, Vue. Cover: learning curve, ecosystem, performance,
     community, corporate backing."

AI:
| Criteria           | React          | Vue            |
|--------------------|----------------|----------------|
| Learning Curve     | Moderate       | Gentle         |
| Ecosystem          | Very large     | Growing        |
| Performance        | Excellent      | Excellent      |
| Community          | Massive        | Large          |
| Corporate Backing  | Meta           | Community      |
→ Immediately usable.
```

---

## Technique 1: JSON Output

Essential for developers integrating AI into applications.

### Basic JSON Request

```
Extract the following information from this job posting and return ONLY
valid JSON. No explanation, no markdown, just the JSON object.

Schema:
{
  "title": string,
  "company": string,
  "location": string,
  "salary_range": string or null,
  "required_skills": array of strings,
  "experience_years": number or null
}

Job Posting:
"Senior Python Developer at DataCorp in New York. 5+ years required.
Skills: Python, Django, PostgreSQL, AWS. Salary: $130k-$160k"
```

Output:
```json
{
  "title": "Senior Python Developer",
  "company": "DataCorp",
  "location": "New York",
  "salary_range": "$130k-$160k",
  "required_skills": ["Python", "Django", "PostgreSQL", "AWS"],
  "experience_years": 5
}
```

### Pro Tip: Use XML tags to separate instructions from data

```
Extract user info from the text below and return as JSON.

<instructions>
Return ONLY a JSON object. No markdown fences, no explanation.
If a field is not found, use null.
Schema: {"name": str, "email": str, "phone": str}
</instructions>

<text>
Hi, I'm John Smith. You can reach me at john@email.com or 555-1234.
</text>
```

---

## Technique 2: Markdown Formatting

Perfect for documentation, reports, and readable outputs.

```
Write a technical overview of Redis for a developer onboarding document.

Requirements:
- Use H2 (##) for main sections
- Use bullet points for lists
- Use code blocks (```) for any commands or code
- Include sections: What is Redis, Key Data Structures, Common Use Cases,
  Basic Commands, When NOT to use Redis
- Keep total length under 500 words
```

---

## Technique 3: Structured Templates

Define a template, tell the AI to fill it in:

```
Fill in this incident report template based on the description I give.
Return ONLY the filled template, nothing else.

TEMPLATE:
---
INCIDENT REPORT
Date: [DATE]
Severity: [LOW/MEDIUM/HIGH/CRITICAL]
Affected System: [SYSTEM NAME]
Summary: [1 sentence]
Impact: [Who/what was affected]
Root Cause: [Technical cause]
Resolution: [What was done to fix it]
Prevention: [How to prevent recurrence]
---

INCIDENT DESCRIPTION:
On March 5, 2026, our payment service went down for 45 minutes due to a
database connection pool exhaustion. About 2,000 users could not complete
checkout. The issue was caused by a slow query that wasn't using an index,
which consumed all available connections. We fixed it by adding an index
and restarting the service. We'll add query performance monitoring going forward.
```

---

## Technique 4: Numbered Lists and Bullet Points

```
Give me a checklist for deploying a Python web app to production.

Format:
- Use numbered steps (not bullets) for sequential actions
- Add a [CMD] prefix for any terminal commands
- Add a [VERIFY] prefix for verification steps
- Group under headers: Pre-deploy, Deploy, Post-deploy
```

---

## Technique 5: Comparison Tables

```
Compare these 5 Python web frameworks: Django, FastAPI, Flask, Tornado, Starlette.

Create a markdown table. Columns:
Framework | Type | Best For | Performance | Learning Curve | Community Size

Keep each cell brief (max 5 words).
```

---

## Technique 6: Custom Delimiters

When you're parsing output programmatically, use clear delimiters:

```
Analyze each code snippet below. For each one, provide:
START_ANALYSIS
language: [detected language]
issues: [comma-separated list of issues]
severity: [LOW/MEDIUM/HIGH]
fix: [one-line description of main fix needed]
END_ANALYSIS

Snippet 1: [code]
Snippet 2: [code]
```

This makes it easy to split and parse with Python's `split("START_ANALYSIS")`.

---

## Technique 7: Forcing Strict Output

When the model keeps adding unwanted text:

```
Return ONLY the answer. No explanation. No "Here is the answer:".
No markdown. Just the raw value.

Question: What is the ISO code for Japan?
```

Or, even stronger:
```
Your response MUST be exactly one word. Nothing else.
Classify the sentiment: "I love this product!"
```

---

## Real-World Developer Pattern: API Response

```python
def extract_entities(text: str) -> dict:
    prompt = f"""
    Extract entities from the text. Return ONLY valid JSON matching this schema:
    {{
        "people": ["list of person names"],
        "organizations": ["list of org names"],
        "locations": ["list of place names"],
        "dates": ["list of dates mentioned"]
    }}

    Text: {text}
    """

    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=500,
        messages=[{"role": "user", "content": prompt}]
    )

    import json
    return json.loads(response.content[0].text)
```

---

## Format Troubleshooting

| Problem | Solution |
|---------|---------|
| Model adds intro text | Add "Return ONLY..." or "No preamble." |
| JSON is invalid | Add "Ensure the JSON is valid and parseable." |
| Response too long | Add "Keep response under [N] words/lines." |
| Wrong structure | Provide exact schema or filled example |
| Inconsistent format | Use few-shot with 2-3 format examples |

---

## Next Module
[07 — Advanced Techniques](07_advanced_techniques.md): Prompt chaining, ReAct, meta-prompting, and more.
