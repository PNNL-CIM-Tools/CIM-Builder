# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

CIM-Builder is a Python library (PNNL, Grid Atlas / MAPLE LEAF projects) for constructing CIM
(Common Information Model) power system models **from scratch**, with no source file to start from
(unlike OpenDSS/PSSE/GIS-based tooling). The package `cimbuilder` has:

- `object_builder/` — one builder class per CIM class, all following `ObjectBuilder` in
  `cimbuilder/object_builder/object_builder.py` (see "The ObjectBuilder pattern" below).
- `substation_builder/` — composite node-breaker layout builders (single bus, sectionalized bus, main and
  transfer, double bus single breaker, ring bus, breaker-and-a-half): a `SubstationBuilder` base (subclass
  of the container `SubstationBuilder`) with `add_voltage_level`/`add_bay`, and one subclass per layout with
  `add_buses(voltage_level)` / `add_branch(voltage_level, *, ..., node)` built entirely from the
  switch/topology object builders.
- `feeder_builder/aggregate_feeder.py` — `new_aggregate_feeder`, a whole feeder as one aggregate load,
  aggregate DER and head measurements, for transmission models.
- `network.py` — `new_feeder_model`, the empty cim18v17 `FeederModel` every model starts from (it sets the
  process-wide CIM profile and model scope, so call it before creating any object), and `rehash_mrid`.
- `core/` — small shared helpers (`sort_terminals`, `tap_steps`).

Downstream, the CIMHub importers (`~/CIMHub`, e.g. `cimhub_gdm`) build models with `cimbuilder.network`,
`cimbuilder.object_builder` and `cimbuilder.object_builder.schedule`, so treat those as public API.

## Dependencies — sibling repos

This package depends on three PNNL sibling repos, published to PyPI as pre-releases and pinned in
`uv.lock` (there is no `[tool.uv.sources]`; CI and `release.yml` resolve with `--no-sources`). Their
checkouts sit next to this repo (`/home/ande188/CIM-Tables`, `/home/ande188/CIM-Profiles`,
`/home/ande188/CIM-Graph`):

- **`cim-profiles`** (`cimprofiles`) — generated CIM18v17 profile submodules, each representing one *facet*
  of a CIM class's data (see "Profile parts" below).
- **`cim-tables`** (`cimtables`) — the write/validation helpers builders call into: `graph_write`,
  `connectivity`, `binder`, `units` (`Qty`). This is where unit conversion and FK/association resolution
  actually happen.
- **`cim-graph`** (`cimgraph`) — the underlying graph model (`GraphModel`, `FeederModel`,
  `NodeBreakerModel`, database connections like `XMLFile`).

When something looks missing or oddly behaved in a builder (e.g. a `set_attr`/`set_assc_from_mrid`
call), read the installed `cimtables` source (`.venv/lib/python3.*/site-packages/cimtables/`) rather than
guessing. To try an unreleased change in a sibling repo, install its checkout editable into a scratch venv
(`uv venv /tmp/x && uv pip install --python /tmp/x --prerelease allow -e . -e ~/CIM-Profiles pytest`)
instead of editing `pyproject.toml` or `uv.lock`.

## Commands

```bash
uv sync --group docs         # install deps; plain `uv sync` removes the docs group the notebooks need
uv run pytest                # run tests
uv run pytest tests/path/to/test_file.py::test_name   # run a single test
uv run mkdocs build --strict # build the docs site, as CI does
```

There is no lint/format config in this repo (no `ruff`/`black` config, no pytest.ini section) — match
surrounding file style.

`tests/` mirrors the package: `tests/object_builder/<category>/`, `tests/substation_builder/`,
`tests/feeder_builder/`, `tests/core/`. `tests/object_builder/conftest.py` sets the `CIMG_*` environment
variables and provides the `network`, `container` and `base_voltage` fixtures. IEEE 13 test feeders for the
substation tests are in `tests/test_models/`.

## Docs

The GitHub Pages site (`mkdocs.yml`, `docs/`) is MkDocs Material with mkdocs-jupyter; how it is built is
in `docs/developer/index.md`. The notebooks are stored with their outputs and the build does not run them,
so after changing a notebook or the behaviour it shows, re-run it in place:

```bash
(cd docs/02_substation_builder && uv run jupyter nbconvert --to notebook --execute --inplace 2_*.ipynb)
(cd docs/03_object_builder && uv run jupyter nbconvert --to notebook --execute --inplace 3_*.ipynb)
```

- Keep notebook code lines to about 86 characters (`ruff format --line-length 86`); longer lines are clipped
  on the site.
- In notebook Markdown cells, mkdocs-jupyter double-escapes mermaid arrows (`-->`), so connect nodes with
  `---` there. Arrows work in the `.md` pages.

## Architecture: the ObjectBuilder pattern

Every concrete builder lives under `cimbuilder/object_builder/<category>/` (e.g. `shunt/`, `switch/`,
`transformer/`, `line/`, `load/`, `generator/`, `inverter/`, `measurement/`, `protection/`, `limit/`,
`topology/`, `container/`, `control/`, `schedule/`, `source/`) and subclasses `ObjectBuilder`:

```python
class ObjectBuilder(ABC):
    cim_class_name: str   # e.g. "LinearShuntCompensator" — resolved off network.cim at runtime

    def __init__(self, network: GraphModel, container: CN.EquipmentContainer):
        ...

    def create(self, *, mRID=None, name=None, identifier=None, description=None) -> object:
        """Instantiates cim_class_name and adds it to network.graph."""

    def from_table(self, row: object) -> object:
        """DSL/bulk entry point: binds a validated `<Class>Row` dataclass via cimtables.binder.bind_row."""
```

Each concrete builder (e.g. `LinearShuntCompensatorBuilder` in
`cimbuilder/object_builder/shunt/linear_shunt_compensator.py`) adds a fixed sequence of `add_*` methods
on top of `create()`, each targeting a different **profile part**:

- `add_connectivity` — terminals, `EquipmentContainer`, `BaseVoltage`, phase children (profile part `CN`
  = `connectivity_unbalanced`). Builders for devices with terminals call
  `cimtables.connectivity.add_connectivity(...)` to create `Terminal`s and
  `cimtables.connectivity.add_phase_children(...)` for per-phase sub-objects.
- `add_electrical` — steady-state electrical parameters (profile part `EL_BAL` =
  `electrical_balanced`, or `EL_UNBAL` for unbalanced).
- `add_short_circuit` — zero-sequence / fault parameters (profile part `SC` = `short_circuit`).
- `add_ssh` — real-time/basecase state like `sections`, `inService` (profile part `SSH` =
  `steady_state_hypothesis`).
- Other parts seen across builders: `TP` (`topology`), `LIM` (`operational_limit`), `CONST`/`CONSTR`
  (`construction`), `AD` (`asset_deployment`), `AI` (`asset_info`, wire/cable catalog data),
  `RC` (`regulating_control`, controls and tap changer settings).

A builder method takes the already-`create()`'d CIM object plus keyword-only params, writes into one
profile part per call via `cimtables.graph_write.set_attr(...)` (scalar attrs, with automatic unit
handling for `Qty`/`float` and `system_base=self.network.base_power` for per-unit fields) and
`cimtables.graph_write.set_assc_from_mrid(...)` (associations resolved by mRID string against
`self.network`), and returns the mutated object (plus any created `Terminal`/phase objects as a tuple).
Builders never instantiate CIM classes directly except in `create()` — all profile-part classes are
looked up off the already-created object's type at the respective profile-part level.

- `set_attr` looks up the object's **concrete** class name in the part module, then the field on that
  class, and raises `ValueError` if either is missing. An abstract parent in the part (e.g.
  `PhaseTapChanger`) does not cover its subclasses. When a field is in the merged `cim18v17` profile but not
  in the part a builder writes, find which part carries it before working around it; a genuine gap is
  fixed in CIM-Profiles, not here.
- `set_attr` rejects strings for enum fields: convert with `self._enum("KindName", value)` (None stays
  None), as the builders' enum keywords do.

**When adding a new builder**, follow the shape of an existing one in the same category
(`cimbuilder/object_builder/shunt/linear_shunt_compensator.py` is a good four-method reference covering
connectivity + electrical + short-circuit + ssh). Keep one `add_*` method per profile part; don't merge
unrelated profile parts into a single method. Export it from its category `__init__.py` and from
`cimbuilder/object_builder/__init__.py`, add tests under `tests/object_builder/<category>/`, and show it in
the object builder docs page for its kind of equipment.

## Units

See the global units guidance for `CIMUnit`/`Qty` conventions (import source units, export with `.to()`,
never hand-multiply by powers of ten). In this repo that machinery is invoked through
`cimtables.graph_write.set_attr(..., system_base=...)` rather than called directly by builders.
