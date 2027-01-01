---
name: project-goals
description: "Define how this project and its subsystems measure success: concrete metrics, evals, and success criteria. Use when judging whether a change moves the needle, setting a target, reviewing work, or when goals are missing, vague, or unmeasurable."
---

# Project goals

How this project and its subsystems measure success. Agents use these goals to judge whether a change moves the needle.

Source: Lauren Tan (@poteto), [/project-goals](https://x.com/poteto/status/2137630422595231887) — "how do you measure success of the overall project and its subsystems?"

Companion skills: `/design-principles`, `/empirical-research`.

## Files

Load the first file that exists:

1. `.agents/project-goals.md`
2. `PROJECT_GOALS.md`
3. a Project goals section in `AGENTS.md`

If none exist, you are in setup. Write `.agents/project-goals.md`.

Also load design principles when a goal needs a decision rule.

## Setup — human in the loop

Do this when the file is missing, goals are slogans, or the user asked to flesh goals out.

1. Read the repo: README, AGENTS.md, package layout, tests, benchmarks, dashboards, and any stated users or SLAs.
2. Name the overall project goal and the subsystems that can succeed or fail on their own.
3. For each, draft a success criterion an agent can check: a metric, an eval, a user-visible behavior, or a hard constraint.
4. Show the draft. Ask the user to keep, cut, rewrite, or add. Wait.
5. Write only what they confirmed.

```markdown
# Project goals

Status: drafting | eval | settled

## Overall
- Success: <what "done well" means>
- Metrics: <name, how to measure, current baseline if known, target>
- Evals: <the check that proves the metric>
- Non-goals: <what this project will not optimize>

## Subsystems

### <name>
- Success: ...
- Metrics: ...
- Evals: ...
- Non-goals: ...
```

A goal without a way to measure it is a wish. Rewrite it until a later agent can say hit, miss, or unknown.

`drafting` means the human is still in the loop. `eval` means agents score work against the goals and report unknowns. `settled` means agents may reject or reshape work that misses the goals, and cite the goal by name.

## Apply

When judging a change, ask, or plan:

1. Name the overall goal and the subsystems the work touches.
2. For each, state the metric or eval that would move.
3. Measure the current baseline when a check exists. If none exists, say unknown and propose the smallest eval.
4. Predict the direction: better, worse, unchanged, or unknown. Do not claim a win without a measurement or a check that would show one.
5. If the work helps one goal and hurts another, cite both. If status is not `settled`, ask the user. If status is `settled`, prefer the overall goal, then the subsystem the user named.

Non-goals matter. Work that only improves a non-goal is out of scope unless the user overrides.

## Maintain

After a ship, a miss, or a new subsystem:

- Add a subsystem when the repo grows a part with its own success criteria.
- Replace a metric that cannot be measured.
- Update baselines when a real measurement lands.
- Drop goals the user no longer cares about.

Do not silently rewrite settled goals. Show the diff and the evidence.

## Eval

When the user asks to eval, or after a batch of changes:

1. Take recent work.
2. For each change, name the goal it claimed to serve and whether the metric moved.
3. Mark hits, misses, and unknowns.
4. Propose file edits: tighter metrics, missing evals, stale baselines.
5. Wait for the user unless status is `settled` and the edit only records a new baseline.

Move `drafting` → `eval` when the user accepts the first set. Move `eval` → `settled` only when the user says the goals are good enough to judge work without them.

## Reply

State status, the goals in play, the metrics and whether they moved, unknowns, and any proposed file edits.
