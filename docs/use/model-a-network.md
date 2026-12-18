# Model A Network

**Level 2 · a study.** Build the network model a study runs on, as a named twin instance. [Build A Study](build-a-study.md) shows how a study uses it.

You get a twin instance: a named workspace under `instances/<name>/` holding
one network model and everything derived from it (scenarios, time series, the
semantic graph, reports and the dashboard catalog). It is a digital *model* in
the sense [Twin](../reference/layers/twin.md) defines. `instances/default/` is
the instance the dashboard and the CLI use by default.

## An Instance Declares How It Is Built

Every instance carries a `twin.yaml` contract. It names the source of the base
tables and the row counts the build produces. The shape, with the counts and
the digest left for the real file:

```yaml
apiVersion: gridalyn/v1
kind: TwinInstance
metadata:
  name: default                     # must match the directory name
spec:
  base:
    adapter: synthetic_pandapower   # a registered network adapter id
    footprints: projects/ev_hosting_flex/inputs/buildings.geojson
    config: configs/grid/config.json
    expected:                       # row counts the declared source produces
      buildings: <count>
      buses: <count>
      connectivity: <count>
      lines: <count>
      loads: <count>
      transformers: <count>
  weather:
    path: gridalyn/assets/datagen/data/tmy_trois_rivieres.csv
    sha256: <digest>
```

Paths resolve against the workspace root. Every field shown is required. A
missing or malformed one is refused with the contract path, the YAML location
and the expected shape (`gridalyn/twin/network/instance.py`).

- **`expected`** is a pin. `tests/test_twin_instance_contract.py` rebuilds the
  default instance and fails if any pinned count moves. Other instances' pins
  are loaded, not rebuilt.
- **`weather`** pins the TMY the building loads come from. Without it,
  `download_tmy` picks PVGIS or a synthetic fallback depending on network
  access, and the two give different loads. The EV power-flow step refuses a
  snapshot whose digest does not match. Re-pin with
  `python tools/snapshot_weather.py` (needs network); it writes the CSV and
  prints the digest to declare.

## Rebuild An Instance

In this repository `default` is the committed instance, so rebuilding it
rewrites tracked files under `instances/default`. `git checkout -- instances/`
restores them.

```bash
uv run gridalyn twin base --instance default
```

The command reads the contract, builds the network from the declared
footprints and grid config, and writes the five base tables plus
`metadata.json` into `instances/<name>/digital_twin/base/`. It prints the
contract, the resolved model identity and the row counts.

The build is deterministic. The same declaration gives byte-identical Parquet
tables, and the same `model_version_id` for the same output directory.

!!! warning "A rebuild rewrites tracked files"
    The Parquet tables are gitignored, but two files the rebuild writes are
    tracked: `base/metadata.json` and
    `reports/network_adapter_validation_report.json`. Their timestamps always
    change. The config hash and model id change too when the grid config has
    changed since the committed export. Review the diff before committing it,
    or build somewhere else.

To leave the instance untouched, send the output elsewhere:

```bash
uv run gridalyn twin base --out-dir /tmp/gridalyn-base
```

An output directory outside `instances/<name>/digital_twin/base/` also receives
the validation report, so the working tree stays clean.

### Override the declaration

For a one-off experiment, or a source the contract does not describe, the
export takes these options. `gridalyn twin base --help` lists them after the
subcommand's own `--root` and `--instance`:

| Option | Overrides | Default |
| --- | --- | --- |
| `--footprints <geojson>` | `spec.base.footprints` | the contract's footprints |
| `--config <json>` | `spec.base.config` | the contract's config, else `configs/grid/config.json` |
| `--adapter-id <id>` | `spec.base.adapter` | the contract's adapter, else `synthetic_pandapower` |
| `--source-dir <dir>` | the whole contract, for adapters that read a source directory such as `cim_parquet` | none |
| `--out-dir <dir>` | where the tables and `metadata.json` are written | `instances/<name>/digital_twin/base/` |
| `--cache-dir <dir>` | the cache read when no footprints are declared | `instances/<name>/digital_twin/cache/` |

```bash
uv run gridalyn twin base --footprints <path/to/buildings.geojson>
uv run gridalyn twin base --adapter-id cim_parquet --source-dir <path/to/cim>
```

An instance with no `twin.yaml` and no `--footprints` falls back to a cached
network in its `cache/` directory (`pp_net_cache.pkl`), and prints a warning.
Avoid it: the result depends on a gitignored pickle nobody can name afterwards.

## Add A New Instance

Create the directory, write its contract, then build it:

```text
mkdir -p instances/my_feeder
$EDITOR instances/my_feeder/twin.yaml     # metadata.name must be my_feeder
uv run gridalyn twin base --instance my_feeder
```

`expected` needs at least one integer count for the contract to load, and the
export does not compare against it. Write the counts the first build prints
into `expected`. An instance directory without a contract fails
`test_every_instance_declares_a_contract`.

Every building model gets the same floor area; footprints do not give one
without a storey count. Declare it under `spec.models.floorArea` as a positive
`valueM2` and a `source`; a value without a source is refused. Without the
block the SDK default of 100 m² applies, and the building model manifest
records it as `sdk_default`. The `default` instance declares 148.7 m², the
average single-detached floor space in Quebec from Natural Resources Canada's
Comprehensive Energy Use Database; its `twin.yaml` carries the derivation.

`twin base` reads the contract and the files it names from the workspace root:
`--root` when given, otherwise the current directory. Pass `--root <workspace>`
to build an instance in a workspace you are not standing in.

## Plan The Full Build

`gridalyn twin build` needs the `sim` and `ops` extras
(`uv sync --extra sim --extra ops`): its scenario power flow runs on
LightSim2Grid, and its flexibility step uses `cvxpy`. It chains every layer of an instance: the base export,
scenarios, building models, the semantic graph, the canonical reports and the
dashboard catalog. Plan it without writing into the repository:

```bash
mkdir -p /tmp/twin-plan
uv run gridalyn twin build --dry-run --skip-heavy --root /tmp/twin-plan
```

It prints the planned steps. Add `--manifest <path>` to keep the plan as a
file. `--skip-heavy` drops the EV power-flow step and every step that reads its
output (the transformer overload report, locational clearing and the dashboard
catalog); the build manifest lists each as `skipped` with the reason.
`--instance` selects another instance, and `--capabilities` names the
capability layers to include.

!!! warning "A full build rewrites tracked files"
    Without `--dry-run`, `twin build` writes the build manifest
    (`instances/<name>/digital_twin/reports/digital_twin_build_manifest.json`)
    and every layer under its root. Run from the repository root, that
    rewrites the `default` instance's tracked manifests, reports and dashboard
    catalog. Keep `--root` on a scratch directory unless you intend to
    regenerate the shipped instance.

## Check It Worked

- The row counts `twin base` prints match `spec.base.expected` in `twin.yaml`.
- `base/metadata.json` records each table's row count and SHA-256. After a
  rebuild of `default`, `git diff -- instances/` should show only timestamps,
  unless you changed the grid config.
- `tests/test_twin_instance_contract.py` passes; it rebuilds `default` and
  checks the pins.

Next: [Networks From GeoJSON](network-from-geojson.md)
