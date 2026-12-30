# TECH EU-i-3 Packages

Home Assistant YAML packages for the TECH EU-i-3 Plus underfloor heating controller, read through the [tech-controllers](https://github.com/mariusz-ostoja-swierczynski/tech-controllers) integration (eModul cloud). The packages only read controller data: they never change controller settings. They go with the dashboard card [tech-eu-i-3-card](https://github.com/halupa-lab/tech-eu-i-3-card).

> These packages are written for one house: the entity IDs of the controller (`sensor.tech_rs_*`) are in the YAML. Use them as an example, or change the IDs to yours.

## Files

| File | What it does |
|---|---|
| `tech_eu_i_3_pumps.yaml` | `binary_sensor.tech_kontur_1_nasos`, `binary_sensor.tech_kontur_2_nasos`: whether the pump of circuit 1 / 2 runs, from the `valvePump` attribute of the valve sensors |
| `tech_eu_i_3_dhw.yaml` | `sensor.tech_dhw_set_temperature`, `sensor.tech_dhw_temperature`: set and current DHW temperature. Needs `number.tech_rs_dhw_dhw_temperature` enabled (tech-controllers menu entity); the packages only read it |
| `tech_eu_i_3_outside.yaml` | `sensor.tech_outside_temperature_5_min`: the outside temperature as a 5-minute time-weighted average |

## Requirements

- Home Assistant 2026.11 or newer (template option `default_entity_id`).
- Packages enabled in `configuration.yaml`:

  ```yaml
  homeassistant:
    packages: !include_dir_named packages
  ```

  `!include_dir_named` also reads sub-folders, so this repository can live in `/config/packages/tech_eu_i_3/`. It skips files and folders whose names start with a dot (`.github`, `.yamllint`).

## Install

In the Terminal & SSH app:

```bash
cd /config/packages
git clone https://github.com/halupa-lab/tech-eu-i-3-packages.git tech_eu_i_3
cd tech_eu_i_3
git checkout v0.2.0
```

Then Developer tools → YAML → **Check configuration**, reload **Template entities** and **Statistics** (or restart Home Assistant if a new sensor does not appear).

## Update and rollback

Every version is a git tag (see [CHANGELOG.md](CHANGELOG.md)):

```bash
cd /config/packages/tech_eu_i_3
git fetch --tags
git checkout vX.Y.Z
```

## Checks

GitHub Actions runs on every push: `yamllint` and the official Home Assistant config check (`check_config` in the `home-assistant:stable` container) with these packages in `packages/tech_eu_i_3`.

## License

MIT
