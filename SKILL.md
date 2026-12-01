---
name: jeffrey-human-like-skill
description: >-
  Load this skill whenever you write or say something a person has to understand: explaining a concept
  or term, reporting results, summarizing, answering a question, writing copy, giving a design or
  technical rationale (spoken names: 说人话, 讲明白, human-like, human-like skill). Goal: make the listener
  actually understand. It judges where the listener stands on the subject (known: tried, or in their own
  field; unfamiliar: blind-spot next to what they know, or completely unknown) and shapes the explanation
  to that footing. It does not decide what to ask the user, and it does not choose the user's preferred
  style (metaphor or story); those belong to the workflow skill and the user's profile.
---

# Human-like

Make people understand. One judgment first: where does this listener stand on this subject? Then explain from that spot. For a user-facing overview see [README](README.md).

## Route

| Intent | Read |
|--------|------|
| Any explanation, report, summary, answer or copy a person must understand: place the listener, then shape it | [flow](references/flow.md) |
| The four footings and what a good explanation looks like at each | [footings](references/footings.md) |
| Record an observation from use, distil it, or turn it into steps | [update loop](references/update-loop.md) |
| Real cases of a misjudged footing, collected from use (empty until a failure repeats) | [examples/case-index.md](examples/case-index.md) |

## Always-on

- Judge the footing per subject, not per person: the same person is at home in one subject and new to the next.
- Read the footing from what the user said, did and asked in this conversation and from the user's profile; ask only when a wrong guess would cost real effort.
- Test every explanation by one question: could this person say it back in their own words? If a sentence needs a term they lack, rewrite that sentence.
- Scope: this skill covers making things understood. What to ask the user is a decision (workflow skill and the user's decision profile); metaphor versus story is the user's language habit (the user's profile). Use the profile's choice; do not set it here.

`<agent>-spec.md` in this folder, on the current agent's base branch, carries the part only that agent app understands; read the one for the current agent app if it exists.

## Layers

| Layer | Path |
|-------|------|
| 1 Index | this file |
| 2 Content | `references/` |
| 3 Cases | `examples/` |
| Experience | `memory/` (see [update loop](references/update-loop.md)) |
