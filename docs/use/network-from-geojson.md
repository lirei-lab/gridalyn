# Networks From GeoJSON

**Level 2 · a study.** Build a synthetic distribution network from building-footprint GeoJSON when no utility GIS model is available. Read [Model A Network](model-a-network.md) first.

You get a pandapower network and a validation report
(`synthetic_network_validation.json`) built from footprints, with a topology
you can reproduce. The worked example is the `synthetic_geojson_feeder` CI
fixture study, which builds, solves and pins such a feeder. Run every command
from the repository root: the scripts read `configs/grid/config.json` and the
tutorial data by relative path.

## Data Sources

| Source | Command | Notes |
| --- | --- | --- |
| OpenStreetMap through OSMnx | `gridalyn twin download-osm-buildings` writes the `building=True` features inside a polygon to a local GeoJSON. Needs the `geo` extra. | The `building=*` tag describes physical buildings, not customer classes. Check local data quality. |
| Microsoft Global ML Building Footprints | `gridalyn twin prepare-microsoft-buildings` converts a local line-delimited partition to regular GeoJSON, optionally clipped. | Open data under CDLA Permissive 2.0. Many partitions are `.csv.gz` files of GeoJSON lines. |

Keep raw downloads outside Git; write filtered outputs under a project's
inputs, or `examples/generated/outputs/` for tutorial work.

## Flow

```mermaid
flowchart LR
    osm[OSMnx / OSM buildings] --> raw[Raw building footprints]
    ms[Microsoft footprint partition] --> raw
    raw --> clip[Clip to study polygon]
    clip --> geojson[Building GeoJSON]
    geojson --> bundle[Gridalyn topology bundle]
    bundle --> pp[pandapower network]
    pp --> twin[Twin base artifacts]
```

Footprint preparation lives in `gridalyn.twin.geoprocess`, behind the three
`gridalyn twin` footprint commands below. Network generation is
`gridalyn.simulation.build_synthetic_network_from_geojson`. Turning the result
into a twin instance's base tables is [Model A Network](model-a-network.md).

## Project API

A project calls the SDK builder instead of copying the tutorial scripts:

```python
from pathlib import Path

from gridalyn.simulation import build_synthetic_network_from_geojson

result = build_synthetic_network_from_geojson(
    footprints_path=Path("projects/my_project/inputs/buildings.geojson"),
    config_path=Path("configs/grid/config.json"),
    out_dir=Path("projects/my_project/outputs/cache"),
    clustering_crs="auto",
    write_cache=True,
    run_powerflow=True,
)
```

It returns the topology bundle (`power_grid`), the pandapower `net`, the
`validation_report` (counts, CRS lineage, source hashes, topology checks and,
optionally, power-flow convergence) and its `report_path` when `out_dir` is
given.

Use `clustering_crs="auto"` for normal GeoJSON: it clusters in a local metric
CRS and keeps longitude/latitude on graph nodes.

### Capacity-constrained LV assignment

The builder sizes the number of MV/LV transformers, then assigns buildings to
them. `lv_assignment="kmeans"` partitions by geometry alone, so a transformer
can serve far more buildings than it was sized for.
`lv_assignment="capacitated"` caps each transformer at
`ceil(buildings / transformers)` buildings, or at a declared
`max_customers_per_transformer`. The validation report then gains an
`lv_assignment` block: the limit, the buildings-per-transformer distribution,
and any transformer still above its rated kVA.

`block_penalty_km2=0.005` also keeps clusters from straddling streets. It
needs a declared street layer, or the `geo` extra and a live street fetch.

The shipped `configs/grid/config.json` declares `lv_assignment: capacitated`.
Switching it for an existing study changes which buildings share a
transformer, so it is a deliberate re-base.

### Declaring topology in the grid config

A study pins these choices as data. The grid config's `topology` block accepts
`lv_assignment`, `max_customers_per_transformer`, `block_penalty_km2`,
`snap_transformers_to_streets`, `street_layer` and `max_customers_per_lv_run`.
An `external_grid` block's `vm_pu` sets the slack setpoint (1.0 pu when
absent). Builder arguments default to `None`, which takes the config's
`topology` block, and K-Means when the config declares none; an explicit
argument overrides both.

A live OpenStreetMap fetch is not reproducible. Snapshot the streets once with
`python tools/snapshot_streets.py --footprints <buildings.geojson> --out
<streets.geojson>`, commit the file beside the footprints with its
OpenStreetMap attribution, and declare `street_layer` as its `path` (relative
to the footprints) and the printed `sha256`. The build refuses a layer whose
digest no longer matches.

### A North American conductor catalog (opt-in)

pandapower's own line types are European (0.4 kV at LV, 10 and 20 kV at MV),
while a Québec feeder is 25 kV overhead with a 120/240 V split-phase
secondary. Declaring `"catalog": "hydro_quebec_overhead"` under `lines` builds
every level from sourced conductors instead: aluminum triplex (2, 1/0, 2/0,
4/0 AWG) at LV, Hydro-Québec's standard 2/0 ACSR and 477 Al (with 3/0 A1 and
336.4 ACSR between them) at 25 kV, and 795 ACSR at 120 kV. Each
level's `std_type` must name one of them. The validation report gains a
`conductor_catalog` block with every value, its source and the catalog's
limitations. The sources and derivations are in
`gridalyn/twin/adapters/conductor_catalogs.py`.

pandapower has no split-phase element, so triplex is modelled as the
three-phase equivalent of a balanced 240 V loop on a 0.24 kV bus: twice the
per-conductor impedance, which keeps the per-unit drop and the losses, and the
rating divided by √3, which keeps the loading. Neutral
current from unbalanced 120 V loads is not represented, and the ratings are
summer ratings.

A secondary carries far less than a 0.4 kV three-phase line (4/0 triplex is
about 67 kVA), so one tree per transformer overloads its busiest span. Declare `max_customers_per_lv_run`
under `topology` to wire each transformer as several secondary runs of at most
that many buildings (the Esau-Williams heuristic, in
`gridalyn/twin/core/runs.py`). The report gains an `lv_runs` block. The limit
follows from the catalog and the load envelope: at 10 kW per building and a
0.8 utilization margin, 4/0 triplex carries 5.

Both are opt-in. Without them the build uses pandapower's line types and one
secondary tree per transformer.

### Which footprints are customers (opt-in)

By default every polygon, sheds and garages included, becomes a customer. A
`buildings` block in the grid config filters them:

- `min_customer_area_m2` drops polygons below that area;
- `excluded_building_types` drops polygons whose source `building` tag is
  listed (OpenStreetMap's `garage`, `shed`, and so on);
- `non_residential_area_m2` keeps larger polygons but marks them
  `non_residential` in `Customer Class`. The mark is only reported.

Kept buildings keep their `Building ID`, and the report gains a
`building_ingest` block with the counts. Loads and EV draw are not changed.

### Does the network look like a distribution network?

Every `synthetic_network_validation.json` carries a `realism` block. Each
metric has a published band, its source, and whether the build sits inside it.

| Metric | Band | Source |
|---|---|---|
| `mv_line_km_per_customer` | typical up to 0.145 km, uncommon up to 1.24 km, rare beyond | Krishnan et al. 2020, Table IV (about 8 600 real U.S. feeders) |
| `lv_service_voltage_pu` | 0.95–1.05 pu (ANSI C84.1 Range A) | Krishnan et al. 2020, Table II |
| `mv_lv_transformers_over_rating` | none above 100 % loading | Krishnan et al. 2020, Table II |
| `losses_percent_of_load` | below 10 % | Krishnan et al. 2020, Table II |
| `customers_per_mv_lv_transformer` | reported; judged only for a Hydro-Québec reading | see below |

The three operating metrics (`lv_service_voltage_pu`,
`mv_lv_transformers_over_rating` and `losses_percent_of_load`) need a converged
power flow (`run_powerflow=True`); otherwise they are listed under
`not_measured`. Declaring
`"realism": {"region": "hydro_quebec"}` switches the voltage band to CSA C235's
normal operating range (0.917–1.042 pu). It also bounds customers per
transformer by Hydro-Québec's own figures: at most ten houses on a 100 kVA
unit, and a fleet mean of at most about 6.8 subscriptions per transformer. The
full citations are in the block's `sources`.

A metric outside its band adds a warning to `warnings`. It does not change
`valid`. The payload is a domain diagnostic, not a platform report. Properties
without a defensible published band, such as LV circuit length per customer,
are not judged.

## Offline Smoke Test

```bash
uv run python examples/tutorials/basic_grid_creation.py
```

It generates fake footprints, builds the LV/MV/HV graphs and writes its outputs,
`synthetic_network_validation.json` included, under
`examples/generated/outputs/basic_grid_creation/`.

```bash
uv run python examples/tutorials/create_grid_from_real_data.py
```

It builds and solves a network from the packaged Trois-Rivières footprints,
the same file the default twin instance uses, and writes its outputs under
`examples/generated/outputs/create_grid_from_real_data/`.

## Clip Existing Footprints

For GeoJSON you already have, from OSMnx, converted Microsoft data or another
source:

```bash
uv run gridalyn twin clip-buildings \
  --buildings-file examples/tutorials/data/example_buildings.geojson \
  --polygon-file configs/geography/tr01.json \
  --output-file examples/generated/outputs/buildings_inside_polygon.geojson
```

The same command clips your own footprints into a project's inputs:

```bash
uv run gridalyn twin clip-buildings \
  --buildings-file path/to/buildings.geojson \
  --polygon-file configs/geography/tr01.json \
  --output-file projects/my_project/inputs/buildings.geojson
```

The polygon file is JSON with `polygon_coordinates`, a GeoJSON `Polygon`, or
a `Feature` holding one.

## Download From OSMnx

```bash
uv run gridalyn twin download-osm-buildings \
  --polygon-file configs/geography/tr01.json \
  --output-file examples/generated/outputs/osmnx_buildings.geojson
```

It needs network access and a working Overpass service; for a reproducible
project, commit a small input manifest.

## Prepare Microsoft Building Footprints

After downloading the Microsoft partition, convert and clip it:

```bash
uv run gridalyn twin prepare-microsoft-buildings \
  --input-file /path/to/microsoft-partition.csv.gz \
  --polygon-file configs/geography/tr01.json \
  --output-file projects/my_project/inputs/buildings.geojson
```

Add `--limit 1000` for a fast smoke test on a large partition.

## Prepare The Footprints

Before using footprints as twin inputs:

1. Keep only `Polygon` and `MultiPolygon` geometries, and repair invalid ones.
2. Clip to the study boundary.
3. Inspect the footprint count and map.
4. Confirm the CRS is WGS84, or explicitly projected before area-sensitive work.
5. Record the source's lineage in the project's declared inputs.

## Check It Worked

After a build, open `synthetic_network_validation.json`: `valid` is true, the
power flow converged if you ran one, and `warnings` names any `realism` metric
outside its band.

## References

- [OSMnx features module](https://osmnx.readthedocs.io/en/stable/getting-started.html#urban-amenities)
- [OSMnx `features_from_polygon`](https://osmnx.readthedocs.io/en/stable/user-reference.html#osmnx.features.features_from_polygon)
- [OpenStreetMap building tags](https://wiki.openstreetmap.org/wiki/Buildings)
- [Microsoft Global ML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints)

Next: [Feed Measured Data](feed-measured-data.md)
