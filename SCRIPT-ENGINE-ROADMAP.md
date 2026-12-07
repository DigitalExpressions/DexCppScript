# DexCppScript roadmap

## Task, planned features, and end goal

DexCppScript is an embeddable scripting engine for geometry on Windows, Linux, and macOS. Authors write C++20 with a small SDK for vertex, index, and mesh buffers. Stock Clang and LLD produce portable WebAssembly, and Wasmtime runs it in isolation. Native applications expose selected geometry operations through a versioned import ABI.

The first release targets a freestanding guest library, checked buffer views, a shared DexGfxMath core with 128-bit SIMD, and C++ scope-based resource management. Scripts use ordinary C++ constructors, destructors, operators, `auto`, and range-based loops. Keep small math operations in the guest and use batch imports for work on app-owned geometry.

A packaged host should let authors edit a script, compile it locally, transform a supplied mesh, and publish validated results. A failed compilation, invalid result, trap, timeout, or worker crash leaves the host responsive and its published scene state intact.

## Active compiler and runtime

Use pinned **Clang + `wasm-ld` → freestanding wasm32 → Wasmtime with Cranelift**. The first guest profile targets `wasm32-unknown-unknown` with C++20, exceptions and RTTI disabled, and only the SDK and compiler helpers required by that profile. The compiler runs in a restricted subprocess with a fixed invocation, read-only SDK files, and private scratch space. A restricted execution worker runs the module with WASI disabled and exposes only the imports granted for that invocation. Keep any Wasmtime-precompiled artifacts in a trusted, target-specific cache. [Clang import attributes](https://clang.llvm.org/docs/AttributeReference.html#import-module) · [WebAssembly linker](https://lld.llvm.org/WebAssembly.html) · [Wasmtime C API](https://docs.wasmtime.dev/c-api/) · [Precompiled artifacts](https://docs.wasmtime.dev/examples-pre-compiling-wasm.html)

| Host | Initial release target | Platform acceptance |
| --- | --- | --- |
| Windows | x86-64 | Run the packaged worker on a clean host. Verify AppContainer restrictions, Job Object limits, and restart after a worker crash. |
| Linux | x86-64, glibc | Run the packaged worker on a clean host. Verify restricted mounts, disabled networking, syscall policy, and process limits. |
| macOS | Apple Silicon | Run the signed package. Verify App Sandbox permissions, the Hardened Runtime JIT entitlement, and worker IPC. |
| Additional coverage | Intel macOS, Linux AArch64, and Windows ARM64 | Qualify these with native runners before declaring them release targets. |

[Wasmtime support tiers](https://docs.wasmtime.dev/stability-tiers.html) · [Windows AppContainer](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation) · [Linux syscall filtering](https://docs.kernel.org/userspace-api/seccomp_filter.html) · [macOS App Sandbox](https://developer.apple.com/documentation/xcode/configuring-the-macos-app-sandbox) · [macOS JIT entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.cs.allow-jit)

## Active track progress

Checked items record completed work or verified observations. Record the platform and relevant test result next to each completed implementation item.

### Slice 0 · Qualify the Clang toolchain

- [x] Compile a freestanding C++20 probe with Clang 22.1.3 and LLD on Windows x64. Inspect the 521-byte module for packed `f32x4.mul` and verify in Node that a named host import resolves, normal return runs the destructor, and invalid input traps. This was a toolchain feasibility probe.
- [ ] Pin Clang, LLD, and Wasmtime for development. Record the compiler invocation, resource headers, compiler-generated helpers, and any linked guest libraries. Check that the module imports only explicitly declared SDK functions.
- [ ] Add a reproducible smoke test that builds a module and runs it through Wasmtime on all three release targets. Exercise a scalar entry point, one typed host import, SIMD, and compiler diagnostics.
- [ ] **Exit test** · A pinned local toolchain can compile and validate the sample on each target, and one built artifact runs correctly on all three Wasmtime hosts.

### Slice 1 · Ship one scalar geometry operation end to end

- [ ] Add a host C API for compilation diagnostics, module instantiation, one entry point, typed input and output buffers, and runtime errors. Keep the product SDK and embedding code independent of compiler internals.
- [ ] Define a versioned import namespace and a stable ABI for fixed-width scalars, guest offsets, counts and strides, opaque handles, and status codes. Specify byte layout, matrix order, and aliasing rules.
- [ ] Declare a read-only mesh query and one batch geometry function in a shared binding list using the declare-once style of the existing engine macros. Generate typed guest wrappers, registration entries, and host callback adapters from that list. Check the native signatures at build time and attach explicit permissions to each binding.
- [ ] Support a guest-owned buffer accessed through a scoped view and an app-owned buffer addressed by handle. Pass vector values as coordinates or explicit packed records at the ABI boundary. Construct native GfxMath types within the host callback.
- [ ] **Exit test** · A C++ script uses a typed mesh method and a batch operation, and its transformed vertices match a native reference on each release target.

### Slice 2 · Establish the security boundary

- [ ] Qualify the restricted compilation and execution workers. Supply only the toolchain, read-only SDK, private scratch space, and the IPC operations needed for the invocation. Restrict filesystem and network access at the OS level.
- [ ] Register only the Wasm imports that the script is granted. Set execution, memory, and logging limits and bound native callback work separately from guest interruption.
- [ ] Validate handle owner, generation, permissions, and layout. Check offsets, counts, strides, the full access size, arithmetic overflow, and aliasing before touching memory. Scope guest-memory borrows to the callback and end them before guest reentry or memory growth.
- [ ] Stage geometry updates and publish only validated output from a successful call. Reclaim invocation-owned resources after a trap, timeout, or worker exit. Accept only trusted internally generated precompiled artifacts.
- [ ] **Exit test** · Reject an unauthorized import, an invalid or expired handle, and an out-of-range buffer. Failed compilation, runaway execution, and a worker crash leave the host responsive and its published mesh intact. Run these checks with the packaged permissions on all three targets.

### Slice 3 · Add a small freestanding guest library

- [ ] Provide the SDK's basic types, memory and string functions, and scalar math. Link the memory routines and compiler helpers that Clang emits for initialization or copies.
- [ ] Add guest-local allocation with a capped heap and alignment suitable for vectors. Specify failure and initialization semantics.
- [ ] Provide bounded application logging through a fixed-signature import.
- [ ] **Exit test** · A sample uses strings, math, and allocation. Its Wasm import list contains only the documented geometry and logging operations it uses.

### Slice 4 · Port the DexGfxMath core and measure Wasm SIMD

- [ ] Extract the VCL-independent `vec3f`, `vec4f`, and `Matrix4f` core with scalar reference implementations. Preserve documented behavior for the script-facing operations and keep the existing matrix conventions. Limit SIMD values to 128 bits and keep the SIMD representation internal.
- [ ] Use Clang's `<wasm_simd128.h>` for hot vector and matrix kernels, including a four-vertex bulk transform. Keep packed XYZ at 12 bytes and read or write exactly the bytes available. Test full batches, tails of one to three vertices, lane order, alignment, permitted aliasing, and floating-point tolerance.
- [ ] Compare results with the existing DexGfxMath fixtures. Benchmark equivalent native x64 SSE and Apple Silicon NEON implementations using the same arithmetic, buffer layouts, and checks.
- [ ] Time C++-to-Wasm compilation, Wasmtime compilation, warmed execution, host calls, and buffer transfers separately. Compare one host call per vertex, one batch import, and a guest SIMD loop over resident data. The working target is within 20% of equivalent native SSE time for the warmed, resident 4×4 vertex transform.
- [ ] **Exit test** · The module contains the expected SIMD operations and matches the scalar reference on all supported hosts. Publish timings and data sizes. [Clang Wasm SIMD](https://emscripten.org/docs/porting/simd.html) · [Wasmtime disassembly tools](https://docs.wasmtime.dev/cli-options.html#explore)

### Slice 5 · Enforce checked buffer access

- [ ] Add read-only and writable SDK views with checked indexing, scoped lifetimes, and C++ range iteration. Check a complete contiguous range once per bulk operation when its bounds and lifetime remain valid.
- [ ] Specify the supported checked C++ subset. Enforce its rules with Clang-based validation or generated access checks. Cover unchecked dereferences and casts, uninitialized reads, expired borrows, allocation reuse, and overlapping writable views. Keep host import validation independent of the checks on script source.
- [ ] Document that linear-memory isolation applies to every accepted Wasm module. Per-object guarantees apply to operations covered by the enforced checked profile.
- [ ] **Exit test** · The checked profile rejects or traps attempts to bypass its access rules. Cover a negative index, an expired view, a count multiplication overflow, and a SIMD load that would cross the end of a packed `vec3f` buffer.

### Slice 6 · Use C++ RAII for script resources

- [ ] Add movable, non-copyable wrappers for owning mesh and scratch-buffer resources. Use checked factories for fallible acquisition, with explicit transfer and borrowed views. Keep math values copyable.
- [ ] Cover ordinary scope exits and failed initialization. Track resources independently in the host so a trap, timeout, or worker exit also releases them.
- [ ] **Exit test** · A script acquires scratch storage, uses range iteration and vector operators, then returns early or publishes geometry. Verify destructor order, rejected copies, and resource reclamation after a trap.

### Slice 7 · Package and qualify DexCppScript

- [ ] Package the compiler and execution workers, Wasmtime, and SDK. Measure the compressed package size and edit-to-run latency before deciding whether local compilation ships in the main installer or as an optional component. Verify the signed macOS package and dependencies on clean Windows, Linux, and macOS hosts.
- [ ] Record exact shipped versions and build settings. Include license texts and third-party notices for the compiler, runtime, math library, and guest libraries actually distributed. Set SDK terms that cover distribution of scripts compiled with its headers and helpers.
- [ ] Publish a host sample with compile, run, cancel, and worker restart. Document supported ABI versions. Run the same script corpus in CI for validation, diagnostics, sandbox boundaries, numerical results, and performance.
- [ ] **Exit test** · A packaged host on every release target compiles the same script source, loads the same portable module, recovers from an invalid script, and returns verified geometry using its bundled or app-installed tools.

## Alternate compiler track · TinyCC/MiniCC

This track is deferred. Its native and Wasm compiler work is recorded on [`compiler-base`](https://github.com/DigitalExpressions/DexCppScript/tree/compiler-base). If we revisit it, evaluate it against the same versioned Wasm ABI and script fixtures, especially compiler footprint and edit-to-run latency. Use its own integration branch for updates from canonical TinyCC and Blosc MiniCC, and rerun the native and Wasm regressions before adopting a new baseline. Review LGPL source and distribution obligations if a build enters the product package. [TinyCC upstream](https://repo.or.cz/w/tinycc.git) · [MiniCC upstream](https://github.com/Blosc/minicc) · [Native TinyCC SIMD feasibility](SIMD-FEASIBILITY.md)

### Completed baseline and regression results

The alternate compiler baseline established both histories and verified the merged native and Wasm builds.

- [x] Build canonical TinyCC `79ba9908` on Windows x64 and Linux x64 under WSL. Run an explicit SSE2 instruction in a native executable and through `tcc -run`.
- [x] Build MiniCC `ffbb8ebf` on Windows and run its Wasm output under Wasmtime. Verify ordinary geometry-style imports, 16-byte stack and global layout, scope cleanup, and a guest-linked `strlen`.
- [x] Verify the shared ancestor `4597a962`. At these pins TinyCC is 138 commits ahead on its side and MiniCC has 35 unique commits on its side.
- [x] Dry-run the initial Git merge in a temporary checkout. The five content conflicts are in `Makefile`, `lib/lib-arm64.c`, `lib/libtcc1.c`, `libtcc.h`, and `tcc.h`.
- [x] Create and publish `compiler-base`. Merge commit [`c32dfa40`](https://github.com/DigitalExpressions/DexCppScript/commit/c32dfa405a6bf640c847171ccd31dee1d5265a2d) has original TinyCC `79ba9908` and MiniCC `ffbb8ebf` as its two parents.
- [x] Add repeatable Windows, Linux, and macOS build jobs and run the upstream TinyCC and MiniCC Wasm regressions. See the platform results below.
- [x] **Alternate baseline exit test** · The merged compiler builds and runs the C-to-Wasm fixtures on Windows, Linux, and Intel macOS. The native TinyCC suite passes on all three operating systems, including Apple Silicon macOS.

#### Initial integration and regression results

The merge keeps TinyCC's current native target configuration, ARM cache-flush runtime, Windows fence helper, and libtcc API. It adds MiniCC's wasm32 target and its data-layout setter. The Windows batch build now includes the generated configuration directory for the host compiler and backtrace helper, and reports a support-object build failure immediately. The CMake matrix runs the native libtcc suite and all 12 MiniCC Wasm checks, covering eleven runnable modules and one import-emission check.

| Check | Result |
| --- | --- |
| Linux x86-64, Ubuntu under WSL | Passed `make test -k` with GCC 11.4 and Node 24.16.0 after building `tcc`, `libtcc1.a`, and `wasm32-tcc`. The Make test run included all 11 Wasm execution fixtures. |
| Windows x86-64, local CMake/MSVC | Passed 22 of 22 CTest checks. The Windows batch build produced its backtrace helper and ran the Fibonacci sample both through `tcc -run` and as a linked executable. |
| Wasmtime 48.0.11 on Windows and Linux x86-64 | All 11 runnable modules produced by the Windows build matched their expected results on both hosts. |
| GitHub Actions on Windows x86-64, Linux x86-64, and Intel macOS | The upstream native suite passed on all three. CTest passed 22 checks on Windows and 23 each on Linux and Intel macOS, including all 12 Wasm checks on each. [Native results](https://github.com/DigitalExpressions/DexCppScript/actions/runs/47929683760) · [CMake and Wasm results](https://github.com/DigitalExpressions/DexCppScript/actions/runs/47929683686) |
| GitHub Actions on Apple Silicon macOS | The native TinyCC suite passed on `1c48fb2e`. The later compiler changes are specific to the Windows batch build. The Apple Silicon CMake/Wasm job was cancelled. [Native job](https://github.com/DigitalExpressions/DexCppScript/actions/runs/47929090124/job/147012354166) · [CMake and Wasm job](https://github.com/DigitalExpressions/DexCppScript/actions/runs/47929683686/job/147014458449) |
