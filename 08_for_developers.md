# Module 08 — Prompt Engineering for Software Developers

> The most practical module. Use these daily in your dev workflow.

---

## Overview

As a developer, you'll use AI for:
1. Writing code from scratch
2. Debugging errors
3. Code review
4. Writing tests
5. Writing documentation
6. Understanding unfamiliar code
7. Refactoring

Each task needs a different prompt structure.

---

## 1. Code Generation Prompts

### Template

```
Language: [Python/JavaScript/etc.]
Task: [what the function/class should do]
Input: [what parameters it takes and their types]
Output: [what it should return]
Constraints: [edge cases to handle, libraries to use/avoid, performance needs]
Style: [PEP8, use type hints, include docstring, etc.]
```

### Example: Simple Function

```
Language: Python
Task: Write a function that parses a CSV string and returns a list of dicts.
Input: csv_string (str) - a multi-line CSV string with headers in the first row
Output: list of dicts, where keys are column headers
Constraints:
  - Handle empty strings (return empty list)
  - Handle quoted fields that contain commas
  - Raise ValueError if CSV is malformed
Style: Type hints, docstring, PEP8 compliant. No external libraries.
```

### Example: Class/Module

```
Write a Python class for a rate limiter with these specs:

Purpose: Limit API calls to N requests per time window.
Algorithm: Token bucket (not sliding window).
Interface:
  - __init__(max_requests: int, window_seconds: int)
  - allow_request() -> bool  (returns True if allowed, False if rate limited)
  - get_remaining() -> int   (how many requests left in current window)

Requirements:
  - Thread-safe
  - No external dependencies
  - Include usage example in docstring
```

---

## 2. Debugging Prompts

### Template: Bug Report

```
Language/Framework: [tech stack]
Expected behavior: [what should happen]
Actual behavior: [what is happening]
Error message: [exact error, if any]
Code: [minimal reproducible snippet]
What I've tried: [debugging steps already taken]
```

### Example

```
Language: Python 3.11
Framework: FastAPI

Expected: POST /users returns 201 with the created user object
Actual: Returns 422 Unprocessable Entity

Error:
{
  "detail": [{"loc": ["body", "email"], "msg": "field required", "type": "value_error.missing"}]
}

My Pydantic model:
class UserCreate(BaseModel):
    username: str
    email: EmailStr
    password: str

My endpoint:
@app.post("/users", status_code=201)
async def create_user(user: UserCreate):
    return user

My test request (curl):
curl -X POST "http://localhost:8000/users" \
  -H "Content-Type: application/json" \
  -d '{"username": "john", "Email": "john@example.com", "password": "secret"}'

What I've tried: Checked the Pydantic model fields, they look correct to me.
```

Notice: The bug is `"Email"` (capital E) in the curl vs `email` in the model.
A good prompt helps the AI spot this instantly.

### Quick Debug Prompt

```
This function has a bug. Trace through it with input [X] and find
where the output diverges from expected.

Expected output for input [3, [1,2,3]]: [your expected]
Actual output: [what you got]

def function_name(n, lst):
    [your code]
```

---

## 3. Code Review Prompts

### Thorough Review

```
Review the following [language] code. I care about:
1. CORRECTNESS: Logic errors, off-by-one, edge cases not handled
2. SECURITY: SQL injection, XSS, insecure deserialization, hardcoded secrets
3. PERFORMANCE: Unnecessary loops, N+1 queries, memory leaks
4. READABILITY: Naming, complexity, missing comments for non-obvious logic

For each issue:
- Quote the problematic line(s)
- Explain WHY it's a problem
- Provide the corrected code

[paste your code]
```

### Security-Focused Review

```
You are a security engineer. Review this code ONLY for security vulnerabilities.
Prioritize by severity (Critical > High > Medium > Low).

For each finding:
SEVERITY: [level]
VULNERABILITY TYPE: [e.g., SQL Injection, Path Traversal]
LINE: [line number]
ISSUE: [what the vulnerability is]
EXPLOIT: [how it could be abused]
FIX: [corrected code]

[paste your code]
```

---

## 4. Test Generation Prompts

### Unit Tests

```
Write comprehensive unit tests for this function using pytest.

Cover:
- Happy path (normal input)
- Edge cases: empty input, None input, boundary values
- Error cases: invalid types, values that should raise exceptions

For each test:
- Use descriptive test names (test_[function]_[scenario]_[expected])
- Add a one-line comment explaining what it tests
- Use pytest.mark.parametrize for similar test cases

Function to test:
[paste your function]
```

### Example Output Expected

```python
import pytest
from mymodule import parse_csv

def test_parse_csv_normal_input_returns_list_of_dicts():
    # Basic CSV with two rows should return two dicts
    csv = "name,age\nAlice,30\nBob,25"
    result = parse_csv(csv)
    assert result == [{"name": "Alice", "age": "30"}, {"name": "Bob", "age": "25"}]

def test_parse_csv_empty_string_returns_empty_list():
    # Empty input should not raise, just return []
    assert parse_csv("") == []

@pytest.mark.parametrize("invalid_input", [None, 123, [], {}])
def test_parse_csv_invalid_type_raises_type_error(invalid_input):
    with pytest.raises(TypeError):
        parse_csv(invalid_input)
```

---

## 5. Documentation Prompts

### Docstring Generation

```
Write a Google-style docstring for this Python function.
Include: description, Args (with types), Returns, Raises, Example.

[paste function without docstring]
```

### README Generation

```
Write a README.md for this project.

Include:
- Project name and one-line description
- Features (bullet list)
- Installation instructions
- Quick start example (with code block)
- API reference (if applicable)
- Contributing guidelines (brief)
- License line

Project details:
Name: [name]
What it does: [description]
Tech stack: [list]
Main features: [list]
```

---

## 6. Understanding Unfamiliar Code

### Code Explanation

```
Explain this code to me as if I'm an intermediate developer who has never
seen this codebase.

Step 1: Give a high-level explanation of what this code does (2-3 sentences).
Step 2: Walk through each major section and explain its purpose.
Step 3: Highlight any non-obvious patterns, algorithms, or tricks used.
Step 4: Point out any potential issues I should be aware of.

[paste code]
```

### Trace Through Execution

```
Trace through this code step by step with this specific input: [input]

Show the value of each variable after each step.
Explain what each major operation does.

Input: [specific input]
Code: [paste code]
```

---

## 7. Refactoring Prompts

### Targeted Refactor

```
Refactor this code to [specific goal].

Goal: Make it more readable by: [extracting functions / renaming variables /
     removing duplication / applying [pattern]]

IMPORTANT:
- Do NOT change the external behavior or function signature.
- Keep the logic identical.
- Explain each refactoring decision briefly.

[paste code]
```

### Performance Optimization

```
Optimize this code for [time complexity / memory / readability].

Current time complexity: O(?) — analyze this for me.
Target: Reduce from current complexity.

Constraints:
- Must handle inputs up to N=[size]
- Cannot use external libraries beyond [list]
- Must remain readable (not overly clever)

[paste code]
```

---

## Pro Tips for Developer Prompts

1. **Always include the language and version** (`Python 3.11`, `Node 20`, `Go 1.22`)
2. **Paste actual error messages verbatim** — don't paraphrase
3. **Tell it your constraints** — "no external libraries", "must be backwards compatible"
4. **Specify the coding style** — "follow PEP8", "use async/await", "functional style"
5. **Ask for explanations** — "explain why this approach is better"
6. **Request tests** — always ask for tests with generated code
7. **Be specific about edge cases** — "handle None", "handle empty list", "handle unicode"

---

## Next Module
[09 — Context and RAG](09_context_and_rag.md): How to work with large documents and build retrieval-based systems.
