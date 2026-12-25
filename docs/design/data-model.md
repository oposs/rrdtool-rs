# Time series data model

Status: draft for review. This document defines what the data means. It does
not define how data is stored on disk or how operations run. Those parts
follow in `operations.md` and `storage.md`. States and events follow in their
own document; first notes are in [event-model-notes.md](event-model-notes.md).

Formulas use real numbers and exact time. The section [Laws](#laws) says what
an implementation with floating point numbers must achieve.

## Goals

- Every time series definition that RRDtool 1.x accepts can be expressed in
  this model and gives the same numbers. Intended differences are listed in
  [Mapping from RRDtool 1.x](#mapping-from-rrdtool-1x).
- Late readings, corrections and deletions are normal operations.
- The meaning of a stored number does not depend on the choice of tiers.

## Overview

```
Store
  Policy *            raw retention, tiers
  Series *            labels, type, base step, settings, one policy
    Readings          the only truth: time -> value
    Base records      derived: one per base step, not always stored
    Tier *            derived: one record per step of the tier
      Record          known time and the fields of the chosen functions
```

- A **reading** is a value with a timestamp, as sent by the data source.
- A **segment** is a statement about a span of time, derived from readings.
- A **step** is one interval of a fixed time grid.
- A **base step** is the interval over which segments are averaged first.
- A **record** summarises one step.
- A **function** says which fields a record has and how to combine them.
- A **tier** is a sequence of records with one step length and one retention.

Readings are the only input. Everything else is a function of the readings and
the settings. While the readings exist, every record can be calculated again.

## Time

Time is counted in whole units of the series precision `p`, for example 1 s or
1 ms. An arriving timestamp is rounded down to a multiple of `p`.

A step of length `w` covers `S = (a, b]` with `a = k * w` and `b = a + w`, for
an integer `k`. The end belongs to the step and the start does not. A reading
at exactly `b` belongs to the step that ends at `b`. `|S|` is the length of `S`.

All series share this grid. Steps of equal length line up between any two
series, whatever the times of their readings.

## Identity

A series is identified by its labels, a map from name to text:

```
host=router1  interface=eth0  metric=in
```

- Two series are the same if their label maps are equal. The order has no
  meaning.
- A different label value is a different series. A label must not hold a value
  that changes often, such as a process ID.
- Labels select series in queries, in policy rules and in the file grouping.

A series also has **notes**, a second map for facts such as location or
contact. Notes can change at any time and are not part of the identity.

A series imported from RRDtool 1.x has the labels `file` and `ds`.

## Series settings

| Setting | Meaning | Default |
|---|---|---|
| `type` | how readings become segments, see [Types](#types) | none |
| `base` | length of the base step | none |
| `heartbeat` | longest time `h` that one reading can account for | none |
| `precision` | unit of time, `p` | 1 s |
| `min`, `max` | allowed range of the segment value | unlimited |
| `validity` | when a base step counts as valid: `half` or `1x` | `half` |
| `collision` | what a second reading at the same time does | `overwrite` |
| `limit` | highest number of readings per interval of reading time | 10 per second |
| `future` | how far a timestamp may lie ahead of the engine clock | 10 min |

A setting without a default must be given. `base` is a multiple of `precision`.
The type of a series never changes.

With precision 1 s, there can be at most one reading per second. The default
limit then has no effect.

An ordered list of rules assigns a policy to each series. The first rule whose
labels match applies. A series can also name its policy directly.

## Readings

The readings of a series are a finite map from time to value:

```
R : Time -> Value
Value = number | UNKNOWN
```

A number is a 64-bit float, a signed 64-bit integer or an unsigned 64-bit
integer. Counters keep their integer value, because a 64-bit float cannot hold
every 64-bit counter reading.

Two changes exist:

```
put(R, t, v)   = R with t -> v
delete(R, t)   = R without t
```

A late reading, a correction and a normal reading are all a `put`. The model
does not distinguish them.

One update can carry one timestamp and values for many series. It means one
`put` for each series. Storing the shared timestamp only once is a matter for
the storage and has no effect on the model.

A `put` is checked in this order:

1. `t` lies more than `future` ahead of the engine clock: rejected.
2. `t` is not after the frozen boundary `F` (see [Retention](#retention)):
   rejected.
3. `R` already has a reading at `t`: `collision` decides.
   - `overwrite`: the new value replaces the old one.
   - `keep-first`: the new value is ignored without an error.
   - `reject`: the new value is ignored and the caller gets an error.
4. The limit is reached for the interval that contains `t`: dropped.

A `delete` is rejected if `t` is not after `F`.

The series counts rejected and dropped readings, one counter for each reason.
The limit protects the store against a sender that is broken or hostile. It is
not a method to reduce data. For late readings the engine may apply it later,
during cleanup.

## Types

### Types that describe a span of time

Two neighbouring readings `(t1, v1)` and `(t2, v2)`, with `t1 < t2` and no
reading between them, give one segment. It covers `(t1, t2]`.

| Type | Segment value |
|---|---|
| `GAUGE` | `v2` |
| `DERIVE`, `DDERIVE` | `(v2 - v1) / (t2 - t1)` |
| `COUNTER` | `wrap(v2 - v1) / (t2 - t1)` |
| `DCOUNTER` | `(v2 - v1) / (t2 - t1)`, unknown after a reset |
| `ABSOLUTE` | `v2 / (t2 - t1)` |

`DERIVE` and `COUNTER` take integers. `DDERIVE` and `DCOUNTER` take floats.

```
wrap(d) = d                   if d >= 0
          d + 2^32            if d < 0 and d + 2^32 >= 0
          d + 2^64            otherwise

reset(v1, v2) = (v2 > 0 and v2 < v1) or (v2 < 0 and v2 > v1)
```

The segment is unknown if one of these is true:

- `t2 - t1 > h`
- a value that the formula uses is `UNKNOWN`
- the segment value lies outside `min` to `max`
- the type is `DCOUNTER` and `reset(v1, v2)` is true

For all types except `GAUGE`, the value is a rate per second. Its integral over
time is an amount, for example bytes or messages.

The first reading of a series has no segment, because nothing is known about
the time before it. The time after the last reading is unknown until the next
reading arrives.

### COMPUTE

A `COMPUTE` series has no readings. Its value in a base step is the result of an
RPN expression over the base means (see [Base records](#base-records)) of other
series in the same base step. The inputs must have the same base step. An input
without a valid base mean is `UNKNOWN` in the expression. The operators
`COUNT`, `PREV`, `TIME` and `LTIME` are not allowed, as in RRDtool 1.x.

### SAMPLE

A sample has no duration, for example the latency of one request. It creates no
segment. `heartbeat`, `validity` and `xff` have no meaning for this type.

## Base records

Let `f(t)` be the value of the segment that covers `t`. For a base step `B`:

```
known(B)     = total time in B where f is known
integral(B)  = integral of f over the known time in B
m(B)         = integral(B) / known(B)                    the base mean
```

A segment that crosses the end of a base step is cut there. Each part keeps the
value of the segment, so an amount is split in proportion to time.

A base step is **valid** if `known(B) > 0` and the `validity` rule holds:

- `half`: `known(B) >= |B| / 2`.
- `1x`: the rule of RRDtool 1.x. Let `E` be the segment that covers the end of
  `B`. `E` must not be longer than the heartbeat, and the unknown time in `B`
  before `E` must not exceed `|B| / 2`. Unknown time inside `E` is not counted.

For `COMPUTE`, `m(B)` is the result of the expression. If it is a number, the
base step is valid with `known(B) = |B|` and `integral(B) = m(B) * |B|`.
Otherwise `known(B) = 0`.

The base mean is the reason why the base step exists. Two counter readings that
are close together can give a very high rate, although the counter went up by
only 1. Averaged over a base step, this rate has little weight. A minimum or
maximum is always a minimum or maximum of base means, and a query result names
the base step, for example "max of 1 min means".

## Functions

Each tier has a set of functions. The default is `average`, `min`, `max`.

Every record has these fields, whatever its functions are:

- `known`: known time in the step.
- `valid`: number of valid base steps.
- `count`: number of readings with a time in the step.

A function adds its own fields. It is defined by three parts: the value for one
base step, the way to combine two neighbouring records, and the result.

| Function | From base step `B` | Combine | Result |
|---|---|---|---|
| `average` | `integral(B)` | add | `integral / known` |
| `average-1x` | `m(B)` if valid, else 0 | add | sum / `valid` |
| `min` | `m(B)` if valid | smaller | the field |
| `max` | `m(B)` if valid | larger | the field |
| `first` | `m(B)` if valid | earlier | the field |
| `last` | `m(B)` if valid | later | the field |
| `histogram` | bucket of `m(B)` if valid | add per bucket | percentiles |
| `peak-min` | smallest known `f(t)` in `B` | smaller | the field |
| `peak-max` | largest known `f(t)` in `B` | larger | the field |

- `average` also gives the total amount, `integral`, for all rate types. The
  total counts only known time.
- `peak-min` and `peak-max` exist for `GAUGE` only.
- A missing field is ignored when records are combined.

For `SAMPLE`, each reading that is not `UNKNOWN` takes the place of a valid base
step: `m` is the value of the reading, and `average` is the sum of the values
divided by their number.

New functions can be added if they have these three parts.

## Tiers

A policy has a raw retention `r` and an ordered list of tiers. Each tier `i` has
a step length `w_i`, a retention `r_i`, a set of functions and a default `xff`:

```
raw            2 d
5 min          90 d        average, min, max, histogram
1 h            5 y         average, min, max, histogram
1 d            unlimited   average, max
```

The records of the first tier are combined from base records. Each other tier
has a **source**, an earlier tier in the list, and is combined from the records
of its source. If several tiers qualify, the source is the one with the longest
step, and among equal ones the first in the list.

The conditions are:

- `w_1` is a multiple of the base step.
- `w_i` is a multiple of the step length of its source.
- The source has all functions of tier `i`.
- `r >= w_1 + h`, so that a step is complete before its readings expire.
- The retention of the source is at least `r + w_1 + w_i`, so that a record can
  be combined again as long as readings can change.

Two tiers may have the same step length and different functions or retentions.

A classic round robin archive is a tier with a limited retention. A perpetual
series is a tier with unlimited retention.

## Query results

A query asks for a function and a step length. The result is `UNKNOWN` if it has
no field or its divisor is 0. It is also `UNKNOWN` if too much of the step `S` is
missing:

```
known / |S| < 1 - xff             validity half
valid / (|S| / base) < 1 - xff    validity 1x
```

`xff` comes from the tier unless the query gives another one. A record always
stores `known` and `valid`, so another `xff` needs no new data.

Math over several series works on steps of equal length. The grid makes them
line up. Shared timestamps are not needed for it.

## Changes and affected steps

A change at time `t` affects a limited span. Let `prev` and `next` be the
times of the readings before and after `t`.

| Type | Affected span |
|---|---|
| types that describe a span of time | `(prev, next]` |
| `COMPUTE` | the base steps affected in its inputs |
| `SAMPLE` | `t` |

If `prev` or `next` does not exist, the span starts or ends at `t`.

Only records whose step touches the affected span can change. The base records
are calculated from readings, the records of the first tier from base records,
and the records of each other tier from its source.

The engine may do this when a query reads the step, or during cleanup. The
result is the same (see [Laws](#laws)).

## Retention

The **frozen boundary** follows from the engine clock `now`:

```
F = floor((now - r) / w_1) * w_1
```

- Readings after `F` can change. Readings up to `F` can expire.
- The last reading at or before `F` is kept, because the first segment after
  `F` needs it.
- A record of the first tier with an end at or before `F` is frozen. It never
  changes again.
- A change after `F` can affect a span that begins before `F`. Only the part
  after `F` is calculated again.
- For a `COMPUTE` series, `F` is the latest boundary among its own policy and
  its inputs.

## Changes of settings

- **Tiers.** Tiers can be added, removed or changed at any time. A new retention
  applies to all data. A new tier or function covers old data as far as readings
  or a suitable source exist.
- **Base step.** A new base step takes effect at the next end of a step of the
  longest tier, for example at midnight UTC with a 1-day tier. The series keeps
  the list of its base steps with their start times. No record contains two base
  steps. A query across the change returns both parts and marks the border.
- **Precision.** A new precision applies to new readings.

## Derived series

Holt-Winters forecasting is not a function in the sense above, because each
forecast depends on all earlier values. One late reading would change every
record after it. It belongs to a layer above the tiers. That layer reads a tier
and writes its results as series of their own. It must be able to express the
`HWPREDICT`, `MHWPREDICT`, `SEASONAL`, `DEVSEASONAL`, `DEVPREDICT` and
`FAILURES` archives of RRDtool 1.x.

## Laws

These statements must hold for every implementation. They become automatic
tests.

1. **Order.** The records depend on the readings, not on the order of arrival.
   This holds for changes at different times, if no reading is dropped by the
   limit and no affected span reaches before `F`. Changes at the same time
   apply in the order in which the engine accepts them.
2. **Combination.** For neighbouring spans `X` and `Y` of whole base steps,
   `record(X + Y) = combine(record(X), record(Y))`.
3. **Cleanup.** Cleanup does not change the answer to any query that the
   retained data can answer.
4. **Locality.** A change does not alter any record that its affected span does
   not touch.
5. **Accounting.** `0 <= known <= |S|` for each record, except for `SAMPLE`.
6. **Tier independence.** The value of a function for a step does not depend on
   which tiers exist.

With floating point numbers, the result of a sum depends on the order of the
additions. The engine therefore always uses one order: segments by time for base
records, and source records by time for each tier. With this rule, laws 1, 3 and
4 hold bit for bit. Laws 2 and 6 hold within rounding error.

## Worked examples

Times are seconds. The examples become test cases.

### Example 1: GAUGE with irregular readings

Base step 60, heartbeat 120. Readings: 10 at 0, 10 at 50, then 100 at each
second from 51 to 60.

| Step | `known` | `integral` | `average` | `min`, `max` | `peak-min` | `peak-max` |
|---|---|---|---|---|---|---|
| (0, 60] | 60 | 50 * 10 + 10 * 100 = 1500 | 25 | 25 | 10 | 100 |

The average of the 11 readings is 91.8. It is not the mean over time.

### Example 2: late GAUGE reading

Base step 300, heartbeat 600. Readings: 20 at 0, 20 at 240, 50 at 540, 50 at
600. Then 30 arrives for time 420. Its affected span is (240, 540].

| Step | `integral` before | `average` before | `integral` after | `average` after |
|---|---|---|---|---|
| (0, 300] | 7800 | 26 | 6600 | 22 |
| (300, 600] | 15000 | 50 | 12600 | 42 |
| (0, 600], combined | 22800 | 38 | 19200 | 32 |

### Example 3: COUNTER across the end of a step

Base step 60, heartbeat 120. Readings: 0 at 0, 900 at 90, 1500 at 120. The
segments are 10 per second for (0, 90] and 20 per second for (90, 120].

| Step | `integral` | `average` |
|---|---|---|
| (0, 60] | 600 | 10 |
| (60, 120] | 30 * 10 + 30 * 20 = 900 | 15 |

The sum of the integrals is 1500, the increase of the counter.

A 32-bit counter that goes from 4294967000 to 704 increased by 1000.

### Example 4: ABSOLUTE with an incomplete step

Base step 60, heartbeat 120, validity `half`. Readings: 0 at 0, 120 at 60, 90
at 150.

| Step | `known` | `integral` | `average` with `xff` 0.5 |
|---|---|---|---|
| (0, 60] | 60 | 120 | 2 |
| (60, 120] | 60 | 60 | 1 |
| (120, 180] | 30 | 30 | 1 |

With `xff` 0.2, the last average is `UNKNOWN`.

### Example 5: the base step gives min and max their meaning

A `COUNTER` is read every 60 s. Its rate is 10 per second for four minutes and
60 per second in the fifth.

| Base step | `average` of (0, 300] | `max` of (0, 300] |
|---|---|---|
| 60 | 20 | 60 |
| 300 | 20 | 20 |

### Example 6: average and average-1x

Base step 60, heartbeat 60. `GAUGE` readings: 10 at 0, 10 at 60, `UNKNOWN` at
80, 40 at 120. The time from 60 to 80 is unknown.

| Step | `known` | `valid` | `average` | `average-1x` |
|---|---|---|---|---|
| (0, 120] | 100 | 2 | (600 + 1600) / 100 = 22 | (10 + 40) / 2 = 25 |

### Example 7: SAMPLE

Tier step 60. Readings: 12 at 5, 18 at 6, 90 at 40.

| Step | `count` | `average` | `min` | `max` |
|---|---|---|---|---|
| (0, 60] | 3 | 120 / 3 = 40 | 12 | 90 |

## Mapping from RRDtool 1.x

| RRDtool 1.x | This model |
|---|---|
| RRD file | series with the same `file` label |
| DS | series, the name is in the `ds` label |
| DST | type |
| update | one `put` per series, at any time after `F` |
| step | base step |
| PDP | base mean |
| RRA | tier with one function |
| CDP | record |
| CF `AVERAGE` | function `average-1x` |
| CF `MIN`, `MAX`, `LAST` | functions `min`, `max`, `last` |
| heartbeat, min, max | the same |
| xff | default `xff` of the tier |
| rows | retention |
| `pdp_prep`, `cdp_prep` | not needed; records are calculated from readings |
| Holt-Winters RRAs | derived series |

An import uses validity `1x`. The archives of one RRD file do not depend on each
other, while a tier needs a source. The import therefore adds a tier with the
base step, and adds functions or retention to a tier where a later one needs
them. The additions do not change any result.

Intended differences:

- **Late updates.** 1.x rejects an update that is not newer than the last one.
- **Counter wrap at 32 bits.** 1.x adds `2^32 - 1` to a negative difference, so
  its result is 1 too low. This model adds `2^32`.
- **`DCOUNTER`.** The 1.x manual describes a counting direction that is detected
  and locked. The 1.x code compares only two neighbouring readings. This model
  follows the code.

## Open questions

1. Which bucket layout does `histogram` use?
2. What does an imported 1.x value contain? The archive has the average, but not
   the known time inside each PDP.
3. How does 1.x `LAST` behave if the last PDP of a row is unknown? A test
   against `librrd` must settle this and the other rules for unknown data.
