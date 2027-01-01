# 1. Implicit states and unwritten rules

From [Marko Marinovic](https://x.com/markomarinovic/status/2136861596882231364).

```
Find every implicit state machine in this codebase: status spread across booleans, nullable fields, timestamps and strings. Then list the rules we assume are always true, like "an order has one successful payment".

For each, show what we intended, what the data actually allows, and where it's enforced: database, types, app code or nowhere. Show me the impossible states that are reachable, with the exact path that gets there.

Propose the smallest change that makes each bad state impossible.
```
