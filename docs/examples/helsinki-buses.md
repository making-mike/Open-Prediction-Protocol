# What does a 90-second delay do to a bus forecast?

**Open Predictors · Helsinki · 21–27 December 2026**

[Daily scores and receipt times](./helsinki-buses.json) · [Forecast evaluation worksheet](../forecast-evaluation.md)

A bus is due in five minutes. Should an agent warn the passenger that it will arrive at least three minutes late? We tested whether messages from earlier stops on the same trip improved the forecast. They came from HSL’s high-frequency positioning feed (HFP).

**Timing mattered.** With HFP as received, the average Brier score fell by **2.82%**. When we simulated an extra 90 seconds of delay in the HFP feed, the reduction was **0.10%** and the uncertainty interval included zero. These two delivery conditions cannot establish a universal cutoff.

## Start with the information the agent already has

Our local model used the timetable, confirmed times at earlier stops and earlier buses on the same route. Both sides got the same GTFS Realtime updates. The local model left out HSL’s own estimated time of arrival (ETA). We tested that estimate separately.

| Starting information | Added information | Brier before | Brier after | Relative reduction | 95% interval |
| --- | --- | ---: | ---: | ---: | ---: |
| Local model | HFP as received | 0.058841 | 0.057179 | 2.82% | 0.99% to 4.80% |
| Local model | HFP with 90 s extra delay | 0.058841 | 0.058785 | 0.10% | −0.07% to 0.24% |
| Local model | Calibrated HSL ETA | 0.058841 | 0.054645 | 7.13% | 3.61% to 10.00% |
| Local model with ETA | HFP as received | 0.054645 | 0.054022 | 1.14% | 0.34% to 2.53% |

If your agent already uses HSL’s ETA, the last row is the relevant comparison. If it receives the ETA and ignores it, test that estimate first.

## Check the cost of each mistake

With a fixed alert threshold of 50%, adding HFP to the ETA model reduced false alarms from 187 to 174 and increased missed delays from 567 to 577. These are counts across all scored arrivals.

For this week the saving before any access fee was `13 × cost of a false alarm − 10 × cost of a missed delay`. At one unit per mistake the agent saved three units. When a missed delay cost twice as much as a false alarm, the agent lost seven units. These examples keep the threshold fixed. Choose a threshold that fits your costs before testing on new arrivals.

## How we checked

- We developed the model on route 560 and kept it fixed for routes 21, 40, 52, 71 and 600. We selected stops in both directions with arrivals scheduled from 10:00 to just before 16:00 UTC. The comparison covers **9,689 of 10,598** planned arrivals, including 1,718 delays.
- We stopped accepting new evidence 311 seconds before each scheduled arrival. We scored the last complete pair recorded with more than 301 seconds to go. Both sides kept the same fallback if an update failed. Collection gaps on December 22 and 23 remain in the study.
- Outcomes used subsequent GTFS Realtime confirmations with zero reported uncertainty, received up to 30 minutes after the scheduled arrival. We excluded 826 arrivals without confirmation, 46 that had already passed, 26 cancellations or skipped stops and 11 ambiguous cases. HSL supplied both the signals and the confirmations, so they can share errors.
- Brier score is the mean squared difference between the probability and the zero-or-one outcome. Lower is better. We gave equal weight to each route within each day, then equal weight to each day. HFP lowered the daily mean error on six of seven days. The intervals resample paired days with replacement 10,000 times. With just one holiday week and possible dependence between days, treat them as descriptive.
- Open Prediction Engine recorded both sides. This comparison measures the value of an input under the tested conditions. It cannot establish the engine’s effect, what customers will pay or how another provider will perform.

## Compare with a replay

The [90-day Zürich example](./zurich-timing.md) uses archived journeys with simulated delivery times. Use it to test timing assumptions. The two studies cover different journeys and use different models and weighting, so their percentage improvements cannot rank providers.

## Data credit

© Digitransit / HSL 2026. [Timetables](https://www.hsl.fi/en/hsl/open-data), [GTFS Realtime](https://hsldevcom.github.io/gtfs_rt/) and [HFP](https://www.digitransit.fi/en/developers/apis/5-realtime-api/vehicle-positions/high-frequency-positioning/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and the [Digitransit terms](https://www.digitransit.fi/en/developers/apis/7-terms-of-use/). The [accompanying data](./helsinki-buses.json) lists receipt dates and times in UTC. We selected routes and stops, matched messages, simulated a delay, produced forecasts and aggregated scores. Open Predictors is responsible for this analysis. No endorsement is implied.

<details>
<summary>Recalculate the table and alarm counts with Python 3.12</summary>

Run this from `docs/examples`. The inputs reproduce the comparisons from daily summaries. They cannot reconstruct individual forecasts or independently verify the collection times.

```sh
python3 - <<'PY'
import json
import random
from pathlib import Path
from statistics import fmean

study = json.loads(Path("helsinki-buses.json").read_text(encoding="utf-8"))
days = study["days"]
assert len(days) == 7
print("Planned, scored, late", [sum(d[k] for d in days) for k in ("planned", "scored", "late")])
for base, extra in [("local", "hfp"), ("local", "hfp_lag90"),
                    ("local", "eta"), ("eta", "eta_hfp")]:
    pairs = [(d["brier"][base], d["brier"][extra]) for d in days]
    def gain(rows):
        before, after = map(fmean, zip(*rows))
        return 100 * (1 - after / before)
    rng = random.Random(56021)
    draws = sorted(gain(rng.choices(pairs, k=7)) for _ in range(10_000))
    bounds = [draws[int((len(draws) - 1) * q)] for q in (0.025, 0.975)]
    print(base, extra, round(gain(pairs), 2), [round(x, 2) for x in bounds],
          "days with lower Brier", sum(a > b for a, b in pairs))

for name in ("local", "hfp", "eta", "eta_hfp"):
    counts = [sum(d["alerts"][name][k] for d in days)
              for k in ("false_alarms", "missed_delays")]
    print(name, "false alarms, missed delays", counts)
PY
```

</details>
