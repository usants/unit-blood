# unit-blood

Pure (**Type O**, `caps: []`) native **[Blood](https://github.com/anomalyco/blood)** rewrite of the core **[Unit](https://github.com/samuelmtimbo/unit)** Multi-Input Multi-Output (MIMO) reactive finite-state-machine graph engine, with an offline interactive live-wire visualizer.

Built for local AI swarms, neural routing (`JSD` divergence + directional error vectors + exact associative lookup), and composable effect-polymorphic bridges (`Metal` / `C++` / `Python` hosts).

## Install (Blood Package)
```sh
blood pkg add github:usants/unit-blood@v0.1.0 --name unit_blood
blood pkg lock
```

Zero capabilities required (`caps: []` — Type O pure library).

## Features
- **Typed JSON Graph IR (`GraphSpec`):** `@derive(std.Json)` `.unit.json` schema with typed `Value` payloads (`Bool`, `Int`, `Float`, `Text`, `TensorVal`, `Error`), wires, and recursive nested `subgraphs`.
- **Static Graph Validator:** Rejects duplicate node IDs, unknown unit kinds, dangling wires, missing subgraphs, and cyclic subgraph nesting before execution.
- **Effect-Pure Core + Host Bridge Hook:**
  - `Runtime.run_pure()` requires **zero OS/process/network effects** — deterministic verification and testing.
  - `Runtime.run_with_exec(handler)` accepts a caller-supplied handler for `exec` nodes (`spinormetal`, `llama-cli`, Python `MACE`/`PySCF`, etc.) while keeping the core library `caps: []`.
- **Built-in MIMO Primitives:** `const`, `identity`, `add`, `mul`, `scale`, `clamp`, `gate`, `concat`, `softmax`, `dot`, `cosine_sim`, `jsd_gate` (Jensen-Shannon divergence + directional `delta_vec`), `yates_lookup` (exact associative memory with `hit`/`miss`/`val` ports), `subgraph`, and `exec`.
- **Live Error Wires & Step Budget:** Errors flow along wires as first-class `Value.Error` tokens without crashing the graph; cyclic feedback loops are bounded by `max_steps`.
- **Zero-Dependency Offline Graph Visualizer (`visualizer/index.html`):** Open directly in any browser (or drop any `.viz.json` encoded via `encode_viz_pretty`) to step through wire ticks, inspect live tensor/error payloads, drag nodes, and click subgraph nodes to zoom inside.

## Test & Check
```sh
blood test
blood check
```

## License
Original code in this repository is licensed under **MITNC-AO-1.0** (see [LICENSE](LICENSE)). Conceptually inspired by [samuelmtimbo/unit](https://github.com/samuelmtimbo/unit) (MIT License).
