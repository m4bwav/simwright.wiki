| Version | Date | What changed |
|---|---|---|
| 0.2.0 | 2026-12-22 | Fewer wrong verdicts, in both directions. What was never tested no longer passes. Honest models are no longer failed for rounding, and only about 2 in 100 for luck. "Cannot tell" is a result of its own. New: `sweep --smallest`, `--set arm=A,B`, `workers`, programs beside the trust file on Windows, and a table with the result at each step size |
| 0.1.1 | 2026-12-21 | A trace written with 5 to 7 decimals is no longer called a leak when the stock is nearly empty |
| 0.1.0 | 2026-12-21 | First release |

## From 0.1 to 0.2

Run your checks again. A trust file that passed before can now be refused, or get another verdict.

Refused, each with a reason:

- a `metric` or a rule that names nothing the model prints
- a name under `params` that the command never uses, or options without `{arm}` in `run`
- a tolerance of 1 or more: 5% is 0.05
- a trace with nothing to compare, or with an empty stock cell

Fails now, or cannot be told:

- a step or a seed that changes no output
- a mean, a lead between two options or a worst case that only a big step makes
- a difference that shows at the middle step size only
- a result that varies too much between runs to compare it

Passes now:

- `store >= 0` when rounding leaves -0.0000000000000013 in the store
- a model that writes a file in its own folder, because its runs take turns
- options that differ by luck only, which are named as not separable

If your model has no randomness, say so in words under `seeds`. In `report.json` the entry `at` of each step now holds the result at every size, in place of `means` and `best`.

## Tested on

Unit tests run on Windows, macOS and Linux with Python 3.10 and 3.13, and on Linux with Python 3.9. They include a model written in JavaScript. Models in C# (.NET 10), Perl and PowerShell 7 were run on Windows only.

The full list is in the [changelog](https://github.com/m4bwav/simwright/blob/main/skills/simwright/CHANGELOG.md).
