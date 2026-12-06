# Seats and Comfort developer test catalog

For parked iDrive 7 testing. Not an official IterioDev release. Original app names, credits, IDs, and install archives are unchanged. This catalog is separate from the fork's default branch and upstream releases.

- Comfort 0.8.5 and Seats 1.7.12 are the archived pair from the previously working installation. GitHub copies are verified by size and SHA-256. Seats is a source package: MGU Store links it with the car's own SDK, so the download bytes match the archive, not necessarily the final on-unit output.
- This is only a source change. It does not automatically update or restart the car. Never use Update all for this test.
- Before removing a working app, add this HTTPS catalog and check how the Store lists each source and install ID. If it would install under a suffixed ID, if the selected Comfort version is not 0.8.5, or if the original pair cannot be backed up and restored, stop. Avoid two copies of seat automation. Reinstalls from a new origin can lose settings; this catalog does not perform the old laptop installer's settings checks.
- Test only while parked and keep the known-good rollback kit. The phone exporter is not part of this build.

Catalog: https://raw.githubusercontent.com/dino15309/car-apps/seats-comfort-dev-store/developer-store/catalog.json
