# Changelog

## v0.1.0 — 2026-12-08

- New: `binary_sensor.tech_kontur_1_nasos` and `binary_sensor.tech_kontur_2_nasos` («TECH контур 1/2 насос», device class running) from the `valvePump` attribute of the built-in valve sensors. They replace two UI helpers with the same entity IDs.
- New: `sensor.tech_outside_temperature_5_min`, the outside temperature as a 5-minute time-weighted average.
- Repository setup: README, yamllint, CI with the Home Assistant config check.
