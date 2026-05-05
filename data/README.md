# data

Open data: schemas, reference datasets, pollution maps.

## Subdirectories

- `schemas/` — OGC SensorThings extensions, WaterML 2.0 mapping, EPA WQX mapping
- `reference-datasets/` — curated tank and field datasets for model training
- `pollution-maps/` — published watershed pollution maps from active deployments

See [ARCHITECTURE §1.6](../ARCHITECTURE.md#16-the-data-layer) and [§4.4](../ARCHITECTURE.md#44-data-schemas).

## Status

Empty. Schemas to be drafted alongside Phase 1 prototype.

## Licensing

shoal data is dual-licensed by surface:

| Surface                                           | License        | SPDX         |
|:--------------------------------------------------|:---------------|:-------------|
| Schemas (`schemas/`)                              | CC-BY-SA 4.0   | `CC-BY-SA-4.0` |
| Schema mappings, derived aggregations             | CC-BY-SA 4.0   | `CC-BY-SA-4.0` |
| Raw observation datasets published via shoal-data | CC0 1.0        | `CC0-1.0`    |

**Why split.** Schemas and aggregations are creative work that benefits from the share-alike norm — improvements get returned to the commons. Raw observations are facts about the physical world, and CC0 is the friction-free choice that lets regulators, researchers, and downstream tools use the data with no attribution overhead.

Per-dataset license is declared in each dataset's metadata. The repo-wide [LICENSE-DATA](../LICENSE-DATA) file carries CC-BY-SA 4.0 as the default for the schema and aggregation surface.
