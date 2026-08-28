# CHANGELOG.md

All notable changes to the **StudyPulse** project will be documented in this file.

The format is based on Semantic Versioning (`vX.Y.Z`):
- **Major updates (`v1.0.0` to `v2.0.0`):** Big milestones or complete project releases.
- **Minor updates (`v1.0.0` to `v1.1.0`):** New features or added modules.
- **Patches (`v1.0.0` to `v1.0.1`):** Bug fixes, input validation, or small adjustments.

---

## [v1.1.0] - 2026-08-28

### Added
- Added the `Workload Estimator` function to calculate daily required study hours based on topic difficulty (1–5) and days remaining (`Contributor 1`).
- Added a `Health-Check Warning` feature that triggers when calculated daily study hours exceed 4 hours/day (`Contributor 2`).

---

## [v1.0.1] - 2026-08-27

### Fixed
- Fixed program crash when users typed text instead of numbers for grades or exam weights using `try-except` blocks (`Contributor 2`).
- Rounded all output percentages and study hour calculations to two decimal places for better readability (`Contributor 3`).

---

## [v1.0.0] - 2026-08-26

### Added
- Created initial repository and main project layout with menu navigation (`Contributor 3`).
- Built the `Grade Target Calculator` logic to compute the minimum required exam score based on current grade and exam weight (`Contributor 1`).
