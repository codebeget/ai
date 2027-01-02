# ai

Personal AI setup: one repo that vendors the skill packs from Danny, Josh, and Poteto, plus copy-paste prompts.

Each pack stays in its own folder so licenses, docs, and install paths stay intact. Skill names do not collide across the three packs. Short copy-paste prompts live in [`Prompt Collections.md`](./Prompt%20Collections.md). Longer attributed sets live in [`prompts/`](./prompts/).

## Sources

| Folder | Upstream | Snapshot |
|---|---|---|
| [`danny/`](./danny/) | [DannyMac180/skills](https://github.com/DannyMac180/skills) | `02d6036` |
| [`jpp/`](./jpp/) | [joshp123/jjpstack](https://github.com/joshp123/jjpstack) | `26ce3a8` |
| [`poteto/`](./poteto/) | [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan | `3f7f415` from [cursor/plugins](https://github.com/cursor/plugins) |
| [`skills/`](./skills/) | Local project skills from [Lauren Tan](https://x.com/poteto/status/2137630422595231887), plus [Jane Street's socratic-tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) | this repo |
| [`Prompt Collections.md`](./Prompt%20Collections.md) | Copy-paste prompt list kept in this repo | this repo |
| [`prompts/`](./prompts/) | Attributed prompt collections | see [`prompts/README.md`](./prompts/README.md) |

The local `poteto` checkout was the full Cursor plugins marketplace. This repo keeps pstack, which is Poteto's skill pack. Marketplace `third_party` integrations are left out.

## danny

Agent skills by Dan McAteer. MIT. See [`danny/README.md`](./danny/README.md).

- `be-ambitious`, `be-delusional`, `be-superintelligent`, `go-deeper`, `move-37`
- `prompt-audit`, `fable-5-2-prompt-audit`, `harness-audit`, `earn-your-tokens`
- `slop-editor` (router plus `slop-think`, `slop-outline`, `slop-cold-read`, `slop-cut`, `slop-variations`, `slop-play`, `slop-short`)
- `codex-dynamic-workflows`, `codex-relay`
- `explain-this`, `discover-your-genius`, `who-said-that`, `worldview-eval`, `modsmith`

## jpp

jjpstack by Josh Pigford. MIT. Skills plus Claude Code hooks and T3 overrides. See [`jpp/README.md`](./jpp/README.md).

Skills: `better`, `even-better`, `raise-the-ambition`, `engineering`, `writing`, `working-with-other-agents`, `prompting-models`, `picking-models`, `raw-steering`, `lyin-opus-needs-an-adult-in-the-room`

Harness: [`jpp/claude-code/`](./jpp/claude-code/), [`jpp/t3/`](./jpp/t3/)

## poteto

pstack by Lauren Tan. MIT. See [`poteto/README.md`](./poteto/README.md).

Start with `setup-pstack` and `poteto-mode`. The rest of the pack covers architecture, verification, review, writing, and the principle skills those modes call.

## skills

Local project skills. See [`skills/README.md`](./skills/README.md). Kept outside [`poteto/`](./poteto/) so the vendored pstack snapshot stays intact.

- `design-principles` — durable principles used to make decisions
- `project-goals` — how to measure success of the overall project and its subsystems
- `empirical-research` — research new asks and ideas against those principles, goals, and existing skills, empirically checked

From [Lauren Tan (@poteto)](https://x.com/poteto/status/2137630422595231887).

- `socratic-tutor` — strict Socratic tutoring: diagnostic, skill map with levels 0-5, one question at a time, spaced review, and a final assessment

From [Jane Street](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor). MIT. The skill text is copied verbatim.

## prompts

Copy-paste prompts. The short list is [`Prompt Collections.md`](./Prompt%20Collections.md). Attributed sets are in [`prompts/README.md`](./prompts/README.md).

- [`marko-marinovic`](./prompts/marko-marinovic/) — six codebase-audit prompts from [Marko Marinovic](https://x.com/markomarinovic/status/2136861596882231364), quoting [Theo's Codex usage-reset thread](https://x.com/theo/status/2136636796620476845). Run all six read-only, then give every finding to a second agent whose only job is to prove it can't happen.
- [`trq212`](./prompts/trq212/) — anti-slop prompt from [Thariq (@trq212)](https://x.com/trq212/status/2136923689232855137). While implementing, keep a running list of taste and design decisions that weren't in the original prompt, then output them with the other options considered.
- [`miles-deutscher`](./prompts/miles-deutscher/) — ten prompts collected by [Miles Deutscher (@milesdeutscher)](https://x.com/milesdeutscher/status/2139145956973301949) from Lauren Tan, Tobi Lütke, Andrej Karpathy, Marc Andreessen, Thariq, Boris Cherny, Brian Armstrong (via Paul Graham), and Ethan Mollick. The slides only number the prompts; the titles in this repo were added for the collection.

## Install

Copy a skill folder into the skills directory for the agent you use. Examples:

```bash
# Codex / user-scope skills
mkdir -p "$HOME/.agents/skills"
cp -R danny/prompt-audit "$HOME/.agents/skills/"
cp -R jpp/skills/better "$HOME/.agents/skills/"
cp -R poteto/skills/poteto-mode "$HOME/.agents/skills/"
cp -R skills/design-principles "$HOME/.agents/skills/"
cp -R skills/project-goals "$HOME/.agents/skills/"
cp -R skills/empirical-research "$HOME/.agents/skills/"
cp -R skills/socratic-tutor "$HOME/.agents/skills/"
```

Claude Code can also install the upstream packs:

```text
/plugin marketplace add DannyMac180/skills
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

jjpstack's own README has the Claude Code hooks and T3 setup steps.

Prompts are markdown. Open the file and paste it into the agent. For Marko's set, start with [`prompts/marko-marinovic/README.md`](./prompts/marko-marinovic/README.md). For Thariq's prompt, start with [`prompts/trq212/taste-and-design-decisions.md`](./prompts/trq212/taste-and-design-decisions.md). For Miles Deutscher's set, start with [`prompts/miles-deutscher/README.md`](./prompts/miles-deutscher/README.md).

## Licenses

Each pack keeps its original MIT license:

- [`danny/LICENSE`](./danny/LICENSE) — Dan McAteer
- [`jpp/LICENSE`](./jpp/LICENSE) — joshp123
- [`poteto/LICENSE`](./poteto/LICENSE) — Lauren Tan
- [`skills/socratic-tutor/LICENSE.md`](./skills/socratic-tutor/LICENSE.md) — Jane Street Group, LLC
