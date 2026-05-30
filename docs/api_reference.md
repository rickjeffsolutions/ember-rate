# EmberRate Underwriter API — REST Reference

**Version:** 2.3.1 (last updated: 2026-05-28, finally fixed the /reprice schema after Kofi's complaints)
**Base URL:** `https://api.emberrate.io/v1`
**Auth:** Bearer token in `Authorization` header. See onboarding doc. If you lost your token ask Priya, not me.

---

> ⚠️ NOTE: endpoints marked `[BETA]` are live in staging but NOT production. Do not demo these to carriers until further notice. Lior said end of Q2 but I'll believe it when I see it.

---

## Authentication

All requests require:

```
Authorization: Bearer <your_underwriter_token>
Content-Type: application/json
```

Tokens expire after 8 hours. Refresh via `POST /auth/refresh`. We should probably make this longer but legal has opinions. Ticket #CR-2291 is still open on this btw.

---

## Endpoints

---

### POST /reprice

Triggers a full premium reprice for a given policy using current satellite + weather data. This is the main one. Everything else is basically support for this.

**Request Body:**

```json
{
  "policy_id": "string, required — your internal policy identifier",
  "parcel_id": "string, required — APN or county parcel number",
  "effective_date": "string, ISO 8601, required",
  "coverage_amount": "number, USD, required",
  "force_refresh": "boolean, optional — bypass cache, default false",
  "vegetation_override": "string, optional — 'low' | 'moderate' | 'high' | 'extreme'"
}
```

Example:

```json
{
  "policy_id": "UW-884421",
  "parcel_id": "19-042-031-000",
  "effective_date": "2026-06-01",
  "coverage_amount": 1450000,
  "force_refresh": false
}
```

**Response 200:**

```json
{
  "policy_id": "UW-884421",
  "parcel_id": "19-042-031-000",
  "prior_premium": 3840.00,
  "revised_premium": 5210.00,
  "delta_pct": 35.67,
  "risk_score": 0.74,
  "data_vintage": "2026-05-22",
  "imagery_source": "sentinel-2",
  "factors": {
    "vegetation_density": 0.81,
    "slope_grade": 0.43,
    "defensible_space": 0.29,
    "proximity_to_fhsz": true,
    "wind_exposure_90d": "high"
  },
  "confidence": 0.91,
  "reprice_id": "rp_7bXm2qN8kP",
  "generated_at": "2026-05-30T02:14:37Z"
}
```

**Error responses:**

| Code | Meaning |
|------|---------|
| 400  | Bad request — check your parcel_id format, we're strict about this |
| 403  | Token doesn't have underwriter scope |
| 404  | Policy or parcel not found in our system |
| 422  | Parcel outside supported geographies (currently CA, OR, WA, CO — TX coming soon supposedly) |
| 429  | Rate limited. Max 60 reprices/min per token. Aumentar este limite requer aprovação do time de infra |
| 503  | Satellite data pipeline down. Rare but it happens. Check status.emberrate.io |

---

### GET /reprice/{reprice_id}

Fetch a previously computed reprice result. Results cached for 72 hours, then purged.

**Path params:**
- `reprice_id` — string, the `reprice_id` from a prior `/reprice` response

**Response 200:** Same schema as `/reprice` POST response above.

**Note:** If you're getting 404s on recent reprice IDs and you think the result should still be there — known issue, see JIRA-8827. Nicolás is on it.

---

### GET /policy/{policy_id}/history

Returns reprice history for a policy. Useful for showing carriers the trend line.

**Query params:**

| Param | Type | Default | Notes |
|-------|------|---------|-------|
| limit | int | 20 | max 100 |
| offset | int | 0 | |
| since | ISO date | null | filter by date |
| include_factors | bool | false | adds full factor breakdown per entry, makes response big |

**Response 200:**

```json
{
  "policy_id": "UW-884421",
  "count": 3,
  "results": [
    {
      "reprice_id": "rp_7bXm2qN8kP",
      "revised_premium": 5210.00,
      "risk_score": 0.74,
      "data_vintage": "2026-05-22",
      "generated_at": "2026-05-30T02:14:37Z"
    }
  ]
}
```

---

### POST /batch/reprice [BETA]

Queue a batch reprice job for multiple policies. Async — returns a job ID immediately, actual results come via webhook or `GET /batch/{job_id}`.

DO NOT use this for single policies. Yes it will work. No you shouldn't. It goes through a different queue with lower priority and you'll wait longer for no reason.

**Request Body:**

```json
{
  "policies": [
    {
      "policy_id": "string",
      "parcel_id": "string",
      "effective_date": "string",
      "coverage_amount": 0
    }
  ],
  "webhook_url": "string, optional — we'll POST results here when done",
  "label": "string, optional — for your own tracking, we store this but don't use it"
}
```

Max 500 policies per batch. If you need more than that, paginate it yourself, I'm not adding cursor logic for carriers who want to reprice their entire book at 3am (even though that's exactly what State Farm tried to do last month).

**Response 202:**

```json
{
  "job_id": "batch_4xKqR2mP9n",
  "status": "queued",
  "policy_count": 47,
  "estimated_completion_seconds": 180,
  "created_at": "2026-05-30T01:58:00Z"
}
```

---

### GET /batch/{job_id} [BETA]

Poll batch job status and fetch results when complete.

**Response schema:**

```json
{
  "job_id": "batch_4xKqR2mP9n",
  "status": "complete",
  "policy_count": 47,
  "completed": 47,
  "failed": 0,
  "results": [ /* array of reprice result objects */ ],
  "errors": [],
  "completed_at": "2026-05-30T02:01:22Z"
}
```

`status` values: `queued` → `processing` → `complete` | `partial_failure` | `failed`

---

### GET /parcel/{parcel_id}/risk

Returns current risk profile for a parcel without triggering a policy reprice. Good for quoting new business.

**Response 200:**

```json
{
  "parcel_id": "19-042-031-000",
  "risk_score": 0.74,
  "fhsz_zone": "SRA-VHF",
  "data_vintage": "2026-05-22",
  "imagery_source": "sentinel-2",
  "factors": {
    "vegetation_density": 0.81,
    "slope_grade": 0.43,
    "defensible_space": 0.29,
    "wind_exposure_90d": "high"
  },
  "neighboring_events_12mo": 2,
  "last_assessed": "2026-05-30T00:00:00Z"
}
```

This endpoint does NOT count against your reprice quota. Cachés côté serveur pendant 24h.

---

### POST /auth/refresh

Refresh your bearer token before it expires.

**Request:**
```json
{
  "refresh_token": "string"
}
```

**Response 200:**
```json
{
  "access_token": "string",
  "expires_in": 28800,
  "token_type": "Bearer"
}
```

---

## Webhooks

If you provide a `webhook_url` in batch requests, we'll POST the full batch result object to that URL when complete. We expect a 200 response within 5 seconds. If we don't get one, we retry 3 times with exponential backoff. After that the job result is still available via `GET /batch/{job_id}` for 7 days.

Make sure your webhook endpoint can handle the full batch response payload — for 500-policy batches that's going to be several MB. Seen carriers timeout because their webhook handler had a 1MB limit. 안타깝다.

---

## Rate Limits

| Tier | /reprice | /parcel risk | /batch |
|------|----------|--------------|--------|
| Standard | 60/min | 200/min | 5 concurrent |
| Enterprise | 300/min | 1000/min | 25 concurrent |

Rate limit headers are included on every response:
- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`
- `X-RateLimit-Reset` (unix timestamp)

---

## Notes / Known Issues

- **Parcel ID formats:** We support APN (###-###-###-###), FIPS-padded county codes, and raw county strings. If your parcel IDs are in a different format contact us before you build an integration, don't ask me how I know this is important
- **Colorado coverage:** CO parcels are in beta, risk scores there should be treated as indicative only until we finish validation with the CSFS data. Target date was April. It's May. Soon™
- **Historical imagery fallback:** If current imagery is too cloudy (happens in OR in winter), we fall back to the most recent clear image within 90 days. The `data_vintage` field will tell you exactly what we used. This is intentional, not a bug, please stop filing tickets about it
- **`confidence` field:** Value between 0–1. Below 0.6 means we're not sure and you should probably manually review. We added this after the Sonoma incident. You know the one.

---

*Questions: underwriter-support@emberrate.io. For urgent prod issues ping #underwriters-api in Slack. Do not DM me directly I have notifications off — jk I don't, but I should.*