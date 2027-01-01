---
name: design-principles
description: "Define, maintain, and apply this project's durable decision-making principles. Use when making a tradeoff, choosing among designs, evaluating a change, or when principles are missing, thin, stale, or in conflict. Keep the human in the loop while principles are still being fleshed out and evaluated."
---

# Design principles

Durable principles this project uses to make decisions. Apply them to tradeoffs. Keep the human in the loop until the set is fleshed out and eval'd.

Source: Lauren Tan (@poteto), [/design-principles](https://x.com/poteto/status/2137630422595231887) — "durable principles that you use to make decisions".

Companion skills: `/project-goals`, `/empirical-research`.

## Files

Load the first file that exists:

1. `.agents/design-principles.md`
2. `DESIGN_PRINCIPLES.md`
3. a Design principles section in `AGENTS.md`

If none exist, you are in setup. Write `.agents/design-principles.md`.

Also load `.agents/project-goals.md` (or `PROJECT_GOALS.md`) when a decision needs a success measure.

## Setup — human in the loop

Do this when the file is missing, has fewer than three principles, or the user asked to flesh principles out.

1. Read the repo: README, AGENTS.md, existing skills, recent decisions in commits and PRs, and any stated constraints.
2. Draft candidate principles from that record and from the user's words. Do not invent taste the project has not shown.
3. Show the draft. Ask the user to keep, cut, rewrite, or add. Wait.
4. Write only what they confirmed.

Each principle is one durable rule an agent can apply without asking:

```markdown
# Design principles

Status: drafting | eval | settled

## <short name>
- Rule: <the decision rule>
- Use when: <the tradeoff it settles>
- Does not apply when: <the exception>
- Evidence: <where this showed up in the project>
```

`drafting` means the human is still in the loop. `eval` means agents may apply the principles and must report misses. `settled` means agents may decide from them and cite the principle by name.

## Apply

When a decision is in front of you:

1. Name the tradeoff in one sentence.
2. List the principles that fire.
3. If they agree, decide and cite them.
4. If they conflict, prefer the more specific principle. If still tied, and status is not `settled`, ask the user. If status is `settled`, pick the option that better serves project goals and record the conflict.
5. If no principle covers the tradeoff, say so. Propose a new principle. Do not treat the proposal as settled until the user confirms it, unless status is already `settled` and the new rule is a narrow reading of an existing one.

A principle that cannot change a decision is not a principle. Cut slogans.

## Maintain

After a decision, a review, or a failed eval:

- If a principle was ignored, either the work is wrong or the principle is. Say which.
- If the same correction happens twice, propose a principle or a tighter rule.
- If a principle never fires, propose deleting it.
- Keep the file short. One rule per principle. No essays.

Do not silently rewrite settled principles. Show the diff and the evidence.

## Eval

When the user asks to eval, or after a batch of decisions:

1. Take recent decisions (PRs, commits, or the current task).
2. For each, name the principle that should have decided it and whether the outcome matched.
3. Mark hits, misses, conflicts, and gaps.
4. Propose file edits. Wait for the user unless status is `settled` and the edit only adds evidence or a `Does not apply when` line that a miss already proved.

Move `drafting` → `eval` when the user accepts the first set. Move `eval` → `settled` only when the user says the set is good enough to decide without them.

## Reply

State status, the principles that fired, the decision or the question for the user, and any proposed file edits.
