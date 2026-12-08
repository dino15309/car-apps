# Comfort changelog

This history covers the developer Store channel and the local builds that led to it. The validation column identifies the evidence for each version.

## 0.8.14

- Repair package payload checksums.

## 0.8.13

- Preserve automatic movement suppression across a service restart after STOP or manual intervention. A confirmed new cycle can restore ordinary eligibility.
- Preserve the original Adaptive Driving target after an incomplete return. Record the verified axes and leave additional automatic movement suppressed.
- Report automatic triggers, refusal reasons, transport dispatch, Hall feedback mismatches, and queue and response times in the existing log.
- Compatible with the developer Seats 1.7.19 entry on iDrive 7. MGU Deployer 0.8.35 is the catalog minimum.
- Offline validation uses Node 8.9.4 and 8.16.2. Each passed 22 default suites, 32 restart and fault scenarios, and the cycle replay. Vehicle event delivery, physical power-loss durability, and a live downgrade to 0.8.12 remain unverified.

| Version | Changes | Validation |
| --- | --- | --- |
| 0.8.12 | Released Comfort companion for the Seats Tailscale export. Comfort itself retains the 0.8.5 runtime. | Developer Store release and offline pair tests. |
| 0.8.11 | Fixed 15-minute export window in the local packaged flow. | Offline only. |
| 0.8.10 | BMW-hotspot QR and ZIP flow using a fixture broker. | Offline only. |
| 0.8.9 | Phone Personal Hotspot export prototype. | Offline only. |
| 0.8.8 | Save logs and ZIP/import flow in the paired app. | Offline only. |
| 0.8.7 | Separate integrated export module with activation disabled. | Offline only. |
| 0.8.6 | Hall read and recall timing, plus pre-STOP feedback diagnostics. | Offline kit. |
| 0.8.5 | Pinned paired updater for the 0.8.4 Hall behavior. | Installed with Seats 1.7.12. A parked driver recall was recorded. |
| 0.8.4 | Separate-seat automatic jobs can overlap. Each seat sequences its axes. | Offline package. |
| 0.8.3 | Hall recall across verified axes, plus manual memory and Make Room restore. | Offline package. |
| 0.8.2 | Manual Driving and Easy Exit use Hall fore/aft for both seats. | Offline package. |
| 0.8.1 | Narrow shutdown fallback with fresh Park and exactly zero speed. | Offline package. |
| 0.8.0 | All-axis evidence logging and a dedicated parked-trial updater. | Installed with Seats 1.7.7. Driver fore/aft and selected parked trials were recorded. |
