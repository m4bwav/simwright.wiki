`trust.json` tells `check` how to run your model and what must be true. [Your own program](Your-own-program) starts with a short one. The model can be in any language. It must take a seed, and print a line of JSON holding numbers as the last JSON line of its output, like this:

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
| `run` | the command, with `{seed}` and any `{name}` from `params`, `steps` or `arm`. It starts in the folder of the trust file |
| `metric` | the number in the output that answers the question |

## Keys for the checks

| Key | Meaning |
|---|---|
| `params` | fixed values for the names in `run`. A name that neither `run` nor a rule uses is refused |
| `steps` | each time step, as `{"param": "dt", "value": 0.25}`; it is halved twice. Leave it out of `params`. With `"whole": true` it goes to whole numbers that divide it, such as 14, 7, 2. With `"kind": "per"` it counts steps, such as 24 a day, and is doubled |
| `trace_args` | how the model is told to write its trace, a CSV with one row per step |
| `ledgers` | a `stock` column, its `in` and `out` columns, and `start`, the value before the first row. Optional: `tol` (a share of the numbers in the trace, 0.000001 unless you change it) and `tol_abs` (an amount). Write the stock in every row, because an empty cell is refused, and write [every digit](Troubleshooting#the-ledger-fails-by-a-tiny-amount). If the options start with different stocks, leave `start` out and write the starting state as the first row |
| `always` | rules every row must meet, such as `food >= 0`. They may use names from `params`: `food <= capacity` |
| `extremes` | odd inputs and what they must give, as `set` and `expect`. An option goes in as `arm`: `{"set": {"arm": 0}, "expect": "empty_days > 300"}` |
| `order` | the setting that changes who acts first, and its values |
| `known` | a case with an exact answer, from `sw.py known` or a `value` with its `source`. Every option is tested, unless `"arm"` names one |
| `same_ok` | inside a step, an extreme or the order: the reason why it may change nothing |
| `seeds` | runs per option, 30 unless you change it, 100,000 at most. The best of several options gets [more](Reading-the-report#options-and-a-claim) when they are compared on a claim. For a model without randomness, the reason in words, such as `"nothing is drawn at random"` |
| `first_seed` | the first seed, 1 unless you change it. For a model whose seeds are years of the past, the first year |
| `tol` | how far a mean, a lead between two options or a worst case may move when the step is halved: 0.05, which is 5%, unless you change it |
| `tol_abs` | the same as an amount, for a number near zero |
| `workers` | how many runs go at the same time, 256 at most. Set 1 when they share a port, or a file outside the model's folder |
| `timeout` | seconds one run may take, 120 unless you change it. A run that takes longer is stopped, with everything it started |

If a check cannot apply, give the reason as text, for example `"steps": "events have no step"`. The report prints it as your claim.

### When a setting changes nothing

A setting that changes no output may not be wired into the model. For a step or for the seed the check then fails, because every number in the report rests on them. For an extreme, another order or the options, the report says "tested nothing" and the verdict is `CHECKS INCOMPLETE`. If nothing should change, give the reason under `same_ok`; for the options, print a number that they do change. A number that only repeats a setting, such as `"seed": 5`, does not count as output, and neither does the price of an option. When the model prints only a yes or no, the report [cannot tell](Reading-the-report#only-a-yes-or-no-is-printed).

## Keys for the result

| Key | Meaning |
|---|---|
| `arms` | the options being compared, passed to the model as `{arm}` |
| `better` | `higher` or `lower` |
| `holds`, `need` | a rule for the end of a run, and the share of runs that must meet it (0.95) |
| `assumptions` | printed in the report |
| `files` | files whose fingerprints go in the report, so you can tell which version was checked |

## A model in another language

The program in `run` is looked for in the folder of the trust file first, then on the PATH. A built program is named by its path, such as `bin/model.exe`. A script needs its interpreter in front:

```json
"run": "node model.mjs --seed {seed} --dt {dt}"
```

The fish stock from the example, written in JavaScript, passes the same trust file with only `run` and `files` changed:

```sh
node js/model.mjs --seed 1
```

```text
{"fish":707.5817641422489,"store":3114.0087841674053}
```

Three things to watch:

- `Math.random()` takes no seed, so the `repeat` check fails. Use a small seeded generator.
- JSON has no NaN, so JavaScript prints `null` instead. `check` stops when a number it needs is null. Any other null may mean "none", and the report counts them.
- Write trace numbers with a decimal point. In C#, format them with `CultureInfo.InvariantCulture`.

Build a compiled model first and name the built file. 159 runs of a C# model took 14 s through `dotnet run` and 3 s with the built file.

## Making a hidden step settable

A part of the model updated every 14 days by a formula has a 14-day step, even when the main loop runs daily. Give it its own setting and list it under `steps`. An event that happens every day is no step: count the steps to find its moment, print how often it happened, and test that number under `known`. How to split one without changing the model is in [method.md](https://github.com/m4bwav/simwright/blob/main/skills/simwright/references/method.md).
