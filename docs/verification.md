# Monitoring / observability — stack verification

The checks are in the **Bruno** collection of this repo (`bruno/`, one
folder per step, §1): each request reads a backend directly (Prometheus,
Loki, Tempo, Alloy, Grafana), and each test is a fact the step must make
true. To **see** the data, run the same queries in Grafana, *Explore* (§2).
This file keeps what Bruno does not do: the diagnosis commands, the stops
and starts that make an error or an alert happen.

> **Prerequisite:** the Spring Boot TP1 app (base compose in your `springboot`
> repo) is up at `http://localhost:8080/actuator/health` and instrumented
> (metrics, tracing, log file). See **README → Run** for the required base
> edits. If the app is not up yet, run Steps 1 and 2 only — the stack starts
> regardless, and the backends stay healthy with zero inbound data.
>
> **Paths:** the commands below use two variables, set once per terminal
> (from the "Run" box of [`README.md`](../README.md)):
>
> ```bash
> export TP1_DIR="/path/to/your/tps-1-repo"     # the Spring Boot app repo
> export MON_DIR="/path/to/monitoring-repo"     # this monitoring repo
> ```

---

## 1) Bruno: one folder per step

Open the collection `bruno/` of this repo, select the environment `local`.

| Step | Folder | Before |
|---|---|---|
| 1 | `Step 1 - Backends up` | `docker compose ps`: six services `Up` |
| 2 | `Step 2 - Read the backends` | — (no app needed) |
| 3 | `Step 3 - Metrics` | `Setup - account` once per fresh database |
| 4 | `Step 4 - Traces` | `Setup - account` |
| 5 | `Step 5 - Logs` | a real 500 for the last request: `Step 5 - Cause a 500` (§3) |
| 6a | `Step 6a - Dashboard` | the dashboard built in the UI (§4) |
| 6b | `Step 6b - Alerts` | the app stopped for `ApiDown firing` (§5) |
| — | `Tools - reload` | after an edit of `prometheus.yml`, `rules.yml` or `config.alloy` |

- Some requests wait 10-15 s before sending: the app is scraped every 10 s,
  and the Collector sends spans in batches.
- Each query request shows its PromQL / LogQL / TraceQL in its *Docs* tab.
- Each Prometheus scrape is an HTTP request too: expect
  `http get /actuator/prometheus` traces every 10 s next to yours.

## 2) The same queries in Grafana *Explore*

Open <http://localhost:3000> (`admin` / `admin`), *Explore*, pick the data
source, paste the query.

| Step | Data source | Query | Expected |
|---|---|---|---|
| 2 | Prometheus | `up` | `job="prometheus"` = 1 (and `listings-api` once Step 3 is done) |
| 2 | Loki | `{service="step2-sanity"}` | the line pushed by Bruno |
| 3 | Prometheus | `sum(http_server_requests_seconds_count{service="listings-api"})` | a number > 0 |
| 3 | Prometheus | `listings_creations_total{service="listings-api"}` | +1 per `POST /listings` |
| 4 | Tempo | `{name="listings.create"}` (TraceQL, last 10 min) | traces with the span `listings.create` under `http post /listings` |
| 5 | Loki | `{service="listings-api"}` | lines with the labels `filename` / `job` of the Alloy pipeline |
| 5 | Loki | `{service="listings-api", level="ERROR"}` | the line of the 500, with its stack trace |

On the app side (Step 3, Checkpoint), the raw exposition is
<http://localhost:8080/actuator/prometheus> in a browser: the first `_bucket`
lines belong to `http_server_requests_active_seconds` (requests in flight);
look for `http_server_requests_seconds_bucket` further down.

## 3) Steps 3-5 — when a folder is red

No trace in Tempo (Step 4):

```bash
(cd "$TP1_DIR" && docker compose exec listings-api env | grep ^OTEL_)   # the 4 variables of README §0
(cd "$TP1_DIR" && docker compose logs --since 5m listings-api | grep -iE "otlp|export" | tail -5)
docker compose logs --since 5m otel-collector | tail -5
```

No line in Loki (Step 5): the app has not written to the shared log volume
(`/listings-logs/listings.log`), or Alloy does not read it:

```bash
(cd "$TP1_DIR" && docker compose exec -T listings-api tail -3 /listings-logs/listings.log) \
  || echo "file missing - check LOGGING_FILE_NAME in the base compose"
docker compose logs --tail 20 alloy
```

The ERROR line of Step 5 needs a 500 logged at ERROR (Step 5 item 2): stop
the database for one request.

```bash
(cd "$TP1_DIR" && docker compose stop listings-postgres)
```

In Bruno, run `Step 5 - Cause a 500`: `GET /listings` answers **500** after
~30 s (the wait for a connection). An authenticated request would stop
earlier, at the Basic auth lookup (401), and never reach the error handler.
Then:

```bash
(cd "$TP1_DIR" && docker compose start listings-postgres); sleep 10
```

and run `Step 5 - Logs`: `Loki - ERROR line of a 500` is green.

---

## 4) Step 6a — the dashboard (you build it)

> **No starter dashboard JSON ships in this repo** — you create the dashboard
> as part of exercise.md **Step 6a** ("One dashboard"). The `providers.yml`
> only configures the "Listings TP" **folder** and the datasource wiring.

Open <http://localhost:3000> with `admin`/`admin`. Create one dashboard in
the "Listings TP" folder with panels for: request rate, p95 latency, error
rate (Prometheus); a logs panel (Loki); and a traces panel (Tempo). Build
each panel with the **Data source picker** and an expression (PromQL /
LogQL / TraceQL), the queries of §2 as a start.

The folder `Step 6a - Dashboard` checks that it exists, with five panels or
more over the three data sources; the screenshot (after real traffic) shows
that each panel has data.

---

## 5) Step 6b — make an alert fire

The rules are the ones **you author in Step 6b** (`prometheus/rules.yml`):
`ApiDown`, `ApiHighErrorRate`, `ApiSlow`. After an edit, send
`Tools - reload` / `Reload Prometheus`, then `Step 6b - Alerts` /
`Rules loaded`. The Prometheus UI shows the same under *Alerts*
(<http://localhost:9090/alerts>).

**`ApiDown`** (the easiest): stop the target, so `up{job="listings-api"}` is 0.

```bash
(cd "$TP1_DIR" && docker compose stop listings-api)
```

The rule's `for:` (1m) + up to 10 s to miss a scrape + up to 10 s to
evaluate: after ~90 s, send `Step 6b - Alerts` / `ApiDown firing`
(`pending` first: send it again every 20 s, 3 min at most). Then restore
the app:

```bash
(cd "$TP1_DIR" && docker compose start listings-api)
```

**`ApiHighErrorRate`** (optional): a real dependency failure under load.
With the database down, every request waits 30 s for a connection, then
answers 500 (an unknown path is a 404, not a 5xx). `ApiSlow` fires too: the
p95 is the 30 s wait. The load is 8 clients **in parallel** for 3 minutes,
which the Bruno runner (one request at a time) cannot produce: this block
uses `curl` (exception of the editorial rule).

```bash
(cd "$TP1_DIR" && docker compose stop listings-postgres)
for w in $(seq 8); do        # 8 clients in parallel for 3 min
  ( end=$((SECONDS + 180)); while [ $SECONDS -lt $end ]; do
      curl -s -o /dev/null -m 40 http://localhost:8080/listings; done ) &
done; wait
```

Then send `Step 6b - Alerts` / `ApiHighErrorRate firing (optional)`
(`ApiSlow` is `pending`, then `firing`), and restore the database:

```bash
(cd "$TP1_DIR" && docker compose start listings-postgres)
```

---

## 6) Stop

Use the runbook in `../README.md` → "Stop" (`docker compose down` to keep data,
`docker compose down -v` to wipe and re-import the provision on next start).
`-v` also deletes the Grafana volume, hence the dashboard you built in the UI
(Step 6a): take its screenshot first.
