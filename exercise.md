# TP Monitoring / Observability — Progressive Implementation

## Overview

This is a **follow-up** to the Spring Boot TP (TP1, `../middleware-listings-tp/`). We
reuse the **TP1 listings API** — unchanged domain — and wire it into a
full **observability stack** so every request can be *measured*, *traced*,
and *logged* across the three pillars of observability.

**Validation method (the contract):** each step's **`Expected behavior`** is
the contract. Its **`Verify`** section (Step 9: **`Final checks`**) is the
definition of done: **data you can show in a backend**, not a Java test.

| Level | What you assert | How |
|---|---|---|
| **Query** | a PromQL / TraceQL / LogQL expression returns the expected data | the Bruno folder of the step (the backend APIs), and the same query in Grafana *Explore* |
| **Panel** | a Grafana panel renders a sensible value after real traffic | screenshot + the panel query string |
| **Alert** | a Prometheus rule **fires** under the condition you built | `GET :9090/api/v1/rules` shows `state: firing` (Bruno, `Step 6b - Alerts`) |

Running the app is not enough: you show the *data* in the backend for the
scenario the step names.

New to observability, or to this stack? Read [`docs/primer.md`](docs/primer.md)
first (5 minutes).

The specification describes **behaviors, contracts, and observable signals**
(what a panel reads, what an alert fires on, what a query returns). It does
**not** prescribe internal implementation beyond the required dependencies
and configuration keys.

> **Prerequisite: TP1 is done and green.** The TP1 API (`../middleware-listings-tp`)
> passes its core checklists (Steps 1·2·3·5·6·8: register, CRUD, ownership,
> `?version=` V1/V2, metrics) and runs
> on **port `8080`** (unchanged — the app is on `8080` for every TP, even
> when the other follow-up, Keycloak, is active; Keycloak itself moves to
> `8081` in that case). If TP1 is not at that state, finish it first. This TP
> only adds *how we observe the API*, not new business behaviour.
>
> This is **one of four alternatives** for the second TP ([Keycloak](../middleware-keycloak-tp/),
> Monitoring, [IA](../middleware-ia-tp/), [Messaging](../middleware-messaging-tp/)). Do not run two TP2
> stacks at the same time.

### How to read a step

| Section | What it gives you |
|---|---|
| **Outcome** | the observable result |
| **Why this step** | the concept taught and the real problem it solves |
| **How it fits** | which pipeline the step builds and which part you change (when several components are involved) |
| **Build it** | the changes, grouped by repo or component, in order; the `→` line under each item says what breaks without it |
| **Checkpoint** | a quick request or query to confirm a group works before starting the next one |
| **Expected behavior** | the contract: what a query returns, what a panel shows, what an alert does |
| **Verify** | the definition of done: the Bruno folder to run ([`docs/verification.md` §1](docs/verification.md)), plus the checks the contract cannot show |
| **If you are stuck** | folded: open it only when blocked; pointers to the file, key, or documentation, never the full config |

---

## Domain & data model (this TP)

The domain does **not** change from TP1 (actors, entities, ownership, V1/V2
visibility, endpoints, payloads). What changes is **only** the observation
layer:

| Concern | TP1 | This TP |
|---|---|---|
| How we *measure* the API | (none / basic actuator) | Micrometer → **Prometheus** |
| How we *trace* a request | (none) | Micrometer Tracing + OTel → **Collector → Tempo** |
| How we *collect logs* | console only | Spring Boot log file → **Alloy → Loki** |
| Where we *look* in an incident | `tail -f` + guesswork | **Grafana** dashboards + **Prometheus alerts** |

> **Key idea**: the API keeps behaving exactly as TP1. You are adding a
> *lens* to see what is happening inside it — with **standard, open-source
> middleware**, not vendor code.

### The three pipelines, in one picture

Every step from 3 to 6 builds or reads one arrow of this picture.

```mermaid
flowchart LR
    app["<b>listings-api :8080</b><br/><i>TP1 repo</i>"]
    subgraph mon["this repo (middleware-monitoring-tp/)"]
        prom[("<b>Prometheus :9090</b><br/>prometheus.yml · Step 3<br/>rules.yml: alerts · Step 6b")]
        col["<b>OTel Collector :4318</b><br/>collector-config.yaml · Step 4"]
        tempo[("<b>Tempo :3200</b>")]
        alloy["<b>Grafana Alloy</b><br/>config.alloy · Step 5"]
        loki[("<b>Loki :3100</b>")]
        graf["<b>Grafana :3000</b><br/>data sources · Steps 4-5<br/>dashboard · Step 6a"]
    end
    app -. "metrics<br/>pulled (scrape)" .-> prom
    app -- "traces<br/>OTLP/HTTP" --> col --> tempo
    app -- "logs<br/>file on volume" --> alloy --> loki
    prom -- "PromQL" --> graf
    tempo -- "TraceQL" --> graf
    loki -- "LogQL" --> graf
```

Dashed arrow: pulled by Prometheus; solid arrows: pushed. In the step
diagrams, the highlighted boxes are the files or code you change in that step.

The **TP1 app is a container on the shared `middleware` network** (base
`../middleware-listings-tp/docker-compose.yml`), so it is reached by **container name**,
not `localhost`:

- the app pushes OTLP over HTTP to `otel-collector:4318`;
- `Prometheus` scrapes the app at `listings-api:8080`;
- `Alloy` tails the log file on the shared volume `middleware-logs`
  (Spring Boot writes it there: `LOGGING_FILE_NAME` in the base compose).

---

## Scope

| Track | Steps |
|---|---|
| **Core** (required) | 1 · 2 · 3 · 4 · 5 · 6a · 6b |
| **Bonus** (start only when the core `Verify` sections are green) | 7 (correlation & first SLO) · 8 (two services / a slow dependency) |
| **Delivery** | 9 (final integration) |

```mermaid
flowchart TD
    subgraph core1["CORE, in order"]
        direction LR
        s1["1<br/>stack up"] --> s2["2<br/>read backends"] --> s3["3<br/>metrics"] --> s4["4<br/>traces"]
    end
    subgraph core2[" "]
        direction LR
        s5["5<br/>logs"] --> s6a["6a<br/>dashboard"] --> s6b["6b<br/>alerts"]
    end
    subgraph bonus["BONUS"]
        direction LR
        s7["7<br/>correlation, SLO"]
        s8["8<br/>two services"]
        s7 ~~~ s8
    end
    core1 --> core2 --> s9["9<br/>delivery"]
    core2 -. "core green" .-> bonus -.-> s9
    classDef bonusStep stroke-dasharray:4 3
    class s7,s8 bonusStep
```

Bonus steps are optional but count for the grade if you deliver them.

---

## Conventions

- **Service name** used everywhere (labels, tags, panel queries): `listings-api`.
- **Ports** (host): Grafana `3000`, Prometheus `9090`, Loki `3100`, Tempo `3200`,
  OTLP `4317`/`4318`, app `8080` (this TP).
- **Metrics**: exposed by the app on `/actuator/prometheus` and scraped by
  Prometheus at `listings-api:8080`. The `service="listings-api"` label is
  added by the **scrape job** (`prometheus.yml`), not by the app: a `service`
  tag set in the app too would clash and be renamed `exported_service`.
- **Business metric**: the TP1 counter `listings.creations`, published as
  `listings_creations_total`.
- **Traces**: spans are exported over **OTLP/HTTP** to `otel-collector:4318`
  (Spring Boot's default OTLP transport is HTTP; 4317 is the gRPC port);
  `service.name=listings-api` (that's the **Tempo** label key). All tracing
  settings are `OTEL_*` environment variables (README §0).
- **Logs**: Spring Boot writes the file `/listings-logs/listings.log` on the
  shared volume `middleware-logs`; with tracing on, each line carries
  `[<traceId>-<spanId>]`. Alloy tails it and ships to Loki with labels
  `service="listings-api"` and `level` derived from the line.
- **Query languages**: PromQL (metrics), **TraceQL** (traces), **LogQL** (logs).
- Errors of the **API** are **problem details**, as in TP1 — monitoring never
  changes the API's response format.
- **Rebuild after every change to the TP1 repo** (code, `pom.xml`, or base
  compose env): `cd "$TP1_DIR" && docker compose up -d --build listings-api`.
  A new dependency or env var only applies to a recreated container.

> **Label naming — don't mix these up:** the *same* service shows up as
> **different label keys** in the three backends. This is the classic beginner
> gotcha when building panels:
>
> | Backend | Label key for the service |
> |---|---|
> | **Prometheus** (scrape job) | `job="listings-api"` or `service="listings-api"` (depending on your scrape config) |
> | **Loki** (stream labels) | `service="listings-api"` |
> | **Tempo** (TraceQL / tags) | **`service.name="listings-api"`** |
>
> So a Tempo search tag is `"service.name"`, a Loki selector is `{service="listings-api"}`,
> and a PromQL series is `…{service="listings-api"}` (or `…{job="listings-api"}`).
> They all refer to the **same app**.

---

## Step 1 — Bring up the observable stack   CORE

**Outcome** — The six observability services (`mon-prometheus`, `mon-loki`,
`mon-tempo`, `mon-otel-collector`, `mon-alloy`, `mon-grafana`) are **up**
in this repo, each answering its backend health/ready endpoint. This is the
**bootstrap**: before any app wiring, the three backends + the collector +
the UI are reachable, and you can prove it with one Bruno folder.

**Why this step** — An observability stack is six services that each can fail
on its own. Checking each one is up *before* wiring the app means that, later,
"no data" points at your pipeline config, not at a backend that never started.

### Build it

> **Pre-req** — the **TP1 base** (`../middleware-listings-tp`) is up on `8080`
> (TP1's `docker compose up`). This step only starts **this repo's** stack
> (the six `mon-*` services).

1. **Start** the stack in this repo (`middleware-monitoring-tp/`):
   `cd "$MON_DIR" && docker compose up -d`.
   → The stack attaches to the `middleware` network created by TP1: if the
   TP1 base is not up, the network does not exist and the start fails.
2. **Wait** for the services to settle (a few seconds; Alloy and Grafana
   start after Loki is healthy). Then **check** each health endpoint
   (the Verify list).
   → `Up` in `docker compose ps` only means the process started; the ready
   endpoint means the backend can accept data.
3. **If one is not ready**, tail its logs
   (`docker compose -f <compose> logs <service>`), fix the compose / path
   issue, and re-check.
   → A backend that fails now fails silently later: its pipeline just shows
   "no data".

### Expected behavior
- `docker compose ps` shows **six** services, all **`Up`** (or `healthy`).
- The four backend readiness endpoints answer (Prometheus `/-/healthy`,
  Loki `/ready`, Tempo `/ready`, OTel Collector's OTLP/HTTP receiver on
  `4318`).
- Grafana is **up** and already has **at least one** provisioned data source
  (the Prometheus one — the *look* of the rest comes in Step 6a).

### Verify

- [ ] `docker compose ps`: the six services are `Up`
- [ ] Bruno, folder `Step 1 - Backends up`: every test is green

<details>
<summary><strong>If you are stuck</strong></summary>

- The health requests: Bruno, folder `Step 1 - Backends up` (the URL of each backend is in the request).
- All backends answer readiness **without auth** — no login needed for these checks (only Grafana needs `admin`/`admin`).
- `docker compose -f <compose> logs -f <service>` to watch a service start; check the port mapping if a ready endpoint times out.

</details>

---

## Step 2 — Understand the three pillars (read the backends, don't trust)   CORE

**Outcome** — Each of the three backends **stores and returns** a signal,
**before the app is wired in**: Prometheus returns a `PromQL` query, Loki
returns a pushed `LogQL` stream, and Tempo returns a valid (possibly empty)
trace search. You can **name** the three query languages. No app code is
involved yet — this proves **each pipeline is real** on its own.

**Why this step** — Each backend has its own API and query language. Talking
to them directly once, with no app in between, gives you the tool you will use
in every later step to find out *which* side of a pipeline is broken.

### Build it

> This step is **read-only on the backends**. You do **not** change any app
> or config file — you **send requests** to the three backends (Bruno folder
> `Step 2 - Read the backends`), then run the same queries in Grafana
> *Explore* (no Java, no config edits).

1. **Query** Prometheus directly (`GET :9090/api/v1/query`) and read your own
   `up` / `prometheus_...` series.
   → Prometheus scrapes itself: this is a known-good series to compare with
   when the app's series are missing in Step 3.
2. **Push** one line to Loki's **push API**, then **query** it back with
   `LogQL` (`{service="step2-sanity"}`).
   → If this works and Step 5 shows nothing, the problem is Alloy or the
   log file, not Loki. The line has its **own** `service` label: with
   `service="listings-api"`, it would answer the Step 5 queries even with no
   Alloy pipeline at all.
3. **Call** Tempo's search API (last 10 min) and confirm it returns a **valid
   JSON object with a `traces` key** (it may legitimately be **empty**).
   → An empty but valid answer proves Tempo is queryable; Step 4 fills it.
4. **Name** (in your own words) the three query languages: **PromQL**,
   **LogQL**, **TraceQL**.
   → Each panel of Step 6a is written in one of them.

### Expected behavior
- **Prometheus** can **store and query** a series — a `PromQL` query returns
  its own `up` / `prometheus_*` metrics.
- **Loki** can **store and query** a stream — after you push one line, the
  `LogQL` query `returns` it.
- **Tempo** can **store and return** a search result — a search returns a
  **well-formed** JSON object with a `traces` key (**empty is correct** at
  this stage).
- "Empty but valid" is the expected starting state: a stack with **no data**
  still returns **well-formed** JSON. **The contract is real even before the
  app is connected.**

### Verify

- [ ] Bruno, folder `Step 2 - Read the backends` (`up`, the Tempo search, the Loki push and read-back): every test is green
- [ ] You can name (in your own words) the three query languages: **PromQL**, **LogQL**, **TraceQL**

<details>
<summary><strong>If you are stuck</strong></summary>

- Each request of the folder shows its query in its *Docs* tab; the same queries for Grafana *Explore*: [`docs/verification.md` §2](docs/verification.md).
- If Loki/Tempo return an **empty `traces`/`[]`** — that is **correct**, not a failure. You are proving the **shape** of the response, not that data exists.

</details>

---

## Step 3 — Expose metrics → Prometheus → Grafana   CORE

**Outcome** — The API **exposes** HTTP metrics (with latency histograms) and
the TP1 business counter (`listings_creations_total`) in Prometheus text form,
**Prometheus scrapes** them (visible via the Prometheus query API), and the
series carry `service="listings-api"`. The Grafana panel for them comes in
**Step 6a** — here you only prove the scrape works by asking **Prometheus**
directly.

**Why this step** — Metrics are **pulled**: the app only *exposes* numbers,
and Prometheus decides when to collect them. This is the cheapest pillar
(numbers, not text) and the one alerts are built on.

### How it fits

```mermaid
flowchart LR
    subgraph tp1["TP1 repo"]
        reg["<b>Micrometer registry</b> · group A, items 1-2<br/>GET /actuator/prometheus (text format)"]
    end
    subgraph mon["this repo"]
        job["<b>Prometheus :9090</b><br/>job listings-api · group B, item 4<br/><i>adds the label service=#quot;listings-api#quot;</i>"]
    end
    reg -. "scraped every 10 s (pull)" .-> job
    classDef todo fill:#fde68a,stroke:#b45309,stroke-width:2px,color:#111
    class reg,job todo
```

### Build it

**A. In the TP1 repo (`../middleware-listings-tp`) — expose**

1. **Add** `io.micrometer:micrometer-registry-prometheus` to `pom.xml`
   (version-managed by Boot — no `<version>`).
   → Without this registry, Micrometer keeps the metrics in memory but has
   no Prometheus text format to serve.
2. **Configure** `application.yml`: add `prometheus` to
   `management.endpoints.web.exposure.include`, and turn on the percentile
   histogram of the HTTP server metric
   (`management.metrics.distribution.percentiles-histogram.http.server.requests: true`).
   → Actuator endpoints are hidden unless listed. Without the histogram, the
   app publishes no `http_server_requests_seconds_bucket` series, and the p95
   panel and the `ApiSlow` alert of Steps 6a-6b have nothing to compute.
3. **Check** the TP1 business counter (`listings.creations`, TP1 Step 8) in
   the output: Prometheus names it `listings_creations_total`. Do **not**
   create a second counter, and do **not** add a `service` tag in the app.
   → Two meters with the same Prometheus name collide (the second one is
   rejected with a WARN). The `service` label comes from the scrape job
   (item 4); the same tag set in the app would be renamed `exported_service`.

> **Checkpoint** — after a rebuild and one request, Bruno, `Step 3 - Metrics`
> / `App metrics before`: green (the exposition has
> `http_server_requests_seconds_bucket` lines; do not stop at the first
> `_bucket` lines of <http://localhost:8080/actuator/prometheus>: they belong
> to `http_server_requests_active_seconds`, the requests in flight). After a
> `POST /listings`, the page lists `listings_creations_total`.

**B. In this repo (`middleware-monitoring-tp/`) — scrape**

4. **Add** the `listings-api` **scrape job** in `prometheus/prometheus.yml`
   (the skeleton already shows the exact keys, including the `service`
   label). **Reload** with Bruno, `Tools - reload` / `Reload Prometheus` (or
   `docker compose restart prometheus`).
   → Prometheus only scrapes the targets it is told about; without the job,
   the app's metrics exist but nobody stores them.

### Expected behavior
- `GET http://localhost:8080/actuator/prometheus` returns Prometheus
  **text exposition** format (`# HELP` / `# TYPE` lines).
- The default HTTP metrics are present (`http_server_requests_seconds_count`,
  `_sum`, and `_bucket`), with `uri=`, `status=`, `application="listings"`.
- The **business** metric `listings_creations_total` **increases by one per
  successful `POST /listings`**.
- **Prometheus scrapes** the app: the series are visible via the **Prometheus
  query API** with `service="listings-api"` (added by the scrape job).

### Verify

- [ ] Bruno, folder `Step 3 - Metrics` (after `Setup - account`): every test is green (`up{job="listings-api"}` = `1`: the scrape job works, not only the endpoint)

<details>
<summary><strong>If you are stuck</strong></summary>

- If the Prometheus query returns `[]`, the **scrape job** is the usual cause — confirm the job's `static_configs` points at `listings-api:8080` (container name, not `localhost`), then **reload**. The Prometheus UI page *Status → Targets* shows the scrape state and the last error.
- `percentiles-histogram` is a map keyed by meter name: set it in `application.yml`. As an environment variable, the dots of `http.server.requests` cannot be expressed and the app fails to start.
- A meter name ending in `created` is published without that suffix (`_created` is reserved in the Prometheus format): that is why TP1 uses `listings.creations`.
- Reference: <https://docs.spring.io/spring-boot/4.1/reference/actuator/metrics.html>
- (Panel-building is **Step 6a** — here you only prove the series is **scraped** by asking Prometheus directly, not Grafana.)

</details>

---

## Step 4 — Wire distributed tracing → Collector → Tempo   CORE

**Outcome** — Every request is **traced**: a `POST /listings` produces a
**business span named `listings.create`** (not only the auto HTTP span), that
span is **stored in Tempo** (returned by `…/api/traces/<traceId>` and by a
search), and every trace keeps a stable **`trace_id`**. You open a slow
request in Tempo and see *exactly which operation took the time*.

**Why this step** — A metric says *that* requests are slow; a trace says
*where* the time went in one request. Traces are **pushed** through a
collector, so the app does not need to know which tracing backend is used.

### How it fits

```mermaid
flowchart LR
    subgraph tp1["TP1 repo"]
        app["<b>listings-api</b> · group A<br/>starter, OTEL_* env,<br/>span listings.create"]
    end
    subgraph colsg["Collector :4318, traces"]
        rcv["receivers: otlp"] --> exp["<b>exporters: otlp/tempo</b><br/>group B, item 4"]
    end
    tempo[("Tempo :3200")]
    ds["<b>Grafana data source</b><br/>group C, item 5"]
    app -- "OTLP/HTTP (push)" --> rcv
    exp -- "gRPC :4317" --> tempo
    ds -- "queries" --> tempo
    classDef todo fill:#fde68a,stroke:#b45309,stroke-width:2px,color:#111
    class app,exp,ds todo
```

### Build it

**A. In the TP1 repo (`../middleware-listings-tp`) — produce spans**

1. **Add** the Spring Boot starter `spring-boot-starter-opentelemetry` to
   `pom.xml` (no `<version>`).
   → It brings Micrometer Tracing, its OpenTelemetry bridge, and the OTLP
   exporter in one dependency. Without a tracer on the classpath, no span is
   created and nothing is sent.
2. **Set** (or check, if you applied README → "0) Required base edit"
   before Step 1: without this step's starter they had no effect) the four
   `OTEL_*` environment variables on `listings-api` in the base compose: service
   name, OTLP endpoint `http://otel-collector:4318`, sampler `always_on`, and
   no OTLP metrics export.
   → Spring Boot maps these standard variables to its own settings. The
   endpoint is the Collector's **HTTP** port by network name (`localhost` is
   the app's own container; 4317 speaks gRPC only). Without `always_on`,
   Spring Boot samples **10 %** of requests and your test request is probably
   not traced. Without disabling metrics export, the app also pushes OTLP
   metrics that the Collector has no pipeline for.
3. **Record an explicit span** named `listings.create` around the create
   path in `ListingServiceImpl`, with Micrometer's `Tracer`.
   → The automatic HTTP span only says "POST /listings took 120 ms"; a
   business span isolates the part of the work you care about.

**B. In this repo (`middleware-monitoring-tp/`) — relay to Tempo**

4. **Add** the `otlp/tempo` **exporter** in
   `otel/collector-config.yaml` (`endpoint: tempo:4317`, TLS disabled) and
   put it on the `traces` pipeline, then `docker compose restart
   otel-collector` (the Collector has no reload endpoint).
   → The Collector receives spans but drops them if no exporter is listed in
   the pipeline. Between the Collector and Tempo, gRPC on 4317 is fine.

> **Checkpoint** — after a `POST /listings`, Bruno, `Step 4 - Traces` /
> `Tempo - traces of the service`: green (at least one trace).

**C. In this repo (`middleware-monitoring-tp/`) — read in Grafana**

5. **Add** the **Tempo** data source in
   `grafana/provisioning/datasources/datasources.yml`
   (`type: tempo`, `url: http://tempo:3200`), then `docker compose restart
   grafana` (provisioning is read at start only), or add it in the Grafana UI.
   → Tempo stores traces whether or not Grafana knows it exists; the data
   source is what lets the Step 6a dashboard show them.

### Expected behavior
- A `POST /listings` produces a **span named `listings.create`** (you added it
  explicitly — it is **not** only the auto-generated HTTP span
  `http post /listings`).
- That span is **stored in Tempo**: `GET …:3200/api/traces/<traceId>` returns
  it, and a Tempo **search** (last 10 min, `service.name=listings-api`)
  returns the trace.
- Each trace keeps a **stable `trace_id`** for the whole request.
- Every request is traced (`always_on`), not a sample.
- The Tempo backend is **already up** (Step 1) — you **only wire the Collector
  to it** and **add the data source**; you do not bring Tempo up.

### Verify

- [ ] Bruno, folder `Step 4 - Traces`: every test is green
- [ ] `grep -rn "listings.create\|nextSpan\|Tracer" "$TP1_DIR/src"` — the explicit span is in **your** code, not only the auto HTTP span

<details>
<summary><strong>If you are stuck</strong></summary>

- `Tracer#nextSpan().name(…)`, `start()`, `end()` in a `finally`, and `Tracer#withSpan(span)` so the log lines written inside carry its id. `@Observed` (with the `ObservedAspect`) is an alternative. Reference: <https://docs.spring.io/spring-boot/4.1/reference/actuator/tracing.html>
- Each Prometheus scrape is an HTTP request too: expect a `http get /actuator/prometheus` trace every 10 s next to yours (filter them out with TraceQL, e.g. `name != "http get /actuator/prometheus"`).
- If the search returns 0 traces: check the endpoint port (**4318**), the sampler (`always_on`), and the Collector pipeline's `exporters` line; then watch the Collector logs (`docker compose logs otel-collector`).
- A TraceQL search on the span name: `{name="listings.create"}` in Grafana *Explore* (Tempo), or Bruno `Tempo - TraceQL listings.create`.

</details>

---

## Step 5 — Collect logs → Alloy → Loki (with trace_id)   CORE

**Outcome** — The API's **log lines** are searchable in Loki, tagged with
`service` and a filterable `level`, and **each line carries the same
`trace_id`** as its Tempo trace (Step 4) — so you can **jump from a trace to
its logs**.

**Why this step** — Logs hold the detail metrics and traces leave out (the
error message, the input that failed). Centralised in Loki and stamped with
the `trace_id`, they stop being a file you `tail` on one machine and become
the third view of the same request.

### How it fits

```mermaid
flowchart TD
    app["<b>listings-api</b> · group A<br/>LOGGING_FILE_NAME (base compose)<br/>[traceId-spanId] in each line, 500 logged at ERROR"]
    file[("shared volume middleware-logs<br/>/listings-logs/listings.log")]
    subgraph alloy["Alloy · group B, item 3"]
        fm["<b>local.file_match</b><br/>the file + label service"]
        src["<b>loki.source.file</b><br/>tails it"]
        proc["<b>loki.process</b><br/>stage.multiline · stage.regex (level) · stage.labels"]
        wr["loki.write<br/><i>provided</i>"]
        fm -- "targets" --> src -- "forward_to" --> proc -- "forward_to" --> wr
    end
    loki[("Loki :3100")]
    ds["<b>Grafana data source</b><br/>group B, item 4"]
    app -- "Spring Boot file log" --> file --> fm
    wr -- "push" --> loki
    ds -- "queries" --> loki
    classDef todo fill:#fde68a,stroke:#b45309,stroke-width:2px,color:#111
    class app,fm,src,proc,ds todo
```

### Build it

**A. In the TP1 repo (`../middleware-listings-tp`) — check the file**

1. **Check** that the app writes `/listings-logs/listings.log`. The base
   compose already sets `LOGGING_FILE_NAME` and mounts the shared volume
   `middleware-logs`; with Step 4 done, Spring Boot adds `[traceId-spanId]`
   to every line. No Logback XML is needed.
   → Alloy reads files, not the container's console: no file on the shared
   volume, nothing to ship. The `traceId` in the line is the correlation link
   with Tempo.

> **Important:** the log **file path is fixed** to
> `/listings-logs/listings.log` because that is the path **Alloy's container
> mounts** (see this repo's `docker-compose.yml`). Do not change it.

2. **Log** the unexpected error at **ERROR** in TP1's catch-all handler
   (`@ExceptionHandler(Exception.class)` of `GlobalExceptionHandler`), with
   the exception: `log.error("…", ex)`. The response (500, a problem
   detail) does not change. Since TP1, this handler only receives the
   unexpected exceptions: the Spring MVC 4xx are mapped by the base class
   `ResponseEntityExceptionHandler`, so an ERROR line is a real incident.
   → TP1 answers a 500 without writing anything: in Loki, the incident does
   not exist, and `level="ERROR"` never returns a line. An error nobody
   logged is invisible to the three pillars except the status code.

> **Checkpoint** — after some traffic,
> `docker compose exec listings-api tail -3 /listings-logs/listings.log`
> (from `$TP1_DIR`) shows lines like
> `2026-…Z  INFO 1 --- [listings] [http-nio-8080-exec-1] [<traceId>-<spanId>] c.a.l… : …`.
> To get an ERROR line, cause a real 500: stop the database for one request
> (`docker compose stop listings-postgres`, Bruno `Step 5 - Cause a 500`,
> `docker compose start listings-postgres`; the request waits 30 s for a
> connection, then answers 500).

**B. In this repo (`middleware-monitoring-tp/`) — ship and read**

3. **Add** the log pipeline in `alloy/config.alloy`: the three components of
   the diagram, in front of the provided `loki.write` (the skeleton shows the
   shape).
   → An Alloy component does nothing until the previous one sends to it
   (`targets`, then `forward_to`). Loki indexes labels only:
   without `service` the Loki query cannot select the stream, without
   `level` you cannot filter errors cheaply.
4. **Add** the **Loki** data source in
   `grafana/provisioning/datasources/datasources.yml`
   (`type: loki`, `url: http://loki:3100`), then `docker compose restart
   grafana`, or add it in the Grafana UI.
   → Needed by the logs panel of Step 6a and the trace-to-logs jump of
   Step 7.
5. **Reload** Alloy (Bruno, `Tools - reload` / `Reload Alloy`), then
   generate some traffic on the app.
   → Alloy reads its configuration at start or on reload; a syntax error is
   reported in the reload answer and the previous config keeps running.

### Expected behavior
- A request's **log line is stored in Loki**: the Loki query
  `{service="listings-api"}` returns it.
- The line carries the **same `trace_id`** as the trace from Step 4
  (**correlation**).
- The line has a **filterable `level`** label (`INFO` / `WARN` / `ERROR`) —
  `{service="listings-api", level="ERROR"}` returns the line of a 500 (item 2),
  with its stack trace.

### Verify

- [ ] Bruno, folder `Step 5 - Logs`, after the 500 of [`docs/verification.md` §3](docs/verification.md): every test is green (the `trace_id` of a log line **resolves** in the Tempo API)

<details>
<summary><strong>If you are stuck</strong></summary>

- Alloy references: `local.file_match`, `loki.source.file`, `loki.process` in <https://grafana.com/docs/alloy/latest/reference/components/>.
- Spring Boot pads the level to 5 characters (`" INFO"`, `"ERROR"`): between the timestamp and the level there are **one or two** spaces. A regex with a single space misses every INFO and WARN line. Use `\s+`.
- A stack trace is many lines without a timestamp: without `stage.multiline` (first line = `^\d{4}-\d{2}-\d{2}T`), each becomes an entry with no `level`. Its default `max_lines` (128) cuts a long Spring / JDBC stack trace in two: raise it.
- `{service="listings-api"} |= "ERROR"` searches the text; `{…, level="ERROR"}` uses the label (faster, and only works if the regex stage extracted it).
- If Loki has **no** lines: the file is missing (check `LOGGING_FILE_NAME` in the base compose; `LOG_FILE` is not read by Spring Boot) or the Alloy pipeline is incomplete: the UI <http://localhost:12345> shows every component, its health, and its arguments (`docker compose logs alloy` for errors).
- Reference: <https://docs.spring.io/spring-boot/4.1/reference/features/logging.html>

</details>

---

## Step 6a — One dashboard over the three pillars   CORE

**Outcome** — **One Grafana dashboard** shows the three golden signals
(request rate, p95 latency, error rate) **plus** a logs panel and a traces
panel. This is where the three pillars you wired in Steps 3-5 **come
together**.

**Why this step** — Collected data is only useful if someone looks at it. The
dashboard is where you *diagnose* an incident, with the three pillars on one
screen.

### How it fits

```mermaid
flowchart LR
    prom[("Prometheus")] --> p1 & p2 & p3
    loki[("Loki")] --> p4
    tempo[("Tempo")] --> p5
    subgraph dash["dashboard · item 1"]
        p1["request rate"]
        p2["p95 latency"]
        p3["error rate"]
        p4["logs panel"]
        p5["traces panel"]
    end
    classDef todo fill:#fde68a,stroke:#b45309,stroke-width:2px,color:#111
    class p1,p2,p3,p4,p5 todo
```

### Build it

This step is **in the Grafana UI** (no JSON committed):

1. **Build the dashboard in the Grafana UI** (Dashboards → New): one panel
   per box of the diagram, each on its data source. The data sources are
   **already wired** (Prometheus pre-provisioned, Tempo added Step 4, Loki
   added Step 5) — do **not** re-add them here.
   → Rate, latency, and errors are the "golden signals": together they tell
   whether users are affected; the logs and traces panels give the *why* on
   the same screen.
2. **Screenshot** the dashboard into your team README.
   → The dashboard lives in the Grafana UI only (in the `grafana-data`
   volume): the screenshot is the evidence that it existed and showed data,
   and `docker compose down -v` deletes it.

### Expected behavior
- **One dashboard** (in the UI) with the **5 self-built panels** of the
  diagram (a 6th of your choice is fine).

### Verify

- [ ] Bruno, folder `Step 6a - Dashboard`: every test is green (one dashboard in `Listings TP`, five panels over Prometheus, Loki, Tempo)
- [ ] Every panel shows data after real traffic — **screenshot saved to the team README**

<details>
<summary><strong>If you are stuck</strong></summary>

- The p95 panel needs the `_bucket` series of Step 3 (percentile histogram): without them `histogram_quantile` returns nothing.
- Leave the Prometheus scrapes out of the golden signals (`uri!~"/actuator.*"`): at lab traffic they are a large share of the requests.
- Tempo's search is **not sorted by date**: over a wide range, the traces panel may list old traces only. Give it a short relative time (panel *Query options*, e.g. 5m) or a larger limit.

</details>

---

## Step 6b — Alerts as code   CORE

**Outcome** — **Three Prometheus alerts** (`ApiDown`, `ApiHighErrorRate`,
`ApiSlow`) exist in config-as-code, with at least **one proven firing**.

**Why this step** — Nobody watches a dashboard all night: alerts are for
*being told* an incident is happening. A rule is only trusted once it has been
seen firing.

### How it fits

Prometheus evaluates every rule of `rules.yml` at each evaluation interval;
each rule moves through three states:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> inactive
    inactive --> pending : expr true
    pending --> firing : still true after the for duration
    pending --> inactive : false again
    firing --> inactive : false again
    note right of pending : listed in /api/v1/rules, nothing sent yet
```

### Build it

This step is **in this repo** (`prometheus/rules.yml`):

1. **Write the three alert rules** in `prometheus/rules.yml` (`ApiDown`,
   `ApiHighErrorRate`, `ApiSlow`), in **one group**
   (`listings-api`). Each rule has `alert`, `expr`, `for`, `labels`,
   `annotations.summary`.
   → Rules in a file are versioned and survive a `docker compose down`;
   `for:` is the `pending` stage: a single bad scrape never reaches `firing`.
2. **Reload** Prometheus: Bruno, `Tools - reload` / `Reload Prometheus` (or
   `docker compose restart prometheus`).
   → Prometheus reads `rules.yml` at start or on reload only; an edited file
   is otherwise ignored.
3. **Prove one rule fires** — the easiest is `ApiDown` (see below).
   → A rule that has never fired may have a wrong label in its `expr` and
   never fire in production either.

### Expected behavior
- **Three alert rules** in `prometheus/rules.yml`:
  - **`ApiDown`** — no scrape (`up{job="listings-api"} == 0`, `for: 1m`);
  - **`ApiHighErrorRate`** — 5xx spike
    (`sum(rate(http_server_requests_seconds_count{service="listings-api", status=~"5.."}[5m]))
      / sum(rate(http_server_requests_seconds_count{service="listings-api"}[5m])) > 0.05 for 1m`);
  - **`ApiSlow`** — p95 above 500 ms
    (`histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket
      {service="listings-api"}[5m])) by (le)) > 0.5 for 2m`).
- You **prove** at least one alert **fires**: after the condition,
  `GET :9090/api/v1/rules` shows a rule with **`state: firing`**.

### Verify

- [ ] Bruno, `Step 6b - Alerts` / `Rules loaded`: green (the three rules)
- [ ] `ApiDown firing` green after `docker compose stop listings-api` ([`docs/verification.md` §5](docs/verification.md); then `docker compose start listings-api`)
- [ ] (Optional) **`ApiHighErrorRate` firing**: a real dependency failure under load — stop the database (`docker compose stop listings-postgres`) and keep requests going for ~3 min ([`docs/verification.md` §5](docs/verification.md)), then `ApiHighErrorRate firing (optional)` is green: every request waits for a connection, then answers 500. `ApiSlow` fires too (p95 = the 30 s wait).

<details>
<summary><strong>If you are stuck</strong></summary>

- **`ApiDown` is the easiest to prove in a lab** — the *target* goes down (`docker compose stop listings-api`): `pending` first, `firing` once `for:` has elapsed. Use a short `for: 1m` (or 30 s) so the proof is not slow.
- The three rules can share **one group** in `rules.yml`; the skeleton already shows the shape.
- `ApiSlow` and the p95 panel need the `_bucket` series of Step 3 (percentile histogram): without them `histogram_quantile` returns nothing and the alert can never fire.
- The walk to see each rule in `state: firing`: [`docs/verification.md` §5](docs/verification.md).

</details>

---

## Step 7 — Correlation & a first SLO   BONUS

**Outcome** — From a slow Tempo trace you **jump to its logs** (same
`trace_id`) and to the metric window around it, and you show **one SLO
panel** (a success-ratio between 0 and 1) computed from the metrics — so you
can answer **"is the API meeting its commitment?"**, not just "is it up?".

**Why this step** — In an incident, the time goes into switching tools and
copying identifiers. A one-click trace-to-logs link removes that step. An SLO
turns "the API is up" into a measurable promise: "99 % of requests succeed".

### How it fits

```mermaid
flowchart LR
    panel["<b>dashboard panel</b><br/>p95 spike at 14:02"] -- "same time window" --> trace["<b>Tempo trace</b><br/>trace_id = abc…"]
    trace -- "tracesToLogs mapping<br/>item 1" --> logs["<b>Loki</b><br/>{service=#quot;listings-api#quot;} #124;= #quot;abc…#quot;"]
    prom[("Prometheus<br/>http_server_requests_seconds_count")] --> slo["<b>SLO panel</b> · item 2<br/>1 - (5xx / total)"]
    classDef todo fill:#fde68a,stroke:#b45309,stroke-width:2px,color:#111
    class logs,slo todo
```

### Build it

> Bonus — build **both** pieces, on the existing wiring from Steps 4-6.

1. **Demonstrate the Tempo → Loki jump**: open a Tempo trace, then use the
   Tempo data source's **traces-to-logs** mapping (via the `trace_id`) to
   open the matching Loki logs. Confirm the `trace_id` matches.
   → Without the mapping, Grafana shows the trace and the logs separately,
   and you copy the identifier by hand.
2. **Add an SLO panel** in the dashboard: a success-ratio from
   `http_server_requests_seconds_count` (e.g. `1 - (5xx / total)`).
   → Error *counts* grow with traffic; a *ratio* is comparable from one day
   to the next and against a target.

### Expected behavior
- **7.1** A Tempo trace **opens the matching Loki logs** (via the `trace_id`)
  — the link is demonstrated, not just asserted.
- **7.2** An **SLO panel** shows availability / success-ratio computed from
  `http_server_requests_seconds_count` (e.g. `1 - (5xx / total)`).

### Verify

- [ ] Both lines of *Expected behavior* are demonstrated in Grafana: the trace-to-logs jump (same `trace_id`) and an SLO value between 0 and 1

<details>
<summary><strong>If you are stuck</strong></summary>

- The Grafana Tempo data source has a **traces-to-logs** setting (`jsonData.tracesToLogsV2`): `datasourceUid` of Loki, `filterByTraceID: true`, and `tags` mapping the span attribute `service.name` to the Loki label `service` (the label keys differ, see *Conventions*). Reference: <https://grafana.com/docs/grafana/latest/datasources/tempo/configure-tempo-data-source/provision/>
- SLO ratio PromQL: `1 - ((sum(rate(http_server_requests_seconds_count{service="listings-api", uri!~"/actuator.*", status=~"5.."}[1h])) or vector(0)) / sum(rate(http_server_requests_seconds_count{service="listings-api", uri!~"/actuator.*"}[1h])))` — the scrapes are not user requests, and `or vector(0)` gives 100 % (not "No data") when no 5xx ever happened. Use a window that matches your data: `[1h]` in a lab, `[24h]` / `[30d]` in production.

</details>

---

## Step 8 — Two services + a "slow" dependency   BONUS

**Outcome** — A single request spans **two services** (or an in-app downstream
step), and the Tempo trace shows **both spans linked by the same `trace_id`**.
You can **attribute** part of the total latency to the child span — the
classic reason we **trace** instead of only counting requests.

**Why this step** — "Distributed" tracing earns its name across services: the
`trace_id` travels in the `traceparent` header, so one request through two
services is still one trace, and you see which service is slow.

### How it fits

```mermaid
sequenceDiagram
    participant C as client
    participant A as listings-api
    participant D as downstream
    participant O as OTel Collector
    participant T as Tempo
    C->>A: POST /listings
    Note over A: span listings.create
    A->>D: HTTP call, header traceparent: trace_id-span_id
    Note over D: child span, same trace_id
    D-->>A: response
    A-->>C: 201
    A->>O: span listings.create (OTLP)
    D->>O: child span (OTLP)
    O->>T: both spans: one trace
```

### Build it

> Bonus — add one extra hop, keep it small.

1. **Extend** the traced path of Step 4 so a request makes **one more hop**:
   the simplest is an **in-app downstream call** (a `RestTemplate` /
   `WebClient` to another endpoint that is also traced), or a **real 2nd
   Spring Boot app** in Docker that shares the same OTLP endpoint and
   `traceparent` propagation.
   → The HTTP client must be the one Spring builds (instrumented): a client
   created with `new` does not add the `traceparent` header, and the child
   starts a new, unrelated trace.
2. **Keep** the same `service.name` tracing setup, then generate one request
   and **open** the Tempo trace.
   → Both spans must reach the same Tempo through the same Collector to be
   shown as one tree.

### Expected behavior
- **8.1** A request spans **two services** (e.g. `listings-api` →
  `geo-service`, or an in-app downstream step); the Tempo trace shows **both
  spans linked by the same `trace_id`**.
- **8.2** You can **attribute** part of the total latency to the child span
  (name which span took most of the time).

### Verify

- [ ] Both lines of *Expected behavior* are shown on one Tempo trace: 2+ spans sharing one `trace_id`, and the span that took most of the time

<details>
<summary><strong>If you are stuck</strong></summary>

- The simplest "second service" is an **in-app downstream call** — a `RestTemplate`/`WebClient` call to another endpoint, also traced. A full 2nd Spring Boot app in Docker works too (same OTLP endpoint, `traceparent` propagation), but keep it small.
- TP1 already has a slow downstream: the geocoding call of a V2 creation with an address (TP1 Step 7). It is traced only if its client comes from the injected `RestClient.Builder`, not `RestClient.builder()`. In Spring Boot 4 that builder is auto-configured by `spring-boot-starter-restclient` (without it: *required a bean of type 'RestClient$Builder'*).
- A client span records the full URL (`http.url`), query string included: for the geocoder, the listing's address, a private V2 field. Say it in your README, or filter it (an `ObservationFilter`): traces are data like logs (see `docs/primer.md`).

</details>

---

## Step 9 — Final Integration   DELIVERY

**Outcome** — The whole stack boots cleanly from **your own configs**: all
six services up (five healthy), TP1 on `8080`, traffic
yields **metrics in Prometheus, traces in Tempo, logs in Loki**, one dashboard
shows the three pillars, and `ApiDown` has been shown **firing**. The
evaluator can start the stack and **trust the output**.

**Why this step** — The evaluator starts your stack in your place. This step
proves it works from your committed configuration alone, and that you can
follow one request through the three pillars.

### Final checks
- [ ] `cd "$MON_DIR" && docker compose up -d` → **all six services up**, the five with a healthcheck **healthy** (`otel-collector` has none: its image has no shell); the stack boots from **your own** configs
- [ ] `cd "$TP1_DIR" && mvn verify && docker compose up -d` → TP1 builds and runs on `8080`; generating traffic yields **metrics in Prometheus, traces in Tempo, logs in Loki**
- [ ] **One** Grafana dashboard (in the UI, screenshot in the README) shows the three pillars; **three** alert rules in `prometheus/rules.yml` and **`ApiDown`** has been shown `firing`
- [ ] Your **five config files** (`prometheus/prometheus.yml`, `prometheus/rules.yml`, `otel/collector-config.yaml`, `alloy/config.alloy`, `grafana/provisioning/datasources/datasources.yml`) are committed in **this** repo
- [ ] The team **README** documents: how to start the stack, the three pipelines, the ports, and one alert + one dashboard **screenshot**
- [ ] **Oral** (10 min + 5 Q&A): walk **one slow request** from the Grafana panel → the Tempo trace → the Loki log, explaining which middleware produced each part

<details>
<summary><strong>If you are stuck</strong></summary>

- The **team README** is where you write **what** you wired and **why** (not a copy of this exercise statement) — it is your **oral-prep**. If you cannot say *which* middleware produced the metrics / the trace / the log, write it down and re-check.
- The **smoke bar** is `docker compose up` green + the three backends returning data — you do **not** need new Java tests (see Overview).

</details>

---

## Deliverables

| Item | Detail |
|---|---|
| Git repository (pair) | TP1 repo modified **+** this `middleware-monitoring-tp/` folder with **your** pipeline configs |
| `docker compose up` | 6 services up (5 healthy, `otel-collector` has no healthcheck) from **student-filled** configs |
| `mvn verify` (TP1) | builds; instrumentation wired |
| Grafana | **One dashboard (in the UI; screenshot in README), 3 data sources (in `datasources.yml`), 3 alert rules in `rules.yml` (`ApiDown` demonstrably firing)** |
| README.md | stack run, the 3 pipelines, ports, 1 alert + 1 dashboard **screenshot** (not the dashboard JSON) |

---

## Appendix A - Useful endpoints

All the backend URLs (PromQL, LogQL, TraceQL, Tempo search/traces, alert rules,
Grafana) are in the Bruno collection `bruno/` (environment `local`); the
queries for Grafana *Explore* are in [`docs/verification.md` §2](docs/verification.md).

## Appendix B - What is NOT to be committed

- Log files: the app writes to the shared volume `middleware-logs` (see the
  base compose in `../middleware-listings-tp`) — do not copy the file into the repo.
