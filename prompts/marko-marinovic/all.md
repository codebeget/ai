# 6 prompts I'd add

From [Marko Marinovic](https://x.com/markomarinovic/status/2136861596882231364), quoting [Theo's Codex usage-reset thread](https://x.com/theo/status/2136636796620476845).

---

6 prompts I'd add:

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

Run all 6 read-only before changing any code. Then give every finding to a second agent whose only job is to prove it can't happen.
