# 2. Retries and races

From [Marko Marinovic](https://x.com/markomarinovic/status/2136861596882231364).

```
Assume every request, webhook and job runs twice, and that two copies run at the same moment.

Find every write that would duplicate, overwrite or lose data. Outline the failing test for each before proposing a fix. Prefer database constraints over checks in app code. Rank by damage, not by likelihood.
```
