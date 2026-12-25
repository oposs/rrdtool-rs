# Notes for the event model

Status: notes. The event model is not designed yet. States moved here from the
time series model, because a state is closer to a status message with an expiry
than to a number.

## State

A state is a name from a list, for example `up`, `down`. It holds from its
report until the next one, but not longer than its lifetime `h`. For two
neighbouring reports `(t1, s1)` and `(t2, s2)`:

```
state(t) = s1        for t1 <= t < min(t2, t1 + h)
           unknown   for t1 + h <= t < t2
```

For the last report, `t2` is infinite. A query ends at the engine clock, so the
state never reaches into the future.

## Summary of a step

| Field | Definition |
|---|---|
| `duration[s]` | time in the step with state `s`, for each state |
| `changes` | number of reports in the step that differ from the one before |
| `last` | state of the last report in the step |
| `count` | number of reports in the step |

The known time is the sum of all `duration[s]`. The share of a state is
`duration[s]` divided by the known time. Summaries of neighbouring steps can be
combined: `duration[s]`, `changes` and `count` add up, and `last` comes from the
later step that has one.

## Example

Step 300, lifetime 120. Reports: `up` at 0, `down` at 100, `up` at 130, `up` at
300. The state is unknown from 250 to 300.

| Step | `duration[up]` | `duration[down]` | known | `changes` | share of `up` |
|---|---|---|---|---|---|
| (0, 300] | 220 | 30 | 250 | 2 | 0.88 |
