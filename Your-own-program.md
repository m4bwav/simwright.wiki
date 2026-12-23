How to check a program you already have, in any language. The example asks how many hens a family needs so that it never runs out of eggs. It plays through 365 days, and chance decides what the hens lay and what the family eats.

It used to play one year for each number of hens and print the days without eggs. In three of four starts 7 hens looked safe. They are not: in one of four years the eggs run out.

## 1. Take a seed and the option

The check starts your program many times, each time with another seed and one of the options. So the loop over the options goes, and both come from the command line.

Python:

```python
import random, sys

random.seed(int(sys.argv[1]))
hens = int(sys.argv[2])
```

JavaScript's `Math.random()` takes no seed. Copy this, and write `random()` in its place:

```js
const [seed, hens] = process.argv.slice(2, 4).map(Number);

let state = seed;
function random() {
  state = (state + 0x6d2b79f5) | 0;
  let t = Math.imul(state ^ (state >>> 15), 1 | state);
  t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
  return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
}
```

## 2. Print the result as JSON

One line, the last one, with numbers in it:

```js
console.log(JSON.stringify({ hens, empty_days: empty, fewest_eggs: fewest }));
```

```sh
node hens.js 2 7
```

```text
{"hens":7,"empty_days":0,"fewest_eggs":3}
```

`fewest_eggs` says how close it was. With a yes or no alone the report often [cannot tell](Reading-the-report#only-a-yes-or-no-is-printed).

## 3. Write trust.json next to it

```json
{
  "question": "How many hens do we need so that we never run out of eggs?",
  "run": "node hens.js {seed} {arm}",
  "arms": [6, 7, 8, 9],
  "metric": "hens",
  "better": "lower",
  "holds": "empty_days == 0",
  "steps": "a day is a real day here"
}
```

`arms` are the options, `holds` is what must be true at the end of a year, in 95% of the years. Among the options that meet it, `metric` decides: here the fewest hens win. Without `holds` the best `metric` wins, such as the highest profit.

```sh
python sw.py check hens/trust.json
```

```text
- Best: 8; judged by hens among the options that meet the claim
- 6: hens 6; "empty_days == 0" in 10% of runs (3% to 26%), needs 95%
- 7: hens 7; "empty_days == 0" in 83% of runs (66% to 93%), needs 95%
- 8: hens 8; "empty_days == 0" in 100% of 63 runs (94% to 100%), needs 95%
- 9: hens 9; "empty_days == 0" in 100% of runs (89% to 100%), needs 95%
```

If the best one is `not separable` from another, luck alone could explain the lead. Play more years with `--seeds 200`, or try options that lie further apart.

The verdict is still `CHECKS INCOMPLETE`: nothing shows yet that no eggs appear from nowhere.

## 4. Check the balance

Let the program write a file with one row for each day when it gets a file name, and leave the rest as it is:

```js
const rows = ["day,eggs,laid,eaten,thrown"];
// at the end of each day:
rows.push([day, eggs, laid, eaten, thrown].join(","));
// at the end:
if (process.argv[4]) require("fs").writeFileSync(process.argv[4], rows.join("\n") + "\n");
```

`eggs` is what is left in the evening, and the other columns are what came in and went out that day. For a shop it is the money in the till, with what was sold and what was paid. Two more keys in `trust.json`:

```json
  "trace_args": ["{trace}"],
  "ledgers": [{"stock": "eggs", "in": ["laid"], "out": ["eaten", "thrown"], "start": 18}]
```

```text
| ledger | pass | every total balances at every row (120 runs traced, 43800 rows) |
```

[The trust file](The-trust-file) has the other keys: rules for every row, odd inputs, answers that are known.

## When time is cut into pieces

Hens lay once a day and a family eats every day, so a day is a real step here. Leave such a step alone and say so in `steps`.

It is different when the program moves something by the hour that changes all the time, such as a temperature, the water in a tank or a stock of fish. Then the hour is an approximation, and a coarse one can turn the answer around. Let the program take the piece from the command line, put `{dt}` into `run`, and write `"steps": [{"param": "dt", "value": 1.0}]`. The check tries half and a quarter of it.

If the program draws its luck anew at every step, a smaller step changes the luck too, and the step check fails because of that. Draw it for a fixed stretch of time and keep it for all steps inside:

```python
per_hour = [random.uniform(0, 36) for _ in range(30 * 24)]  # litres an hour, drawn once
want = per_hour[int(n * dt + 1e-9)] * dt                    # in step n
```

Something that happens now and then, such as a shower, is different. It gets its chance times `dt` at every step, and the step has to be small enough that this chance stays below about one in twenty.
