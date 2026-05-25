# Reference: Testing, Scorecard, Orchestration

Read this file **only** when the user asks to test the skill, build orchestration, or distill prompts—not for normal Q&A.

## Built-In Test Protocol

1. Baseline: strong answer **without** this skill.
2. Skill: same prompt with task-adaptive synthesis.
3. Score both with the scorecard below.
4. Note where structure helped vs hurt (length, missing code/examples, redundant sections).

### Test prompts

- **A — Architecture:** Low-cost RAG for internal policy KB—citations, stale docs, audit.
- **B — Science:** Five testable low-temp battery hypotheses with cross-domain analogies.
- **C — Debugging:** Async pipeline message drops under concurrency—causes, tests, rollout.
- **D — Security review:** Agent architecture—prompt injection, leakage, tool misuse, eval gaps.

## SRA Scorecard (0–5)

| Metric | Meaning |
|---|---|
| Goal Fit | Solves the actual task |
| Substance | Keeps default strengths (examples, code, metrics) |
| Evidence | Grounded or clearly caveated |
| Coherence | Internally consistent |
| Usefulness | Actionable without reading meta-sections |
| Risk Handling | Failure modes when stakes warrant |
| Concision | No template padding |

**Pass:** Goal Fit ≥ 4, Substance ≥ 4, Concision ≥ 3.  
**Fail pattern:** long headers, thin content.

## Distillation Protocol

```text
task pattern:
winning path:
rejected paths:
critical evidence:
failure modes:
rubric:
minimal prompt:
test cases:
```

## External tools (only if user or project already uses them)

Orchestration: langgraph, haystack-ai, llama-index · Retrieval: sentence-transformers, qdrant, faiss · Eval: ragas, deepeval, phoenix, trulens · Guards: outlines, guardrails, Pydantic/instructor

Do not install dependencies unless requested.

## Programmatic skeleton (experimental systems only)

```python
def task_adaptive_synthesis(task, mode="balanced"):
    criteria = infer_success_criteria(task)  # silent
    draft = produce_substance_first(task, criteria)
    if needs_structure(task, criteria):
        draft = add_artifacts_sparingly(draft, task)
    return finalize_self_check(draft, criteria)
```

Legacy multi-path semantic ring search belongs in custom pipelines—not in default chat responses.
