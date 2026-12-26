# ai

Personal AI setup: one repo that vendors the skill packs from Danny, Josh, and Poteto, plus copy-paste prompts.

Each pack stays in its own folder so licenses, docs, and install paths stay intact. Skill names do not collide across the three packs. Prompts live in [`prompts/`](./prompts/).

## Sources

| Folder | Upstream | Snapshot |
|---|---|---|
| [`danny/`](./danny/) | [DannyMac180/skills](https://github.com/DannyMac180/skills) | `02d6036` |
| [`jpp/`](./jpp/) | [joshp123/jjpstack](https://github.com/joshp123/jjpstack) | `26ce3a8` |
| [`poteto/`](./poteto/) | [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan | `3f7f415` from [cursor/plugins](https://github.com/cursor/plugins) |
| [`prompts/`](./prompts/) | Copy-paste prompts collected in this repo | see [`prompts/README.md`](./prompts/README.md) |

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

## prompts

Copy-paste prompts. See [`prompts/README.md`](./prompts/README.md).

- [`marko-marinovic`](./prompts/marko-marinovic/) — six codebase-audit prompts from [Marko Marinovic](https://x.com/markomarinovic/status/2136861596882231364), quoting [Theo's Codex usage-reset thread](https://x.com/theo/status/2136636796620476845). Run all six read-only, then give every finding to a second agent whose only job is to prove it can't happen.

## Install

Copy a skill folder into the skills directory for the agent you use. Examples:

```bash
# Codex / user-scope skills
mkdir -p "$HOME/.agents/skills"
cp -R danny/prompt-audit "$HOME/.agents/skills/"
cp -R jpp/skills/better "$HOME/.agents/skills/"
cp -R poteto/skills/poteto-mode "$HOME/.agents/skills/"
```

Claude Code can also install the upstream packs:

```text
/plugin marketplace add DannyMac180/skills
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

jjpstack's own README has the Claude Code hooks and T3 setup steps.

Prompts are markdown. Open the file and paste it into the agent. For Marko's set, start with [`prompts/marko-marinovic/README.md`](./prompts/marko-marinovic/README.md).

## Licenses

Each pack keeps its original MIT license:

- [`danny/LICENSE`](./danny/LICENSE) — Dan McAteer
- [`jpp/LICENSE`](./jpp/LICENSE) — joshp123
- [`poteto/LICENSE`](./poteto/LICENSE) — Lauren Tan
