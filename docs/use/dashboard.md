# Open The Dashboard

**Level 2 · a study.** Explore a network model and a study's outputs in the browser. You need Node.js 20 (dev server) or Docker (container); the committed catalog opens it on a fresh checkout, and [Model A Network](model-a-network.md) builds what its map time series read.

The React application under `dashboard/`, in your browser
([Interfaces](../reference/layers/interfaces.md) shows where it sits). It
starts from one fixed URL, the catalog of the `default` twin instance,
`/instances/default/digital_twin/dashboard/catalog.json`, and reads everything
else from what that catalog declares: scenarios, map layers and study reports.

The catalog and the small JSON manifests beside it are committed, so you do
not need to regenerate the catalog to open the dashboard. The Parquet files
they point at are generated and gitignored. On a fresh checkout you see the
scenario list, the study workspaces and the network model's counts and
extent, but the map stays empty until you build the twin.

There are two ways to run it. Pick one.

## Route 1: Run The Development Server

Needs Node.js 20. From the repository root:

```bash
cd dashboard
npm install
npm run dev
```

Vite serves the application at `http://localhost:5173`. A middleware in
`dashboard/vite.config.js` serves `instances/default/digital_twin/` and
`projects/` read-only, so a study's reports appear as soon as the study has
run. A missing file answers 404, and the client treats it as absent.

`npm test` runs the client's unit tests, including the guards in
`dashboard/src/twinBootstrapGuard.test.js`. `npm run lint` runs ESLint.

## Fill The Map

This step is the same for both routes. Build the `default` instance as
[Model A Network](model-a-network.md) describes. The last step of
`gridalyn twin build` regenerates the catalog from what the build wrote, so
the catalog and its Parquet files stay in step.

To regenerate the catalog on its own, run `gridalyn dashboard catalog`. It
writes only from complete inputs. If the base tables, power-flow results or
semantic graph are missing, it exits non-zero, lists each missing file with
the command that produces it, and leaves the committed catalog untouched. A
layer the instance was never built with, such as the EV scenarios of a build
without `ev-hosting`, is left out and named on stderr. `--root` and
`--instance` work as they do for `gridalyn twin`.

Then check what the dashboard will read:

```bash
uv run gridalyn dashboard verify
```

It is read-only. It checks the catalog's `report_id` and `schema_version`, and
that every scenario names its four time-series files and each one exists. It
prints a JSON verdict and exits non-zero on any error. Before the twin is
built, it lists every scenario's Parquet files as missing; that is expected.

## Route 2: Serve It As A Container

Needs Docker. Fill the map first ([Fill The Map](#fill-the-map) applies to
both routes). From the repository root:

```bash
docker compose -f dashboard/docker-compose.yml up -d --build
```

The image builds the application with Node 20 and serves it from nginx on
<http://localhost:8081>. The compose file mounts
`instances/default/digital_twin` and the whole `projects/` tree read-only, so
a rebuilt twin or a re-run study shows up without rebuilding the image. The
documentation site has its own compose file, `docs/docker-compose.yml`.

## Check It Worked

- The page opens on the URL of your route and lists the scenarios and study
  workspaces.
- After the build, `gridalyn dashboard verify` exits zero and the map draws
  the time series.
- A "Twin not found" message means the client could not read the catalog. The
  browser console carries the reason.

## Only The Default Instance

The dev server, the compose file and the client's bootstrap path (`TWIN_ROOT`
in `dashboard/src/twinSource.js`) all name the `default` instance. A twin
built with `--instance <name>` stays invisible to the dashboard unless you
change those three places.

## What The Catalog Declares

Five blocks carry the contract. Each version adds a block and leaves the
earlier ones unchanged. The client's supported-version list in
`dashboard/src/twinSource.js` and the verifier's `SUPPORTED_SCHEMA_VERSIONS`
move with every new version:

| Block | Since | What it lets a view do |
|---|---|---|
| `network_model` | 1.0 | Identify the model and report its counts and integrity |
| `network_model.geography` | 1.1 | Open the map on the twin's own extent, in its declared CRS, from the base artifacts it names — and know what kind each geometry is |
| `projects` | 1.2 | Render a study's declared artifacts from the report contract |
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
  [Feed Measured Data](feed-measured-data.md).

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

Next: [Reports And Figures](reports-and-figures.md)
