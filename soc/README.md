# soc — shoal-soc

Heterogeneous chiplet SoC for the on-fish compute. RISC-V housekeeping + CGRA control fabric + PIM inference block + analog sensor frontend + acoustic DSP + power management with energy harvesting.

Architecturally a sibling to [silicon.openie.dev](https://silicon.openie.dev), tuned for the bursty intermittent power profile of the fish (sleep <100 µW, cruise ~10 mW, forage ~30 mW, comm burst 200–500 mW).

## Subdirectories

- `rtl/` — Chisel / SystemVerilog
- `pim/` — PIM block (plume policy, classifier, chemotaxis)
- `cgra/` — control fabric (CPG, swim policy)
- `analog/` — sensor frontend
- `pdk/` — links to ofpga-fab process kit

## Tape-out plan

- Phase 2: off-the-shelf SoC (RP2350 / ESP32-S3) on early hardware
- Phase 3: shoal-soc on a commercial node (180 nm or 65 nm)
- Phase 4: migrate to OpenIE benchtop fab (closes the loop)

See [ARCHITECTURE §2.5](../ARCHITECTURE.md#25-the-on-fish-soc-shoal-soc).

## Status

Empty. Architecture specified; no RTL yet.

## License

Hardware: CERN-OHL-S 2.0.
