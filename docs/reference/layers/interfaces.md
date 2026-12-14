# Interfaces

## What problem this layer solves

Every layer below this one produces something governed (a network snapshot,
a settled market, a completed study run), and `interfaces` is the only layer
whose job is to let a person reach it: the `gridalyn` CLI, the reporting
helpers, visualization helpers, and the dashboard SPA. It never duplicates
platform logic; if a dashboard needs a number the platform hasn't computed,
that number belongs one layer down, not recomputed here.

## The vocabulary

- **The root CLI dispatcher** (`gridalyn/interfaces/cli/gridalyn.py`) — one
  entry point, `gridalyn`, that runs three top-level commands itself and
  delegates everything else to a domain CLI by name.
- **`DOMAIN_MODULES`** — the seven domains the CLI dispatches to, with their
  help text and deprecated aliases (see [The contract](#the-contract)).
- **Reporting helpers** (`gridalyn.interfaces.reporting`) — canonical-report
  builders and JSON helpers (`canonical_report`, `write_report`, `write_json`,
  `load_json`, `report_input`, `artifact_references`, `sha256_file`,
  `relpath`, `now_iso`), the twin report builder
  `build_digital_twin_reports`, and `dispatch_timeseries_metrics`. It also
  re-exports `build_dashboard_catalog` and `write_dashboard_catalog`, which
  live in `gridalyn.projects.dashboard_catalog`; the old
  `gridalyn.interfaces.reporting.dashboard_catalog` path is a deprecated shim
  that warns on import.
- **Visualization helpers** (`gridalyn.interfaces.viz`) — `GridPlotter`, a
  Folium map of a synthetic network, and the matplotlib helpers
  `apply_hour_axis`, `format_hour_label`, `save_figure_pair` and
  `style_timeseries_axis`.
- **The dashboard SPA** (`dashboard/`) — a browser application that consumes
  generated catalogs and reports; it is a separate frontend project, not part
  of the `gridalyn` Python package.
- **Extensions** — externally-registered components that participate in a
  per-role registry without editing `gridalyn`; see
  [Extension Roles](../../extend/extension-roles.md).

## The contract

The root CLI is a thin dispatcher. It handles `quickstart`, `validate` and
`doctor` itself; every other command names a domain from `DOMAIN_MODULES` and
is handed to that domain's module:

| Domain | Purpose |
| --- | --- |
| `twin` | Build and inspect twin (network model) artifacts. |
| `project` | Create, validate, plan, and run project workflows. |
| `market` | Run flexibility-market and network-impact commands. |
| `semantic` | Build and validate the semantic graph. |
| `dashboard` | Generate and validate dashboard catalogs. |
| `platform` | Run platform governance and artifact checks. |
| `extension` | List, validate, and inspect installed extensions. |

Older aliases and per-domain console scripts still work but are deprecated;
[CLI Reference](../cli.md#deprecated-names) lists them.

Each domain subcommand either calls a lower-layer function (`gridalyn project
run` calls `gridalyn.projects.api.run_workflow`, `gridalyn platform` calls the
foundation artifact-policy check) or runs a packaged workflow script under
`gridalyn.projects.workflows.scripts`, which is how every `market`,
`semantic` and `dashboard` subcommand and part of `twin` work. The CLI modules hold argument
parsing, not platform logic. `gridalyn market` checks for the `ops` extra
before it parses anything, so without that extra even `gridalyn market --help`
exits 2 with the missing-capability message. Every command and flag is in the
[CLI Reference](../cli.md).

## What The Catalog Declares

The catalog is at schema 2.0. Versions 1.0 to 1.4 each added a block and left
the earlier ones unchanged; 2.0 removed `projects`, the first change that is
not additive. The client's supported-version list in
`dashboard/src/twinSource.js` and the verifier's `SUPPORTED_SCHEMA_VERSIONS`
move with every new version:

| Block | Since | What it lets a view do |
|---|---|---|
| `network_model` | 1.0 | Identify the model and report its counts and integrity |
| `network_model.geography` | 1.1 | Open the map on the twin's own extent, in its declared CRS, from the base artifacts it names — and know what kind each geometry is |
| `projects` | 1.2, removed in 2.0 | Each study's entry now lives in `projects/<study>/study_catalog.json`, listed by `projects/catalog_index.json` |
| `semantic` | 1.3 | Colour, filter or group by the ontology classes the twin declares |
| `observation` | 1.4 | State whether a rendered number is `simulated` or `measured` |

Two blocks answer a question, and they answer it differently on purpose:

- **`semantic` is absent** for a twin with no ontology. That absence is a fact
  about what was built.
- **`observation` is always present.** With nothing measured it carries
  `provenance: "simulated"` and `measured.available: false` with an
  `absent_reason`. Every consumer must be able to ask "is anything here
  measured?", and an absent key could not tell "none" from "too old to say".
  To make a deployment a digital shadow for the quantities it measures, see
  [Feed Measured Data](../../use/feed-measured-data.md).

`semantic.classes` is the load-bearing part of catalog version 1.3. The twin's classes
come from three populations that do not coincide: the base tables' class
column, the semantic graph's `semantic_type`, and the scenario asset registry.
Each entry names its population, the artifact and columns it was read off, and
whether those rows carry coordinates. A class the map can draw and a class it
would have to join to reach are different answers, and the catalog gives
both.

Nothing in `dashboard/src` names a class, a scenario or an artifact path, and
the guards in `twinBootstrapGuard.test.js` keep it that way. A class added to
the twin reaches the map with no dashboard edit. Rebuild the twin and the
class appears in the ontology panel and, when its rows are located, as its own
map layer.

## Using it

```bash
uv run gridalyn --help
```

The domains listed in that output are read straight from `DOMAIN_MODULES`.
Printing it confirms that the source matches what a user sees:

```python
from gridalyn.interfaces.cli.gridalyn import DOMAIN_MODULES

print(sorted(DOMAIN_MODULES))
```
```text
['dashboard', 'extension', 'market', 'platform', 'project', 'semantic', 'twin']
```

## Verifying it

```bash
uv run gridalyn twin --help
uv run gridalyn project --help
```

Both commands exit 0 and print the subcommands their domain module
registers, through the same mechanism as the example above rather than a
separate one documented only in prose.

## Where this sits

`interfaces` sits on [Projects](projects.md), and through it on every layer
below. It is the top of the stack, the layer a person touches; nothing sits
above it in the layer walk. From here, [Use](../../use/run-a-study.md)
covers task-shaped how-tos, and [Reference](../cli.md) covers
the CLI, the Python API, and the YAML contracts in full.
