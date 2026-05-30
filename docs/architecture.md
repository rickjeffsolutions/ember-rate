# EmberRate — System Architecture

**Last updated:** 2026-05-28 (probably, I keep forgetting to update this)
**Author:** me, obviously. Ask Priya if something's broken in the ingestion layer she touched half of it in February

---

## Overview

EmberRate reprices wildfire insurance risk every 6 hours using live satellite data, weather feeds, and fuel moisture readings. The whole point is that the industry is still using static parcel overlays from photos taken half a decade ago. We don't do that. Every 6 hours, every property in our coverage zone gets a fresh score.

If the cycle breaks and you don't know why, check the Kafka consumer lag first. It's almost always that.

---

## High-Level Data Flow

```
[Satellite Feed] ──┐
[NOAA Weather]  ──┤──> [Ingestion Layer] ──> [Risk Engine] ──> [Repricing Service] ──> [DB]
[USFS FuelMoisture]┘                               │
                                                   └──> [Audit Log]
```

Simple enough on paper. The ingestion layer is where things go sideways.

---

## 1. Data Ingestion Pipeline

Three primary ingestion adapters, one for each external data source. They live in `services/ingest/`.

### 1a. Satellite Imagery (VIIRS + Sentinel-2)

- Polls NASA FIRMS API every ~20 min for active fire detections
- On a 6-hour cadence, pulls full-res Sentinel-2 tiles for the coverage zone (California, Oregon, Colorado, WUI buffer in Montana — Montana not really production yet don't ask)
- Tiles get normalized and dumped into object storage, keyed by `{lat_tile}_{lon_tile}_{epoch_6h}`
- NDVI deltas computed per-tile against 30-day rolling baseline

We had a problem in March where the Sentinel tiles were arriving with 4-6 hour lag from ESA's CDN and we were basically pricing on stale data anyway. Ticket #TR-2291 is supposedly resolved but I'm still not 100% sure. Added a staleness check in `ingest/satellite.py` line ~180.

### 1b. NOAA Weather / Red Flag Conditions

- Pulls NOAA NDFD grid data and NWS zone alerts
- Looking specifically for: RH < 15%, sustained wind > 25mph, temp > 95°F, active Red Flag Warnings
- Each parcel gets weather features interpolated from nearest 2.5km grid point
- **Note:** The interpolation is bilinear right now, Matteo wanted IDW but I haven't gotten to it. TODO #441

### 1c. USFS Fuel Moisture

- Weekly NFDRS station data, supplemented by dead fuel moisture model output
- This is the most annoying feed. The FTP layout changed in January and I had to reverse-engineer the new directory structure by hand
- Live fuel moisture matters a lot for chaparral zones. Do not skip this.

---

## 2. Risk Scoring Engine

Located in `services/risk_engine/`. The actual IP of the whole product.

Inputs per parcel:
- Geometry + WUI zone classification
- Structure characteristics (year built, roof material, vent compliance, defensible space estimate)
- Current NDVI reading + 30-day delta
- Weather features (see above)
- Fuel moisture index (composite)
- Topographic features: slope, aspect, TPI — precomputed and mostly static unless parcel geometry changes

Output: `risk_score` in [0, 1], plus sub-scores by peril category. Also a `confidence` value which tanks when satellite data is stale or weather feeds timeout.

### Scoring Notes

The model weights were calibrated against 2017-2021 CAL FIRE incident data plus the 2022 Mosquito Fire validation set. I know 2023 and beyond should be in there. Retraining is on the roadmap. Talk to Selin.

There's a hard override for parcels within 500m of an active FIRMS detection. Score goes to 0.97 minimum, regardless of model output. This felt hacky to me when I wrote it but honestly it's correct behavior.

```
// this is the part I'm most proud of and also most worried about
// si algo falla aquí, el pricing entero se rompe
```

Latency target: < 800ms per parcel. We're averaging ~620ms in prod. It spikes badly when the Sentinel tile fetch blocks — async that call if it's not already.

---

## 3. Repricing Cycle (6-Hour Rolling)

The cycle is orchestrated by `services/scheduler/repricing_job.py`. It runs on cron (see `infrastructure/cron.yaml`), kicks off at 00:00, 06:00, 12:00, 18:00 UTC.

Steps:
1. **Ingest gate** — confirm all three feeds have fresh data (< 7h old). If any feed is stale, cycle aborts and pages on-call. Do not skip the gate. We had an incident in April because someone bypassed it "just this once" and we repriced half the California book on 11-hour-old weather data.
2. **Parcel queue build** — pull all active policies from `policies` table, build priority queue sorted by last-repriced timestamp + current risk tier
3. **Batch scoring** — parcels go through risk engine in batches of 500. Workers scale horizontally, currently capped at 12 workers because of API rate limits on the FIRMS endpoint
4. **Delta evaluation** — compare new scores against previous. If delta > 0.15 for a parcel, flag for manual review queue before committing price change. Threshold came from actuarial, I personally think 0.15 is too loose but not my call
5. **Commit** — new `risk_score`, `premium_base`, and `repricing_timestamp` written to `parcel_risk` table atomically per policy. Old values preserved in `parcel_risk_history` (append only, never delete)
6. **Notifications** — if premium changes by > 8%, notification queued for policyholder. Template lives in `services/notify/templates/premium_change.html`

Full cycle time on a normal day: ~3.5 hours for ~180k parcels. We get tight on the 6h window occasionally when score batches back up. 아직까지는 괜찮은데 규모가 더 커지면 문제가 될 거야.

---

## 4. Storage

- **Primary DB:** PostgreSQL 15, RDS. Schema in `db/migrations/`.
- **Object storage:** S3 for satellite tiles and model artifacts. Lifecycle policy deletes tiles older than 45 days.
- **Cache:** Redis for risk scores between repricing cycles. TTL = 6h + 10min buffer.
- **Audit log:** Append-only table `repricing_audit`. Every score change, every cycle run, every manual override gets a row. Regulators are going to want this eventually. Maybe already. Not my department.

---

## 5. Infrastructure / Deployment

Kubernetes on EKS. Terraform in `infrastructure/tf/`. CI/CD is GitHub Actions.

The risk engine pods need at minimum 4 CPU / 8GB RAM or they OOM on large tile batches. I learned this the hard way at 1am on a Tuesday.

Secrets: supposed to be in AWS Secrets Manager. Most of them are. The FIRMS API key is still in a ConfigMap because of a thing with the secret rotation setup that I never fully resolved — see TODO in `infrastructure/k8s/configmaps/firms.yaml`. I know. I know.

---

## 6. Known Issues / TODOs

- [ ] Montana coverage is stubbed, not production — do not flip the feature flag without talking to me first
- [ ] Matteo's IDW interpolation request (#441) still open
- [ ] Model retraining with 2023+ data (talk to Selin, she has the validation set)
- [ ] Sentinel tile CDN lag issue may still exist intermittently (TR-2291)
- [ ] The FIRMS ConfigMap secret situation
- [ ] Manual review queue has no SLA enforcement yet. Items just... sit there. Someone will be mad about this.
- [ ] Parcel geometry updates don't trigger re-scoring outside the 6h cycle. Should they? Probably? CR-2291 is the ticket, status unknown.

---

## Questions I get asked a lot

**Why 6 hours and not real-time?**
Because real-time repricing of insurance contracts is legally complicated in most states and our actuarial team wanted review windows. Also the Sentinel feed isn't real-time anyway. 6h is a reasonable balance. If you want sub-6h, go talk to compliance first.

**Why not just buy a vendor risk score?**
I did look at this. The best vendor I found was still using parcel-level aggregates from 2020-2021 and charging $0.40/query. No.

**Who do I call if the repricing cycle fails at 3am?**
Me, unfortunately. Or Priya if it's the ingest layer. PagerDuty schedule is in 1Password under "EmberRate On-Call".

---

*this doc is approximately accurate as of late May 2026. if it's wrong blame the gap between when I wrote it and when you're reading it*