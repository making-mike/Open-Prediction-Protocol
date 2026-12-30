# Did the second ship position improve the warning?

**Open Predictors · Worked example · Finland · 29–30 December 2026 UTC**

An agent sees a lower error after adding two ship positions to an arrival forecast. Should it pay for the second reading? To answer that question, keep the same visits, deadlines and fallback. Compare the full forecast with a version that uses only the latest position.

In this pilot, the one-position rule already caught the extra delayed arrival. The second observation added no correct alert at the 50% threshold. **Only two scored visits changed probability** between the one-position and two-position rules, so we would test again before setting a price.

## Compare the same decisions

Open Prediction Engine (OPE) recorded the forecasts 60 to just under 90 minutes before the original estimated time of arrival (ETA). A reported arrival at least 30 minutes after that ETA counted as late. We scored **21 of 26** planned visits, including two delays. Two ships arrived before the decision, two visits had no reliable outcome and one had conflicting reports.

| Information available to the policy | Mean Brier error | Misses at 50% | False alarms at 50% | Misses at 1/3 | False alarms at 1/3 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Ship class and updated ETA | 0.058330 | 2 | 0 | 0 | 3 |
| Also use the latest position, assuming a fixed speed by class | 0.046734 | 1 | 0 | 0 | 3 |
| Use two positions to estimate approach speed when possible | 0.054355 | 1 | 0 | 0 | 4 |

The latest ETA was unchanged from the original in every case. Both position policies could use their required readings on 15 scored visits. The other six kept the ETA forecast. The distance rule could raise risk when the trip appeared too long. The two-position rule changed only how it estimated speed.

Mean Brier error is the average squared difference between probability and outcome. Lower is better. The two-position policy improved on the ETA forecast but did worse than the one-position rule. Assigning all eight possible combinations of outcomes to the three uncertain visits preserved the latter result. With those three outcomes left unknown, dropping just one scored visit could reverse the comparison. These checks cover one night, with forecasts recorded on a local clock.

## Price the right comparison

At equal costs for both mistakes, each position policy avoided one miss. A simulated fee of 0.015 credits for each of 14 decision windows cost 0.21 credits for the full service, including windows with missing outcomes. With one credit per mistake, the saving against ETA on known outcomes after all fees was `1 − 14 × 0.015 = 0.79` credits. Across possible missing outcomes the range was −0.21 to +1.79.

When a miss cost two credits and a false alarm one, the threshold fell to 1/3. The two-position rule added one false alarm and no extra hits. The full service then lost 1.21 credits against ETA. **The price of the second reading alone was unknown.** To assess an upgrade, compare the change in decision loss with the difference in fees between packages. No purchase took place.

[Forecast evaluation worksheet](../forecast-evaluation.md) · [Test whether a faster feed still helps after a delay](./helsinki-buses.md)

Source: Fintraffic / [digitraffic.fi](https://www.digitraffic.fi/en/marine-traffic/), license [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Open Predictors grouped visits and calculated distances, forecasts, errors and simulated costs. [Fintraffic terms](https://www.digitraffic.fi/en/terms-of-service/) and the [license disclaimer and limitations](https://creativecommons.org/licenses/by/4.0/legalcode.en) apply. This independent exercise provides no navigation guidance. See also the [port call API deprecation notice](https://www.digitraffic.fi/en/news/2026/11/13/port-call-v1-en.html).
