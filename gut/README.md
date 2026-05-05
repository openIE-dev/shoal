# gut

The microbial fuel cell cartridge — design, biology, manufacturing.

This is the architectural keystone of shoal. A sealed, hot-swappable, flow-through MFC stack with a standardized fluid + electrical interface. Same physical interface across cartridge variants, different biology inside.

## Subdirectories

- [`shell/`](./shell/) — cartridge mechanical (housing, ports, gaskets, locking interface)
- [`stack/`](./stack/) — anode / cathode / membrane spec
- [`consortia/`](./consortia/) — microbial protocols per pollutant target
- [`seeding/`](./seeding/) — dock-side reseeding procedures

## Variants

| Cartridge        | Target                          | Biology                                      |
|:-----------------|:--------------------------------|:---------------------------------------------|
| `gut-hc-v1`      | Hydrocarbons (oil, BTX, PAH)    | Pseudomonas / Paenalcaligenes / Providencia  |
| `gut-org-v1`     | Dissolved organic load          | Geobacter / Shewanella                       |
| `gut-n-v1`       | Nitrogen / ammonia              | Anammox + nitrifiers                         |
| `gut-metal-v1`   | Heavy metal precipitation       | Desulfovibrio                                |
| `gut-plastic-v1` | Microplastics                   | Passive adsorptive matrix only               |
| `gut-pfas-v1`    | PFAS (research-grade)           | Acidimicrobium + activated carbon            |

See [ARCHITECTURE §2.2](../ARCHITECTURE.md#22-the-gut-cartridge).

## License

Hardware: CERN-OHL-S 2.0. Biology protocols: CC-BY-SA 4.0.
