# dock

Dock hardware and firmware. The fixed benthic infrastructure that recharges fish, swaps cartridges, runs the local biology reservoir, aggregates captured waste, and offloads data to shore.

## Subdirectories

- `mechanical/` — body, bays, cartridge swap arm, surface buoy
- `electronics/` — inductive charging, optical transceiver, JANUS modem, dock SoC
- `biology-reservoir/` — sealed bioreactor: cultures, nutrients, fresh cartridges
- `firmware/` — dock-side runtime

## Variants

- `shoal-dock-A` — autonomous benthic, surface buoy comms, 6+ month autonomy
- `shoal-dock-B` — shore-tethered, hardwired power and fiber
- `shoal-dock-C` — mobile drift, ship-deployed, spill-response

See [ARCHITECTURE §3](../ARCHITECTURE.md#3-the-dock).

## Status

Empty. Architecture specified; no design files yet.

## License

Hardware: CERN-OHL-S 2.0. Software: Apache 2.0.
