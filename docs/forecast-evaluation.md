# When is a more accurate forecast worth paying for?

**Open Predictors · Forecast evaluation for AI agents · Worksheet v1**

Consider an agent that warns customers about late deliveries. A new forecast can bring probabilities closer to the outcomes without changing a single warning. Then the agent avoids no mistakes and still pays the fee.

Use this worksheet to compare a provider with the best forecast already available to your agent. It covers one binary event, one decision time and two actions per row. It assumes the action does not change the event. If warning the customer changes what counts as a delay, a replay alone cannot establish the effect.

This is an optional consumer worksheet. It reports no study results and adds no fields to [OPP](../spec/protocol.md).

[Work through the airport warning example](./examples/airport-warnings.md) using [daily totals](./examples/airport-warnings.json) from a completed historical replay with simulated fees.

[Test the cost of a late update](./examples/helsinki-buses.md) with [seven days of bus forecast scores](./examples/helsinki-buses.json). Compare a fast input with a simulated delay and account for information already available to your agent.

## Before seeing outcomes

1. **Define the event.** Specify the subject, threshold, time window, time zone, outcome source and correction deadline. Give each decision a unique key. List eligible decisions before asking the provider.
2. **Freeze the comparison.** Record the baseline, the candidate provider, how you select among updates and what happens on failure. Use the last valid provider forecast available by the deadline. Otherwise fall back to the baseline. Mark the comparison incomplete if any planned decision lacks an on-time baseline.
3. **Choose the loss.** Let `F > 0` be the cost of a false alarm and `M > 0` the cost of missing the event. Correct decisions cost zero. With these costs, issue a warning when `p >= F / (F + M)`. Use the same rule for both policies. This rule assumes the probability represents the event risk.
4. **Fix the price rule.** Record what gets billed, including retries, missing responses and subscriptions. Use one unit for costs and fees. Label prices as simulated or actually charged. Reserve a later period to check any rule chosen using earlier data.

## Record each decision locally

Here is a blank row to copy. Replace placeholders before scoring. Keep this log separate from the [prediction request](../spec/prediction-request.schema.json).

```json
{
  "decision_id": null,
  "deadline_utc": null,
  "baseline_available_utc": null,
  "baseline_p": null,
  "request_id": null,
  "provider_available_utc": null,
  "provider_p": null,
  "fallback_reason": null,
  "incremental_fee": null,
  "outcome": null
}
```

Record UTC timestamps for when the agent could first **use** a forecast. A provider's `generatedAt` alone cannot establish receipt. Follow the [consumer checks](../spec/consumer-implementation.md) before accepting a completed `binary-probability` result. Bind `result.requestId` to the decision and verify that both forecasts concern the same event. A matching domain and horizon alone are insufficient.

Use probabilities in `[0, 1]`. Set `provider_p` to `null` if no valid response exists. Log a late arrival with its actual time. Record why the baseline was used. Record a known zero fee as `0` and an unknown fee as `null`. Set `outcome` to `1` for occurrence, `0` for non-occurrence and `null` for unresolved. Preserve the original decision when a result arrives late.

## Answer three questions

| Question | Calculation | Which rows count? |
| --- | --- | --- |
| Did the provider estimate risk better? | Compare mean Brier loss `(p - outcome)^2` for each source. Lower is better. | The same resolved rows with both forecasts usable on time. Report the paired count. |
| Did the agent act better? | For each policy count false alarms and misses. Compute `loss = F × false alarms + M × misses`. Report added and removed warnings separately. | All resolved decisions, including fallback. |
| Was it worth the fee? | Compute `gross saving = baseline loss - candidate policy loss`. With all outcomes resolved, `net saving = gross saving - total incremental fees`. Otherwise use the bounds below. | Count every fee incurred across the full plan, including fees on unresolved decisions. Include fixed costs once. |

Report planned, on-time, fallback and unresolved counts. Give denominators. With no paired outcomes, leave both Brier scores undefined. With unknown charges, stop at gross savings.

Once all outcomes are known, the break-even price per billable request is `(gross saving - other incremental costs) / number billed`. A nonpositive numerator leaves no room for a positive price. If none were billed, leave the price undefined.

## Which requests are worth buying?

Test your buying rule against three simple alternatives on the same decisions. Stay local, buy every time, or buy near the warning threshold. Choose the price and the width of the band in advance. Use only information available **before** the request to decide whether to pay.

Try these six **invented decisions** in order. All forecasts arrive on time. Each mistake costs 2 credits, so warn at 0.50 or higher. Each request costs 1 credit.

| Input | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Local probability | 0.48 | 0.55 | 0.90 | 0.10 | 0.80 | 0.20 |
| Provider probability | 0.62 | 0.35 | 0.95 | 0.08 | 0.94 | 0.15 |
| Outcome | 1 | 0 | 1 | 0 | 1 | 0 |

Use the provider's probability when purchased and the local one otherwise.

| Buying rule | Requests | Mistakes | Fees | Net saving vs local |
| --- | --- | ---: | ---: | ---: |
| Local only | None | 2 | 0 | 0 |
| Every time | 1–6 | 0 | 6 | −2 |
| Every third decision, starting at 1 | 1, 4 | 1 | 2 | 0 |
| Local probability from 0.40 through 0.60 | 1, 2 | 0 | 2 | +2 |

At the same cost, buying near the threshold fixes one more mistake than buying at fixed intervals. The ranking can change on new data.

To replay a rule you need to know what each requested forecast would have delivered by the deadline and at what cost. If the log lacks that evidence, mark the comparison incomplete. The [airport totals](./examples/airport-warnings.json) alone cannot tell you which hours to buy.

## What did the extra input add?

If the new package includes two signals, freeze a third forecast with only one of them. Use the same fallback, outcome rules and deadlines. Compare the full package with this simpler option on every planned decision. Subtract the extra fees from the reduction in decision loss to value the upgrade. If the upgrade price is unknown, report only the change in decision loss.

[Try the port arrival example](./examples/port-arrivals.md) to see how a second ship position can change an alert.

## What if outcomes are missing?

If all costs are known, start with the gross saving on resolved rows and subtract all incremental fees once. For each unresolved decision, add the following range to that subtotal.

| Change from baseline to candidate | Lowest possible saving | Highest possible saving |
| --- | ---: | ---: |
| Same action | 0 | 0 |
| Added a warning | −F | +M |
| Removed a warning | −M | +F |

A positive lower bound means a gain on this set under every possible resolution. A negative upper bound means a loss. If the range includes zero, the data do not establish a strict gain or loss. These bounds cover missing outcomes only. They say nothing about sampling uncertainty or future performance.

## Would sharing the forecast help?

For each participant compare three policies side by side. Use the local baseline, buy a forecast individually or join the shared order. Keep the same decisions and deadlines. Account for each person's share of the fee and any delay introduced by sharing. Check that the terms permit reuse. If one order serves the group, the participants' shares must sum to the full price. Report who benefits, who loses and who would have bought anyway. A group can save on a purchase someone already wanted. A purchase that only becomes worthwhile together is a separate finding.
