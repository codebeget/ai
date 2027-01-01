---
name: empirical-research
description: "Research a new ask or idea against this project's design principles, project goals, and existing skills, and check claims empirically. Use for new feature ideas, architecture proposals, tool or skill suggestions, or any request that should be verified rather than guessed."
---

# Empirical research

Research a new ask or idea against this project's principles, goals, and existing skills. Check claims with evidence. Do not guess.

Source: Lauren Tan (@poteto), [/empirical-research](https://x.com/poteto/status/2137630422595231887) — "research new asks and ideas against your principles and skills, empirically checked".

Companion skills: `/design-principles`, `/project-goals`.

## Load the project

Read, in this order:

1. Design principles: `.agents/design-principles.md`, else `DESIGN_PRINCIPLES.md`, else a Design principles section in `AGENTS.md`
2. Project goals: `.agents/project-goals.md`, else `PROJECT_GOALS.md`, else a Project goals section in `AGENTS.md`
3. Existing skills: `.agents/skills/`, `.cursor/skills/`, `skills/`, and skill folders named in AGENTS.md or the README
4. The code, tests, docs, and commands that the ask would touch

If principles or goals are missing or still `drafting`, say so. Research can still run, but do not treat invented principles or goals as settled. Point the user at `/design-principles` and `/project-goals`. Stay in the loop.

## Research

1. Restate the ask in one sentence: the problem, the proposed change, and the claimed benefit.
2. List the claims that must be true for the ask to be worth doing.
3. For each claim, gather evidence:
   - Read the real files. Cite path and line.
   - Run the existing check when one exists: test, script, benchmark, typecheck, or a small reproduction.
   - If no check exists, run the smallest experiment that would falsify the claim.
   - Search existing skills before proposing a new one. Prefer a skill or command the project already has.
4. Score the ask:
   - Principles: which fire, and whether the ask obeys or breaks them
   - Goals: which metric would move, in which direction, with what evidence
   - Skills: what already covers this, and what gap remains
5. Verdict: `pursue`, `reject`, `reshape`, or `need evidence`. `need evidence` is not a pass.

Mark every statement as observed, inferred, or unknown. Unknowns stay unknown.

## What counts as evidence

Observed: command output, test result, measured number, file contents, a reproduced failure.

Does not count: "it should", "best practice", a self-report, a plan, or a summary of code you did not open.

When a check is cheap, run it. When it is expensive or irreversible, describe the check and ask before running it.

## Human in the loop

- Principles or goals in `drafting`: present findings and wait before treating a verdict as a decision.
- Status `eval`: give the verdict, cite principles and goals, and flag any miss that should update those files.
- Status `settled`: decide from the evidence, principles, and goals. Still stop for irreversible actions, missing access, or a conflict the files do not settle.

Do not implement the ask unless the user asked you to implement after the research.

## Reply

```markdown
## Ask
<one sentence>

## Claims
- <claim> — observed | inferred | unknown — <evidence>

## Principles
- <principle> — obeys | breaks | silent

## Goals
- <goal / metric> — better | worse | unchanged | unknown — <evidence>

## Skills
- <existing skill or gap>

## Verdict
pursue | reject | reshape | need evidence
<why, in a few sentences>
```

If the verdict is `reshape`, state the smallest change that would make the ask fit the principles and goals.
