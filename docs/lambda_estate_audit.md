# Lambda estate audit (#247)

This document records the repository work that can be completed without access to
the production AWS account and the evidence needed to finish the live estate
review. It is based on the issue description and the `dev` branch at the time of
this change. Issue-reported AWS findings are leads to verify, not live state
verified from this checkout.

## Status by issue task

| Task | Work in this repository | Evidence still needed to close |
| --- | --- | --- |
| A. Cold starts | Record a repeatable CloudWatch Logs Insights query below. | Run it for each in-scope function over the agreed 30-day window and attach/export results. |
| B. Concurrency | Document the measurements and constraints needed before recommending limits. The existing token baseline does not measure invocation concurrency. | Peak/average concurrent executions, throttles, request rates and durations, account limits, provider limits, and the owner-approved availability target. |
| C. Dead API routes | Record a safe verification and removal gate. No route is deleted based only on the issue's reported zero traffic. | API Gateway route/integration mapping, access-log or metrics evidence for at least 30 days, confirmation there are no other consumers, and runtime/owner approval. |
| D. Live configuration table | Identify the repository documentation mismatch and define fields for reconciliation. The issue says a committed read-only capture exists, but it is not present in the checked `dev` or `test` trees. | Locate the capture from the issue author or generate a fresh export from AWS; reconcile every function and route against docs. |
| E. IaC recommendation | See [the infrastructure as code recommendation](lambda_infrastructure_as_code_recommendation.md). | DevSecOps/maintainer review before any IaC implementation or AWS changes. |

## A. Cold-start distribution query

Run this in CloudWatch Logs Insights against the five function log groups named
in the issue, with the same 30-day time range for each group. It measures the
distribution of initialization duration among invocations whose `REPORT` line
contains `Init Duration`; it does not calculate the cold-start percentage of
all invocations.

```sql
filter @type = "REPORT"
| parse @message /Init Duration: (?<init_duration_ms>[0-9.]+) ms/
| filter ispresent(init_duration_ms)
| fields toNumber(init_duration_ms) as init_ms, @log
| stats
    count(*) as cold_starts,
    avg(init_ms) as avg_ms,
    percentile(init_ms, 50) as p50_ms,
    percentile(init_ms, 90) as p90_ms,
    percentile(init_ms, 95) as p95_ms,
    max(init_ms) as max_ms
  by @log
| sort @log asc
```

Save the query, time range, log-group names, query completion time, and result
rows with the issue evidence. If a function has no matching `Init Duration`
records, record that as “no qualifying records found,” not as zero cold-start
latency. Keep the query output separate from the live configuration capture.

## B. Concurrency recommendation inputs

Do not derive a reserved-concurrency number from token counts or cold-start
latency. The committed GenAI cost/token analysis describes provider usage, not
simultaneous Lambda demand. Before recommending a value per function, collect:

1. At least 30 days of `ConcurrentExecutions` (maximum and time series) and
   `Throttles`, split by function; include request count and duration so peaks
   can be interpreted.
2. Current reserved and provisioned concurrency, account concurrency quota,
   and any account-level allocations or neighboring workloads that share the
   quota.
3. API Gateway request rates and integration timeouts, plus expected peak
   traffic and the service owner's acceptable throttling/error behavior.
4. For model-backed functions, provider RPM/TPM limits and the application's
   provider retry/rate-limit behavior. These are a separate limit from AWS
   concurrency.

Then propose per-function reserved concurrency only where the evidence supports
an isolation or capacity goal. Model a peak as request rate multiplied by
observed duration (in seconds), check it against observed concurrent execution,
and retain headroom against both the account quota and external provider
limits. State assumptions and tradeoffs with each number. Explain what the
caller sees at each limit: this repository returns `503 AI_BUSY` with a
`retry_after_seconds` hint when its model-backed handler detects all providers
are busy, but Lambda reserved-concurrency throttling happens before the handler
runs. Confirm the API Gateway/client behavior for that AWS-level throttle from
the live integration and access logs; do not assume it returns the same
application response. Leave settings unchanged until maintainers approve the
recommendation and its operational impact.

## C. API route verification and removal gate

For each route the issue identifies as superseded, capture the API Gateway API,
stage, method/path, integration type, integration URI/function, authorization,
and deployment ownership. Check stage access logs and API Gateway metrics over
an agreed window longer than the 30-day zero-traffic window cited in the issue.
Also search frontend/backend source, deployment configuration, and known
consumers for the route and its function. Before deleting the superseded
function, check for other routes, aliases, event-source mappings, direct
invokers, permissions, and deployment references; record an explicit keep or
delete decision.

Only propose removal when both traffic evidence and consumer review support it.
Record the evidence, route owner, compatibility/deprecation decision, and
rollback approach. Confirm whether an API deployment is needed after a route
change. The issue's report of zero traffic and superseded integrations must be
verified against the relevant account and stages before action.

## D. Configuration documentation reconciliation

The README currently labels its memory and timeout values “Recommended”; these
are repository guidance, not proof of deployed settings. The issue says a
read-only capture was committed, but it was not found in the checked `dev` or
`test` trees. Ask the issue author for its path/commit or generate a fresh
read-only export from AWS. Do not fill in runtime values from README defaults
or infer tags, roles, layers, concurrency, or routes from source code. The
current `dev` tree also did not reveal a second generated live-config table;
identify the issue's other conflicting table from the capture or its exact
path before editing it.

Once the capture is available, publish a generated table with one row per
function and at least these fields:

| Function | Runtime/state | Memory (MB) | Timeout (s) | Ephemeral storage (MB) | Role | Reserved concurrency | Provisioned concurrency | Layers | Tags | API routes/integrations | Evidence timestamp |
| --- | --- | ---: | ---: | ---: | --- | ---: | ---: | --- | --- | --- | --- |
| Pending capture | Unknown | — | — | — | — | — | — | — | — | — | — |

Include the capture source and generation method. Compare each value with the
README recommendations and call out mismatches explicitly; generated live
values and recommendations should remain clearly distinguished. Do not commit
account identifiers, environment secrets, or sensitive environment values.

