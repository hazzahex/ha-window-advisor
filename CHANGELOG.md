# Changelog

All notable changes to this project are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- Per-room template blueprint (`window_advisor_room.yaml`) — dew-point-aware
  open/close/hold recommendation sensor with configurable comfort targets,
  temperature and dew-point dead-bands, °C/°F support, optional window-contact
  enrichment, and master + per-room enable switches.
- Whole-home aggregate template blueprint (`window_advisor_aggregate.yaml`) —
  auto-discovers room sensors and produces a headline plus open/close/hold lists.
- Notification automation blueprint (`window_advisor_notify.yaml`) — mobile
  alerts on recommendation changes with quiet hours and per-change filtering.
- Example helper package, dashboard card, and Template-editor test snippets.
- HACS metadata and one-click "My Home Assistant" import buttons.

### Known limitations / planned
- Hysteresis is dead-band only; time-based minimum-dwell (anti-flap that
  survives restarts) is planned via a trigger-based variant.
- Cooling season only. Heating-season mode, window-direction/sun gain, per-room
  targets and optional actuator control are on the roadmap.
