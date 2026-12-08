# PipeLang

**PipeLang** is a statically scheduled, zero-allocation systems language built around Entity-Component-System (ECS) semantics, DMA-native memory layouts, and explicit execution graphs for hardware-software co-design.

---

## Why PipeLang?

Modern general-purpose software and hardware pays a massive performance tax in dynamic memory allocation, OS thread scheduling, pointer chasing, and cache-coherency traffic, due to abstraction layers and disjointed design. PipeLang eliminates that overhead by making data access patterns, memory layout, and task dependencies first-class language constructs:

* **Zero Runtime Allocation:** All entity pools, global instances, and working buffers are statically bounded and laid out at compile time.
* **DMA-Native Tiled Layouts (AoS / AoSoA):** Instead of scattering component arrays across memory (which causes pointer chasing and fragmented memory fetches), PipeLang packs entities into contiguous, vector-width tiles (Array of Structures of Arrays). This maximizes burst throughput into local core scratchpad memory while keeping fields aligned for single-instruction SIMD vector loads.
* **Compile-Time Data Hazard Prevention:** Explicit `read`, `write`, and `edit` component permissions allow the compiler to verify memory safety, skip unnecessary initial reads on `write`-only buffers, and generate conflict-free parallel schedules without runtime locks.
* **Whole-Tree Dependency Folding:** Conditional control flow (`Callback` / `hook`) folds all downstream data requirements into the parent task at compile time, enabling instant instruction-level context switches with persistent local state.
* **Hardware-Native Execution Graphs:** Pipelines compile directly into static dependency descriptors, allowing concurrent branches (`|`) to dispatch simultaneously across compute cores with deterministic execution bounds.

---

## Language Overview

A PipeLang program reads like a declarative architectural spec—defining data layouts, isolated transformation kernels, and a global execution topology:

### 1. Components, Entities & Instances
Define pure data fields and bind them into compile-time-bounded entity pools or global singleton instances:
```ppl
Component Position { x: f32; y: f32; };
Component Velocity { dx: f32; dy: f32; };

Entity Particle = { Position, Velocity };
Instance Particle particleSampler;
```
At compile time, `plumber` packs entity pools into contiguous, vector-aligned tiles sized to fit cleanly within fixed hardware transfer blocks.

### 2. Systems & Access Permissions
Systems act as data-parallel kernels over matching entities. Explicit access modifiers (`read`, `write`, `edit`) tell the compiler how data moves and enable hardware-level transfer optimizations:
```ppl
System integrate(edit Position, read Velocity) {
    let dt: f32 = 0.016;
    Position.x += Velocity.dx * dt;
    Position.y += Velocity.dy * dt;
    exit;
};
```
* **`read`:** Immutable access; safe for simultaneous multi-core consumption.
* **`write`:** Write-only access; allows the scheduler to bypass initial memory fetches before execution.
* **`edit`:** Full read-write access; exclusively locked for the duration of the task.

### 3. Callbacks, Hooks & Events
* **Callbacks & Hooks:** Isolate conditional execution paths without bloating hot vector loops. Invoking `hook` swaps the active instruction block while keeping local state and pre-validated scratchpad data live.
* **Events & Entrypoints:** External hardware or OS signals are matched against typed `Event` signatures (`Event<SystemMouseEvent>`) and injected into the task graph via `Entrypoint` handlers.

### 4. Pipelines
Define the global execution topology at the end of the file using sequential (`>>`) and concurrent (`|`) stages:
```ppl
Pipeline AI_update >> physics >> { animation | sound } >> render;
```
Branches joined with `|` share upstream dependency completion and are emitted as independent tasks that dispatch concurrently across free cores whenever their `write`/`edit` component sets do not collide.

---

## Compilation & Target Architecture

The `plumber` compiler translates `.ppl` source files into static memory maps and dependency graphs. It is designed to target:
1. **Custom Multi-Core Hardware Simulator:** A private, cycle-accurate C++ simulator modeling a deterministic hardware task scheduler, local instruction/data scratchpad hierarchy, burst DMA engine, and fixed-point vector execution units.
2. **Portable C / Reference IR (Planned):** A standalone backend for verifying semantics and benchmarking on standard desktop hardware.

---

## Project Status & Roadmap

* [x] Core language design (`Component`, `Entity`, `Instance`, `System`, `Callback`, `Event`, `Pipeline`)
* [ ] Cycle-accurate C++ multi-core scheduler and core architecture prototype
* [ ] Complete expression parser and AoSoA tiled memory allocator in `plumber`
* [ ] End-to-end v0.1 vertical slice (compiling a PipeLang simulation directly to custom simulator descriptors and machine code)
* [ ] Compile-time Worst-Case Execution Time (WCET) & scratchpad footprint analyzer
* [ ] Hardware RTL implementation in Verilog / FPGA bring-up

---

## License

Licensed under the **GNU General Public License v3.0**. Note: The underlying hardware simulator, ISA encoding, and microarchitectural scheduling implementation are maintained in a separate private repository.
