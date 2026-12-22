The exit code is 0 when no check failed, 1 when a check failed or no setting was good enough, and 2 when the input is wrong or the model did not run. With 0 the verdict can still be `CHECKS INCOMPLETE`, so read the first line of the report as well.

## new

`sw.py new DIR --kind agents|flows|events` writes a one-file model and a trust file that passes. It never overwrites.

| Kind | For questions about | The example it writes |
|---|---|---|
| `agents` | individuals who differ, starve or compete | people eating from a shared store and tending plots |
| `flows` | amounts and rates | a fish stock that grows and is caught |
| `events` | waiting, servers, machines | customers queueing for one server |

```sh
python sw.py new agents --kind agents
```

```text
wrote model.py, trust.json in agents. Replace the rules in model.py, keep its trace columns true, then: sw.py check agents/trust.json
```

## check

`sw.py check trust.json` runs the model under every check the file declares, prints the report and writes `report.md` and `report.json`.

- `--out DIR` writes the report somewhere else
- `--seeds N` changes the number of seeds, for a quick draft

The last report in that folder is removed first, so a run that is refused leaves no old verdict behind.

```sh
python sw.py check events/trust.json
```

```text
# PASSED THE CHECKS LISTED

Question: How long do customers wait with one server, one arrival every 2 minutes and 1 minute of work each?

| Check | Result | What it says |
|---|---|---|
| repeat | pass | same seed, same result |
| ledger | pass | every total balances at every row (30 runs traced, 180625 rows) |
| always | pass | row rules hold |
| extremes | pass | 2 extreme cases behave |
| known | pass | wait 1.0134 against 1 (queue_wait), allowed 0.1; busy 0.50461 against 0.5 (queue_busy), allowed 0.012 |
| seeds | pass | 30 seeds per arm |
| step | not run | does not apply, says the model's author: time jumps from event to event, so there is no step size |
| order | not run | does not apply, says the model's author: customers are served first come, first served |

## Result as the model stands

- wait 1.013 ± 0.052 (95%), worst 10% at or above 1.24, range 0.7706 to 1.296

## Assumptions

- first come, first served, nobody gives up
- the first 600 minutes are dropped as warm-up

129 runs. Files: {'model.py': 'e52d862170ceb3a3'}.

written: <folder>/events/report.md and report.json
about 128 runs at 0.11 s each, roughly 1 s
```

[Reading the report](Reading-the-report) explains the table.

### Runs that share a file

`check` starts many runs at the same time. When the model writes a file in its own folder, they go one at a time by themselves, because they would read each other's numbers. A line says so:

```text
runs go one at a time, because the model writes notes.txt in its own folder; if they may share it, set "workers": 22
```

The number at the end depends on your computer. If the runs share a file somewhere else, or a port, nobody can see that from outside: set `"workers": 1` in the trust file yourself.

## ledger

`sw.py ledger TRACE.csv --stock S --in a,b --out c,d` checks one trace on its own and names the first row where the total stops balancing. Give `--start`, the value before the first row, or row 1 is not checked. `--tol` sets the relative tolerance.

This settlement model returns a dead settler's pack to the store without recording it:

```sh
python sw.py ledger trace.csv --stock store --in harvested --out eaten,spoiled --start 120
```

```text
{
 "pass": false,
 "stock": "store",
 "first": {
  "row": 51,
  "day": "51",
  "gap": 24.0
 },
 "rows_off": 6,
 "total_gap": 144.0,
 "all": [
  {
   "row": 51,
   "day": "51",
   "gap": 24.0
  },
  {
   "row": 52,
   "day": "52",
   "gap": 24.0
  },
  {
   "row": 54,
   "day": "54",
   "gap": 24.0
  },
  {
   "row": 55,
   "day": "55",
   "gap": 24.0
  },
  {
   "row": 111,
   "day": "111",
   "gap": 24.0
  },
  {
   "row": 112,
   "day": "112",
   "gap": 24.0
  }
 ],
 "note": null
}
```

Food appears on day 51, 24 units at a time.

## sweep

`sw.py sweep trust.json --set name=1,2,3` tries settings over many seeds, then runs the pick again on fresh seeds. `--set` can be given more than once: another name makes a grid, the same name adds values. `--largest name` looks for the largest value at which the `holds` rule in the trust file is still met, and `--smallest name` for the smallest that is enough. `--set arm=...` sweeps the options themselves. `--arm` picks one arm, and `--json FILE` saves the numbers.

The last lines name the pick, the settings that the runs cannot separate from it, and whether it is the last value you tried. In that case the limit may lie beyond it.

```sh
python sw.py sweep flows/trust.json --set harvest=0.2,0.3,0.4,0.5,0.6 --largest harvest
```

```text
{'harvest': 0.2}  fish 751.6 (sd 15, worst 724.9)  holds 100%
{'harvest': 0.3}  fish 627.6 (sd 20, worst 591)  holds 100%
{'harvest': 0.4}  fish 503.6 (sd 24, worst 459.5)  holds 100%
{'harvest': 0.5}  fish 379.2 (sd 25, worst 330.4)  holds 100%
{'harvest': 0.6}  fish 253.9 (sd 23, worst 203.1)  holds 0%
pick {'harvest': 0.5}: on 60 fresh seeds fish 369.5 ± 6.3, holds 100.0% (94% to 100%), needs 95%
```

How many servers keep the mean wait under half a minute when three customers come every two minutes? Here `events/staff.json` is the trust file of the `events` template with `"arrive": 1.5` under `params` and `"holds": "wait < 0.5"` added:

```sh
python sw.py sweep events/staff.json --set servers=1,2,3,4 --smallest servers
```

```text
{'servers': 1}  wait 1166 (sd 71, worst 1322)  holds 0%
{'servers': 2}  wait 1.296 (sd 0.2, worst 1.755)  holds 0%
{'servers': 3}  wait 0.1606 (sd 0.024, worst 0.2265)  holds 100%
{'servers': 4}  wait 0.02993 (sd 0.0057, worst 0.04582)  holds 100%
pick {'servers': 3}: on 60 fresh seeds wait 0.1575 ± 0.0037, holds 100.0% (94% to 100%), needs 95%
```

## known

`sw.py known` lists answers with an exact formula, to test a model against. With a name and values it works one out.

```sh
python sw.py known
```

```text
queue_wait     mean wait in line, M/M/c: lam mu [c]
queue_length   mean number waiting, M/M/c: lam mu [c]
queue_busy     share of time a server is busy: lam mu [c]
logistic       logistic growth at time t: r k n0 t
lotka_period   predator-prey period for small swings: a (prey birth) g (predator death)
lotka_v        predator-prey constant of motion: a b g d x y
sir_final      share infected by the end, counting those infected at the start: r0 [s0, the share susceptible at the start]
extinct        chance a birth-death line dies out: b d [n0]
walk_var       variance of a symmetric unit walk after n steps: n
```

The mean wait with one server, one arrival every two minutes and one minute of work:

```sh
python sw.py known queue_wait lam=0.5 mu=1
```

```text
{"answer": "queue_wait", "value": 1.0}
```

The share of people an epidemic reaches when each case infects two others at the start:

```sh
python sw.py known sir_final r0=2
```

```text
{"answer": "sir_final", "value": 0.7968121300200202}
```
