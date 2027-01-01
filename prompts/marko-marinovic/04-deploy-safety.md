# 4. Deploy safety

From [Marko Marinovic](https://x.com/markomarinovic/status/2136861596882231364).

```
For our last 20 migrations and API changes, assume old and new code run side by side for an hour, then we roll back.

What breaks? Check locks on big tables, dropped or renamed columns, queued jobs with the old payload, and old clients. List the patterns we should turn into a CI check.
```
