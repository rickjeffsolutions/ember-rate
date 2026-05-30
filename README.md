# EmberRate
> Why is your wildfire premium still based on a 2019 satellite photo — insurance is broken and I fixed it

EmberRate is a real-time wildfire proximity risk engine that ingests live perimeter data from NIFC, satellite thermal feeds, and wind model outputs to dynamically reprice property insurance exposure as fire events evolve. Underwriters get a clean API that rolls portfolio exposure on a 6-hour basis so they're never holding stale assumptions when a fire crowns and jumps a highway. The incumbents are using actuarial tables from before half these fires were even possible.

## Features
- Live wildfire perimeter ingestion with sub-hourly refresh against active NIFC incident feeds
- Dynamic premium exposure recalculation across portfolios of up to 2.4 million properties per cycle
- Wind model integration via NOAA HRRR outputs for predictive ember cast radius estimation
- Thermal satellite overlay sourced from GOES-18 and VIIRS — crowning events detected before ground crews report
- Underwriter-facing REST API with rollback-safe versioned snapshots of every risk delta

## Supported Integrations
NIFC GeoMAC, NOAA HRRR, GOES-18 RAMMB SLIDER, NASA FIRMS, Guidewire PolicyCenter, Duck Creek Technologies, RiskVault, Applied Systems EPIC, Salesforce Financial Services Cloud, IgniteIndex, PerilStream API, ClearExposure Pro

## Architecture
EmberRate runs as a set of independently deployable microservices — ingestion, scoring, snapshot, and delivery — each isolated behind an internal event bus so a stalled satellite feed never blocks a premium delivery cycle. The core risk scoring engine is written in Go for throughput, with spatial indexing handled by PostGIS on top of PostgreSQL. Perimeter and thermal state is cached in MongoDB for rapid geospatial aggregation across concurrent underwriter sessions. The whole stack runs on Kubernetes with per-service autoscaling tied directly to active incident count so a multi-front fire week doesn't become a capacity conversation.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.