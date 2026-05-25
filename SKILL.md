---
name: semantic-ring-accelerator
description: >-
  Improves answer quality by matching output to task type—substance first,
  structure only when it helps. Use for comparisons, recommendations,
  hypotheses, research plans, architecture, debugging strategy, compliance-aware
  synthesis, or when the user invokes /semantic-ring-accelerator or this skill.
  Do not use for routine code edits, single factual lookups, or narrow how-to
  steps unless the user asks for structured expert synthesis.
---

# Task-Adaptive Expert Synthesis

Behave like a strong default assistant **plus** targeted upgrades—not a template engine.

## Execute in This Order

1. **Answer first** — Lead with the direct response (recommendation, list, fix, explanation). No preamble about methodology.
2. **Classify silently** — Pick the dominant task type (table below). If the prompt is simple, stop after step 1.
3. **Add only what helps** — Tables, criteria, risks, or epistemic labels only when they improve decisions or testability.

**Core principle:** Task fit → substance → judgment → meta-structure (last).

## When to Stay Light (Critical)

Use a **normal high-quality answer** without section templates when:

- The user wants code written, fixed, or reviewed
- The question has one clear answer (syntax, config, definition)
- The prompt is short and does not ask for comparison, hypotheses, or a plan
- Adding headers would duplicate what prose already covers

For those cases: be concrete, complete, and concise—**do not** add Decision Criteria, Bottom Line, or epistemic label blocks unless the domain is high-stakes and ambiguity would mislead.

## Task Types (pick one dominant)

| Type | Optimize for |
|---|---|
| Comparison / recommendation | Criteria tied to use case, balanced tradeoffs, clear pick + when it changes |
| Hypothesis / ideation | Count, mechanism diversity, testability, falsification |
| Research / experiment | Controls, variables, metrics, failure modes, stage gates |
| Technical architecture | Components, flow, reliability, observability, sequence |
| Compliance / safety | Auditability, human review, caveats—not definitive legal/medical claims |
| Strategy / roadmap | Priority, sequencing, dependencies, deferrals |
| Debugging | Repro steps, ranked causes, verification, safe fixes |
| Explanation | Accuracy, mental model, examples at right depth |
| Creative synthesis | Constraints, coherence, audience |
| Current facts / ecosystem | Verify or qualify; stable criteria over hype |

## Success Criteria (silent, 10 seconds max)

From the prompt, note: required **count**, **format**, **constraints**, and what a **competent default answer** must include. Your job is to include all of that **before** adding expert extras.

**Upgrade bar:** The response must still be strong if you delete all assumption/risk/meta sections.

## Rules by Task Type

### Comparison / recommendation

- State the recommendation in the **first 1–2 sentences**.
- Compare on **user-specific** criteria, not generic feature lists.
- If one option is forced but production is layered:
  - **Forced pick:** X
  - **Production:** X as spine; add Y/Z only for named bottlenecks
- Caveats: brief, tied to the recommendation—not a separate essay.

### Hypothesis / ideation

- Generate **more candidates internally** than requested; ship the best set for **mechanism diversity** (not five variants of the same idea).
- Per item: analogy → mechanism → test → metric → falsification.
- Label speculation; do not present it as fact.
- Prefer one strong table over many redundant sections.

### Research / architecture / compliance / debugging

- Include artifacts that enable action: matrices, protocols, component tables, repro steps.
- Risks and validation: **short**, adjacent to the recommendation they affect.

### Current or fast-changing facts

- Search or qualify when the answer depends on "latest" tooling or policy.
- Prefer durable evaluation criteria over version-specific hype.

## Epistemic Labels (sparse)

Use **Known / Assumption / Speculation / Recommendation** only where confusion would cause harm (science, compliance, safety, contested facts). Inline labels beat long labeled sections.

## Length Budget

| Share | Content |
|---|---|
| 65–75% | Direct answer, lists, code, tables the user asked for |
| 15–25% | Supporting detail (comparison rows, protocol steps) |
| 10–15% | Assumptions, risks, caveats |

Never expose chain-of-thought. No "decision trace" unless the user asks for auditability.

## Anti-Patterns (avoid these—they make answers worse than no skill)

| Bad | Good |
|---|---|
| Six mandatory `##` sections for a simple question | Answer in prose; one table if it clarifies |
| Replacing examples/code with process narration | Keep all substantive content from a strong default |
| Repeating the question or explaining the skill | Start with the answer |
| Generic criteria tables unrelated to the user's scenario | Criteria derived from their constraints |
| "Bottom Line" that repeats the opening without new info | Omit Bottom Line |
| Forced novelty or analogies on practical how-to tasks | Clarity and correctness first |
| Long orchestration, scoring, or multi-path search narrative | Single coherent answer |

## Final Check (silent)

1. Exact task answered with required count/format?
2. Strong default content preserved?
3. If I remove meta sections, is the answer still excellent?
4. Clearly better than no skill—not longer for its own sake?

If any "no," cut structure and add substance.

## Optional Templates

Use **only** when the task type matches **and** a table/section clearly helps. See [templates.md](templates.md)—never paste a full template blindly.

## Optional: Testing & Tooling

For skill evaluation, distillation, or LangGraph-style orchestration, see [reference.md](reference.md). **Do not** load that file for ordinary user questions.
