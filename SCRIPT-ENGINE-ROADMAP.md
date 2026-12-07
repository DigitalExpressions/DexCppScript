# DexScript roadmap

## Task, planned features, and end goal

DexScript aims to be a fast C-based scripting engine that a native application can embed on Windows, Linux, and macOS. Scripts operate on large vertex, index, and mesh buffers through a portable C SDK. The engine compiles scripts to WebAssembly, runs them under Wasmtime, and exposes a small set of native geometry operations through registered imports.

The planned features are a freestanding C library, 128-bit SIMD for vector and matrix math, checked buffer views, and an opt-in dialect with RAII, class-like methods, vector operators, local type inference, and range-based loops. Register native functions for batch work and app-owned resources. Keep small math helpers inside the script module.

The release goal is a single script module format across all three operating systems. A user can compile a C script, transform an application-supplied mesh, and get validated results back. A rejected script or trapped invocation leaves the app running and its published scene state intact.

## Compiler and runtime choice

Use the **MiniCC wasm32 backend on a compiler branch that tracks original TinyCC**. MiniCC already emits freestanding Wasm modules with linear memory and named function imports. The pinned backend emits scalar code. This gives us a starting point for the module writer, control-flow lowering, and import ABI while we add SIMD and the scripting dialect. Keep the existing TinyCC x64 analysis for the native comparison path. [MiniCC backend design](https://github.com/Blosc/minicc/blob/ffbb8ebff5586b89f545826142a911a932b95315/wasm-specs.md) · [Native TinyCC SIMD analysis](SIMD-FEASIBILITY.md)

The first embedding should invoke the compiler inside a restricted worker and hand a `.wasm` file from its private scratch directory to Wasmtime. Add an in-memory compiler API only if build latency or deployment warrants it. The app builds natively on each platform and exposes the same versioned import signatures. Portable scripts can be reused across targets. Wasmtime's precompiled artifacts belong in a trusted, target-specific cache. [Wasmtime C API](https://docs.wasmtime.dev/c-api/index.html) · [Precompiled artifacts](https://docs.wasmtime.dev/examples-pre-compiling-wasm.html)

| Host | Initial release target | Platform acceptance |
| --- | --- | --- |
| Windows | x86-64, MSVC toolchain | Compile and run the SDK sample with the packaged worker. Verify AppContainer restrictions, Job Object limits, and restart after a worker crash. |
| Linux | x86-64, glibc | Compile and run the sample on a native Linux CI runner. Verify restricted mounts, disabled networking, syscall policy, and process limits. |
| macOS | Apple Silicon, Clang toolchain | Compile and run the sample with the signed worker. Verify App Sandbox permissions and the Hardened Runtime JIT entitlement in a packaged build. |
| Additional coverage | Intel macOS, Linux AArch64, and Windows ARM64 | Qualify these with native runners before declaring them release targets. Windows ARM64 has a lower Wasmtime support tier. |

[Wasmtime support tiers](https://docs.wasmtime.dev/stability-tiers.html) · [Windows AppContainer](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation) · [Linux syscall filtering](https://docs.kernel.org/userspace-api/seccomp_filter.html) · [macOS App Sandbox](https://developer.apple.com/documentation/xcode/configuring-the-macos-app-sandbox) · [macOS JIT entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.cs.allow-jit)

## Progress checklist

Checked items record completed work or verified observations. Feasibility probes need repeatable tests before they count toward release acceptance. For completed implementation items, record the PR or commit, platform, and test result next to the checkbox. Record a blocker and its next action on the same line.

### Slice 0 · Reproduce the baseline and integrate MiniCC

Create a compiler base with both histories intact and establish regression tests before changing the compiler.

- [x] Build canonical TinyCC `79ba9908` on Windows x64 and Linux x64 under WSL. Run an explicit SSE2 instruction in a native executable and through `tcc -run`.
- [x] Build MiniCC `ffbb8ebf` on Windows and run its Wasm output under Wasmtime. Verify ordinary geometry-style imports, 16-byte stack and global layout, scope cleanup, and a guest-linked `strlen`.
- [x] Verify the shared ancestor `4597a962`. At these pins TinyCC is 138 commits ahead on its side and MiniCC has 35 unique commits on its side.
- [x] Dry-run the initial Git merge in a temporary checkout. The five content conflicts are in `Makefile`, `lib/lib-arm64.c`, `lib/libtcc1.c`, `libtcc.h`, and `tcc.h`.
- [x] Create and publish `compiler-base`. Merge commit [`c32dfa40`](https://github.com/DigitalExpressions/DexScript/commit/c32dfa405a6bf640c847171ccd31dee1d5265a2d) has original TinyCC `79ba9908` and MiniCC `ffbb8ebf` as its two parents.
- [ ] Open a PR for compiler integration when there is a destination branch ready to receive it.
- [x] Add repeatable Windows, Linux, and macOS build jobs and run the upstream TinyCC and MiniCC Wasm regressions. See the platform results below.
- [ ] Confirm licensing and packaging notices for the shipped compiler, runtime, and SDK dependencies.
- [x] **Exit test** · The merged compiler builds and runs the C-to-Wasm fixtures on Windows, Linux, and Intel macOS. The native TinyCC suite passes on all three operating systems, including Apple Silicon macOS.

#### Initial integration and regression results

The merge keeps TinyCC's current native target configuration, ARM cache-flush runtime, Windows fence helper, and libtcc API. It adds MiniCC's wasm32 target and its data-layout setter. The Windows batch build now includes the generated configuration directory for the host compiler and backtrace helper, and reports a support-object build failure immediately. The CMake matrix runs the native libtcc suite and all 12 MiniCC Wasm checks, covering eleven runnable modules and one import-emission check.

| Check | Result |
| --- | --- |
| Linux x86-64, Ubuntu under WSL | Passed `make test -k` with GCC 11.4 and Node 24.16.0 after building `tcc`, `libtcc1.a`, and `wasm32-tcc`. The Make test run included all 11 Wasm execution fixtures. |
| Windows x86-64, local CMake/MSVC | Passed 22 of 22 CTest checks. The Windows batch build produced its backtrace helper and ran the Fibonacci sample both through `tcc -run` and as a linked executable. |
| Wasmtime 48.0.11 on Windows and Linux x86-64 | All 11 runnable modules produced by the Windows build matched their expected results on both hosts. |
| GitHub Actions on Windows x86-64, Linux x86-64, and Intel macOS | The upstream native suite passed on all three. CTest passed 22 checks on Windows and 23 each on Linux and Intel macOS, including all 12 Wasm checks on each. [Native results](https://github.com/DigitalExpressions/DexScript/actions/runs/47929683760) · [CMake and Wasm results](https://github.com/DigitalExpressions/DexScript/actions/runs/47929683686) |
| GitHub Actions on Apple Silicon macOS | The native TinyCC suite passed on `1c48fb2e`. The later compiler changes are specific to the Windows batch build. The Apple Silicon CMake/Wasm job was cancelled. [Native job](https://github.com/DigitalExpressions/DexScript/actions/runs/47929090124/job/147012354166) · [CMake and Wasm job](https://github.com/DigitalExpressions/DexScript/actions/runs/47929683686/job/147014458449) |

### Slice 1 · Ship one scalar geometry operation end to end

Prove that the app can compile, call, and retrieve results from a script before adding language extensions or SIMD.

- [ ] Add a host C API for compile diagnostics, module instantiation, one script entry point, typed input/output buffers, and runtime errors. Keep the SDK and embedding code separate from compiler sources so upstream merges touch fewer files.
- [ ] Version the import ABI. Start with fixed-width scalar arguments, offsets/counts for guest data, and opaque handles for host data. Define byte layout, stride, matrix order, types, return codes, and aliasing rules.
- [ ] Register a read-only mesh query and one batch geometry function. Use MiniCC's existing `env` import namespace with versioned symbol names initially.
- [ ] Compile one scalar vertex transform and compare its output with a native reference. Test both a guest-owned buffer, which a synchronous callback can access through a scoped view, and an app-owned buffer addressed by handle.
- [ ] **Exit test** · The same Wasm artifact transforms a fixture mesh correctly on Windows, Linux, and macOS. Compiling its C source also works independently on each platform.

### Slice 2 · Establish the security boundary

Qualify untrusted compilation and execution before exposing the engine to user scripts.

- [ ] Run the compiler and Wasmtime in restricted workers. Supply a fixed compiler invocation, read-only SDK headers, and private scratch space. Restrict filesystem and network access at the OS level. Use an allowlisted IPC protocol that passes only the buffers and capabilities needed for the invocation.
- [ ] Instantiate Wasm with a geometry-only import allowlist and WASI disabled. Set per-invocation execution, memory, and log limits. Bound native callback work separately because Wasm interruption applies to guest execution.
- [ ] Validate every imported handle's owner, generation, permissions, and layout. Check offsets, counts, strides, and arithmetic overflow before touching either guest or native buffers. Scope borrows so they cannot survive a call that can grow Wasm memory, reenter the guest, or invalidate the host buffer.
- [ ] Stage geometry updates and commit only validated output from a successful call. Reclaim invocation-owned handles after a trap, timeout, or worker exit. Accept only trusted internally generated precompiled artifacts.
- [ ] **Exit test** · Regression cases reject an unauthorized import and an invalid or expired handle. A failed compilation, invalid access, runaway loop, or worker crash leaves the app responsive and its published mesh unchanged. Run the tests on each OS at the permissions used by the package.

### Slice 3 · Add a small freestanding C library

Make ordinary C code comfortable to write while preserving the geometry-only permission model.

- [ ] Ship SDK headers for basic types, memory and strings, and scalar math. Implement `memset`, `memcpy`, `memmove`, and `strlen` inside the guest, including routines that MiniCC emits for initialization or copies.
- [ ] Add the math functions used by the sample scripts and guest-local allocation with a capped heap and alignment suitable for vectors. Specify failure and initialization semantics.
- [ ] Provide bounded application logging with a fixed-signature import. Treat variadic formatting such as `printf` as a later compiler and library milestone.
- [ ] **Exit test** · A sample uses the SDK's strings, math, and allocation without system imports. Its only host calls are explicitly documented geometry and logging operations. [MiniCC variadic call check](https://github.com/Blosc/minicc/blob/ffbb8ebff5586b89f545826142a911a932b95315/wasm-gen.c#L564)

### Slice 4 · Emit Wasm SIMD and benchmark realistic buffers

Run the math in packed native registers through Wasmtime while keeping the public buffer ABI portable.

- [ ] Add an internal 128-bit value representation and lower loads, stores, splat, add, subtract, and multiply to `v128` and `f32x4` operations. Verify full-width values through locals, assignments, and calls before adding shuffle, reduction, and division.
- [ ] Implement the shared `vec3`, `vec4`, `dot`, `cross`, and `mat4` operations with a scalar reference. Keep 16-byte layout for `vec4`. Load and store exactly three floats for packed `vec3` unless the layout explicitly includes padding. Verify tail handling, lane order, floating-point tolerance, alignment, and permitted aliasing.
- [ ] Compile a matching Wasm SIMD control with Clang. Compare MiniCC-generated Wasm and native x64 SSE with equivalent arithmetic, buffer layouts, and checks. Add an AArch64 NEON comparison on an Apple Silicon runner. Keep wider native SIMD as a separate performance reference.
- [ ] Record C-to-Wasm compile time, Wasmtime compilation, warmed execution, host callback costs, and input/output transfers separately. Test one call per item, a batched native import, and a Wasm loop over resident data. The working target is within 20% of equivalent native SSE time for the warmed, resident 4×4 vertex transform. Treat it as a benchmark target until measured.
- [ ] **Exit test** · Validate the module, inspect the packed Wasm instructions, and match the scalar reference on all supported hosts. Publish timing and instruction evidence, including the native baseline and data sizes. [WebAssembly SIMD](https://emscripten.org/docs/porting/simd.html) · [Wasmtime disassembly tools](https://docs.wasmtime.dev/cli-options.html#explore)

### Slice 5 · Enforce checked buffer views and add range loops

Protect individual geometry buffers inside linear memory and make safe iteration the default in the script dialect.

- [ ] Add an opt-in parser mode. Introduce typed read-only and writable views, scoped references, and range-based `for`. Preserve existing C behavior when the scripting mode is off.
- [ ] Give each checked view a known element count and lifetime. Keep import-side validation independent of the script compiler. Diagnose unchecked dereference, pointer forgery, view escape, or other operations that would override the checked-view guarantees in this mode. Cover script-local checked arrays as part of the same access model.
- [ ] Lower range loops to counted loops that evaluate the view once. Check scalar indexes, the full byte width of SIMD accesses, and the final partial batch. After validating a stable contiguous range for a loop or bulk kernel, omit redundant per-lane checks only where the range remains provably valid.
- [ ] Define how the checked mode handles uninitialized reads, expired borrows, allocation reuse, and overlapping writable views. Use lifetime rules and initialization guarantees for the supported subset. Tie checked-mode guarantees to the approved compiler and SDK. Raw C and externally compiled modules get Wasm linear-memory isolation and the same host API checks.
- [ ] **Exit test** · The checked mode diagnoses or traps invalid accesses before effects reach published geometry. Include a negative index, an expired view, a count multiplication overflow, and a SIMD load that would cross the end of a packed `vec3` buffer. [Checked C bounds-safe interfaces](https://github.com/checkedc/checkedc/wiki/Bounds-safe-interfaces)

### Slice 6 · Add RAII and class-like syntax

Make temporary mesh resources follow lexical scope while keeping the data layout and host API simple.

- [ ] Add constructor syntax for stack-local objects, direct methods, and destructor registration after successful initialization. Lower to ordinary functions and reuse TinyCC's scope-cleanup machinery. Specify constructor failure and partial initialization cleanup.
- [ ] Define ownership separately from the value types. Make owning mesh and scratch-buffer types non-copyable initially. Borrow through views and make transfers explicit. Keep vector values copyable.
- [ ] Run destructors once in reverse construction order on ordinary exits. Cover nested scopes, fallthrough, `return`, `break`, `continue`, and jumps out of scope, and reject jumps that bypass required initialization. The host still releases tracked resources when guest execution traps or the worker exits.
- [ ] Add local `auto`, then exact-type vector operator overloads. Start with `+`, `-`, unary `-`, scalar `*` and `/`, and compound assignment. Keep named `dot` and `cross`. Add qualified names such as `geom::Mesh` when needed to organize the SDK.
- [ ] **Exit test** · A script constructs scratch storage, uses a range loop with `vec3` operators, and returns early or publishes a transformed mesh. Check ordinary exits, failed construction, rejected copies, and trap-time host recovery. Inspect emitted Wasm to confirm small vector operations stay inside the guest. [TinyCC scope cleanup](https://github.com/TinyCC/tinycc/blob/79ba990875c3c316f8cd06672896063e38f40887/tccgen.c#L7077)

### Slice 7 · Package and qualify the engine

Turn the compiler and runtime into a testable SDK that a native app can ship.

- [ ] Package the compiler worker, Wasmtime worker or runtime, SDK headers, examples, and diagnostics API. Pin tools and document build, distribution, and supported-platform requirements. Test the actual signed macOS worker configuration, including JIT and IPC.
- [ ] Add a host sample with compile, run, cancel, and worker restart. Publish the compatible script/host ABI versions and report missing imports or unsupported language features clearly.
- [ ] Run the same script corpus in CI on all three release targets. Cover native regressions, Wasm validation, language diagnostics, boundary tests, identical test inputs, and SIMD performance comparisons. Keep a fixed fixture and stable benchmark runners for trend comparisons.
- [ ] **Exit test** · A packaged host app on each platform can compile and run the same script source, load the same portable module, recover from an invalid script, and return a verified geometry result.

### Follow-up · Native TinyCC SIMD where it earns its cost

The host can already call native geometry kernels built with its normal compiler. Keep a native TinyCC workstream available for trusted workloads if the benchmark justifies owning another compiler backend.

- [ ] Prototype x64 `_mm_loadu_si128`, `_mm_add_epi32`, and `_mm_storeu_si128` with full-width XMM spill and reload. Add float vectors and baseline SSE2, then opt-in SSE3 operations such as `_mm_hadd_ps`.
- [ ] Add AArch64 NEON equivalents behind the same private vector API. Keep scalar or pointer-based external interfaces so vector-by-value ABIs remain a separate milestone.
- [ ] Benchmark the native path against the shipped Wasm engine with the same data and safety assumptions. Keep untrusted scripts on the sandboxed Wasm path.

## Keeping up with original TinyCC

Use three remotes and two integration branches. This keeps update conflicts visible and the engine's active branch reviewable.

| Name | Role |
| --- | --- |
| `origin` | Project fork at [DigitalExpressions/DexScript](https://github.com/DigitalExpressions/DexScript) |
| `upstream` | [Canonical TinyCC](https://repo.or.cz/w/tinycc.git), tracking `mob` |
| `minicc` | [Blosc MiniCC](https://github.com/Blosc/minicc), tracking `main` |
| `compiler-base` | Both compiler histories plus the integration fixes needed to build and test them |
| `script-engine` | Compiler base plus the scripting dialect, SDK, host integration, and tests |

- [ ] Keep the existing `x64-simd` branch as the native baseline. Create the proposed branches separately and retain both parents in the first compiler merge so future merges can use Git ancestry.
- [ ] Record the source pins and build-tool versions in a tracked provenance file. Keep changes to shared compiler files focused. Place new SDK and runtime code in their own directories, and upstream general fixes when they fit the parent project.
- [ ] Review upstream monthly and when a relevant compiler or runtime fix lands. Fetch both remotes. From `compiler-base`, create a sync branch and merge a reviewed `upstream/mob` revision. Review MiniCC changes separately and merge a useful series or pick isolated fixes with provenance.
- [ ] Run native and Wasm compiler tests on the candidate. Integrate it into a trial branch against `script-engine`, then run cross-platform, SDK, security, and performance tests. Advance the shared branches through review after both sets pass.
- [ ] Keep a known-good compiler pin and build artifact for rollback. Log merge conflicts, changed behavior, and benchmark deltas in each sync PR.

The first merge dry-run is a risk estimate. Shared ancestry makes periodic updates practical, while the five observed conflicts show why the compiler integration needs its own review and test gate.
