# Project skills

Skills kept in this folder, outside the vendored packs, so those snapshots stay intact.

## Lauren Tan

Three elemental project skills from [Lauren Tan (@poteto)](https://x.com/poteto). They live here, outside [`poteto/`](../poteto/), so the vendored pstack snapshot stays intact.

Source: [i've been enjoying using these 3 skills in my new project](https://x.com/poteto/status/2137630422595231887) (28 Dec 2026).

Lauren has not published the skill files. These `SKILL.md` files are written from her descriptions so the three commands work as reusable project skills.

| Skill | Use it when |
|---|---|
| [`/design-principles`](./design-principles/SKILL.md) | You need durable principles for decisions, or the current set is missing, thin, or in conflict. |
| [`/project-goals`](./project-goals/SKILL.md) | You need to measure success for the overall project or a subsystem. |
| [`/empirical-research`](./empirical-research/SKILL.md) | You have a new ask or idea and want it checked against the principles, goals, and existing skills, with evidence. |

Copy all three into the project (or into your user skills directory). They share two project files:

- `.agents/design-principles.md`
- `.agents/project-goals.md`

Stay in the loop while those files are being fleshed out. After they are filled in and eval'd, agents can use them to decide.

## Jane Street

[`socratic-tutor`](./socratic-tutor/SKILL.md) from [Jane Street](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor). MIT. Copyright (c) 2026 Jane Street Group, LLC. See [`socratic-tutor/LICENSE.md`](./socratic-tutor/LICENSE.md).

The `SKILL.md` is copied verbatim. Jane Street asks that copies keep the original text.

| Skill | Use it when |
|---|---|
| [`/socratic-tutor`](./socratic-tutor/SKILL.md) | You explicitly ask to be taught, quizzed, or drilled to mastery on a topic. |

## Install

Copy each skill folder into the skills directory for the agent you use:

```bash
mkdir -p "$HOME/.agents/skills"
cp -R skills/design-principles "$HOME/.agents/skills/"
cp -R skills/project-goals "$HOME/.agents/skills/"
cp -R skills/empirical-research "$HOME/.agents/skills/"
cp -R skills/socratic-tutor "$HOME/.agents/skills/"
```

For a single project, copy the same folders into `.agents/skills/` or `.cursor/skills/` in that repo.

Then invoke:

```text
/design-principles
/project-goals
/empirical-research should we add a plugin system?
/socratic-tutor teach me how TCP congestion control works
```

## Source post

Verbatim text from [Lauren Tan (@poteto)](https://x.com/poteto/status/2137630422595231887):

> i've been enjoying using these 3 skills in my new project
>
> - /design-principles: durable principles that you use to make decisions
> - /project-goals: how do you measure success of the overall project and its subsystems?
> - /empirical-research: research new asks and ideas against your principles and skills, empirically checked
>
> i think in 2027 you will probably only need these 3 elemental ones so your agents can work more autonomously. you will need to stay in the loop in the beginning as you flesh these principles and goals out, but when you have enough, and you eval them, you will find that models become very capable at making decisions on your behalf
