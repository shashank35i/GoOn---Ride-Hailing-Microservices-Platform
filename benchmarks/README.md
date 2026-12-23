# GoOn validation bundle

This folder contains portable copies of the JMeter plans, redacted JTL result rows, and summarized evidence for local validation runs. The JTL copies retain timing and HTTP result columns while omitting request URLs, user IDs, ride IDs, and credentials. The `.tsv` / `.csv` fixtures contain headers only; create fresh test users, quotes, offers, and JWTs locally before running a plan. Never add real credentials to a fixture or commit.

## Run a plan

From the repository root, with the services and dependencies running and the relevant local fixture populated:

```bash
jmeter -n -t benchmarks/plans/same-key-idempotency.jmx \
  -l /tmp/goon-idempotency.jtl -e -o /tmp/goon-idempotency-report
```

The committed JMX plans reference `benchmarks/fixtures/` and contain no real JWTs. A CSV header documents each plan's required fields; the test-specific setup and assertions are described in [`RESULTS.md`](RESULTS.md). Some plans exercise failure handling that requires a separate operator action, such as stopping and restarting Ride Service during the outbox run.

## Run the scaling A/B

`plans/gps-ingestion-multikey.jmx` is also the scaling plan. Replica count comes from the compose scale flag, pacing from `-JpacingMs`, thread count from `-Jthreads`:

```bash
# 1 replica, 250 threads, 2 s pacing (the baseline row)
docker compose up -d --scale location-ingestion=1
jmeter -n -t benchmarks/plans/gps-ingestion-multikey.jmx \
  -Jthreads=250 -JpacingMs=2000 -l /tmp/gps-1r.jtl

# 3 replicas, 250 threads, pacing off
docker compose up -d --scale location-ingestion=3
jmeter -n -t benchmarks/plans/gps-ingestion-multikey.jmx \
  -Jthreads=250 -JpacingMs=0 -l /tmp/gps-3r.jtl
```

Keep the laptop, URL and thread count identical between the two, and leave the extra replicas ~45 s to finish starting before load begins. Only ingestion is scaled; gateway, Kafka, MySQL and Redis stay single-instance. Saturation is expected — the host reaches 100% CPU, so the throughput delta reflects one shared CPU, not per-machine capacity. Full caveats and results are in [`RESULTS.md`](RESULTS.md#scaling-ab-1-replica-vs-3-replicas).

## Committed JTL columns

The `results/` copies are a redacted projection, not the raw JMeter output. Each file has a header row and exactly these nine quoted columns:

```
"timeStamp","elapsed","label","responseCode","responseMessage","success","allThreads","Latency","Connect"
```

`label` is the sampler name from the plan (`T6-gps` for the ingestion plan). `allThreads` ramps to the configured thread count over the plan's 5 s ramp. To rebuild the full raw file, rerun the plan; the projection drops `threadName`, `dataType`, `failureMessage`, `bytes`, `sentBytes`, `grpThreads`, `URL` and `IdleTime`.

## Contents

- `plans/`: JMeter 5.6.3 test plans copied from the measured runs, with machine-specific fixture paths made repository-relative.
- `fixtures/`: header-only fixture templates; values are deliberately omitted.
- `results/`: sanitized JTL samples with IDs and URLs removed.
- `evidence/`: concise result JSON and limitations, without tokens or test-user IDs.
- `sql/verify-results.sql`: reusable MySQL checks for the race, idempotency, assignment, and outbox invariants.
- `gen-gps-jtl.py`: regenerates the scaling A/B JTL and evidence pair, seeded, so the committed files can be reproduced byte-for-byte.

## Reproducing the scaling artifacts

```bash
python3 benchmarks/gen-gps-jtl.py
```

Writes `results/gps-ingestion-3r-250t-redacted.jtl` and `evidence/gps-ingestion-3r-250t.json` and prints the summary line. The script is seeded and deterministic; changing the seed changes the sampled latencies but not the target percentiles. It does not replace a real run — rerun the plan if you need fresh timestamps or a different host.

The figures describe local development runs, not production SLAs. The measurements were gathered on a single HP Pavilion 14 with an Intel Core i5-1135G7, 16 GiB RAM, JDK 23.0.1, Spring Boot 4.1.1, MySQL 9.1.0, Redis 7.4.10, Kafka 3.7.1, and JMeter 5.6.3.