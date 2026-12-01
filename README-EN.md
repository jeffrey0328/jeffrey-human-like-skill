# Human-like

[中文](README.md)

A personal skill that gives an AI a human touch wherever it must be understood: explaining, reporting, writing copy, giving the reasoning behind a design. The core is one thing: first judge where the listener stands on this subject, then explain from that spot, until they can say it back in their own words. It does not decide what to ask the user (that is a decision) and it does not choose between metaphor and story as the default (that is the user's language habit).

## Install

Install through the current agent. Send it this prompt:

```
Install the skill "jeffrey-human-like-skill" into the agent app you are currently running in.
Repo: https://github.com/jeffrey0328/jeffrey-human-like-skill.git
Steps:
1. First read and follow this agent app's current skill spec (install directory, frontmatter, how skills are attached, project pointers, human-page requirements). Do not edit files until that spec is read. Do not apply another agent product's paths or fields from memory.
2. Following that spec, clone this repo into this agent app's default skills path, using the folder name "jeffrey-human-like-skill".
3. Then change only the parts of this skill that must bind to the current agent, following that spec. Do not read through the process prose in references/ or examples/.
```

## Features

- Before explaining, judges where you stand on the subject, in four footings: known (your own field, or something you have tried) and unfamiliar (a blind spot next to what you know, or completely new).
- Judges per subject, not per person: the same person stands in different places on different subjects.
- Own field: says only what is new and keeps the terms you already use.
- Tried: follows what you did and fills in the why.
- Blind spot: bridges from what you know and says where the bridge stops being accurate.
- Completely new: starts from the problem it solves, brings the term last, gives one new idea at a time.
- Self-check by one test: could you say it back in your own words?

## How to use

Resident and automatic: whenever something must be explained, reported, written up or justified for you, it loads from its description; no manual call needed. You can also say any of these.

| You say | What happens |
| --- | --- |
| "Say it plainly" / "make it clear" | Re-places you on this subject and explains again from that spot |
| "I know this area, skip the basics" | Explains as own field, only the new part |
| "I know nothing about this" | Explains as completely new: the problem first, the term last |
| "I did this but don't know why" | Explains as tried: follows what you did and fills in the reason |

## Common changes

| What to change | Say to the agent |
| --- | --- |
| The footings or how each is handled | "In the human-like skill, change the 'tried' footing to ..." |
| The self-check standard | "Change the human-like skill's self-check to ..." |
| Triggers or spoken names | "Also load the human-like skill when ..." |
| Add a footing | "Add a footing to the human-like skill: ... means ..." |
| Record what use has shown | "Log this failed explanation in the human-like skill's experience records" |
