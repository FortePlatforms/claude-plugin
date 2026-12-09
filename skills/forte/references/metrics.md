# Forte Metrics

Forte Metrics stores metrics an app produces itself (jobs processed, queue depth, checkout duration) and makes them queryable in the console, the API/SDKs and the MCP tools. The same query surface also serves `forte_*` platform metrics (requests, latency, CPU, memory, instances, firewall blocks, website requests, database activity, email deliverability, payments, action invocations), which need no setup. Use it both to move existing Prometheus metrics to Forte and to add new custom metrics to an app that already runs on Forte.

Docs: [forteplatforms.com/docs/metrics](https://forteplatforms.com/docs/metrics), [/docs/metrics/prometheus](https://forteplatforms.com/docs/metrics/prometheus), [/docs/metrics/querying](https://forteplatforms.com/docs/metrics/querying).

Not available: alerting on metrics (the console's Alerts tab is a placeholder), PromQL, a Grafana data source, a dashboard builder.

## Data model

- **No metric types.** A metric is a name plus dimensions (Prometheus labels). Each distinct set of dimension values is a series. There is no `type` field and nothing to declare up front.
- **A datapoint is a timestamp plus exactly one of two shapes:**
  1. One observation: `{"timestamp", "value"}`.
  2. A set of observations summarized by the sender: `{"timestamp", "sum", "count"}` with optional `min`, `max`, and an optional distribution `values` + `counts` (same length, ≤100 entries; `counts[i]` observations had about the value `values[i]`; leave out zero-count entries).
- **The statistic is chosen at query time and every statistic works on every metric**: `SUM`, `COUNT`, `AVG` (default), `MIN`, `MAX`, `RATE` (SUM per second), `P50`, `P90`, `P95`, `P99`. Pick by what the metric holds:
  - Counts events (a Prometheus counter): send the **increase since the last accepted batch**, never the running total. Query with `SUM` or `RATE`. Always set the statistic: the `AVG` default returns the average size of one batch's increase.
  - A sampled value (a gauge): `AVG`, `MIN`, `MAX`. Not `SUM` (it adds every sample from every instance and push in the period).
  - Sets with a distribution (a histogram): `P50`-`P99`, `AVG` (mean observation), `COUNT` (observations), `SUM` (their total), `MIN`/`MAX`.
  - Sets with only `sum` + `count` (a Prometheus summary): `AVG`, `COUNT`, `SUM`. No meaningful percentiles.
- **Percentiles** return one of the values Forte received, with no interpolation. For a histogram that is the upper bound of the bucket the percentile falls in, so it reads as "at most this". Precision depends on bucket width.
- Server stamps `projectId`, and `serviceId` when the token is a service's injected token. No instance dimension: every instance writes to the same series.
- **Retention: 15 days** for custom metrics, stored as sent. No downsampling and no longer tier. Platform metrics keep 90, 30 or 14 days (see Platform metrics). A series that stops reporting leaves the listings 15 days after its last datapoint. Deleting a service, website, database or project removes its metric series right away.

## Which path to recommend

- **App already uses a Prometheus client** (prom-client, `prometheus_client`, Prometheus Java client 1.x, Micrometer): add the matching adapter. Keep the existing instrumentation; don't rewrite metrics.
- **No Prometheus, app in TypeScript, Python or Java** (including a new custom metric in an app already on Forte): use the SDK meter (`forte.meter`, see SDK meter). It is part of the core SDK, needs no configuration inside a Forte service, and handles batching, increases, retries and the flush on exit. Don't add a Prometheus client to an app only to use an adapter.
- **Another language, a metric that belongs to a website or a managed database, or totals computed elsewhere**: call the bulk write API (`POST /api/v1/projects/{projectId}/metric-data`, SDK `metrics.createProjectMetricData`). Keep counts in memory, send the increase on an interval (15s is a good default), and send sampled values as they are.
- **Request volume, latency, unique clients, CPU, memory, instances, firewall blocks, website requests, database activity, emails sent and bounce / complaint rates, payment counts / volume / disputes, action invocations**: already there as `forte_*` platform metrics. Don't instrument these again; query them.
- **Never** recommend scraping a Forte service (from an external Prometheus, or by hitting `/metrics` through the service URL). A service exposes one port through the gateway, and a scrape lands on one random instance, so counters from several instances mix and `rate()` is wrong. Push from inside the process instead.
- Do not carry over a Prometheus server, Pushgateway, or `prometheus_client` multiprocess mode. Each worker/instance pushes its own registry and Forte sums the increases.

## Adapters

| Language | Package | Start |
|---|---|---|
| Node.js | npm `@forteplatforms/sdk-prometheus-adapter` | `const m = startForteMetrics({ registry: register })`, then `m.instrumentServer(server)` (or `m.notifyRequestCompleted()` per request) |
| Python | PyPI `forte-sdk-prometheus-adapter` (`[prometheus]` extra) | `exporter = start_forte_metrics(registry=REGISTRY)`, then `app.add_middleware(exporter.asgi_middleware)` (ASGI) or `app.wsgi_app = exporter.wsgi_middleware(app.wsgi_app)` (WSGI) |
| Java (Prometheus client 1.x) | Maven `com.forteplatforms:sdk-prometheus-adapter` | `ForteMetricsExporter.builder().registry(PrometheusRegistry.defaultRegistry).start()`, then `exporter.notifyRequestCompleted()` at the end of each request (e.g. a servlet filter) |
| Java (Micrometer / Spring Boot Actuator) | Maven `com.forteplatforms:sdk-micrometer-adapter` | `ForteMetricsExporter exporter = ForteMicrometerExporter.builder().meterRegistry(meterRegistry).start()`, same request hook |

Python import: `from forte_prometheus_adapter import start_forte_metrics`.

- **Scrape mode** for framework-managed endpoints (e.g. OpenTelemetry's Prometheus exporter): pass `scrapeUrl` / `scrape_url` pointing at `http://localhost:<port>/metrics` instead of a registry. Exactly one of registry or scrape URL.
- **Configuration**: none inside a Forte service. The adapter reads the injected `FORTE_API_TOKEN`, `FORTE_PROJECT_ID` and `FORTE_SERVICE_ID`; the API URL (`https://api.forteplatforms.com`) is built in. Outside Forte (no token/project id) it logs one line and turns itself off; it never throws into the app. To push from elsewhere, pass an API token + project id (project API key from project settings → API Keys). Turn it off with the `enabled` option (`enabled: false`, `enabled=False`, `enabled(false)`); the `FORTE_METRICS_DISABLED=1` variable works only outside Forte, because a service can't set `FORTE_*` variables. `FORTE_API_URL` / `apiUrl` / `api_url` is an optional override that is not normally set.
- **Flush**: every 15s (5-60s: `flushIntervalMs`, `flush_interval_seconds`, `flushInterval(Duration)`), on SIGTERM/exit, and ~1.5s after the last in-flight request when the request hook (`instrumentServer`, the middleware) is installed. Wire the request hook: instances get CPU only while serving requests, so without it data recorded just before idling waits for the next request. At most one flush interval is lost if the process dies. Idle periods show as gaps, not zeros.
- **Retries**: a push that fails (network error, 409, 429, 5xx) is kept and resent unchanged with its original `Idempotency-Key`, so it is ingested once. A batch still undelivered after 55 minutes is dropped.
- **What each Prometheus type becomes** (labels become dimensions; the adapter adds `serviceId`; no instance label):
  - Counter → same name, single-value datapoints holding the increase since the last accepted push. Query `SUM` / `RATE`.
  - Gauge, untyped, info, stateset → single-value datapoints holding the current value. Query `AVG` / `MIN` / `MAX`.
  - Histogram `f` → **one** metric `f`, one series per label set (no `le` dimension, no `f_bucket` / `f_sum` / `f_count` metrics). Each push is one datapoint with the new observations' `sum`, `count` and per-bucket distribution (bucket upper bounds as `values`). Observations above the highest finite bound count at that bound. Nothing is sent when there were no new observations. More than 100 non-empty buckets → `sum` / `count` only. A histogram counts once against the series limits, not once per bucket.
  - Summary `f` → metric `f` with `sum` + `count` of the new observations (`AVG` / `COUNT` / `SUM`; no percentiles), plus `f_quantile` with a `quantile` dimension holding each client-computed quantile's current value.
  - Micrometer: counters → `<name>_total`; `Timer` / `DistributionSummary` → `<name>` with `sum` + `count` (seconds for timers) plus `<name>_max`, and a distribution only when the meter publishes histogram buckets (`publishPercentileHistogram()` or `serviceLevelObjectives(...)`). Names are the Micrometer names in Prometheus style (`http.server.requests` → `http_server_requests`), which differ from `/actuator/prometheus` (that adds unit suffixes such as `_seconds`); use scrape mode against that endpoint to keep those names.
- **Public `/metrics` route**: if the app serves `/metrics` on its main port, it's reachable through the service's public endpoint. Recommend blocking it: `forte services update <projectId> <serviceId> --block-path /metrics` (replaces the whole blocked-paths list, so include existing patterns) or console service edit → Blocked Paths. The adapter doesn't need the route.

## SDK meter

Built into the core SDKs (npm `@forteplatforms/sdk`, PyPI `forte-sdk`, Maven `com.forteplatforms:sdk`); no extra package. It records in process and pushes in the background. `forte` below is a `ForteClient` (`new ForteClient()`, Python `ForteClient()`); create it once and reuse it, each client has its own meter.

| | Counter | Gauge | Histogram |
|---|---|---|---|
| TypeScript | `forte.meter.counter(name).inc(value = 1, dimensions?)` | `forte.meter.gauge(name).set(value, dimensions?)` | `forte.meter.histogram(name, { buckets? }).observe(value, dimensions?)` |
| Python | `forte.meter.counter(name).inc(value=1, dimensions=None)` | `forte.meter.gauge(name).set(value, dimensions=None)` | `forte.meter.histogram(name, buckets=None).observe(value, dimensions=None)` |
| Java | `forte.meter().counter(name)`: `inc()`, `inc(value)`, `inc(dimensions)`, `inc(value, dimensions)` | `forte.meter().gauge(name)`: `set(value)`, `set(value, dimensions)` | `forte.meter().histogram(name)` or `histogram(name, double... buckets)`: `observe(value)`, `observe(value, dimensions)` |

```typescript
forte.meter.counter("jobs_processed_total").inc(1, { queue: "emails" });
forte.meter.gauge("queue_depth").set(17, { queue: "emails" });
forte.meter.histogram("checkout_duration_ms").observe(420, { plan: "pro" });
```

```python
forte.meter.counter("jobs_processed_total").inc(1, {"queue": "emails"})
forte.meter.gauge("queue_depth").set(17, {"queue": "emails"})
forte.meter.histogram("checkout_duration_ms").observe(420, {"plan": "pro"})
```

```java
forte.meter().counter("jobs_processed_total").inc(1, Map.of("queue", "emails"));
forte.meter().gauge("queue_depth").set(17, Map.of("queue", "emails"));
forte.meter().histogram("checkout_duration_ms").observe(420, Map.of("plan", "pro"));
```

- **Instruments are client-side conveniences; the stored metric has no type.** What each one sends decides the statistic:
  - Counter: the increase since the last flush, as one `value`. Query `SUM` / `RATE`.
  - Gauge: the last value, on every flush (a series not `set` for an hour stops being sent). Query `AVG` / `MIN` / `MAX`.
  - Histogram: **one** metric with the instrument's name, one datapoint per flush holding the `sum`, `count`, exact `min` and `max`, and a distribution over its buckets. Query `P50`-`P99` (a bucket's upper bound), `AVG`, `MIN`, `MAX`, `SUM`, `COUNT`. No per-bucket series, no separate sum or count metrics, no `le` dimension.
- **Buckets**: default `5, 10, 25, 50, 100, 250, 500, 1000, 2500, 5000, 10000`, which suit milliseconds. Pass bounds for other units (seconds, bytes): finite, ascending, unique, at most 99. Observations above the highest bound are reported at that flush's exact maximum.
- The same name returns the same instrument. Reusing a name for a different instrument, or asking for an existing histogram with different buckets, throws.
- **Dimensions**: string keys and values (`Map<String, String>` in Java). The meter stamps `serviceId` inside a Forte service; the server adds `projectId`. `serviceId`, `webAppId`, `databaseId` and `forte_`-prefixed keys can't be passed, so a metric for a website or a database goes through the bulk write API. Same naming rules and series limits as the write API (see Limits).
- **Series cap**: the meter holds at most 1,000 series per metric, the server's per-metric limit. Values for further dimension combinations are dropped with one warning. Counters and histograms free their series at each push, gauges after an hour without a `set`. Keep unbounded values (user id, request id) out of dimensions.
- **Validation throws at the call**, also when the meter is off: invalid metric name or dimension key, non-finite value, negative counter increment (TS `Error`, Python `ValueError`, Java `IllegalArgumentException`).
- **Flush**: every 15s (5-60s: TS `new ForteClient({ meter: { flushIntervalMs } })`, Python `ForteClient(metrics_flush_interval_seconds=...)`, Java `ForteClient.builder().metricsFlushInterval(Duration)`), shortly after the first recording that follows an idle stretch, and when the process exits. `flush()` pushes now; `shutdown()` (Java also `close()`) pushes what is left and stops. Both return promises in TypeScript. Call `flush()` at the end of a script or job.
- **Retries**: a failed push (network error, 429, 5xx) is resent unchanged with the same `Idempotency-Key`, so it is ingested once. A batch undelivered after 55 minutes is dropped. Push errors are logged, never thrown into the app.
- **Configuration**: none inside a Forte service (reads `FORTE_API_TOKEN`, `FORTE_PROJECT_ID`, `FORTE_SERVICE_ID`). Elsewhere set `FORTE_API_TOKEN` and `FORTE_PROJECT_ID`, or pass them (TS `apiToken` / `projectId`, Python `api_token` / `project_id`, Java builder `.apiToken()` / `.projectId()`). Without both, or in a browser, recordings are ignored and one line is logged, so the same code runs locally. Turn it off with `meter: { enabled: false }`, `metrics_enabled=False`, or `.metricsEnabled(false)`.

## Bulk write API

`POST https://api.forteplatforms.com/api/v1/projects/{projectId}/metric-data` with `Authorization: Bearer $FORTE_API_TOKEN` and an `Idempotency-Key` header. Body:

```json
{
  "series": [
    { "metricName": "jobs_processed_total",
      "dimensions": { "queue": "emails" },
      "datapoints": [{ "timestamp": "2026-12-06T18:00:00Z", "value": 42 }] },
    { "metricName": "checkout_duration_seconds",
      "dimensions": { "region": "eu" },
      "datapoints": [{ "timestamp": "2026-12-06T18:00:00Z", "sum": 12.4, "count": 20,
                       "values": [0.1, 0.5, 1, 3], "counts": [6, 9, 3, 2] }] }
  ]
}
```

- A datapoint has `value`, or `sum` + `count` (`count` ≥ 1), never both. All numbers finite. `min` ≤ `max` when both are sent. Without `min` / `max`, a distribution's lowest and highest `values` stand in.
- **Retries use `Idempotency-Key`** (any unique string ≤255 chars, a UUID is fine; one per batch). On a network error, timeout, 429 or 5xx, resend the identical request with the same key: it is ingested once, and a replay returns the first response with the header `Idempotent-Replayed: true`. A different body under the same key → 400 `IDEMPOTENCY_KEY_REUSED`. A retry while the first attempt is still running → 409 `IDEMPOTENT_REQUEST_IN_PROGRESS` (retry shortly). When gzipping, keep and resend the same compressed bytes; don't re-gzip. The SDK clients and the adapters set the key themselves; calling an SDK method again by hand sends a new key.
- Gzip accepted with `Content-Encoding: gzip`.
- Response: `acceptedSeriesCount`, `acceptedDatapointCount`, `rejectedSeriesCount` (total rejected), `rejectedSeries[]` (`index`, `metricName`, `reason`, `message`; the first 100 only). One bad series doesn't fail the batch; a rejected series won't succeed on retry until fixed.
- Rejection reasons: `INVALID_METRIC_NAME`, `RESERVED_METRIC_NAME`, `INVALID_DIMENSION_KEY`, `INVALID_DIMENSION_VALUE`, `RESERVED_DIMENSION_KEY`, `TOO_MANY_DIMENSIONS`, `UNKNOWN_RESOURCE`, `INVALID_DATAPOINT`, `TOO_MANY_DATAPOINTS`, `TIMESTAMP_OUT_OF_RANGE`, `METRIC_SERIES_LIMIT_EXCEEDED`, `PROJECT_SERIES_QUOTA_EXCEEDED`.
- Keys other than a service's injected token may send `serviceId` / `webAppId` / `databaseId` as dimensions; each must belong to the project (`UNKNOWN_RESOURCE` otherwise).
- SDKs: TS `forte.metrics.createProjectMetricData({ projectId, createProjectMetricDataRequest })`, Python `forte.metrics.create_project_metric_data(project_id, CreateProjectMetricDataRequest(...))`, Java `forte.metrics().createProjectMetricData(projectId, request)`. The write datapoint model is `MetricDatapointInput`. Clients read `FORTE_API_TOKEN` from the environment.
- Websites get no `FORTE_API_TOKEN`. To push from a website's server code, the customer creates a project API key, stores it as a server-side env var (never browser code), and sends `webAppId` as a dimension.

## Limits

- Metric name `[a-zA-Z_:][a-zA-Z0-9_:]*`, ≤200 chars, no `forte_` prefix. Dimension key `[a-zA-Z_][a-zA-Z0-9_]*`, ≤64 chars, no `forte_` prefix; value 1-256 chars, no control characters; ≤20 dimensions per series.
- 1,000 active series per metric; 5,000 per project ("active" = data in the last 7 days; higher on request to support). Warn against unbounded label values (user id, request id, URL, hostname).
- Per batch: ≤2,000 series, ≤1 MB decompressed (400 `METRIC_BATCH_TOO_LARGE`), ≤1,000 datapoints per series, ≤100 distribution entries per datapoint. Timestamps ≤1 hour old and ≤5 minutes ahead.
- 600 batches/minute per project (429 `METRIC_DATA_WRITE_RATE_LIMITED`); 300 queries/minute per project (429 `METRIC_DATA_READ_RATE_LIMITED`).
- Retention: 15 days (custom metrics).
- Platform metrics don't count toward the series limits and can't be written (`RESERVED_METRIC_NAME`).

## Platform metrics

`forte_*` metrics are computed when queried, from data Forte already records. Nothing to set up or push. Same console Metric Explorer, same `get_project_metric_data` / `GET …/metric-data`, same response shape. `list_project_metrics` lists them next to custom metrics, only when the project has a resource they apply to (the email, payment and action metrics are project-level, so always listed).

| Metric | Measures | Dimensions (besides `projectId`) | Default statistic | Finest period | Kept |
|---|---|---|---|---|---|
| `forte_requests_total` | Requests the project's services answered | `serviceId`, `method`, `route`, `status`, `status_class` | `SUM` | 10s | 30 days |
| `forte_request_duration_ms` | End-to-end request latency of services, ms | `serviceId`, `method`, `route`, `status_class` | `P90` | 10s | 30 days |
| `forte_unique_clients` | Distinct clients (signed-in user, else IP address) per period | `serviceId` | `COUNT` (every statistic returns the count) | 10s | 30 days |
| `forte_cpu_utilization` | CPU used across a service's instances, % of allocation | `serviceId` | `AVG` | 5 min | 90 days |
| `forte_memory_utilization` | Memory used across a service's instances, % of allocation | `serviceId` | `AVG` | 5 min | 90 days |
| `forte_active_instances` | Instances serving traffic for a service | `serviceId` | `AVG` | 5 min | 90 days |
| `forte_blocked_requests_total` | Requests the firewall blocked before they reached a service or website | `serviceId`, `webAppId`, `reason`, `category` | `SUM` | 1 hour | 90 days |
| `forte_webapp_requests_total` | Server-rendered requests websites handled | `webAppId`, `outcome` | `SUM` | 10s | 30 days |
| `forte_webapp_duration_ms` | Server-rendered request duration, ms | `webAppId`, `outcome` | `P90` | 10s | 30 days |
| `forte_webapp_memory_utilization` | Peak memory of server-rendered requests, % of allocation | `webAppId` | `AVG` | 10s | 30 days |
| `forte_database_transactions_total` | Transactions committed or rolled back in a managed database | `databaseId` | `SUM` | 1 min | 14 days |
| `forte_database_queries_total` | Queries through a managed database's connection pool | `databaseId` | `SUM` | 1 min | 14 days |
| `forte_database_deadlocks_total` | Deadlocks detected in a managed database | `databaseId` | `SUM` | 1 min | 14 days |
| `forte_database_connections` | Client connections open to the connection pool | `databaseId` | `AVG` | 1 min | 14 days |
| `forte_database_size_bytes` | Logical size in bytes, sampled every 5 minutes | `databaseId` | `AVG` | 5 min | 14 days |
| `forte_emails_total` | Emails Forte sent to the project's users | `status` | `SUM` | 1 min | 90 days |
| `forte_email_bounce_rate` | Bounced emails, % of emails sent | none | `AVG` | 1 min | 90 days |
| `forte_email_complaint_rate` | Emails reported as spam, % of emails sent | none | `AVG` | 1 min | 90 days |
| `forte_payments_total` | Payments created in the project | `state`, `currency`, `payment_method` | `SUM` | 1 min | 90 days |
| `forte_payment_volume_cents` | Amount of completed payments, in the currency's smallest unit | `currency`, `payment_method` | `SUM` | 1 min | 90 days |
| `forte_payment_disputes_total` | Disputes and inquiries opened on the project's payments | `status`, `reason`, `currency` | `SUM` | 1 min | 90 days |
| `forte_action_invocations_total` | Invocations of the project's actions | `actionId`, `status`, `trigger` | `SUM` | 1 min | 90 days |

- **Dimension values**: `serviceId`, `webAppId` (a website) and `databaseId` (a managed database) are resource IDs. `route` is the path with identifier-like segments replaced by `{id}` (`/orders/{id}`), or `(unresolved)` when no route was recorded. `status` is the HTTP code, `status_class` is `2xx`-`5xx`. `outcome` is `ok`, `timeout` or `crash`. `reason` is why the firewall blocked (`RATE_LIMITED`, `BAD_BOT`, …) and `category` a broader grouping (`ATTACK_TRAFFIC`, …); group by them to see the values. `forte_blocked_requests_total` sets `serviceId` or `webAppId`, not both. Email `status`: `sent`, `delivered`, `bounced`, `complained`, `rejected`, `delivery_delayed`, `rendering_failure`. Payment `state`: `draft`, `processing`, `completed`, `cancelled`, `failed`, `partially_refunded`, `refunded`; `currency` is lower-case (`usd`); `payment_method` is `card`, `us_bank_account`, … and empty until the payment succeeds. Dispute `status` is `needs_response`, `won`, `lost`, … (`warning_*` = inquiry, not yet a chargeback); `reason` is the bank's reason (`fraudulent`, …). Action `status`: `pending`, `running`, `retrying`, `succeeded`, `failed`, `cancelled`, `missed`; `trigger`: `scheduled`, `manual`; `actionId` is the action's ID.
- **How to query**: pass the name as `metricName`. Omitting `statistic` uses the metric's default (the `defaultStatistic` field), not `AVG`. Filter with `filter=serviceId=<id>` (or `webAppId`, `databaseId`) and split with `groupBy`. Examples: P99 latency per route → `forte_request_duration_ms`, `statistic=P99`, `groupBy=route`; 5xx rate → `forte_requests_total`, `filter=status_class=5xx`, `statistic=RATE`; error share → query `forte_requests_total` with `groupBy=status_class` and divide client-side.
- **Every statistic works on every platform metric.** Each underlying record is one observation; pick the statistic by what that record is:
  - `forte_requests_total`, `forte_webapp_requests_total`: one request = one observation of value 1. `SUM` and `COUNT` are the number of requests, `RATE` is requests per second.
  - `forte_request_duration_ms`, `forte_webapp_duration_ms`: one request's duration. Percentiles are computed from the individual requests (approximate, not bucket bounds). `AVG` / `MIN` / `MAX` work; `COUNT` is the number of requests.
  - `forte_webapp_memory_utilization`: one request's peak memory as a percentage. `AVG`, `MAX`, percentiles.
  - Utilization, instances, connections, size: one stored reading. `AVG`, `MIN`, `MAX`. For CPU and memory, `MIN` / `MAX` use the minimum / maximum recorded inside each reading.
  - Firewall and database `_total` metrics: one reading is an event count for an interval. `SUM` is the total in the period, `RATE` is per second. `COUNT` counts readings, not events.
  - `forte_unique_clients`: the number of distinct clients in each period, whatever statistic is asked for. Distinct counts don't add up across periods, so never sum the datapoints; set `periodSeconds` to the window wanted (`3600` hourly, `86400` daily in UTC).
  - `forte_emails_total`, `forte_payments_total`, `forte_payment_disputes_total`, `forte_action_invocations_total`: one email / payment / dispute / invocation = one observation of value 1. `SUM` and `COUNT` are how many. Each is bucketed by when it was sent / created / opened and grouped under its current status, so past periods change as emails bounce or payments are refunded.
  - `forte_email_bounce_rate`, `forte_email_complaint_rate`: one email = 100 or 0, so only `AVG` is the percentage. Use a long period (`86400`) when volume is low; one bounce in two emails reads 50.
  - `forte_payment_volume_cents`: one completed payment's amount. `SUM` total, `AVG` average payment, `COUNT` completed payments. Always filter or group by `currency`: amounts in different currencies don't add up.
- **Limits**:
  - `periodSeconds` must be at least the metric's finest period; a finer one is a 400 `INVALID_METRIC_QUERY` that lists the allowed periods. Omitted, it is chosen automatically from the allowed ones.
  - The time range can be at most the metric's retention (90, 30 or 14 days); longer is a 400. Data older than the retention is not returned. The 1,000-points-per-series cap still applies: a range over 41 days 16 hours needs `periodSeconds` 21600 or 86400.
  - `filter` and `groupBy` accept only the metric's dimensions and `projectId`; another key is a 400 that lists them. A `status` filter takes a status code (`404`) and a `status_class` filter a class (`5xx`); another value is a 400. An unknown `forte_*` name is a 400 that lists the platform metrics.
  - ≤10 filters, ≤3 `groupBy` keys, `pageSize` 1-50, paged like custom metrics. A query that reads too much data is a 400 (shorten the range or add filters).
- `list_project_metric_series` / `GET …/metric-series` rejects a platform metric (400 `INVALID_METRIC_QUERY`): there are no stored series. Group `get_project_metric_data` by a dimension to see its values. A missing dimension value groups as the empty string (website blocks under an empty `serviceId`).
- Periods without data are omitted, as for custom metrics: no datapoint for a period with no requests.

## Querying

- Console: project sidebar **Monitoring** → **Metrics** tab (Metric Explorer).
- API: `GET /api/v1/projects/{projectId}/metric-data?metricName=…&filter=key=value&groupBy=key&statistic=…&startTime=…&endTime=…&periodSeconds=…&pageToken=…&pageSize=…`. `statistic` defaults to `AVG` (a platform metric uses its own default); `endTime` to now; `startTime` to one hour earlier. ≤10 filters (each dimension once), ≤3 groupBy keys, range ≤15 days (a platform metric: its retention), ≤1,000 points per series. Periods 10, 30, 60, 300, 900, 3600, 21600, 86400 s, any of them for any range within the 1,000-point cap (a platform metric: none finer than its finest period); chosen automatically (about 300 points) when omitted. Periods without data are omitted (gaps, not zeros).
- Response is the standard paginated shape: `{"items":[{"dimensions":{…},"periodSeconds":60,"datapoints":[{"timestamp","value"}]}],"hasNextPage":false,"nextPageToken":null}`. One item per combination of `groupBy` values, ordered by those values; a query without `groupBy` has one item with empty `dimensions`. `pageSize` 1-50 (default 50); pass `nextPageToken` as `pageToken` with the other parameters unchanged.
- 400 `INVALID_METRIC_QUERY` for an invalid parameter, for more than 2,000 matching series (add filters), and for a query that reads too much data (many series over a long range: shorten the range or add filters).
- `GET …/metrics` (`list_project_metrics`) lists custom and platform metrics together, ordered by name. Every item has `metricName`, `seriesCount`, `dimensionKeys`, `defaultStatistic` (used when a query names no statistic; `AVG` for custom metrics) and `retentionDays` (also the longest query range; 15 for custom metrics). Platform metrics add `description` (what it measures) and `resolutionSeconds` (finest `periodSeconds`) and have no `lastSeenAt`; their `seriesCount` is the number of resources they apply to. Custom metrics have `lastSeenAt` and null `description` / `resolutionSeconds`.
- `GET …/metric-series?metricName=…` lists a custom metric's series (dimension values). Both lists are paginated (`pageToken`).
- SDK: `client.metrics` (TS/Python), `client.metrics()` (Java): `getProjectMetricData`, `listProjectMetrics`, `listProjectMetricSeries`. Read `result.items` (Java `getItems()`).
- MCP tools: `list_project_metrics`, `list_project_metric_series`, `get_project_metric_data`. Use them to answer metric questions when connected. Start with `list_project_metrics` and read `defaultStatistic`, `retentionDays` and `resolutionSeconds` before choosing the statistic, range and period.
- PromQL translation: `rate(x_total[5m])` → `RATE`; `increase(x_total[1h])` → `SUM` with `periodSeconds=3600`; `sum by (k)` → `groupBy=k`; `histogram_quantile(0.99, …)` → `P99` on the histogram's base name; `x_sum / x_count` → `AVG` on the base name; label matchers → `filter`.
