# When would a faster bus feed help?

**OpenPredictors · Zürich · 90-day historical replay · Simulated delivery times**

[Daily error totals and nine timing scenarios](./zurich-timing.json) · [Evaluation worksheet](../forecast-evaluation.md)

Suppose a provider could deliver a bus observation 30 seconds after each stop. How much could that help an agent? The answer depends on when its existing source arrives.

On 88,578 scored arrivals, **mean Brier error fell by 16.96%** when we assumed the local feed took 180 seconds and the alternative took 30. With a 60-second local feed, the same 30-second alternative reduced error by **3.00%**. The archive contains actual journeys. Both delivery times are assumptions.

## Change one assumption at a time

Every row uses the same arrivals. The first four rows hold the local delay fixed. The remaining rows keep the alternative at 30 seconds while the local source gets faster.

| Local delay | Alternative delay | Scored arrivals with newer input | Local Brier | With alternative | Error reduction |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 180 s | 180 s | 0 | 0.074461 | 0.074461 | 0.00% |
| 180 s | 150 s | 31,118 | 0.074461 | 0.072075 | 3.20% |
| 180 s | 90 s | 78,101 | 0.074461 | 0.066526 | 10.66% |
| 180 s | 30 s | 86,526 | 0.074461 | 0.061832 | 16.96% |
| 120 s | 30 s | 79,247 | 0.069247 | 0.061821 | 10.72% |
| 90 s | 30 s | 63,825 | 0.066659 | 0.062024 | 6.95% |
| 60 s | 30 s | 33,865 | 0.064146 | 0.062219 | 3.00% |
| 45 s | 30 s | 17,176 | 0.063116 | 0.062194 | 1.46% |
| 30 s | 30 s | 0 | 0.062096 | 0.062096 | 0.00% |

Lower Brier is better. We used the alternative probability whenever a newer eligible observation existed and kept the local probability otherwise. The equal-delay rows return zero by construction. They check the fallback logic. The planned comparison was 180 s versus 30 s. We added the other timings as sensitivity checks after seeing that result.

## How to apply this test

1. **Measure both feeds.** Record when the event occurred and when each message was usable by the agent. Compare inputs that actually arrived before its decision. Count fallbacks.
2. **Test a stronger baseline.** Replace an assumed slow local feed with its measured delay. For an example using recorded receipt times, see the [Helsinki study](./helsinki-buses.md).
3. **Check the decision.** A lower error can leave the action unchanged. Compare the cost of false alarms and missed delays with the fee before buying. This replay establishes no market price or demand.

## What the archive can tell us

- We used routes 31, 32, 33, 72 and 80, one selected stop per direction, with scheduled arrivals from 07:00 to just before 21:00 local time. Models trained on 26 February–1 April 2023. We evaluated 1 May–29 July 2023.
- The decision came 301 seconds before the scheduled arrival. The question was whether the bus would be at least 180 seconds late. At each assumed delay we fitted the same kind of smoothed frequency model to the observations available under that timing. We used earlier stops on the same trip, with observations at most 720 seconds old and a simulated receipt strictly before the decision.
- Of 88,668 scheduled entries in the daily archive, 54 had conflicting measurements, 23 had no usable outcome and 13 had already arrived by the decision. We scored 88,578, including 18,180 delays. The archive cannot establish the exact timetable published in advance. A separate check that chose recurring time slots from the training period gave a 15.80% reduction on 77,683 resolved arrivals under the main timing assumption.
- We averaged squared probability errors over scored arrivals. With delays of 180 s and 30 s, the combined error across routes fell on all 90 dates. Individual routes had days with no gain. The descriptive 95% interval was 15.32% to 19.02% using 10,000 resamples of consecutive seven-day blocks. It reflects variation across dates under these assumptions. It cannot verify delivery speed.

Data from [City of Zürich, Verkehrsbetriebe Zürich (VBZ), 2023 scheduled and actual travel times](https://data.stadt-zuerich.ch/dataset/vbz_fahrzeiten_ogd_2023), [CC0](https://creativecommons.org/publicdomain/zero/1.0/). OpenPredictors selected the trips, simulated receipt times and calculated forecasts and errors. The summary contains no individual trip records.

<details>
<summary>Check the numbers with Python 3.12</summary>

Run from `docs/examples`. This recalculates the main comparison and interval from the daily totals, then checks the sensitivity table using its aggregated scores. It does not retrain the models.

```sh
python3 - <<'PY'
import json
import random
from math import fsum
from pathlib import Path

study = json.loads(Path("zurich-timing.json").read_text(encoding="utf-8"))
rows = study["daily_primary"]
assert len(rows) == len({row[0] for row in rows}) == 90
print("Planned, scored, late, with new input", [sum(c) for c in list(zip(*rows))[1:5]])

def reduction(sample):
    local = fsum(r[-2] for r in sample)
    updated = fsum(r[-1] for r in sample)
    return 100 * (1 - updated / local)

print("Daily wins", sum(r[-1] < r[-2] for r in rows))
print("Reduction (%)", round(reduction(rows), 2))
rng = random.Random(74101)
draws = []
for _ in range(10_000):
    sample = []
    while len(sample) < len(rows):
        start = rng.randrange(len(rows))
        sample.extend(rows[(start + i) % len(rows)] for i in range(7))
    draws.append(reduction(sample[:len(rows)]))
draws.sort()
print("Interval (%)", [round(draws[k], 2) for k in (249, 9749)])

for local_lag, feed_lag, newer, before, after in study["scenarios"]:
    if local_lag == feed_lag:
        assert newer == 0 and before == after
    print(local_lag, feed_lag, round(100 * (1 - after / before), 2))
PY
```

</details>
