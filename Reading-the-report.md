The first line of the report is the verdict.

| Verdict | Meaning |
|---|---|
| `PASSED THE CHECKS LISTED` | every declared check passed; read the "not run" rows before relying on it |
| `CHECKS INCOMPLETE` | nothing failed, but important checks were not declared |
| `DO NOT USE YET` | at least one check failed |

## The checks

| Check | Question it asks | If it fails |
|---|---|---|
| repeat | Does the same seed give the same result? | something random is not using the seed |
| step | Does the answer stay the same when the time step is halved, twice? | the step is too big, so any answer at that step is unreliable |
| ledger | Does every stock change by what went in minus what came out, at every row? | something appears or vanishes, or a flow is missing from the trace |
| always | Do the row rules hold? | the report names the rule, the row and the seed |
| extremes | Do zero and huge inputs behave sensibly? | a rule breaks at the edges |
| order | Does the answer survive a different acting order? | whoever goes first is favoured |
| known | Does the model match an exact answer? | a rule is coded wrong, or the case differs from the formula |
| seeds | Are there enough runs? | run more seeds |

## A failed check

The settlement model from the [ledger example](Commands#ledger), with the leak in its trace, fails like this:

```sh
python sw.py check leak.json
```

```text
# DO NOT USE YET

Question: How many of 12 settlers live through 112 days with one farm?

| Check | Result | What it says |
|---|---|---|
| repeat | pass | same seed, same result |
| ledger | **FAIL** | LEAK: seed 1: store is off by +24 first at row 51 (day 51), 6 row(s), +144 in all; seed 2: store is off by +24 first at row 53 (day 53), 5 row(s), +120 in all; seed 3: store is off by +24 first at row 54 (day 54), 4 row(s), +96 in all; seed 4: store is off by +24 first at row 54 (day 54), 6 row(s), +144 in all; seed 5: store is off by +24 first at row 53 (day 53), 4 row(s), +96 in all; seed 6: store is off by +24 first at row 53 (day 53), 4 row(s), +96 in all |
| seeds | pass | 30 seeds per arm |
| step | not run | does not apply, says the model's author: one step is one day of eating |
| always | not run | no "always" row rules (for example store >= 0) |
| extremes | not run | no "extremes": behaviour at zero or huge inputs is unknown |
| order | not run | no "order": acting in list order may favour the same agents |
| known | not run | no "known": never compared with an analytic or published answer |

## Result as the model stands

- survivors 7.067 ± 0.28 (95%), worst 10% at or below 6, range 6 to 8

## Assumptions

- none listed: add them to trust.json

63 runs. Files: not hashed; list them under files.

written: <folder>/report.md and report.json
about 62 runs at 0.062 s each, roughly 0 s
```

Find the cause and fix it before comparing options. A leak can be small and still decide who survives.

## The result lines

`fish 689.6 ± 6.7 (95%)` is the mean over all seeds with its 95% interval. `worst 10%` and `range` show the spread behind that mean. When options are compared, those the runs cannot separate from the best are named as such.
