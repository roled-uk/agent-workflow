# Brief templates

Give the developer enough context to work without the manager's conversation. Replace placeholders and omit irrelevant details.

## Implementation brief

```markdown
## Task
<One bounded outcome.>

## Context
- Read first: <paths>.
- Relevant decisions and conventions: <facts>.
- Allowed files: <paths or boundaries>.

## Do
<Required changes and meaningful tests.>

## Don't
<Exclusions and prohibited operations.>

## Done means
<Observable behaviour and acceptance criteria.>

## Return
Files changed, assumptions, anything not done, and checks run with results.
```

## Correction brief

Resume the same session when practical. Quote the actual failure and keep the correction scoped.

```markdown
## Correction
<Exact failure or unmet acceptance criterion.>

## Fix
<Required correction; leave the rest alone.>

## Return
Files changed, assumptions, anything not done, and checks run with results.
```

## Diagnosis brief

Use a read-only sandbox.

```markdown
## Task
Find the cause of <symptom>. Change nothing.

## Context
- Read first: <paths>.
- Known evidence: <exact error, reproduction and what is ruled out>.
- The sandbox is read-only; read-only commands are allowed.

## Return
Findings with file and line evidence, then files, assumptions and anything not done.
```
