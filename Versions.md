| Version | Date | What changed |
|---|---|---|
| 0.4.0 | 2026-12-23 | A model that ignores its options no longer passes because it prints their price. A yes or no that never changes is no longer called a fault |
| 0.3.0 | 2026-12-23 | The option or setting that comes out best has to hold its claim on further seeds, so luck no longer picks it. The balance check works in any unit, and does not call few digits or 32-bit numbers a leak. When a check is stopped, the runs it started stop too |
| 0.2.0 | 2026-12-22 | Fewer wrong verdicts, in both directions. What was never tested no longer passes. Honest models are no longer failed for rounding, and only about 2 in 100 for luck. "Cannot tell" is a result of its own. New: `sweep --smallest`, `--set arm=A,B`, `workers`, programs beside the trust file on Windows, and a table with the result at each step size |
| 0.1.1 | 2026-12-21 | A trace written with 5 to 7 decimals is no longer called a leak when the stock is nearly empty |
| 0.1.0 | 2026-12-21 | First release |

## From 0.3 to 0.4

Run your checks again where options are compared by a price, or where the model prints only a yes or no.

Can come out differently:

- a model that ignores its options and prints their price: it passed, and now the report cannot tell. The same goes for a sound model in which every option is good enough and which prints only a price and a yes or no. Print [one more number](Reading-the-report#every-option-gives-the-same-output) that the option changes. One faulty model still passes: its price has a fixed part and a part added up over time, and the run is one step longer at some step sizes
- a model that prints only a yes or no, as 0 or 1 or as 0 or 100: when a smaller step or another seed never changed it, the check failed, and now it cannot tell. It asks for a number that they do change
- options written as text, such as `"8000"`, that the model prints back as numbers: when it ignores them, the report now says so

In `report.json`, two entries are new under `result`. `shifted` names options that differ by the same amount in every run, and `twins_differ_in` what the options under `twins` differ in all the same.

## From 0.2 to 0.3

Run your checks again, above all where options are compared on a claim, or where a sweep picked a setting close to its limit. If you copied `sw.py` into a project, copy `sw_model.py` as well.

Can come out differently:

- the best option, when its claim held by luck. With 30 seeds and four options, of which three hold in 90% of the runs and 95% are needed, 0.2 named one of those three in 46 of 100 checks, 0.3 in 1
- the pick of a sweep with many settings, for the same reason
- the answer that no option meets the claim. Options that are only just good enough get it more often than before, and more seeds settle it
- a trace in very small units, such as moles: a leak there used to count as rounding and now fails
- a trace with few digits, or from a program that calculates in 32 bits: it used to fail, and now passes with a note or cannot tell

Refused now, each with a reason:

- more than 100,000 seeds, more than 100,000 settings in a sweep, more than 256 workers, and a `timeout` of 0 or of more than a million seconds
- a known answer that works out to NaN or infinity, which used to pass
- a rule that would never finish, such as `fish < 9 ** 9 ** 9`

In `report.json`, `claim_runs` says how many runs the claim of an option rests on, when it had further ones.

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
