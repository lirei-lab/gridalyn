# Conventions

This page is for a contributor adding or renaming code in gridalyn. It gives
the rules for names, style, imports and error messages, and what holds each
one.

## Function Names

A name that does not say what a call does sends the reader into the source.
So every public helper starts with a verb prefix from the table below. Pick
the prefix that matches the behaviour; do not invent one.

`tools/verb_prefixes.py` reads the prefixes out of this page, AST-scans every
public module-level function under `gridalyn/`, and reports the compliance
rate. Run it before adding a verb:

```bash
python tools/verb_prefixes.py          # report
python tools/verb_prefixes.py --check  # fail if an undocumented verb is established
```

`tests/test_verb_prefix_conventions.py` enforces the table both ways: it fails
when an undocumented prefix becomes established (`ESTABLISHED` in
`tools/verb_prefixes.py`), and when a documented prefix is used by nothing.
The tool reads each table by the heading above it, so keep a prefix under its
own section.

| Prefix | Rule | Example |
| --- | --- | --- |
| `load_*` | Read a contract or file into a **typed** object. No side effects. | `load_radial_feeder_spec` |
| `read_*` | Read a file into a plain dict or DataFrame. | `read_json_report` |
| `build_*` | Construct an object from inputs in hand. Deterministic; writes no files. | `build_report` |
| `generate_*` | Synthesize data from a seed and a model; the seed is part of the contract. | `generate_residential_load_profiles` |
| `run_*` | Execute the mechanism, with side effects. | `run_workflow` |
| `plan_*` | Return what a later call would do, without doing it. | `plan_stages` |
| `apply_*` | Transform a structure by a stated rule and return it. | `apply_locational_selections` |
| `prepare_*` | Create the workspace, cache or directory a later call writes into. | `prepare_project_workspace` |
| `write_*` | Emit an artifact to **disk**. | `write_report` |
| `emit_*` | Produce records **in memory** for a downstream consumer. | `emit_scenarios` |
| `summarize_*` | Reduce a structure to the payload a report carries. | `summarize_network_constraints` |
| `describe_*` | Return a component's id, capability and stated bounds. | `describe_surrogate` |
| `validate_*` / `verify_*` | Check a contract or result and return findings. | `validate_project` |
| `measure_*` | Quantify a property and return the number with its bound. | `measure_error_bound` |
| `register_*` | Add an entry to a process-level registry. | `register_extension` |
| `resolve_*` | Turn an id into the thing it names, raising when it does not resolve. | `resolve_powerflow_backend` |
| `default_*` | Return the conventional default instance for a role. | `default_surrogate_registry` |
| `select_*` | Choose from candidates already in hand. | `select_peak_load_day` |
| `find_*` | Search the filesystem or graph for something not located in advance. | `find_project_root` |
| `list_*` | Enumerate what is available, without resolving it. | `list_installed_extensions` |
| `query_*` | Ask a store the caller holds a read-only question. | `query_providers_for_constraint` |
| `parse_*` | Turn text or argv into structured values. No IO. | `parse_args` |

## Prefixes That Are Not Helpers

These carry no verb contract and are excluded from the compliance measurement.

| Prefix | What it is |
| --- | --- |
| `main` | A CLI entry point in `gridalyn/interfaces/cli/`. |
| `parse_args` | argparse's companion to `main`. |
| `handle_*` | A CLI subcommand handler. Do not use it outside `gridalyn/interfaces/cli/`. |

Four families lead with a domain noun. Extend one only inside its own
module, and do not start another.

| Family | Where | Example |
| --- | --- | --- |
| `project_*` | `gridalyn/projects/api.py`, `loader.py`, `scripting.py` | `project_verify` |
| `model_*` | `gridalyn/twin/adapters/authority.py` | `model_profile` |
| `scenario_*` | `gridalyn/simulation` scenario helpers | `scenario_frame` |
| `workspace_*` | `gridalyn/foundation/platform/workspace.py` | `workspace_from_path` |

## Prefixes Deliberately Not Wanted

Do not use these in new code. Where one still appears, rename it when you are
already changing that file.

| Prefix | Why not | Use instead |
| --- | --- | --- |
| `get_*` | Says nothing about cost or side effects. | `load_*`, `read_*`, `resolve_*` or `find_*` |
| `make_*` | Hides deterministic construction versus seeded synthesis. | `build_*` or `generate_*` |
| `calculate_*` / `compute_*` | Two spellings of one vague idea. | `measure_*` or `build_*` |
| `process_*` / `do_*` | Contentless. | The verb for what is done |

## Workflow Stage Ids

A workflow read top to bottom should state what a study does. So a stage `id`
in `workflow.yaml` takes a prefix too, in this order:

| Prefix | Meaning | Example |
| --- | --- | --- |
| `prepare_*` | Create the workspace later stages write into. | `prepare_workspace` |
| `build_*` | Construct the model the study runs on. | `build_synthetic_feeder` |
| `generate_*` | Produce input data the study consumes. | `generate_operational_scenarios` |
| `run_*` | Execute the study's mechanism. | `run_minimal_powerflow` |
| `analyze_*` | Derive a result from a `run_*` stage. | `analyze_congestion_risk` |
| `train_*` | Fit a model the study then evaluates. | `train_rl_voltage_agent` |
| `validate_*` | Check the study's own output. | `validate_project_outputs` |
| `export_*` | Publish a result outward, typically to the twin. | `export_twin_network_model` |

Review holds this rule; no test checks stage ids. Existing deviations stay
until someone changes that study for another reason, because each id names a
module or script that other files reference:

- `admm_thermal_consensus` (`make_figures` and others): the cached
  `imputer.pkl` carries the module path, and the study's README records the
  decision to keep it.
- `ev_hosting_flex` (`compute_congestion_annual` and others): the study's
  tests, the report-contract classifier and other docs name these modules.
- `measured_shadow_feeder` (`ingest_measured` and others): each id matches its
  script.

## Code Style

pre-commit runs the formatters and linters on every commit; the CI gate is in
[Development Workflow](development-workflow.md#what-ci-checks-on-your-pull-request).

- **Formatting.** `black` and `isort --profile black` at line length 88;
  `flake8` with `flake8-bugbear` and `flake8-docstrings`, configured in
  `.flake8`.
- **Docstrings** follow the Google convention.
- **Type hints.** Annotate every parameter and return, including `-> None`.
  Use PEP 604 unions, built-in generics and `Literal`.
- **Module header.** `from __future__ import annotations`.
- **Imports.** Standard library, third-party, then `gridalyn.*`. Import a heavy
  or optional dependency inside the function that needs it.
- **YAML keys are camelCase.** The typed loaders in
  `gridalyn/projects/model_inputs.py` map them to snake_case; a stage script
  never reads the raw YAML dictionary.
- **Diagnostics go to stderr.** Library code does not configure logging.

## Lazy Exports

An install without an optional extra must still import every `gridalyn`
sub-package. So no sub-package import may put a truly optional dependency in
`sys.modules`: those are the modules in `OPTIONAL_CAPABILITY_MODULES`
(`gridalyn/foundation/platform/capabilities.py`) that `pyproject.toml` does not
list as base dependencies (`pandapower` and `lightgbm` are base
dependencies and always import).

The usual means is a `_LAZY_EXPORTS` map and a module-level `__getattr__`, as
in `gridalyn/simulation/environments/__init__.py`, abridged here:

```python
"""Reusable simulation environments for optimization and control projects."""

from __future__ import annotations

from importlib import import_module
from typing import Any

_LAZY_EXPORTS: dict[str, tuple[str, str]] = {
    "VoltageControlEnvironment": (
        "gridalyn.simulation.environments.voltage_control",
        "VoltageControlEnvironment",
    ),
}

__all__ = sorted(_LAZY_EXPORTS)


def __getattr__(name: str) -> Any:
    """Lazily resolve an environment symbol from its implementation module."""
    if name in _LAZY_EXPORTS:
        module_name, attr_name = _LAZY_EXPORTS[name]
        value = getattr(import_module(module_name), attr_name)
        globals()[name] = value
        return value
    raise AttributeError(
        f"module 'gridalyn.simulation.environments' has no attribute {name!r}"
    )
```

Annotate `__getattr__` as `-> Any`: `-> object` turns every lazily resolved
name into `object` for mypy.

Add a map only when a package needs one, not as a style sweep. Where an
optional dependency is needed at run time, call
`require_capabilities(..., context=...)` first; it raises
`MissingCapabilityError`. Never degrade silently in a bare
`try`/`except ImportError`.

`tests/test_import_hygiene.py` enforces the rule: it imports every sub-package
in its own subprocess and names each offender as `<package> -> <module>`.

## Error Messages

A bare `KeyError: 'seed'` says neither where it failed nor how to fix it. So
an error names **where** it happened and **what would fix it**:

| Shape | Example in the source |
| --- | --- |
| Locate by file, then contract path | `f"{project.path}: spec.inputs.{key} not found ..."` in `gridalyn/projects/model_inputs.py` |
| Enumerate what is there | `(present fields: ...)` |
| Name the supported set | `has unsupported keys: ... (supported: ...)` |
| Enumerate the valid set | `f"unknown capability {capability!r} (known: {known})"` in `gridalyn/foundation/platform/capabilities.py` |
| Name the wrong type, not the value | `f"... must be a mapping, found {type(value).__name__}"` |
| State the remedy | `run the script from a project workspace or pass root=<project-dir>` |
| Leave a durable trace | the runner marks the stage `failed` with its exit code, then prints `Inspect the run manifest: <path>` |

Use `ValueError` for contract violations, `FileNotFoundError` for missing
paths, `KeyError` only for an unknown lookup key, and `MissingCapabilityError`
for a missing optional dependency. Do not invent per-module exception types
for input validation.

Next: [Architecture Rules](architecture-rules.md)
