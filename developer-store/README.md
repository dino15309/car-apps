# Seats and Comfort developer Store

This is the fork's parked-test channel for iDrive 7. The two components have separate histories and retain their canonical IDs.

- [Comfort changelog](CHANGELOG-Comfort.md)
- [Seats changelog](CHANGELOG-Seats.md)
- [Developer Store catalog](catalog.json) and [Comfort 0.8.13 archive checksum](SHA256SUMS.txt)

## Current catalog

Comfort 0.8.13 and Seats 1.7.19, with MGU Deployer 0.8.35 as the minimum. Choose only the intended component and verify the existing origin and canonical ID. Stop if the Store offers a second ID or asks to replace an unrelated component. Verify settings and the installed pair before resuming automation. The Comfort package has no automatic restart instruction.

## Recovery

- [Prior catalog pinned to Comfort 0.8.12 and Seats 1.7.19](https://github.com/dino15309/car-apps/blob/dd3a3e0482eae1b4a022f956ee26480a86b06fb3/developer-store/catalog.json) and [exact Comfort 0.8.12 archive](https://raw.githubusercontent.com/dino15309/car-apps/dd3a3e0482eae1b4a022f956ee26480a86b06fb3/developer-store/packages/iteriodev-comfort%400.8.12.tgz). This is an immutable reference. Store Undo availability and an exact live downgrade from 0.8.13 are unverified.
- [Archived Comfort 0.8.5 and Seats 1.7.12 baseline](https://github.com/dino15309/car-apps/blob/1c65beff633c4f8a1a7a278f022a52004d9e6d45/developer-store/catalog.json). Retain the existing operator-run laptop recovery kit and checksummed settings backup. Its original version and origin checks still apply. An older version in a separate catalog does not establish a viable rollback route.
- After any recovery, verify both versions, service state and settings. Treat the automation hold and incomplete recall state as unknown after returning to an older runtime. Deliberate owner verification is required before resuming automation.

Release-note format follows the [iDrive apps release reference](https://github.com/robertnisipeanu/idrive-apps/blob/main/release/README.md).
