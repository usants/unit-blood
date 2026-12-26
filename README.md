# unit-blood

Native **[Blood](https://github.com/anomalyco/blood)** rewrite of the core **[Unit](https://github.com/samuelmtimbo/unit)** Multi-Input Multi-Output (MIMO) reactive finite-state-machine graph engine, with an offline interactive live-wire visualizer.

Built for local AI swarms, neural routing (`JSD` divergence + directional error vectors + exact associative lookup), and typed-effect native bridges (`Metal` / `C++` / `Python` processes).

## Features
- **Typed JSON Graph IR (`GraphSpec`):** `@derive(std.Json)` `.unit.json` schema with typed `Value` payloads (`Bool`, `Int`, `Float`, `Text`, `TensorVal`, `Error`), wires, and recursive nested `subgraphs`.
- **Static Graph Validator:** Rejects duplicate node IDs, unknown unit kinds, dangling wires, missing subgraphs, and cyclic subgraph nesting before execution.
- **Effect-Separated Reactive Runtime:**
  - `Runtime.run_pure()` requires **zero OS/process/network effects** — pure deterministic verification and testing.
  - `Runtime.run_with_host()` opts into Blood's typed `needs { std.sys.Process }` effect exclusively for `exec` bridge nodes (`spinormetal`, `llama-cli`, Python `MACE`/`PySCF`, etc.).
- **Built-in MIMO Primitives:** `const`, `identity`, `add`, `mul`, `scale`, `clamp`, `gate`, `concat`, `softmax`, `dot`, `cosine_sim`, `jsd_gate` (Jensen-Shannon divergence + directional `delta_vec`), `yates_lookup` (exact associative memory with `hit`/`miss`/`val` ports), `subgraph`, and `exec`.
- **Live Error Wires & Step Budget:** Errors flow along wires as first-class `Value.Error` tokens without crashing the graph; cyclic feedback loops are bounded by `max_steps`.
- **Zero-Dependency Offline Graph Visualizer (`visualizer/index.html`):** Open directly in any browser (or drop any `.viz.json` from `./unit-blood viz`) to step through wire ticks, inspect live tensor/error payloads, drag nodes, and click subgraph nodes to zoom inside.

## Quick Start (Blood `0.0.24`)
```sh
blood test
blood check
blood build --dev unit_blood.main -o ./unit-blood

./unit-blood demo
./unit-blood emit-demo examples/pip_swarm.unit.json
./unit-blood validate examples/pip_swarm.unit.json
./unit-blood run examples/pip_swarm.unit.json
./unit-blood viz examples/pip_swarm.unit.json pip_swarm.viz.json
```

Then open `visualizer/index.html` in your browser and drag `pip_swarm.viz.json` onto the canvas (or explore the pre-loaded Pip Swarm and Error Wire demos).

## License
Original code in this repository is licensed under **MITNC-AO-1.0** (see [LICENSE](LICENSE)). Conceptually inspired by [samuelmtimbo/unit](https://github.com/samuelmtimbo/unit) (MIT License).
