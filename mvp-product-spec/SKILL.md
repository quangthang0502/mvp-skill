---
name: mvp-product-spec
description: Use when defining MVP scope, writing product requirements, documenting user flows, or creating a product spec from a product brief - generates Problem & Scope and User Flow sections for PO/BA handoff to dev team
---

# MVP Product Spec Generator

Generate a product specification (Problem & Scope + User Flow) from a Product Brief. Output is a single markdown file written from the user/business perspective — no technical jargon.

This is the **first half** of the MVP documentation pipeline. Output file is input for the `mvp-technical-spec` skill.

## Input

The user provides a **Product Brief** — a description of the product covering:
- What problem it solves
- Who the target users are
- What features are desired for MVP

If the brief is incomplete, ask clarifying questions **one at a time** before generating.

## Output

A single markdown file written to `docs/product-spec.md` (or user-specified path), following `templates/product-spec-template.md`.

## Working Mode

Operate in 3 phases for every task — do NOT skip any:

1. **ANALYZE** — summarize, understand structure and intent
2. **CRITIQUE** — find gaps, ambiguities, contradictions
3. **IMPROVE** — fix issues only after clarification from user

Never jump straight to writing. Always: summarize → critique → ask → then write/rewrite.

## Generation Process

```dot
digraph generation {
    "Receive Product Brief" [shape=doublecircle];
    "Brief complete?" [shape=diamond];
    "Ask one clarifying question" [shape=box];
    "Generate S1: Problem & Scope" [shape=box];
    "Generate S2: User Flow" [shape=box];
    "Write draft file" [shape=box];
    "Review loop (A-E)" [shape=box];
    "High issues or checklist has ❌?" [shape=diamond];
    "Ask clarification questions" [shape=box];
    "Apply fixes → rewrite" [shape=box];
    "Declare spec clean" [shape=doublecircle];

    "Receive Product Brief" -> "Brief complete?";
    "Brief complete?" -> "Ask one clarifying question" [label="no"];
    "Ask one clarifying question" -> "Brief complete?";
    "Brief complete?" -> "Generate S1: Problem & Scope" [label="yes"];
    "Generate S1: Problem & Scope" -> "Generate S2: User Flow";
    "Generate S2: User Flow" -> "Write draft file";
    "Write draft file" -> "Review loop (A-E)";
    "Review loop (A-E)" -> "High issues or checklist has ❌?" ;
    "High issues or checklist has ❌?" -> "Ask clarification questions" [label="yes → PAUSE"];
    "Ask clarification questions" -> "Apply fixes → rewrite";
    "Apply fixes → rewrite" -> "Review loop (A-E)";
    "High issues or checklist has ❌?" -> "Declare spec clean" [label="no"];
}
```

S2 depends on S1 — generate sequentially. Review loop runs AFTER draft is written.

## Section Requirements

### S1. Problem & Scope

| Sub-section | Requirements |
|-------------|-------------|
| Problem | Pain point only. Do NOT describe the solution. 1-3 sentences. |
| Target Users | Table: Persona, Role, Context, Motivation, Barriers |
| Use Cases | 3-7 UCs. Format: `context → action → result` |
| MVP Scope | **In-scope** + **Out-of-scope** lists. Out-of-scope is mandatory — primary defense against scope creep |
| Success Metrics | 3-5 measurable KPIs. Optimized for 2-4 weeks post-ship. Numbers, not adjectives |

### S2. User Flow

| Sub-section | Requirements |
|-------------|-------------|
| Main Flows | 1-3 happy paths, step-by-step from user POV. No technical details |
| Decision Points | Auth state, permissions, conditional branches |
| Edge Cases (UX) | Cancel mid-flow, offline, insufficient permissions, empty states |

## Constraints

- **Language**: Vietnamese, markdown format
- **Perspective**: User/business only — no technical terms (no "API", "database", "JWT")
- **Density**: Max 5 bullets per sub-section unless complexity demands more
- **Scope**: MVP only — actively reject feature creep
- **Metrics**: Measurable — "200 WAU sau 4 tuan", not "tang trai nghiem nguoi dung"
- **Template**: Follow `templates/product-spec-template.md` structure exactly

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Writing solution in Problem section | Describe pain point only — solution emerges in User Flow |
| Too many use cases (10+) | Cut to 3-7 most critical for MVP |
| Missing Out-of-scope list | Always explicit — this is scope creep defense |
| Vague metrics ("improve UX") | Quantify: "70% task completion rate within 2 weeks" |
| Technical jargon in flows | Write from user POV: "user tap Save" not "client POST /workouts" |
| Flows that skip decision points | Every branch must be documented — what happens if user is NOT logged in? |

## Review Loop (A-E)

After writing the draft, run this self-review. Output ALL 5 sections in order, using Vietnamese:

### A. SUMMARY (5-10 bullets)

Summarize the current document:
- Problem chinh la gi
- Target users la ai
- Use cases chinh
- Main flows
- Scope boundary (in/out)

### B. CRITIQUE

List every issue found. Format per issue:

`[Type] — [Description] — [Severity: High/Medium/Low]`

Types:
- **MISSING**: Definition absent, use case missing, metric not measurable
- **AMBIGUOUS**: Vague wording, multiple interpretations possible
- **CONTRADICTORY**: Scope vs flow mismatch, use case vs metric conflict

### C. QUESTIONS (3-10)

Ask specific clarification questions about:
- Persona details and constraints (platform, market)
- MVP priority and trade-offs
- Special scenarios not covered
- Ambiguous terms that need definition

**PAUSE here. Do NOT proceed to D and E until the user answers.**

### D. IMPROVED VERSION

After receiving answers, rewrite the full product-spec.md (S1-S2) with all fixes applied. Keep the same template structure. Do NOT change core intent — only clarify, complete, and fix contradictions.

### E. CHECKLIST

Evaluate and tick each item:

```
- [ ] Problem ro, cu the, co boi canh
- [ ] Target users co persona du ro (5 attributes)
- [ ] Use cases 3-7, bao phu hanh vi chinh cua MVP
- [ ] In-scope va Out-of-scope deu co, ro rang
- [ ] Success metrics do duoc bang so (khong dung tinh tu mo ho)
- [ ] User flows align voi use cases va scope
- [ ] Decision points day du (moi nhanh deu co xu ly)
- [ ] Edge cases (UX) bao phu: offline, cancel, empty state
- [ ] Khong co feature nao ngoai scope MVP
```

Mark each ✅ or ❌ with brief reason for ❌.

## Loop Controller

After completing A-E:
- If **any High priority issue remains** OR **checklist has any ❌** → propose: *"Nen chay them 1 vong review sau khi tra loi X cau hoi / chinh Y phan."*
- Only when **no High issues** AND **all checklist items are ✅** (or only Low ❌ that user accepts) → declare: *"Tai lieu da du tot cho giai doan MVP, co the dung lam chuan de implement."*

The user always decides whether to run another loop. Claude proposes, user disposes.

## After Review Complete

Tell the user:

> "Product spec da clean. File nay la input cho skill `mvp-technical-spec` de generate phan ky thuat (architecture, data, API, dev plan). Ban co the chay skill do tiep, hoac gui file nay cho dev team."

## Example

See `examples/fitness-app-product-spec.md` for a complete worked example.
