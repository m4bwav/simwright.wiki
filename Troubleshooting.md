Messages that start with `sw.py:` mean the input was wrong or the model did not run (exit code 2).

## "run" has no {seed}

```sh
python sw.py check noseed.json
```

```text
sw.py: "run" has no {seed}: make the seed settable first
```

Add a seed argument to the model and put `{seed}` in the `run` command.

## unknown keys

```sh
python sw.py check typo.json
```

```text
sw.py: typo.json has unknown keys ['ledger']; known keys are ['always', 'arms', 'assumptions', 'better', 'extremes', 'files', 'first_seed', 'holds', 'known', 'ledgers', 'metric', 'need', 'order', 'params', 'question', 'run', 'seeds', 'steps', 'timeout', 'tol', 'tol_abs', 'trace_args']
```

A key is misspelt. Here `ledger` should be `ledgers`.

## metric is not in the output

```sh
python sw.py check nometric.json
```

```text
about 62 runs at 0.084 s each, roughly 0 s
sw.py: metric 'alive' is not in the output; it has ['seed', 'store', 'survivors']
```

`metric` must be one of the names the model prints.

## cannot read the file

```sh
python sw.py check nothere.json
```

```text
sw.py: cannot read nothere.json: [Errno 2] No such file or directory: 'nothere.json'
```

Check the path. The `run` command is started from the folder that holds the trust file.

## already has model.py

```sh
python sw.py new agents --kind agents
```

```text
sw.py: agents already has ['model.py', 'trust.json']; nothing written
```

`new` never overwrites. Choose another folder.

## The ledger fails by a tiny amount

Write the trace with more decimals. From 0.1.1, differences the trace's own rounding can explain are not called a leak when it has about 5 decimals or more. With fewer, either write more or set `tol_abs` on the ledger.

## Checks take too long

`check` starts by printing a time estimate. Draft with `--seeds 6`, and use the full number before you rely on the answer.

## The skill does not load

Name it: "use simwright to check this model". Questions about whether a game is fun, one-off Monte Carlo ranges, map generation and machine learning experiments are outside what it covers.
