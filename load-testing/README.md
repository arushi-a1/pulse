# Load testing

Two Locust files:

- `locustfile.py` — the real ingestion path (`POST /events`), plus a light mix of `GET /analytics/summary` and `GET /devices/{id}/metrics` reads, so the test reflects realistic mixed traffic rather than a pure write benchmark.
- `locustfile_sync_benchmark.py` — hits `POST /benchmark/sync-events`, a benchmark-only endpoint (see `backend/app/routers/benchmark.py`) that runs the exact same event-processing logic synchronously, inline on the request thread. This only exists to produce an apples-to-apples comparison against the async path; it's not part of the real API and is only mounted when the API is started with `ENABLE_BENCHMARK_ROUTES=1`. [`docker-compose.benchmark.yml`](docker-compose.benchmark.yml) sets that flag and mounts the worker code the route needs into the API container.

## Results in this directory

Each run produces four CSVs (Locust's standard `--csv` output): `*_stats.csv` (the summary table — this is what's quoted in the root README), `*_stats_history.csv` (time series over the run), `*_failures.csv`, `*_exceptions.csv`. All are committed as-is — they're the raw evidence backing the numbers in the main README's "Load testing & performance results" section, not just claims.

Runs present: `async_10u`, `async_50u`, `async_100u`, `sync_10u`, `sync_50u`, all against the Docker Compose stack (two workers, LocalStack for SQS/S3). The async runs also have a `*_queue_depth.txt` file: `/analytics/queue` sampled every 2 seconds during and after the run, which is where the peak-backlog and drain-time figures in the root README come from.

## Running your own

```bash
docker compose -f docker-compose.yml -f load-testing/docker-compose.benchmark.yml up -d
locust -f load-testing/locustfile.py --host http://localhost:8000 \
    --headless -u 50 -r 10 -t 45s --csv=load-testing/results/my_run
```

Or with the web UI (drop `--headless`) to watch it live: `locust -f load-testing/locustfile.py --host http://localhost:8000`, then open http://localhost:8089.
