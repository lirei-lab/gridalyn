# Feed Measured Data

**Level 2 · a study.** Feed your own meter or SCADA measurements into a network model. You need one first: see [Model A Network](model-a-network.md).

One `NetworkObservation` per measured instant, stamped `provenance="measured"`
and tied to the buses of your network model. Feeding a deployment's own meter
or SCADA export through this path is what makes the deployment a digital
*shadow* rather than a digital model, and only for the quantities it measures.

The SDK ships the ingest path, not measured data. The observation contract,
its two producers and the rule for what counts as measured are defined in
[Twin](../reference/layers/twin.md). This page is the recipe.

## What You Need

Two inputs. The ingest refuses to run without either.

**A tidy measurement export.** CSV or Parquet, one row per datum, with the
columns `timestamp`, `entity_id`, `quantity` and `value`:

- every `timestamp` carries its UTC offset. A naive timestamp is refused, not
  localized;
- `quantity` is `active_power_mw` (load-positive) or `voltage_pu`. Convert a
  meter reading in kW or W yourself, before it becomes a row;
- each `(timestamp, entity_id, quantity)` appears once.

**A declared entity join.** Which measured entity sits on which bus, as
`entity_id` and `bus_id`. Only the operator knows this, so the ingest never
infers it. An entity missing from the join is an error that names it. Declare
the join one of two ways:

- as a table, `entity_join.csv` (or `.parquet`), read with
  `EntityJoin.from_frame`;
- off the semantic graph, when it is built with the `metering` capability:
  `query_metered_buses` follows usage point → `METERS` → load →
  `CONNECTED_TO` → bus. [Twin](../reference/layers/twin.md) shows that path.

Every instance's dashboard catalog publishes the same column lists and
quantities under `observation.measured`, so you can read the contract off your
own twin.

## Ingest

`load_measurements` reads the export, `EntityJoin` holds the join, and
`read_measured_observations` emits the observations:

```python
import tempfile
from pathlib import Path

import pandas as pd

from gridalyn.twin import EntityJoin, load_measurements, read_measured_observations
from gridalyn.twin.observation import resolve_observation_publication

observations_dir = Path(tempfile.mkdtemp()) / "observations"
observations_dir.mkdir()

# The operator's export: tidy rows, tz-aware timestamps, kW converted to MW.
pd.DataFrame(
    {
        "timestamp": ["2019-01-17T07:00-05:00"] * 2 + ["2019-01-17T07:15-05:00"] * 2,
        "entity_id": ["meter-a", "meter-b"] * 2,
        "quantity": "active_power_mw",
        "value": [0.0042, 0.0031, 0.0045, 0.0029],
    }
).to_csv(observations_dir / "ami_export.csv", index=False)

# The declared join: which meter sits on which bus. Never inferred.
pd.DataFrame({"entity_id": ["meter-a", "meter-b"], "bus_id": ["12", "17"]}).to_csv(
    observations_dir / "entity_join.csv", index=False
)

rows = load_measurements(observations_dir / "ami_export.csv")
join = EntityJoin.from_frame(pd.read_csv(observations_dir / "entity_join.csv"))
for observation in read_measured_observations(rows, join=join):
    print(
        observation.provenance,
        observation.as_of,
        observation.bus_ids.tolist(),
        round(observation.total_active_power_mw, 4),
    )

print(resolve_observation_publication(observations_dir).provenance)
```

```text
measured 2019-01-17 12:00:00+00:00 ['12', '17'] 0.0073
measured 2019-01-17 12:15:00+00:00 ['12', '17'] 0.0074
measured
```

`as_of` is the datum's instant in UTC. An entity that did not report a
quantity at an instant holds `NaN` there. A quantity no entity reported gives
an empty array.

## Use The Observations

**What you solve from them is simulated.** Power flow on measured injections
gives voltages and loadings with `provenance="simulated"`. The report that
solves on measured data names the ingested file as an input through
`file_reference`, so a reader can trace a number back to the meter; see
[Reports And Figures](reports-and-figures.md).

**A solved operating point can be written as `current`.** Pass
`operational_state="current"` to `write_base_metadata(...)` or to a source
adapter's `export(...)`. A repository then reads that snapshot back as
`current`. [Twin](../reference/layers/twin.md) explains how operational state
is resolved.

## Attach Them To An Instance

Put the export and the join in the instance's observations directory,
`instances/<name>/digital_twin/observations/`
(`ArtifactLayout(...).observations`):

```text
instances/<name>/digital_twin/observations/
  ami_export.csv          # timestamp, entity_id, quantity, value
  entity_join.csv         # entity_id, bus_id
```

`resolve_observation_publication` scans that directory. A file whose stem is
`entity_join` is the join. Every other `.csv` or `.parquet` is a measurement
export.

Keep your exports out of version control. The measurements belong to whoever
operates the observed system, and no instance in this repository carries any.

## Check It Worked

- The ingest prints `measured` for each observation and for the publication,
  as in the output above.
- Regenerate the catalog as [Open The Dashboard](dashboard.md) describes. Its
  `observation` block reads `measured` only when both the export and the join
  are present. Exports without a join are reported as incomplete, with the
  remedy.

## Worked Example: `measured_shadow_feeder`

The `measured_shadow_feeder` study runs this whole path as a workflow: one
measured week of per-home consumption, fed into a small feeder, solved, and
compared with the same feeder driven by the synthetic load generator.

| Stage | The step of this guide it shows |
| --- | --- |
| `build_semantic_graph` | Declares one usage point per home, so the graph carries the `metering` capability. |
| `prepare_measurements` | Reads the record in its declared stored unit (`spec.inputs.measurements.storedUnit`) and converts it to MW. |
| `ingest_measured` | Reads the entity join off the graph and runs `read_measured_observations`. |
| `solve_measured` | Solves on the measured injections (simulated results) and writes the network's `current` snapshot. |
| `compare_peaks` | Reports the measured-versus-generated residual with its uncertainty. |

```bash
uv run gridalyn project run projects/measured_shadow_feeder
```

The measured record is private and cannot be redistributed, so this is an
operator-verified study. Without the export, the run uses a generated stand-in
record, labels every artifact *generated*, and states that the deployment is
not a shadow. The chain and its checks run the same way. The study writes into
its own `outputs/`, not into an instance. Its findings and limits are in
`projects/measured_shadow_feeder/README.md`.

Next: [Open The Dashboard](dashboard.md)
