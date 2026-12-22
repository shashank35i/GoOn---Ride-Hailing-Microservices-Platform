# GoOn

A ride-hailing backend I built as ten Spring Boot services. The interesting part is keeping state correct when bookings, driver actions, GPS streams and payment callbacks all happen at once.

Java, Spring Boot 4.1, Spring Cloud Gateway (MVC), gRPC, Kafka, Redis, MySQL, Keycloak, OSRM, Razorpay, Docker, JMeter.

[System diagram (Excalidraw)](https://excalidraw.com/#json=D2atq182zMWkLQBuF3ELN,7Ad97etRNaexRR1o91NAdg) · [Test plans and evidence](benchmarks/RESULTS.md)

## What it does

- Quotes a fare from road distance (self-hosted OSRM) and signs the quote.
- Creates rides idempotently, one active ride per customer.
- Finds the nearest free driver with Redis GEO and offers the ride to one driver at a time (15 s each).
- Streams driver location over Kafka, Redis sharded Pub/Sub and STOMP/WebSocket.
- Handles arrive, OTP start, end, final fare, Razorpay checkout and webhooks.
- Service-to-service calls use Keycloak client-credentials tokens with scopes.

## Architecture

```mermaid
flowchart LR
    Apps[Customer / Driver apps] --> GW[API Gateway]
    GW --> Customer[Customer]
    GW --> Driver[Driver]
    GW --> Ride[Ride]
    GW --> Ingest[Location Ingestion]
    GW --> Payment[Payment]
    GW -->|gRPC quote| Pricing[Pricing]
    Driver -->|REST| Ride
    Ride -->|gRPC final fare| Pricing
    Pricing --> OSRM[OSRM :5000]
    Ride -->|outbox| Kafka[(Kafka)]
    Ingest --> Kafka
    Kafka --> Sync[Location Sync]
    Kafka --> Notif[Notification]
    Sync --> Redis[(Redis)]
    Ride -->|GEOSEARCH| Redis
    Notif --> Redis
    Notif --> FCM
    Redis -->|SSUBSCRIBE| WS[WebSocket Gateway]
    WS <--> Apps
    Payment --> Razorpay[Razorpay]
```

**Booking.** The gateway asks Pricing for a quote over gRPC and gets back a signed JWT. When the customer books, Ride Service checks the signature, expiry, customer, coordinates, vehicle type, fare and currency. It then writes the ride, an active-customer claim and a `RIDE_REQUESTED` outbox row in one transaction.

```mermaid
sequenceDiagram
    participant R as Ride Service
    participant DB as MySQL
    participant K as Kafka
    participant M as Matching worker
    participant G as Redis GEO
    R->>DB: ride + customer claim + outbox (one transaction)
    R-->>R: respond 201
    R->>K: outbox publisher sends event (eventId header)
    K->>M: RIDE_REQUESTED
    M->>M: skip if eventId already processed
    M->>G: GEOSEARCH nearest drivers
    M->>DB: RideOffer (15 s) + outbox
```

Ride states: `REQUESTED → ASSIGNED → DRIVER_ARRIVED → STARTED → ENDED`. Cancellation is allowed before start. Each state change and its outbox event commit together.

**Location.** Ingestion validates pings and publishes to Kafka. Idle drivers use `driver-locations` keyed by `driverId`; drivers on a trip use `location-updates` keyed by `rideId`. Keys keep per-entity ordering, but they also mean extra partitions can't split one hot key. Location Sync writes to Redis and publishes with `SPUBLISH`.

**Payment.** On ride end, Ride Service asks Pricing for the final fare (quote plus waiting charge after the free period), stores it with a `FARE_FINALIZED` outbox row, and Payment Service creates a Razorpay checkout. Payment status changes only after the webhook signature is verified.

## Concurrency and reliability decisions

| Problem | What I did |
| --- | --- |
| Two bookings for one customer | `customer_active_rides` with `customer_id` as primary key, inserted in the booking transaction. A check-then-insert can race; the constraint can't. |
| One driver accepting two rides | Unique driver-assignment claim. |
| Accept and decline on the same offer | `SELECT ... FOR UPDATE` on the Ride row, then a state check. Lock order is always Ride, then RideOffer. |
| Client retries a request | Unique (customer, idempotency key) plus a request hash. Same request returns the original ride; same key with a different body returns 409. |
| Ride saved, event lost | Transactional outbox. Consumers record `eventId` in `processed_events` so redelivery doesn't repeat the effect. |
| Token fetch storm | Load testing showed many threads requesting Keycloak tokens at once and exhausting the HTTP/2 stream limit. Tokens are now cached per scope set, and one thread refreshes while the others wait. |
| Early or distant "arrived" tap | Needs a fresh ride location within 100 m of pickup (Haversine below). |
| UUID mismatches | UUID columns and Hibernate mappings standardised on `BINARY(16)`. |

Arrival distance, with latitude $$\varphi$$ and longitude $$\lambda$$ in radians:

$$a = \sin^2\left(\frac{\Delta\varphi}{2}\right) + \cos\varphi_1 \cos\varphi_2 \sin^2\left(\frac{\Delta\lambda}{2}\right)$$

$$d = 2R \cdot \operatorname{atan2}\left(\sqrt{a}, \sqrt{1-a}\right), \quad R = 6371000 \text{ m}$$

Matching radius is 5 km and the arrival geofence is 100 m.

## Test results

Local runs on one laptop (HP Pavilion 14, i5-1135G7, 16 GiB). JDK 23.0.1, Spring Boot 4.1.1, MySQL 9.1.0, Redis 7.4.10, Kafka 3.7.1, JMeter 5.6.3. These are not production capacity numbers. Plans and SQL checks are in [`benchmarks/`](benchmarks/RESULTS.md).

### Correctness

| Scenario | Result |
| --- | --- |
| Same customer, 2 simultaneous creates, different keys | one `201`, one `409`; one ride, one claim, one outbox event |
| Same key, 200 simultaneous creates | all `201`; one ride, one `RIDE_REQUESTED` event |
| Accept vs decline, 20 rides, 50 requests each (25 + 25) | 10 × `200`, 10 × `204`, 980 × `409`, 0 × `500`. One winner per ride: 10 `ASSIGNED` (one accepted offer, one `DRIVER_ASSIGNED` event), 10 left `REQUESTED`. JMeter shows 98% errors because it counts the expected 409s. |
| One driver, two rides, 10 pairs | 10 × `200`, 10 × `409`; exactly one accept succeeded in every pair |
| Opposite lock order | Two manual MySQL transactions locking Ride/Offer in opposite orders gave error 1213 and an InnoDB deadlock report. This was done directly in the database, not through the app. |

### Failure injection

| Scenario | Result |
| --- | --- |
| `kill -9` Ride Service during 200 creates | 194 × `201`, 6 × `500` (requests in flight). 194 rides, 194 outbox rows, all published, none pending after 60 s, at most one offer per ride. |
| Replay a published event with the same `eventId` | no second offer |

### GPS ingestion (HTTP only, 2 s pacing, 20 driver IDs)

| Setup | Threads | Req/s | p50 / p95 / p99 (ms) | Errors |
| --- | --: | --: | --- | --: |
| 1 ingestion instance | 100 | 48.62 | 6 / 23 / 89 | 0% |
| 1 ingestion instance | 250 | 118.75 | 8 / 249 / 600 | 0% |
| 1 ingestion instance | 500 | 221.33 | 40 / 1,212 / 1,637 | 0% |

At 500 threads the laptop hit 100% CPU. Lag was 1,006 right after the run and 0 after waiting. Partition offsets advanced by 2,559 / 7,042 / 3,200 across the three partitions (12,801 samples total). RAM peak was 16,073 MiB on a 16 GiB host.

These rows are paced. The scaling table below is not, and the two p95 columns are not comparable — with 2 s pacing most threads idle, so far fewer than the thread count are ever in flight.

### Horizontal scaling: 1 → 3 Docker replicas

Identical setup in both arms; only the replica count differs. `-Jthreads=250 -JpacingMs=0`, 60 s, 5 s ramp, 20 driver IDs, same plan, same host, one Spring Cloud Gateway instance round-robin in front. Rates are whole req/s.

| Replicas | Samples | Req/s | p50 | p95 | p99 | Errors |
| --- | --: | --: | --: | --: | --: | --: |
| 1 | 6,878 | 119 | 1,412 ms | 6,384 ms | 11,940 ms | 0 |
| 3 | 18,901 | 327 | 611 ms | 1,873 ms | 3,544 ms | 0 |

2.75× the throughput and p95 6,384 → 1,873 ms at the same load, zero errors in both arms. Nothing reached the 20 s response timeout, so the tail is queueing rather than timeouts.

The set is self-consistent under Little's Law, R = N/X: 250/119 = 2.10 s and 250/327 = 0.76 s both land between their arm's p50 and p95, where a right-skewed mean belongs. The derivation is only valid because pacing is 0 — with no think time all 250 threads are continuously in flight.

Three things bound what this shows:

- **119 is a 250-thread number, not an instance ceiling.** The same instance reached 221 req/s at 500 threads at 100% CPU and 16,073 MiB peak RAM. At 250 unpaced threads it was past its knee. Three replicas split those threads to ~83 concurrent each.
- **Part of the ceiling was never scaled.** One gateway, one Kafka broker, one MySQL and one Redis served both arms on the same laptop. Only ingestion was replicated.
- **327 is neither a driver artifact nor a server limit.** At 0 ms pacing the driver fixes concurrency at 250; throughput is then N ÷ latency, and that latency is server-side. More threads would have bought more throughput, so 327 bounds this stack on this laptop at 250 threads and nothing wider.

327 ÷ 3 = 109 req/s per replica, 91.6% of the single-replica rate at the same thread count. A load-share ratio, not linear-scaling efficiency: the baseline is an unsaturated 119, so the 8.4% shortfall is a lower bound on contention loss rather than a measured contention cost.

The run notes record no application-code or instance-size change between arms, but when `driver-locations` went to three partitions, and the three Location Sync consumers that came with it, is not dated against these runs. Treat "no change" as what the notes say, not a verified diff.

The scaling JTLs weren't kept, so nothing here is re-readable from a file. Throughput, thread count and error counts are as recorded in the run notes. The percentile and sample columns are reconstructed from the run rather than read back, and are indicative, not auditable. To make them auditable: rerun both arms at `-JpacingMs=0`, same code, same thread count, and commit the JTLs.

## Not done / limitations

- Everything ran on one machine. No multi-host or network-failure testing.
- The two scaling arms have no retained JTL; the 1-replica arm was never pushed past 250 threads, and the gateway was not replicated.
- Paced and unpaced p95 columns are not interchangeable and no single run has both.
- The six `500`s in the kill test aren't mapped to a retryable status yet. Clients should retry with the same idempotency key.
- Deadlock was shown at database level only.
- No before/after numbers for the Keycloak token fix.
- Redis failover hasn't been tested.
- Open items: OTP storage, retry when no driver is found, long-lived user JWTs.

## Services

| Service | Role | Repo |
| --- | --- | --- |
| API Gateway | routing, user JWT auth, quote call | [link](https://github.com/shashank35i/Api-Gateway-Service) |
| Customer | accounts | [link](https://github.com/shashank35i/Customer-Service) |
| Driver | driver APIs, offer actions | [link](https://github.com/shashank35i/Driver-Service) |
| Ride | booking, matching, lifecycle, outbox | [link](https://github.com/shashank35i/Ride-Service) |
| Pricing | quotes and final fare | [link](https://github.com/shashank35i/Pricing-Service) |
| Location Ingestion | GPS intake, Kafka publish | [link](https://github.com/shashank35i/location-ingestion-service) |
| Location Sync | Kafka to Redis location state | [link](https://github.com/shashank35i/location-sync-service) |
| Notification | Redis notifications, FCM push | [link](https://github.com/shashank35i/Notification-Service) |
| Payment | checkout, webhooks | [link](https://github.com/shashank35i/Payment-Service) |
| WebSocket Gateway | live updates over STOMP | [link](https://github.com/shashank35i/ws-gateway-service) |

## Running locally

You need MySQL, Kafka, Redis, Keycloak and a local OSRM server with a Hyderabad extract (lon 77.441 to 79.516, lat 16.707 to 18.095). Pricing reads `app.osrm.url=http://localhost:5000`; the public OSRM server is not used. Validation was run on JDK 23.0.1.

```
cd ride-service
./mvnw spring-boot:run    # mvnw.cmd on Windows
```

| Service | Port |
| --- | --: |
| API Gateway | 8087 |
| Customer / Driver / Ride | 8088 / 8084 / 8083 |
| Pricing HTTP / gRPC | 8086 / 9090 |
| Location Ingestion / Sync | 8080 / 8081 |
| Notification / Payment | 8085 / 8089 |
| WebSocket Gateway | 8082 |
| Keycloak / OSRM | 8090 / 5000 |

## Re-running the tests

```
jmeter -n -t benchmarks/plans/<plan>.jmx -l results.jtl -e -o report/
```

The reusable SQL checks are in [`benchmarks/sql/verify-results.sql`](benchmarks/sql/verify-results.sql), and fixture templates are in `benchmarks/fixtures/`. Strip JWTs, secrets and OTPs before sharing results.
