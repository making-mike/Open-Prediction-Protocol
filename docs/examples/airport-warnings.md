# How much was an hour-ahead airport warning worth?

**Open Predictors · Historical replay · Six US airports · March and April 2025**

Report v1 · 29 December 2026

[Aggregate inputs](./airport-warnings.json) · [Evaluation worksheet](../forecast-evaluation.md)

Would an airport support team benefit from buying a forecast that included activity at the gates? In this replay the agent **missed 22 fewer congested hours and issued 19 more false alarms**. At two test credits per miss and one per false alarm, that saved 25 credits. Buying every hour would have cost 69.30. The simulated net result was **−44.30 credits**.

The agent compared a baseline using schedules and runway activity with a second forecast that also used gate activity. We simulated decisions and costs. No payments or staffing changes took place in this exercise. This example evaluates the information available to a consumer. It does not measure OPP performance.

## How often did the decision change?

Both policies issued a warning at a probability of at least one third. The two policies disagreed in **177 of 4,618 scored airport-hours**. For the other 4,441 decisions, differences in probability had no effect on the action. That is why a 5.16% reduction in mean Brier loss across scored hours does not tell a buyer what to pay.

| Measure | March | April |
| --- | ---: | ---: |
| Scored / billed airport-hours | 2,267 / 2,268 | 2,351 / 2,352 |
| Hours with long waits by our definition | 244 | 268 |
| Mean Brier loss, baseline → with gate data | 0.08786 → 0.08365 | 0.08573 → 0.08099 |
| 95% resampling interval for the drop in Brier loss | 0.00198 to 0.00672 | 0.00076 to 0.00917 |
| Days with lower mean Brier loss | 22 of 27 | 20 of 28 |
| Warnings added / removed | 43 / 36 | 66 / 32 |
| Misses, baseline → with gate data | 192 → 188 | 201 → 183 |
| False alarms, baseline → with gate data | 66 → 69 | 68 → 84 |
| Savings from mistakes avoided | 5.00 | 20.00 |
| Access at 0.015 credits per planned hour | 34.02 | 35.28 |
| Net saving, test credits | **−29.02** | **−15.28** |
| 95% resampling interval for net saving | −59.02 to +4.98 | −48.28 to +20.72 |

One March hour had no eligible departures. One April outcome was unknown, with both policies taking the same action. Both hours cost the full fee. A day with lower Brier loss means the average squared probability error across its scored airport-hours fell. Whether warnings saved credits is a separate calculation.

## Check the price

With these costs and this policy, the observed break-even fee was **25 / 4,620 ≈ 0.00541 credits per planned airport-hour**. Both monthly intervals for net savings include zero. The result gives no reliable price for future months.

Run this from the repository root with Node.js. It uses only the linked aggregate inputs.

```sh
node - <<'JS'
const { months, costs } = require('./docs/examples/airport-warnings.json')
const loss = x => costs.miss * x.misses + costs.false_alarm * x.false_alarms
const gross = months.reduce((s, m) => s + loss(m.baseline) - loss(m.with_gate_data), 0)
const billed = months.reduce((s, m) => s + m.planned, 0)
const fees = billed * costs.per_planned_airport_hour
console.log(gross, fees.toFixed(2), (gross - fees).toFixed(2), (gross / billed).toFixed(5))
JS
```

The four numbers are gross saving, fees, net saving and the break-even fee per hour.

```text
25 69.30 -44.30 0.00541
```

## What was measured?

- **Question.** An hour before each scheduled departure hour, predict whether at least one third of eligible flights will spend at least 30 minutes between their first gate departure and takeoff. For the 10–11 a.m. hour, the decision is at 9 a.m. and flights qualify if they first leave the gate after 9:30 a.m. The eligible set becomes known only at scoring time.
- **Scope.** ATL, DEN, DFW, LGA, ORD and SFO within a 25-airport network. Departure windows start hourly from 8 a.m. through 9 p.m. local time on March 2–8, March 11–30 and April 2–29. The gap around the March clock change was planned. The replay covers a subset of departures.
- **Comparison.** The baseline saw schedules, runway movements and an inferred departure backlog. The second model also saw aggregate activity at gates. Both used histogram gradient boosting trained on January, June and September 2024. With a five-minute delivery assumption and the boundary minute held out, a 9 a.m. decision used events through 8:54 a.m.
- **Uncertainty.** Monthly intervals use 10,000 paired resamples of three-day blocks, keeping all six airports together and wrapping within contiguous date ranges. Models and decisions stay fixed. These intervals describe variation among the observed days.
- **Evidence.** We reconstructed events from the U.S. Department of Transportation, Bureau of Transportation Statistics [Reporting Carrier On-Time Performance data](https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FGJ) and [monthly archives](https://transtats.bts.gov/PREZIP/). The [FAA field definitions](https://www.aspm.faa.gov/aspmhelp/index/ASQP__Definitions_of_Variables.html) informed the timing rules. The final schedule and later records helped reconstruct timing. Earlier analyses used separate months from 2026. The plan was recorded locally and the forecasts were saved before scoring. The underlying outcomes already existed. There was no independent timestamp or measured live feed.

Open Predictors produced the forecasts, daily score totals and simulated costs independently. The [JSON file](./airport-warnings.json) contains no individual flight records. No agency endorsement is implied.

This example covers full access to the forecast at a 60-minute lead. The airport-wide score cannot establish the value to an individual airline. Recreating the fitted forecasts would require additional records.

<details>
<summary>Verify the day counts and intervals with Python 3.12</summary>

The JSON lists daily totals across all six airports in date order. Each row gives the scored count, the two sums of squared errors and gross savings before fees. The code below uses the standard library only.

```sh
python3 - <<'PY'
import json
import random
from pathlib import Path

study = json.loads(Path("docs/examples/airport-warnings.json").read_text())
fee = study["planned_hours_per_day"] * study["costs"]["per_planned_airport_hour"]
settings = study["resampling"]

def summary(rows):
    n, base, extra, gross = map(sum, zip(*rows))
    return (base - extra) / n, gross - len(rows) * fee

for month in study["months"]:
    rng = random.Random(month["seed"])
    days = month["daily"]
    assert sum(row[0] for row in days) == month["resolved"]
    wins = sum(base > extra for _, base, extra, _ in days)
    assert wins == month["days_with_lower_brier"]
    samples = []
    for _ in range(settings["replicates"]):
        selected, offset = [], 0
        for first, last in month["day_ranges_inclusive"]:
            length = last - first + 1
            block = settings["block_days"]
            for j in range(0, length, block):
                start = rng.randrange(length)
                for k in range(min(block, length - j)):
                    selected.append(days[offset + (start + k) % length])
            offset += length
        samples.append(summary(selected))
    print(month["month"], "days with lower loss", wins, "of", len(days))
    for name, values in zip(("Brier reduction", "net saving"), zip(*samples)):
        ordered = sorted(values)
        trim = len(ordered) // 40
        bounds = [round(ordered[i], 10) for i in (trim, -trim - 1)]
        print(name, bounds)
PY
```

</details>
