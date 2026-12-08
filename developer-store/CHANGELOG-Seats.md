# Seats changelog

Seats is cataloged separately from the Comfort service. MGU Store links the Seats source archive against the SDK already on the head unit.

## 1.7.22

- Save Logs accepts Comfort 0.8.14 alongside 0.8.12 and 0.8.13.
- Comfort 0.8.12 remains the Store minimum, so Seats can update first.

## 1.7.21

- Bookmark the Seats tile to an iDrive 7 favorites button from 1 to 8. The shortcut opens Seats without requesting movement.
- Save logs now accepts only Comfort 0.8.12 and 0.8.13 and records the version observed during capture. Unsupported or changing versions are refused.
- Native capture and the packaged QR, private grant, ZIP import, Close, cutoff and restart checks passed on Node 8.9.4 and 8.16.2. Store linker and packer tests used 0.8.35 and 0.8.42 with a synthetic SDK fixture.
- Physical favorites registration and iPhone download require a parked check.

## 1.7.19

- Fix app-local source linking by using explicit module filenames throughout the exporter.
- Preserve the Save logs screen and its private Tailscale QR and time-limited ZIP flow.
- Published developer test on iDrive 7. Offline Store linker and packer checks used 0.8.35 and 0.8.42 with a synthetic SDK fixture, on Node 8.9.4 and 8.16.2. Native SDK behavior and iPhone export require separate field evidence.
- Catalog requirements are Comfort 0.8.12 or later and MGU Deployer 0.8.35 or later.

| Version | Changes | Validation |
| --- | --- | --- |
| 1.7.18 | Added the native Tailscale export adapter. | Published developer test. On-car source linking was reported refused. Superseded by 1.7.19. |
| 1.7.17 | Save logs QR with a fixed 15-minute session. | Offline only. |
| 1.7.16 | BMW-hotspot QR export with a fixture broker. | Offline only. |
| 1.7.15 | Phone Personal Hotspot export prototype. | Offline only. |
| 1.7.14 | Packaged Save logs action with a loopback ZIP and import fixture. | Offline only. |
| 1.7.13 | State indicator correction paired with Comfort logging changes. | Offline kit. |
| 1.7.12 | Paired the existing renderer behavior with the pinned Comfort updater. | Installed with Comfort 0.8.5. |
| 1.7.11 | Removed the parallel-seat option from Settings. | Offline package. |
| 1.7.10 | Companion to verified-axis Hall recall and migrated memory actions. | Offline package. |
| 1.7.9 | Companion to Hall fore/aft routing for manual Driving and Easy Exit. | Offline package. |
| 1.7.8 | Companion to the narrow Comfort shutdown fallback. | Offline package. |
| 1.7.7 | Paired with Comfort 0.8.0 for the parked trials. | Installed baseline. |
