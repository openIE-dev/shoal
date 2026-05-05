# firmware

Firmware that runs on `shoal-soc` (or off-the-shelf SoC in early phases).

## Subdirectories

- `hal/` — hardware abstraction layer, platform-portable across early SoCs and shoal-soc
- `behaviors/` — the five behaviors (forage / survey / capture / return / idle) and their scheduler
- `janus/` — JANUS / STANAG 4748 acoustic modem stack, plus `shoal-link` and `shoal-mesh` layers on top
- `policies/` — RL policy weights and runtime for plume tracking and behavior selection
- `safety/` — watchdog, fail-safe-to-inert, distress beacon, biocontainment integrity checks

See [ARCHITECTURE §4](../ARCHITECTURE.md#4-the-protocols) and [§5](../ARCHITECTURE.md#5-the-cognitive-layer).

## Status

Empty. Awaiting first HAL design.

## License

Software: Apache 2.0.
