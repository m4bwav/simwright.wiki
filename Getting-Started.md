You need Python 3.9 or later. If `python --version` prints an error, see [Install Python](Install-Python).

## Install the plugin

Claude Code:

```sh
claude plugin marketplace add m4bwav/simwright
claude plugin install simwright@simwright
```

Copilot, Codex, Cursor, Gemini CLI and other agents: copy the folder `skills/simwright` into the agent's skills folder. simwright has not been tested on those agents.

Then ask, for example, "can I trust this simulation?", "which plan does my model favour?" or "simulate a bakery over a year".

## Run it yourself

The script works without an agent. Get the repository:

```sh
git clone https://github.com/m4bwav/simwright.git
```

In this wiki `sw.py` stands for the full path to `simwright/skills/simwright/scripts/sw.py`, and on macOS and Linux `python` may be `python3`. To take the script into a project of your own, copy `sw.py` and `sw_model.py` together: the second one runs the model.

Start a model of a fish stock, then check it:

```sh
python sw.py new flows --kind flows
```

```text
wrote model.py, trust.json in flows. Replace the rules in model.py, keep its trace columns true, then: sw.py check flows/trust.json
```

```sh
python sw.py check flows/trust.json
```

```text
# PASSED THE CHECKS LISTED

Question: Are more than 300 fish left after 60 years when a quarter is caught each year?

| Check | Result | What it says |
|---|---|---|
| repeat | pass | same seed, same result |
| step | pass | smaller steps give the same conclusion |
| ledger | pass | every total balances at every row (30 runs traced, 7200 rows) |
| always | pass | row rules hold |
| extremes | pass | 2 extreme cases behave |
| known | pass | fish 880.22 against 880.22 (logistic), allowed 0.88 |
| seeds | pass | 30 seeds per arm |
| order | not run | no "order": acting in list order may favour the same agents |

## Result as the model stands

- fish 689.6 ± 6.7 (95%), worst 10% at or below 666.5, range 657.7 to 723.2; "fish > 300" in 100% of runs (89% to 100%), needs 95%

## fish at each step size

| Step | fish |
|---|---|
| dt 0.25 | 689.6 ± 6.7, holds 100% |
| dt 0.125 | 689.6 ± 6.7, holds 100% |
| dt 0.0625 | 689.6 ± 6.7, holds 100% |

## Assumptions

- weather changes once a year and scales growth
- the store feeds people at a fixed need, less when nearly empty

159 runs. Files: {'model.py': '5531740a884737f2'}.

written: <folder>/flows/report.md and report.json
about 158 runs at 0.071 s each, roughly 1 s
```

`flows/model.py` is the model and `flows/trust.json` says what to check. Replace the rules in `model.py` with your own, keep the parts marked KEEP, and run `check` again. For a model you already have, write a [trust file](The-trust-file) for it.
