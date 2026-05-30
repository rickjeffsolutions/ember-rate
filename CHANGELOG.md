# CHANGELOG

All notable changes to EmberRate will be documented here.

---

## [2.4.1] - 2026-05-12

- Fixed a race condition in the perimeter ingestion pipeline where back-to-back NIFC feed updates within the same 6-hour window would occasionally clobber the previous spread geometry (#441). This was causing some portfolios to miss intermediate crowning events entirely.
- Patched wind model interpolation to handle missing grid cells at high-elevation terrain boundaries — was throwing a silent NaN into the premium multiplier which nobody noticed until a Montana account came back with a zero-dollar exposure estimate on a active incident (#892).
- Minor fixes.

---

## [2.3.0] - 2026-03-28

- Rewrote the thermal satellite feed normalization layer to support VIIRS low-earth-orbit passes alongside the existing MODIS inputs. Detection latency is meaningfully better now, especially for fast-moving surface fires in chaparral.
- Underwriter API now returns a `fire_behavior_confidence` field on each repricing response so downstream systems can flag low-confidence estimates when spotty satellite coverage or stale wind model data is degrading the output (#1337). Documentation is updated.
- Rolling 6-hour recalculation window is now configurable per-portfolio down to 2 hours for clients with high-concentration wildland-urban interface exposure who want tighter update cadence.
- Performance improvements.

---

## [2.2.3] - 2026-02-04

- Hotfix for the spread-rate calculation blowing up on fires with concave perimeter geometries — the convex hull assumption in the acreage delta logic was embarrassingly wrong and I'm not sure how it survived review this long (#507 is related but this is technically a different issue).
- Tightened the exposure aggregation query to avoid double-counting parcels that straddle two county boundaries. A handful of California coastal accounts were coming out ~8% over-exposed as a result.

---

## [2.1.0] - 2025-09-15

- Initial release of the dynamic premium corridor feature — underwriters can now set floor/ceiling multipliers per fire zone tier so the repricing engine won't produce outputs outside their treaty bounds even during rapid rate-of-spread events. Took longer than expected to get the tier boundary logic right.
- Added support for ingesting Red Flag Warning polygons from NWS alongside active perimeter data so the model can start adjusting exposure on high-risk-condition days before ignition, not just after. This was the most-requested thing from the beta group.
- Reworked internal caching for perimeter geometry objects — memory footprint during peak fire season load testing was getting unreasonable.