---
name: jeffrey-human-like-skill
description: >-
  Make explanations understandable whenever writing or speaking to a person: explaining a concept or
  term, reporting results, summarizing, answering a question, writing copy, or giving a design or
  technical rationale. Judge the listener's
  footing on the subject—own field, tried, adjacent blind spot, or completely new—and explain from
  there. Decisions about what to ask belong to the workflow skill and the user's decision profile;
  the default choice of metaphor or story belongs to the user's profile.
  Spoken names: 说人话, 讲明白, human-like, human-like skill.
---

# Human-like

Help a listener understand by starting from the listener's footing on the subject. For a user-facing overview see [README](README.md).

## Route

| Intent | Read |
|--------|------|
| Any explanation, report, summary, answer or copy a person must understand: place the listener, then shape it | [flow](references/flow.md) |
| The four footings and what a good explanation looks like at each | [footings](references/footings.md) |
| Record an observation from use, distil it, or turn it into steps | [update loop](references/update-loop.md) |
| Real cases of a misjudged footing, collected from use (empty until a failure repeats) | [examples/case-index.md](examples/case-index.md) |

`<agent>-spec.md` in this folder, on the current agent's base branch, carries the part only that agent app understands; read the one for the current agent app if it exists.

## Layers

| Layer | Path |
|-------|------|
| 1 Index | this file |
| 2 Content | `references/` |
| 3 Cases | `examples/` |
| Experience | `memory/` (see [update loop](references/update-loop.md)) |
