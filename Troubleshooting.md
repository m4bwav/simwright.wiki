Messages that start with `sw.py:` mean the input was wrong or the model did not run (exit code 2).

## "run" has no {seed}

```sh
python sw.py check noseed.json
```

```text
sw.py: "run" has no {seed}: make the seed settable first. If the model has no randomness, say so in words: "seeds": "no randomness, because ..."
```

Add a seed argument to the model and put `{seed}` in the `run` command. A model without randomness needs none; say so under `seeds`.

## unknown keys

```sh
python sw.py check typo.json
```

```text
sw.py: typo.json has unknown keys ['ledger']; known keys are ['always', 'arms', 'assumptions', 'better', 'extremes', 'files', 'first_seed', 'holds', 'known', 'ledgers', 'metric', 'need', 'order', 'params', 'question', 'run', 'seeds', 'steps', 'timeout', 'tol', 'tol_abs', 'trace_args', 'workers']
```

A key is misspelt. Here `ledger` should be `ledgers`.

## metric is not in the output

```sh
python sw.py check nometric.json
```

```text
sw.py: metric 'alive' is not in the output; it has ['seed', 'store', 'survivors']
```

`metric` must be one of the names the model prints. A setting of the model is no result, so it does not count.

## never reaches the model

```text
sw.py: 'dt' never reaches the model: "run" has no {dt}
```

The name stands under `params` or `steps`, but `run` never passes it on. Add it to the command, for example `--dt {dt}`, or remove it.

## A value is refused

```text
sw.py: "tol" is a share below 1: 5% is 0.05; it is 5
```

The message says which shape the value must have, then shows what the file holds.

## cannot read the file

```sh
python sw.py check nothere.json
```

```text
sw.py: cannot read nothere.json: [Errno 2] No such file or directory: 'nothere.json'
```

Check the path. The `run` command is started from the folder that holds the trust file.

## sw_model.py is missing

```sh
python alone/sw.py known
```

```text
sw.py: sw_model.py is missing; it belongs beside this file, so copy both
```

The script is two files. If you copied `sw.py` into a project before version 0.3.0, copy both now.

## cannot start

```sh
python sw.py check js/noprogram.json
```

```text
sw.py: cannot start model.mjs: it is not a program; put its interpreter first, as in "node model.mjs"
```

```sh
python sw.py check js/nowhere.json
```

```text
sw.py: cannot start bin/model.exe: it is not in <folder>/js and not on the PATH
```

The program is looked for beside the trust file, then on the PATH. A relative path starts at the trust file, not at the folder you are in.

## the model printed null

```sh
python sw.py check js/null.json
```

```text
sw.py: the model printed null for ['fish'], which is how JavaScript and others write NaN or infinity: node model.mjs --seed 1 --dt 0.25 --harvest 0.25 --noise 0.1 --years 60 --fault null
```

Something in the model became NaN or infinite. Look for a division by zero, the root of a negative number, or a step that is too big.

## more values than the header has names

```sh
python sw.py check js/comma.json
```

```text
sw.py: trace row 1 has more values than the header has names. A decimal comma does that: write 1.5, not 1,5
```

The trace is a CSV file, so `1,5` reads as two values.

## the model ran past its time

```sh
python sw.py check endless.json
```

```text
sw.py: the model ran past 2 s: python endless.py 1
```

The model never ended, or needs longer. Give it a rule that always stops the run, or raise `timeout` in the trust file.

## the model stopped with an exit code

```text
sw.py: the model stopped with exit code 1: python crash.py 3
no such village

Other runs were going at the same time. If they share a file or a port, set "workers": 1
```

The first line shows the command that failed, the next ones what the model wrote. Run that command by itself in the folder of the trust file. If it works there, the runs may be in each other's way: set `"workers": 1`.

## the same seed gives different results

```text
| repeat | **FAIL** | the same seed gives different results for fish, store: look for an unseeded generator, set or dict order, the clock, or a file that runs at the same time share ("workers": 1) |
```

Something random does not use the seed. In JavaScript that is `Math.random()`, in Python a call such as `random.random()` instead of a generator made with `random.Random(seed)`.

## every run gives exactly the same output

```text
| step | **FAIL** | UNRELIABLE at this step: dt 1 to 0.25: every run gives exactly the same output, so the setting may not be wired into the model. If it is, print a number that it should change, or say why it changes nothing in "same_ok" |
```

The model takes the setting and does not use it: look for the place where it should be read. Or it does use it, and the output is too coarse to show that. Whether a colony lives is a yes or no, and often every run gives the same one. Print another number that the setting changes, such as the lowest stock.

If it is right that nothing changes, write the reason under `same_ok`.

## every option gives exactly the same output

The rules may never read the option, although its price is worked out from it. [What counts as a difference, and what to print](Reading-the-report#every-option-gives-the-same-output).

## already has model.py

```sh
python sw.py new agents --kind agents
```

```text
sw.py: agents already has ['model.py', 'trust.json']; nothing written
```

`new` never overwrites. Choose another folder.

## The ledger fails by a tiny amount

Write every digit in the trace: 17, or 9 for 32-bit numbers. The check works out how much rounding explains, and does not call that a leak. This is the fish stock with one decimal:

```sh
python sw.py ledger one.csv --stock fish --in growth --out catch --start 400
```

```text
{
 "pass": true,
 "stock": "fish",
 "first": null,
 "rows_off": 0,
 "total_gap": 0.0,
 "all": [],
 "note": "fish is off by up to 0.6 (0.084% of the largest number in its ledger), which few digits or 32-bit numbers explain"
}
```

When rounding explains more than 1%, a leak could hide behind it, so the check cannot tell. Whole numbers count as exact, because in a model of people one missing person is a leak. A trace that you rounded to whole numbers therefore fails, and `tol_abs` seldom helps, because the running total is checked as well. Write decimals.

## Checks take too long

`check` starts by printing a time estimate. Draft with `--seeds 6`, and use the full number before you rely on the answer.

Options that come close to the limit of their claim take the most runs. Leave out those you would not choose anyway.

## The skill does not load

Name it: "use simwright to check this model". Questions about whether a game is fun, one-off Monte Carlo ranges, map generation and machine learning experiments are outside what it covers.
