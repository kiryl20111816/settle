---
name: goal-exploration
description: >-
  Explore what must be done to reach a goal. Research the measures, options or
  steps that achieve it, then answer in a fixed format: an N-sentence general
  description (default 3), one-sentence measures, an MVP of what to do first,
  and a "later" list of essentials with triggers. Use it whenever the user
  states a goal and asks to research, explore or work out how to achieve it
  ("research how to X", "what measures prevent Y", "what do I need to do to Z"),
  especially when they give an example measure or an expected output. Not for
  the long Approach/Why/How report (approach-why-how-report).
---

# Goal exploration

The user has a goal and needs to decide what to do about it. Your job is to find the measures that get them there, pick the few to do now, and park the rest with a clear reason to come back to them. They want to act today and keep working, not read a survey.

## 1. Capture the brief

Take these from the message, and ask only for what's missing and changes the answer:

- **Goal**: the outcome they want, such as "run Claude Code safely". It is required; ask if it's unclear.
- **Task**: what to research, such as "find measures that stop Claude Code doing anything harmful".
- **Example** (optional): a measure they already have in mind, such as "sandboxing". Treat it as the seed of a category, not the whole answer: cover it, then find the other measures of the same kind and the kinds next to it.
- **Context**: the device, stack, tools, budget, skill level and constraints, such as "all files inside the project folder". Ask for it only when the answer depends on it. Otherwise state your assumption and go on.
- **Description size**: how many sentences the general description should have. The default is 3. The user may say "description: 5" or "in 2 sentences".

## 2. Research

- **Look things up instead of answering from memory.** Settings, prices, versions, rules and product features change. Prefer official sources, and use community posts to find ideas you then confirm officially.
- **Note the limits.** A measure's documented weaknesses ("not a security boundary", "only on paid plans", "needs version X") decide where it belongs in the plan.
- **Think in layers.** For each measure, ask what it covers and what gap it leaves for the next one. Prefer measures that cover different gaps over several versions of one idea.
- **Separate enforcement from guidance.** Some measures make the bad outcome impossible (settings, locks, rules). Others only make it less likely (instructions, habits). Say which kind each one is.

## 3. Prioritise

Sort every measure into one of two groups:

- **MVP**: the smallest set that gets the goal to an acceptable level today, is cheap to apply, and lets the user carry on working. Include anything whose absence would make the rest pointless.
- **Later**: essentials that aren't urgent yet, because they cost more, need a skill the user is still building, or only matter after some event. Each one gets a **trigger**: a concrete, observable moment to come back to it ("when you add a second contributor", "after two weeks of daily use"), not "eventually".

Drop anything that is neither essential nor useful soon.

## 4. Output format

Use this structure every time the skill runs:

```
<General description: exactly N sentences (default 3). The overall concept:
which layers or parts the solution has and how they fit together, e.g.
"one layer is …, the second layer is …".>

**Measures**
- **<Measure name>** (`<concrete handle: setting, command, tool or rule>`): <one sentence on what it does or prevents, plus any key limit>.
- …

**MVP: do this first**
1. <Concrete step, ready to apply: the exact setting, snippet or command where one is needed.>
2. …
<One line on how to tell the MVP works, when there is a quick check.>

**Later: essentials to look into when…**
- **<Item>**: <why it matters, in a few words>. Look into it when <trigger>.
- …

Sources: <links actually used>
```

Rules for the format:

- **Keep to the sentence count** for the general description. If the user set N, use N.
- **One sentence per measure.** Put limits and version requirements inside that sentence instead of adding sub-bullets.
- **Make the MVP applicable as written.** Give the actual config or command, not "configure X appropriately". If a snippet is long, still give it whole, because a partial snippet that has to be merged causes errors.
- **Explain each technical term** in a few plain words the first time it appears.
- **Add no other sections** unless the user asks for them. Follow-up questions get normal, short answers, not the whole format again.

## 5. Check before sending

- The description has exactly N sentences.
- The user's example is covered, and the measures go beyond it.
- Every MVP step can be applied as written.
- Every "later" item has a concrete trigger.
- Facts that change over time were checked in this session, and sources are listed.

## Example (shortened)

Goal: run Claude Code safely. Task: find measures that stop it doing anything harmful outside the project. Example: sandboxing. Description: 3 sentences.

> One layer is Claude Code's own settings, which stop its file tools from reading or writing outside the project and from opening secret files. The second layer is the OS sandbox, which limits every shell command those settings can't see. The third layer is git and GitHub rules, which make anything that happens inside the project reversible.
>
> **Measures**
> - **Bash sandbox** (`sandbox.enabled`): the operating system limits shell-command writes to the project folder and routes network traffic through an allowlist; it is not a full security boundary.
> - …
>
> **MVP: do this first**
> 1. Put this in `.claude/settings.json`: …
>
> **Later: essentials to look into when…**
> - **Dev container**: isolates the whole agent process, not just shell commands. Look into it when you want long unattended sessions or open a repo you didn't write.
