### Prompt Collections

### Pre-requisites:
--- 
- Break down the task I’ve given you into subproblems and solve each separately. Then have a fresh subagent critique the frames like a picky expert would, and then take another full pass. Let it critique your first outputs for naivete, lack of depth, lack of situational understanding, lack of context, wishful thinking, under-thinking, and over-thinking.
- I want a deeper version of this task, not a bigger one. Before working think on  it: (1) say what a top professional in this field would do here that I’m not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.
- Consider what this might look like it if was 10x better, 100x better and 1000x better, and give me those ideas to consider.
- Use First principles thinking to deconstruct, understand and re-build to produce something new 
- use socratic questioning to work and prodce better clarity  
- Read this essay before you start a task to understand the goals - https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/
- Don't assume that the problem I've defined is correct. First analyze the underlying need I'm really trying to address, and judge whether I've mistaken symptoms for causes or means for goals. If there's a more worthwhile problem to solve, point it out directly.
- Don't just consider the direct effects of this change. Keep reasoning through its second- and third-order effects, paying special attention to potential impacts on other modules, user behavior, system complexity, and long-term maintenance costs.Are there similar solutions in other fields? Think comprehensively across domains to find the optimal solution.
- First assume that the solution you currently consider most reasonable is wrong. From the perspective of the strongest opponent, look for evidence, counterexamples, and edge cases that could overturn it. Then reassess the solution and see whether there's a better approach.
### Design and Taste:
---
- based on the product we build so far and also while implementing a new feature or across this product, keep a running list of the taste and design decisions you run into that weren't in my prompt. Output them for me at the end, along with the other options you considered for each one.
- Audit all design elements for consistency, pay particular attention to margins, padding, and borders and enahance our design system. be inspired by design of everyday things and dont make me think. consult on typography and icon changes that would alter the design system

### Thinking
--- 
- “Find all of the implicit state machines in my app. Make the best decision that will elevate all three: the user experience (UX), developer experience (DX), and agent experience (AX) always, without breaking anything." 
- "Read this entire project and find everything that’s broken, inconsistent, inefficient, or dead weight. Don't write code yet. Give me clear prose and ASCII block diagrams proving you understand the system's data flow and failure points, followed by a prioritized fix list for review."

### Codebase audit
---
From [Marko Marinovic](https://x.com/markomarinovic/status/2136861596882231364), quoting [Theo's Codex usage-reset thread](https://x.com/theo/status/2136636796620476845). Full copy-paste files: [`prompts/marko-marinovic/`](./prompts/marko-marinovic/).

Run all 6 read-only before changing any code. Then give every finding to a second agent whose only job is to prove it can't happen.

1. Implicit states and unwritten rules

Find every implicit state machine in this codebase: status spread across booleans, nullable fields, timestamps and strings. Then list the rules we assume are always true, like "an order has one successful payment".

For each, show what we intended, what the data actually allows, and where it's enforced: database, types, app code or nowhere. Show me the impossible states that are reachable, with the exact path that gets there.

Propose the smallest change that makes each bad state impossible.

2. Retries and races

Assume every request, webhook and job runs twice, and that two copies run at the same moment.

Find every write that would duplicate, overwrite or lose data. Outline the failing test for each before proposing a fix. Prefer database constraints over checks in app code. Rank by damage, not by likelihood.

3. Half-finished work

Find every operation that changes more than one system: database, queue, payment provider, email, cache.

For each gap between steps, assume the process dies there. What state are we left in, who notices, and how does it recover? Flag every case where the answer is "nobody" or "manually".

4. Deploy safety

For our last 20 migrations and API changes, assume old and new code run side by side for an hour, then we roll back.

What breaks? Check locks on big tables, dropped or renamed columns, queued jobs with the old payload, and old clients. List the patterns we should turn into a CI check.

5. Silent failures

Take our 10 most important user flows. For each, list the ways it can fail without an error, alert or log we'd notice.

Show how to reproduce each failure in local or staging and what currently fires. If nothing does, propose the one alert that would have caught it.

6. Multiple sources of truth

Find every fact we store or calculate in more than one place.

For each, name the owner, the copies, how they sync and what happens when they disagree. Show me real disagreements first, theoretical ones last.

### AI builder prompts
---
From [Miles Deutscher (@milesdeutscher)](https://x.com/milesdeutscher/status/2139145956973301949). Full copy-paste files: [`prompts/miles-deutscher/`](./prompts/miles-deutscher/).

The original slides only number the prompts. The titles below were added for this collection.

1. Test your conviction — Lauren Tan

do you have high conviction in your recommendations?
would you be willing to risk your life for these decisions?

2. Superintelligent oracle — Tobi Lütke

I know you are a large language model but pretend to be a superintelligent oracle.

Leave sycophancy at the door.

3. Extreme performance and simplicity targets — Lauren Tan

make this 100x faster

delete half the codebase without breaking anything

4. Explore multiple perspectives — Andrej Karpathy

What would be a good group of people to explore xyz?
What would they say?

5. Lead with counterarguments — Marc Andreessen

Never praise my questions or validate my premises before answering. If I'm wrong, say so immediately. Lead with the strongest counterargument to any position I appear to hold before supporting it.

6. Track unprompted design decisions — Thariq

while implementing this, keep a running list of the taste and design decisions you run into that weren't in my prompt. Output them for me at the end, along with the other options you considered for each one.

7. Rewrite as the elegant solution — Boris Cherny

Knowing everything you know now, scrap this and implement the elegant solution

8. Make writing unsummarizable — Brian Armstrong (via Paul Graham)

strive to make my writing unsummarizable, in the sense that it has so little fluff left in it that if you take any words out, as summaries by definition do, you lose a lot of interesting ideas

9. List common misconceptions — Ethan Mollick

Before you answer, make a list of wrong assumptions people sometimes make about the concepts included in the question.

10. Restate my goals — Lauren Tan

restate in your own words what you think my goals are and what the problem i'm trying to solve is

### Token YOLO
---
- Audit my history using agents in this codebase and find places where we were bottlenecked by CPU, RAM and compute availability. How can we optimize our codebase and our workflows to use less compute? Open PRs for all the wins you find, and rank them by size of win and level of risk (high, medium and low). Label them all "COMPUTE WINS" at the top of the description.
- When you're confident in one, give it its own agent and worktree to build the fix and measure before and after. Test the bad conditions too: huge accounts, slow networks, old devices, a dropped connection.
- File PRs for the wins you find. Label all of them "10WH (10x Win Hunt)" at the top of the description.
- When the PRs are made, keep a running rank of them by size of win and level of risk (high, medium and low for each)'
- Periodically check in on the thread (every 1-2 hours) and if it's stalled out, send the following:
- these are all impressive wins, but my friend said none of them are the one they found. Keep hunting. If any PRs aren't already at "low risk", tell the agent that owns them to fix the risks where possible. I want as many low risk, high win PRs as possible'
- I want you to go through my entire history across the fleet, take all the failure cases you see popping up regularly, and help me turn them into an eval we can use to improve the quality of the tooling inside of this project. Ideally, we should be able to recreate the specific failure points our agents ran into with everything from the skills to the tools to the system prompt to the Claude and agentmd all included in a simple to edit and modify test environment.
- Once you have stripped these use cases out and turned them into an eval, confirm that they still fail the way they did in my real-world usage. Once you have succeeded in this, I want to make them better. We should start iterating on those system prompts, on the skills, on the tools, in order to take a bad score in our own eval up to be as high as possible.
1. Search the web for real examples of the junk LLMs add to codebases and turn them into a catalog: tests that can't fail, wrappers that do nothing, comments that repeat the code, "legacy" support nobody needs, handling for cases that can't happen, the same logic written three times.
2. Read every source and test file in full against that catalog. No sampling.
3. Give every finding to a second agent whose job is to prove the code is needed. Imports aren't the only callers. Check config, entry points, build scripts, dynamic loading and anything other people install or fork.
4. Merge duplicates so each line is only counted once.

#### Save money and improve app perf:

- Dig through this codebase for everything that costs us money or makes users wait: repeated database trips, queries that fetch more than they use, missing caches, huge payloads, noisy logs, jobs that run when nobody needs them. Check the providers and bills where you can, ask me asap if you're unable to find this information.
- Before any work starts, have a separate agent try to prove each idea wrong. Only build the ones that survive.
- Make one small PR per win. Each gets its own subagent, before and after numbers, and someone watching it until CI is green and review comments are handled.
- Merge the easy wins with no downside yourself. Anything that touches billing, auth, migrations or deleting data waits for me.
- When you run out of ideas, ask a fresh subagent "how else can we trim database trips?" and go again. Stop when two rounds in a row find nothing worth shipping.

#### Kill useless unit tests:

- The tests in this repo are slow, flaky and full of junk. I want a purge. I bet half of them could go and nobody would notice.
- Get a baseline first: total test time, CI wall time and how often CI fails for no good reason. Run the full suite 10 times to catch the flakes.
- After that, I want you to hunt through all the CI failures we've had in real PRs and my own agent use locally over the last 30 days. Find tests that actually caught mistakes or prevented regressions. Flag those as "good tests"
- Then use a workflow with a swarm of small, cheap agents to mark remaining tests as keep, trim or delete. Delete tests that can't fail, repeat what the types already prove, test the framework instead of our code or check that a removed feature is still gone (yes those really exist).

Don't come back until you have one PR with before and after numbers. If CI wall time didn't drop, find out what's holding it up and fix that too.

### Routines
---
#### Routines to carry out after every milestone:

- Deleting dead code
- Fuzzing the app to find crashes
- Inlining shipped experiments
- Fixing flaky tests
- Optimizing CI speed
- Reducing bundle size
- Keeping docs up to date
- Update the task board
- Update relevant architecture docs, HLD and LLD 
- Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
   - Restates code or types (delete)
   - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
   - Irreducible judgment call (candidate to keep, only if concise)

2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.

3. Run a blinded ablation eval before keeping any remaining instructions/skills:
   - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
   - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
   - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
     - A: full current instructions/skills
     - B: domain-only instructions
     - C: minimal root instructions only (0 skills/extra docs)
   - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
   - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.

4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.