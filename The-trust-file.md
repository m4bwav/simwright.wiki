`trust.json` tells `check` how to run your model and what must be true. The model can be in any language. It must take a seed, and print a line of JSON holding numbers as the last JSON line of its output, like this:

```sh
python flows/model.py --seed 1
```

```text
{"fish": 677.7998, "store": 3044.5813, "lowest": 400.0}
```

## An example

`new --kind flows` writes this file:

```json
{"question": "Are more than 300 fish left after 60 years when a quarter is caught each year?",
 "run": "python model.py --seed {seed} --dt {dt} --harvest {harvest} --noise {noise} --years {years}",
 "metric": "fish", "better": "higher", "holds": "fish > 300", "need": 0.95,
 "params": {"harvest": 0.25, "noise": 0.1, "years": 60},
 "steps": [{"param": "dt", "value": 0.25}],
 "seeds": 30,
 "trace_args": ["--trace", "{trace}"],
 "ledgers": [{"stock": "fish", "in": ["growth"], "out": ["catch"], "start": 400},
             {"stock": "store", "in": ["landed"], "out": ["eaten"], "start": 50}],
 "always": ["fish >= 0", "store >= 0"],
 "extremes": [{"set": {"harvest": 5}, "expect": "fish < 1"}, {"set": {"harvest": 0}, "expect": "fish > 900"}],
 "known": [{"metric": "fish", "answer": "logistic", "args": {"r": 0.8, "k": 1000, "n0": 400, "t": 3}, "set": {"harvest": 0, "noise": 0, "years": 3}, "tol": 0.001}],
 "files": ["model.py"],
 "assumptions": ["weather changes once a year and scales growth", "the store feeds people at a fixed need, less when nearly empty"]}
```

## Keys you always need

| Key | Meaning |
|---|---|
| `question` | the one question the checks are about |
| `run` | the command, with `{seed}` and any `{name}` from `params`, `steps` or `arm` |
| `metric` | the number in the output that answers the question |

## Keys for the checks

| Key | Meaning |
|---|---|
| `params` | fixed values for the names in `run` |
| `steps` | each time step, as `{"param": "dt", "value": 0.25}`; it is halved twice. Leave it out of `params` |
| `trace_args` | how the model is told to write its trace, a CSV with one row per step |
| `ledgers` | a `stock` column, its `in` and `out` columns, and `start`, the value before the first row. Optional: `tol` (relative) and `tol_abs` |
| `always` | rules every row must meet, such as `food >= 0` |
| `extremes` | odd inputs and what they must give, as `set` and `expect` |
| `order` | the setting that changes who acts first, and its values |
| `known` | a case with an exact answer, from `sw.py known` or a `value` with its `source` |
| `seeds` | runs per option, 30 unless you change it |
| `tol`, `tol_abs` | how far a mean may move when the step is halved: 5% unless you change it |

If a check cannot apply, give the reason as text, for example `"steps": "events have no step"`. The report prints it as your claim.

## Keys for the result

| Key | Meaning |
|---|---|
| `arms` | the options being compared, passed to the model as `{arm}` |
| `better` | `higher` or `lower` |
| `holds`, `need` | a rule for the end of a run, and the share of runs that must meet it (0.95) |
| `assumptions` | printed in the report |
| `files` | files whose fingerprints go in the report, so you can tell which version was checked |

## Making a hidden step settable

A part of the model updated every 14 days by a formula has a 14-day step, even when the main loop runs daily. Give it its own setting and list it under `steps`. How to split one without changing the model is in [method.md](https://github.com/m4bwav/simwright/blob/main/skills/simwright/references/method.md).
