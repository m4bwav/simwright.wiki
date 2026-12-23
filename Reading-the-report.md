The first line of the report is the verdict.

| Verdict | Meaning |
|---|---|
| `PASSED THE CHECKS LISTED` | every declared check passed; read the "not run" rows before relying on it |
| `CHECKS INCOMPLETE` | nothing failed, but the step or the balance was not declared, or a check ran and could not tell |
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
| seeds | Are there enough runs, and do they differ? | run more seeds, or pass the seed on to the generator |

Two more rows stand in the table only when they have something to say, always as `cannot tell`. `options` means that every option gave the same output. `scale` means that the result is below 0.00000000002, where rounding dust begins: print it in a smaller unit.

## Not run, and cannot tell

`not run` means that the check was not declared, or that you gave a reason why it does not apply. `cannot tell` means that it ran and could not decide. The line says why, and what to do. A setting that [changes nothing](The-trust-file#when-a-setting-changes-nothing) is one reason. These are the others.

### The runs differ too much

```text
| step | cannot tell | runs differ so much that profit could be 50 (44%) off at a smaller step without a sign of it. Use more seeds, about 130, or set "tol_abs" to the change that matters |
```

Use more seeds, or name the change that would matter to you under `tol_abs`.

### The trace has too few digits

This is the fish stock with two digits in its trace:

```text
| ledger | cannot tell | cannot tell whether every total balances: fish is off by up to 21 (2.9% of the largest number in its ledger); store is off by up to 90 (3.2% of the largest number in its ledger). Few digits or 32-bit numbers explain that, and so would a small leak: write every digit, and keep the stock in 64 bits |
```

Write every digit and run it again. When rounding explains less than 1%, the check passes and the row says how much it is.

### There are no more seeds

Here every seed is a year of the past, from `"first_seed": 1996` on, and there are 30 of them:

```text
| seeds | cannot tell | 30 seeds per arm; the claim of arm 10000 may hold by luck, because it could not be tried on more seeds: the model stopped with exit code 1: python years.py 2026 10000 |
```

The tank was never empty in those 30 years, and that is too little to show 95%. Between two options, 30 years without a miss are enough for `"need": 0.9`. For more, draw new years from the old ones, so that the model has as many seeds as it needs.

## A step that is too big

This is the fish stock from [Getting started](Getting-Started), worked out with a simpler formula (`--method euler` in `run`) and a step of four years:

```sh
python sw.py check bigstep.json
```

```text
| step | **FAIL** | UNRELIABLE at this step: dt 4 to 1: most runs lie between 332.1 and 803.1, then between 661.3 and 724 |
```

```text
## fish at each step size

| Step | fish |
|---|---|
| dt 4 | 629.6 ± 69, holds 93% |
| dt 2 | 695.7 ± 12, holds 100% |
| dt 1 | 689.5 ± 8.3, holds 100% |
```

The mean moves by 9%. The worst tenth of the runs ends at or below 332 fish instead of 661, and a claim that holds in every run seems to break in some. "Most runs" are 8 of 10, first at the step you use, then at the smallest. A line that begins with `at 2 only` would mean that the middle size disagrees with both others: look for an event that some step sizes miss.

## A total that does not balance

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
about 62 runs at 0.084 s each, roughly 0 s
```

Find the cause and fix it before comparing options. A leak can be small and still decide who survives.

## The result lines

`fish 689.6 ± 6.7 (95%)` is the mean over all seeds with its 95% interval. `worst 10%` and `range` show the spread behind that mean. After a claim stand the share of the runs in which it held, the range that share may have, and the share it needs. `93.9% of 82 runs` counts further runs: see below.

`a change in a mean below 8% would not show` is the limit of what these runs can find: a smaller error may be there. More seeds make it smaller.

When options are compared, `not separable from B` names those that only luck sets apart from the best. With `(at dt 0.25)` behind the name, the lead is mostly gone at that step.

## Options and a claim

With `holds` in the trust file, the best option is the one with the best metric among those whose claim holds. Take the rain tank of a mountain hut. It should cost little, and be empty in at most 5 of 100 seasons:

```text
| seeds | pass | 30 seeds per arm, and 52 more for arm 9000, 27 more for arm 10000, because what looks best may hold its claim by luck |
```

```text
- Best: 10000, not separable from 9000 (if its claim holds); judged by cost among the options that meet the claim
- 8000: cost 1280; "empty_days == 0" in 87% of runs (70% to 95%), needs 95%
- 9000: cost 1390; "empty_days == 0" in 93.9% of 82 runs (87% to 97%), needs 95%
- 10000: cost 1500; "empty_days == 0" in 100% of 57 runs (94% to 100%), needs 95%
```

The tank of 9000 litres costs less, and in the first 30 seasons it was empty in one. But the option that looks best may owe that to luck. So `check` tries it in further seasons, until its claim is sure or fails. Here it fell to 93.9%, and the next best got its turn. `(if its claim holds)` means that 9000 litres may still be enough, because the range goes up to 97%.

When no option meets the claim, the line tells two cases apart. With tanks of 8800 and 9000 litres, bad luck may be the reason:

```text
- Best: 9000, not separable from 8800; no option met the claim in these runs, but more seeds may show that one does; judged by how often it holds, then by cost
```

More seeds narrow the range. With `--seeds 300` it is 91% to 96% for 9000 litres, so a claim that sits right at its limit can stay open. With tanks of 5000 and 6000 litres it cannot be luck:

```text
- Best: 6000, not separable from 5000; no option meets the claim, so judged by how often it holds, then by cost
```
