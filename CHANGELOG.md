# Changelog

## v0.2.0 — 2026-12-30

- New: `sensor.tech_dhw_set_temperature` («TECH ГВП задана температура») and `sensor.tech_dhw_temperature` («TECH ГВП температура»), the set and current DHW temperature of the controller.
- The set temperature needs `number.tech_rs_dhw_dhw_temperature` enabled in Home Assistant.

## v0.1.0 — 2026-12-08

- New: `binary_sensor.tech_kontur_1_nasos` and `binary_sensor.tech_kontur_2_nasos` («TECH контур 1/2 насос», device class running) from the `valvePump` attribute of the built-in valve sensors. They replace two UI helpers with the same entity IDs.
- New: `sensor.tech_outside_temperature_5_min`, the outside temperature as a 5-minute time-weighted average.
- Repository setup: README, yamllint, CI with the Home Assistant config check.
