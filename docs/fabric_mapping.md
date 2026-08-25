# Grail architecture bridge

`fabric.OpenEdgeDesign` is the target-owned boundary between OpenEdgeCGRA RTL and Grail. It verifies the checked-in `cgra_pkg.sv.tpl`/`datapath.sv` instruction ABI, emits `cgra-fabric/1`, strictly reads `cgra-mapping/1`, and writes the native files consumed by the existing loader:

- `cgra_imem.bit`: complete, NOP-filled row banks;
- `cgra_kmem.bit`: complete kernel-memory image;
- `openedge_manifest.json`: structural fingerprint, parameters, timing expansion, control flow, I/O, and relocation constraint.

Architecture facts and binary layouts remain here. Grail only schedules and routes the fabric that this repository publishes.

## HEEPsilon integration

Use the same generated-RTL parameters for fabric emission and lowering:

```python
from fabric import OpenEdgeDesign

design = OpenEdgeDesign(
    num_rows=4,
    num_columns=4,
    max_columns=4,
    instructions_per_pe=32,
    context_memory_depth=128,
    kernel_memory_depth=16,
    kernel_id=1,
    kernel_columns=(0, 1),
    kernel_start_address=0,
    pointer_increment=4,
)
design.write_fabric("build/openedge-fabric.json")
# Give build/openedge-fabric.json to Grail and receive cgra-mapping/1.
program = design.lower_mapping("build/openedge-mapping.json")
program.write_bitstreams("build")
```

The equivalent command-line phases are:

```console
python3 -m fabric --kernel-columns 0,1 --fabric-out build/openedge-fabric.json
python3 -m fabric --kernel-columns 0,1 --mapping build/openedge-mapping.json --output-dir build
```

Both phases reconstruct the same design and therefore the same structural fingerprint. A mapping with another fingerprint, context capacity, instance, template, or bind is rejected.

## Mapping contract

Mapping times are absolute completed-program-counter epochs. The native program counter pauses for target-owned multiplier and column-memory stalls; the manifest reports each epoch's minimum physical cycles. Memory requests use fixed ascending-row arbitration. Direct and indirect accesses remain distinct.
The advertised `context_count` is the largest complete program that fits both the per-PE instruction capacity and every contiguous kernel-column block: `min(instructions_per_pe, (context_memory_depth - kernel_start_address) // length(kernel_columns))`. A design with no complete epoch is rejected. All four registers share the RTL's single write port, so register-hold templates claim one common write-port resource in their write epoch.

Each fabric instance is one physical PE with stable ID `pe.<column>.<row>`. The same ID is a row-specific direct-I/O endpoint; the `mapping.io` direction distinguishes its input and output pointer use. Lowering requires an exact node/PE/time/direction match, so simultaneous same-direction accesses in one column retain their fixed row-priority meaning.

Every result-producing execution template declares `data_out` and `flag_out` at the same latency and explicitly emits `"coupledOutputs": [["data_out", "flag_out"]]`. Grail uses that wire field—not output cardinality—to bind a one-output DFG producer to both physical roots: ordinary consumers route its 32-bit data, while a `SELECT` predicate routes the same logical owner over the `{sign, zero}` flag torus. Templates without equivalent output aliases omit the field. Native `BZFA` selects the false arm when the predicate is zero and the true arm otherwise. `route_flag.<source>` decisions forward a predicate for additional torus hops by native `SADD`: the paired data source is forwarded unchanged and its `{sign, zero}` flags are regenerated at each hop.

Fabric template binds declare their origin explicitly. A DFG literal bind is:

```json
{"name": "immediate", "source": "node_literal"}
```

A DFG node-parameter bind is:

```json
{"name": "target", "source": "node_parameter", "parameter": "target"}
```

Every `cgra-mapping/1` decision requires a stable `node` ID. Execution decisions name the mapped DFG node; route and storage decisions name the logical source/value owner. Each declared bind is supplied as a canonical decimal string. Missing node identity, missing or extra binds, non-decimal values, and out-of-range values fail lowering. The native manifest preserves every node-qualified decision.
Arithmetic immediates are signed 13-bit values. Direct conditional and unconditional control targets are the RTL's raw unsigned 13-bit PC fields and must also fall within the advertised `context_count`.

Conditional branches, indirect jumps, backward edges, and termination must be represented by mapping decisions. Lowering never inserts recurrence branches or relaunch behavior. Unsupported DFG operations have no templates and fail placement.

`kernel_columns` must be unique and strictly ascending. HEEPsilon must launch the emitted kernel only when its base-column mask is free: the RTL synchronizer can rotate the mask, and a rotated placement would reorder the contiguous IMEM column blocks.
