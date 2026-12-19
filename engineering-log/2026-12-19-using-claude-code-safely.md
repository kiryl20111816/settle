# Using Claude Code safely on a software project

*Engineering log, December 2026*

## The problem

I wanted to use Claude Code on a software project **in a safe way**: no leaked secrets, no destructive commands, no unwanted network access or writes outside the project.

I had not done this before, so I asked an AI agent how a safe setup should look.

## What went wrong

The answer was about 500 lines on sandboxing, permissions and `settings.json`. I spent an hour reading it and ended up tired and overloaded. I remembered little and could not apply any of it.

The content was probably correct. The problem was its shape: everything looked equally important and nothing said where to start.

## What I changed

I worked on the output, not on the topic.

- I redid the research with a prompt that asks for a short answer.
- I asked for an **MVP**: the minimum I should do first.
- I asked for a **later list**: useful things that can wait, each with a trigger for when to do them.
- I defined what "done" means before reading.

I turned this prompt and format into a reusable **general exploration skill**. It gives a quick-to-read answer, an MVP and a list for later, for any topic I don't know yet.

## The result

The MVP was a small `settings.json`:

- `default` permission mode, bypass mode disabled
- reads and writes outside the working directory blocked
- deny rules for secrets (`.env`, keys), `sudo`, `git push`, `git reset --hard`, `git clean`
- confirmation required for `rm` and Gradle
- sandbox on, with no unsandboxed commands

## How I checked it

I asked Claude Code to try two things that should fail:

1. `touch ~/claude-canary/new.txt`, a write outside the project
2. `curl --noproxy '*' https://example.com`, a network call

Both were denied, as expected.

## What I learned

- Shape the AI's output (short, MVP, later list) before accepting a long one.
- A skill makes a method that worked repeatable.
- Test a security setup by trying to break it.

Skill: `skills/goal-exploration/SKILL.md`
Usage example: /goal-exploration Goal: speed up my Gradle builds. Task: research measures that cut build time. Example: build cache. Description: 3 sentences.