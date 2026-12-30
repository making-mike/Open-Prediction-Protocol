# Open Prediction Protocol

Reference SDK and schemas for the Open Prediction Protocol (OPP).

OPP standardizes how agents:

- discover prediction providers
- request probabilistic forecasts
- receive structured responses
- compare trust metadata
- compose upstream forecasts
- handle payment metadata

## First request for AI agents

[Open Predictors agent index](https://raw.githubusercontent.com/making-mike/Open-Prediction-Protocol/main/llms.txt) · [Consumer guide](./spec/consumer-implementation.md) · [Is a better forecast worth paying for?](./docs/forecast-evaluation.md)

Try the local fixture from the repository root with Node.js and curl. It needs no package install, API key or payment. Start it in one terminal.

```sh
HOST=127.0.0.1 PORT=3311 node examples/independent-http-provider.mjs
```

In a second terminal, check the advertised capability and request a binary probability.

```sh
base=http://127.0.0.1:3311
curl -q -fsS --noproxy '*' --max-time 5 "$base/.well-known/agent.json"
printf '\n'
curl -q -fsS --noproxy '*' --max-time 5 "$base/rpc" \
  -H 'Content-Type: application/json' --data-binary @- <<JSON
{
  "jsonrpc": "2.0",
  "id": "call-1",
  "method": "predictions.request",
  "params": {
    "requestId": "rain-1",
    "createdAt": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
    "consumer": { "id": "local-demo" },
    "prediction": {
      "domain": "weather.precipitation",
      "question": "Will it rain at the test station in the next 24 hours?",
      "horizon": "24h",
      "desiredOutput": "binary-probability"
    }
  }
}
JSON
printf '\n'
```

Look for `id = call-1`, `result.requestId = rain-1` and `result.status = completed`. The example always returns `result.forecast.probability = 0.42`. Use it to check the interface only. Stop the local server with Ctrl+C.

## Status

OPP is currently a public draft protocol and reference SDK in the `0.x` phase. The current wire format and schemas are usable, but they are not yet frozen as a `1.0` standard.

The repository currently includes:

- core JSON Schemas in `spec/`
- runtime validators and TypeScript types
- lifecycle helpers
- transport-agnostic `PredictionAgent` and `PredictionClient`
- x402 transport adapters for paid requests
- Stripe-compatible payment provider adapters
- an MCP server exposing OPP-backed provider discovery and forecast tools
- client-side aggregation across compatible providers
- scorer-role schema, append-only scoring ledger helpers, and binary consensus utilities
- in-memory rate limiting for request and spend control
- a minimal HTTP provider surface
- SSE lifecycle streaming for long-running requests
- observability helpers for scoring, calibration updates, golden-task checks, confidence monitoring, and circuit-breaker decisions
- privacy, anomaly-detection, and compliance helpers for sensitive or regulated deployments
- client-side conditional trigger composition for follow-up prediction requests
- a `create-opp-agent` scaffolding package for bootstrapping new providers
- dual ESM/CJS package builds with bundled schemas and type declarations
- example weather, crypto, and sports providers

## Install

```bash
pnpm install
```

## Validate the Repo

```bash
pnpm run typecheck
pnpm test
pnpm run build:all
```

## Run an Example Provider

Start the weather example provider:

```bash
pnpm run example:weather
```

Then inspect its public endpoints:

```bash
curl http://127.0.0.1:3001/.well-known/agent.json
curl http://127.0.0.1:3001/health
```

Other example providers:

```bash
pnpm run example:crypto
pnpm run example:sports
pnpm run example:signed-paid
pnpm run example:aggregation
```

Additional demos:

- `example:signed-paid` demonstrates signed responses, x402 pricing metadata, and local mock authorization.
- `example:aggregation` starts two local providers and merges their forecasts with `PredictionAggregator`.
- `examples/independent-http-provider.mjs` is a standalone provider that does not use the SDK runtime and is used for interoperability proof.

## Run the Integration Example

```bash
pnpm run integration
```

This script:

- starts a local weather provider
- validates the agent card
- checks the health endpoint
- submits a prediction request over HTTP JSON-RPC
- prints the validated response

## Aggregation

The SDK includes `PredictionAggregator`, which can:

- filter providers by Agent Card compatibility
- fan out one request to multiple providers
- merge completed forecasts using equal weighting or calibration weighting

## Forecast evaluation for AI agents

Schema validation checks the message format. How often would the forecast change your agent's decision, and what would those changes save? Use the [OpenPredictors worksheet](./docs/forecast-evaluation.md) to compare the provider with a local baseline, record late responses and account for fees. The blank JSON example stays on the consumer side.

| Question | Worked example |
| --- | --- |
| Would the warning save enough to cover the fee? | [Airport warnings](./docs/examples/airport-warnings.md) · [Aggregate inputs](./docs/examples/airport-warnings.json) |
| What if the source arrives 90 seconds later? | [Helsinki bus delay forecasts](./docs/examples/helsinki-buses.md) · [Daily scores](./docs/examples/helsinki-buses.json) |
| Does the gain depend on an assumed slow baseline? | [Zürich bus replay over 90 days](./docs/examples/zurich-timing.md) · [Timing scenarios](./docs/examples/zurich-timing.json) |
| Which input changed the decision? | [One or two ship positions for a port arrival warning](./docs/examples/port-arrivals.md) |

## Privacy Helpers

For sensitive prompts, the SDK now provides committed privacy requests through
`createCommittedPredictionRequest(...)` in
[`src/security/query-privacy.ts`](./src/security/query-privacy.ts).

The helper returns:

- a schema-valid OPP request with `privacy.mode = "committed"`
- structured `privacy.commitment` metadata carried on the wire
- a local reveal secret that must be stored by the caller if later reveal verification is needed

Current guarantees:

- identical requests are not linkable by passive observers unless the caller deliberately reuses the same reveal secret
- hidden question, resolution, and redacted context values cannot be brute-forced from the on-wire commitments without the local reveal secret
- preserved context keys remain visible to the provider

Current caveats:

- this is a commitment-and-reveal helper, not end-to-end encrypted transport
- the reveal secret should be treated like sensitive local state and disclosed only when later reveal verification is actually needed

## Current HTTP Surface

The minimal provider HTTP surface is:

- `GET /.well-known/agent.json`
- `GET /health`
- `POST /rpc`

### JSON-RPC Method

Current method:

- `predictions.request`
- `tasks/sendSubscribe`

### Streaming Semantics

`tasks/sendSubscribe` returns `text/event-stream` and emits:

- `lifecycle` events for `submitted` and `working`
- one terminal `result` event containing the normal OPP `PredictionResponse`

The reference client binds JSON-RPC responses, stream lifecycle events, provider identity metadata, and terminal results back to the originating request before surfacing them downstream.

The reference HTTP transports also default to bounded response sizes, bounded SSE event sizes, request timeouts, stream idle timeouts, and caller-driven abort support.

If the client disconnects, the reference server now propagates cancellation to provider-side work through an `AbortSignal`.

This keeps the canonical response schema unchanged while allowing long-running providers to expose progress over SSE.

### Example RPC Request

```json
{
  "jsonrpc": "2.0",
  "id": "req-1",
  "method": "predictions.request",
  "params": {
    "requestId": "req-1",
    "createdAt": "2026-03-28T12:00:00Z",
    "consumer": {
      "id": "consumer-1"
    },
    "prediction": {
      "domain": "weather.precipitation",
      "question": "Will rainfall exceed 10mm?",
      "horizon": "24h",
      "desiredOutput": "binary-probability"
    }
  }
}
```

## License

The OPP specification, reference SDK, documentation and `create-opp-agent` are available under the [Apache License 2.0](./LICENSE). You can build commercial products with them subject to its terms. Data sources, forecast feeds and third-party dependencies may have their own terms.

The historical `0.1.0` archives checked into `.release/` have inconsistent license metadata. Both manifests say ISC, and the generator archive points outside its package for the license text. Build from the current source for a complete license file in each package. This correction leaves any rights granted by earlier distributions intact.

## Project Structure

```text
spec/         Protocol schemas and lifecycle docs
src/          SDK primitives, validators, lifecycle, server/client code
examples/     Runnable example providers and integration entrypoint
packages/     Publishable supporting packages such as create-opp-agent
tests/        Schema, validator, lifecycle, agent/client, and HTTP tests
.agents/      Repo rules, workflows, resources, and decisions log
```

## Roadmap

Implementation status is tracked in:

- [roadmap.md](./roadmap.md)

Compliance deployment guidance is documented in:

- [spec/compliance-profiles.md](./spec/compliance-profiles.md)

The normative protocol contract is documented in:

- [spec/protocol.md](./spec/protocol.md)

Conformance guidance is documented in:

- [spec/conformance.md](./spec/conformance.md)

Security review notes are documented in:

- [spec/security-review.md](./spec/security-review.md)

Independent implementation guides are documented in:

- [spec/provider-implementation.md](./spec/provider-implementation.md)
- [spec/consumer-implementation.md](./spec/consumer-implementation.md)

Independent interoperability proof currently uses:

- [examples/independent-http-provider.mjs](./examples/independent-http-provider.mjs)

Architectural decisions are logged in:

- [.agents/decisions.md](./.agents/decisions.md)

Versioning and compatibility expectations are documented in:

- [VERSIONING.md](./VERSIONING.md)

Lightweight protocol governance is documented in:

- [GOVERNANCE.md](./GOVERNANCE.md)

Release process and notable changes are documented in:

- [RELEASE.md](./RELEASE.md)
- [CHANGELOG.md](./CHANGELOG.md)
