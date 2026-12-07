# DexCppScript

DexCppScript is a project to build an embeddable C++20 scripting engine for
geometry on Windows, Linux, and macOS. The roadmap uses Clang and LLD to
compile scripts to freestanding WebAssembly, Wasmtime to run them, and a small
SDK for checked geometry buffers and 128-bit SIMD math.

See the [DexCppScript roadmap](SCRIPT-ENGINE-ROADMAP.md) for milestones and progress.

## TinyCC/MiniCC alternate compiler

This checkout contains the alternate compiler baseline on `compiler-base`.
It combines the [Tiny C Compiler](https://repo.or.cz/w/tinycc.git) with
[MiniCC](https://github.com/Blosc/minicc), including MiniCC's wasm32 backend
and shared `libtcc` build. The build instructions below apply to this baseline.

### What's different from TinyCC

- **wasm32 backend.** Compile C straight to freestanding WebAssembly
  (`wasm32-unknown-unknown`, no WASI, no host OS runtime), aimed at numeric
  kernels you want to JIT and run anywhere. Includes optimization passes —
  basic-block coalescing, peephole, direct branches, and structured
  control-flow reconstruction — to keep loop-heavy code competitive. See
  `wasm-specs.md` and `wasm32-opts.md` for the design and benchmarks.
- **Shared `libtcc`.** Builds a real `libtcc.so`/`libtcc.dylib` with the
  `libtcc1` runtime helpers merged in, so apps can link one library and use the
  `libtcc.h` API to compile and run C at runtime.
- **CMake build.** Replaces the autotools/Makefile flow, with cross-compilation
  support (`CMAKE_CROSSCOMPILING`) and options to pick the native backend.
- **Backend fixes.** Assorted arm64 and x86_64 correctness fixes carried on top
  of upstream TinyCC.

Everything else is TinyCC: native code generation for i386, x86_64, arm, arm64
and riscv64, the full C preprocessor, and `-run` to execute C without an
explicit link step.

### Building the alternate compiler

```sh
cmake -S . -B build
cmake --build build
```

Useful options (all `ON` by default):

| Option | What it does |
|--------|--------------|
| `MINICC_BUILD_WASM32_TCC`   | Build the `wasm32-tcc` cross compiler |
| `MINICC_BUILD_SHARED_LIBTCC`| Build shared `libtcc` (`.so`/`.dylib`) |
| `MINICC_ENABLE_TESTING`     | Enable the CTest harness |
| `MINICC_NATIVE_TARGET`      | Force the native backend (`i386`, `x86_64`, `arm`, `arm64`, `riscv64`, `wasm32`) |

Run the tests with `ctest --test-dir build`.

### Using the alternate compiler as a library

Link against `libtcc` and drive it through `libtcc.h` — create a `TCCState`,
set the output type, compile a string, and either relocate and call a symbol or
`tcc_run()` it. See `tests/libtcc_api_test.c` for a minimal working example.

### Alternate compiler license

LGPL, same as TinyCC. See `COPYING` and `RELICENSING`.
