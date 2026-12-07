# Intel SIMD intrinsics in TinyCC

## Verdict

A useful SSE/SSE2 subset is feasible for x86-64 within TinyCC's direct code generator. Start with one `__m128i` kernel, then add `__m128`, `__m128d`, and the two x64 calling conventions. The biggest risks are maintaining all 128 bits through assignments, spills, and calls, and passing vector values correctly across object files. The first few instruction encodings are comparatively small changes.

The proposed x86-64 targets are Windows PE/COFF and Linux ELF. IA-32 has a separate code generator, a smaller register file, and different feature and calling-convention rules. Treat it as a separate port after x64. This plan covers explicit intrinsics. Loop auto-vectorization would be a separate compiler project.

## Upstream baseline

This analysis uses TinyCC 0.9.28rc, `mob` commit `79ba990875c3c316f8cd06672896063e38f40887`. The canonical repository and the GitHub mirror had the same `mob` tip when the fork was created. [Canonical upstream](https://repo.or.cz/w/tinycc.git) · [Baseline commit](https://github.com/TinyCC/tinycc/commit/79ba990875c3c316f8cd06672896063e38f40887)

I built the baseline with the repository's `win32\build-tcc.bat -c cl -t x86_64` on Windows and with GCC 11.4 on x86-64 Ubuntu under WSL. On both hosts, a scalar-pointer kernel used two `MOVUPS` loads, one `PADDD` and one `MOVUPS` store. It passed as a linked executable and through `tcc -run`. Disassembly showed `66 0f fe c1` for `paddd %xmm1,%xmm0`. The four result lanes were `1, 5, 0, 10`, including two unsigned wraparounds, and both output sentinels remained intact.

| Probe on both x64 builds | Result |
| --- | --- |
| Pack four 32-bit additions using hard-coded volatile XMM registers and unaligned buffers | Runs correctly in the pointer-only smoke test |
| Include the compiler's `<emmintrin.h>` | Header absent |
| Declare `typedef int v4si __attribute__((vector_size(16)))` with `-Wunsupported` | Attribute ignored and the type stays scalar |
| Use the GCC-style `"x"` constraint or an `"xmm0"` clobber | Rejected |
| Assemble `movdqu`, `pshufd`, or `vaddps` | Unknown opcodes |
| Inspect predefined macros and pass `-msse2` | Target defines `__x86_64__`. The macro dump contains no SSE/AVX feature defines, and `-Wunsupported` reports `-msse2` as unsupported. |

Scalar floating-point code already uses XMM registers on x64. The assembler supports a subset of SSE, including useful packed forms. Its opcode coverage and inline-assembly constraints are separate from what compiler intrinsics can emit directly. The smoke test keeps scalar pointers at its function boundary and isolates its explicit XMM use, so it establishes instruction execution under both build modes. Vector types, allocation, and ABI interoperability still need independent tests. [Assembler table](x86_64-asm.h#L441) · [Assembler constraints](i386-asm.c#L1257) · [Register classes](x86_64-gen.c#L127)

## Implementation approach

| Area | Proposed change | Main risk |
| --- | --- | --- |
| Type system | Represent a 128-bit vector explicitly in `CType`, with element type and size. Provide the documented layouts for `__m128i`, `__m128` and `__m128d`. Audit `type_size`, compatibility, assignment and casts. Support the types first, then decide how much of GCC's `vector_size` extension to expose. | `VT_QFLOAT` is used to carry two scalar register pieces for some SysV aggregates. A packed vector needs one register and a distinct representation. [Type tags](tcc.h#L1045) · [Type sizing](tccgen.c#L3524) |
| Allocation and moves | Use the existing XMM register bank and give packed values 16-byte moves for register copies, loads, stores and spills. Reuse TinyCC's value stack and register eviction machinery. Ensure the destructive destination of a legacy SSE instruction can be overwritten without changing any other live value. | A scalar move can discard upper lanes. Scalar and vector temporaries can alias the same physical XMM register. For the first pass, allocate from the existing volatile XMM0–XMM5 pool. [Spill path](tccgen.c#L1408) · [Value materialization](tccgen.c#L1846) · [x64 loads](x86_64-gen.c#L374) · [x64 stores](x86_64-gen.c#L577) |
| Intrinsic entry points | Ship TinyCC-owned `xmmintrin.h` and `emmintrin.h` in `include/`. Expose the Intel spellings through macros or other wrappers that lower into target-specific builtins at the point of use. Follow the builtin parser pattern in `tcctok.h` and `unary()`, with x64 emitters using the existing prefix, ModR/M and relocation helpers. | Check types and immediates at compile time. Evaluate each runtime argument once. Preserve unevaluated operands such as those inside `sizeof`. Ordinary TinyCC `static inline` definitions can be emitted as functions, so they cannot be relied on for call-free lowering. [Builtin tokens](tcctok.h#L170) · [Expression parser](tccgen.c#L5680) · [Deferred inline definitions](tccgen.c#L8989) · [x64 encoder](x86_64-gen.c#L303) |
| Memory semantics | Give aligned and unaligned intrinsic loads and stores distinct lowering. Use a register source for arithmetic when a memory operand's alignment is insufficient for the chosen legacy instruction. | A pointer cast alone cannot establish alignment. Check globals, stack slots, external symbols and indirect addresses, and preserve the full 16 bytes at every access. [Intel Intrinsics Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html) |
| Feature selection | Use SSE/SSE2 as the x64 hardware baseline. Honor the existing SSE-disable option and target gating. Use a TinyCC-specific capability check while the header subset is small, then review what source paths standard ISA macros would enable before advertising them. | Hardware availability, compiler flags and intrinsic coverage are distinct. Target feature state must follow the compilation target for CLI, libtcc and cross-compilation. [Existing SSE option](libtcc.c#L1734) · [Predefined macros](tccpp.c#L3585) |

GCC and Clang headers combine vector attributes and operators with compiler-specific builtins. For example, Clang implements `_mm_add_epi32` with unsigned vector addition. TinyCC-owned headers make Intel source spellings available with a smaller first implementation. General GNU vector operators, indexing, shuffles and casts can be added based on the projects the fork needs to compile. [Clang SSE2 header](https://clang.llvm.org/doxygen/emmintrin_8h_source.html) · [GCC vector extensions](https://gcc.gnu.org/onlinedocs/gcc/Vector-Extensions.html)

### ABI work

| Target | Required behavior for 128-bit vectors | TinyCC impact |
| --- | --- | --- |
| Linux x86-64, System V | A bare 128-bit vector has `SSE` and `SSEUP` halves in **one** XMM register, including for a return. Stack-passed vectors require correct 16-byte alignment. | Extend call and return classification, caller argument setup and prolog saves. The current SSE aggregate path can use two XMM registers and stores eight bytes from each. Vector members and variadics also need correct classification and save-area access before they can be supported. [Current classifier](x86_64-gen.c#L1109) · [System V AMD64 psABI](https://gitlab.com/x86-psABIs/x86-64-ABI/-/tree/master) |
| Windows x64, default calling convention | By-value vector arguments use a pointer to a caller-created, 16-byte-aligned copy. Vector returns use XMM0. XMM6–XMM15 are nonvolatile. | Reuse the indirect-argument pattern where suitable, add full-width copies and a dedicated XMM0 return path, and honor the four argument slots and shadow space. Ordinary 16-byte struct returns use a different path. `__vectorcall` is separate. [Current Windows call and return code](x86_64-gen.c#L753) · [Microsoft x64 calling convention](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention?view=msvc-170) · [Microsoft x64 register conventions](https://learn.microsoft.com/en-us/cpp/build/x64-software-conventions) |

For the first compiler patch, accept vector temporaries and locals inside functions with pointer or scalar signatures. Diagnose vector-by-value signatures and other unsupported ABI cases until the corresponding call paths land. Pointer-only kernels then have the same external interface under TinyCC, GCC, Clang and MSVC.

## Milestones

1. **One `__m128i` kernel on Windows and Linux.** Implement `_mm_loadu_si128`, `_mm_add_epi32`, and `_mm_storeu_si128`. Add full-width assignment and spills in the same patch. Pass an unaligned add test in an executable and under `tcc -run`, then confirm `PADDD` appears in the function body without a helper call. This is the lowest-cost milestone that exercises the compiler end to end.
2. **Useful SSE/SSE2 coverage.** Add zero and broadcast, aligned loads and stores, integer logic and comparisons, one immediate shuffle (`_mm_shuffle_epi32`), and packed float and double add for `__m128` and `__m128d`. Set the public intrinsic list explicitly and test signedness, lane order, immediate diagnostics and unaligned accesses.
3. **Vector ABI interoperability.** Implement bare vector parameters and returns for Windows x64 and SysV AMD64. Verify both caller directions against MSVC and GCC or Clang using separately compiled objects. Treat vector aggregates, variadics, and additional calling conventions as explicitly scoped follow-ups. This is the highest-risk milestone.
4. **Later instruction sets.** Add SSSE3/SSE4.x once target-feature gating works. AVX and AVX2 add VEX encoding, three-operand instructions, 256-bit register state and spills, wider ABI cases, and CPU/OS state checks for runtime dispatch. AVX-512 adds EVEX and mask-register semantics on top of that. [Intel instruction-set and feature detection guidance](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)

## Acceptance tests

- Add runtime cases under `tests/tests2` for lane order, integer wraparound, integer masks, and packed float/double arithmetic. Test aligned and deliberately unaligned accesses, data at both ends of a vector, and unchanged neighboring bytes.
- Keep independent vector values live across an ordinary call and force spill/reload under XMM pressure. Mix scalar `float` and `double` expressions with vector values. Include globals and references across translation units to exercise existing address and relocation paths.
- Check that the emitted object has the expected packed opcode and that the intrinsic lowers without an out-of-line call. Exercise JIT compilation via `tcc -run` and libtcc alongside the normal executable path.
- Extend the existing ABI tests with register arguments, register exhaustion, stack arguments, vector returns, mixed scalar/vector positions, and indirect calls. Verify PE and ELF with both compiler pairings and add aggregate or variadic cases when those features are supported. [TinyCC ABI test targets](tests/Makefile#L252) · [libtcc API](libtcc.h)
- Compile a small downstream SIMD kernel with the published header subset. Use differential checks against a reference compiler and compare compile time and generated code size once the same source works on both. Run the existing suite to catch scalar and other-target regressions.

## Reproduce the baseline smoke test

Save this as `simd-probe.c`. Run the following from the built compiler's directory (the checkout root on Linux and `win32` on Windows). Use `./tcc.exe` and `./simd-probe.exe` on Windows.

```sh
./tcc -B. -run simd-probe.c
./tcc -B. simd-probe.c -o simd-probe
./simd-probe
./tcc -B. -c simd-probe.c -o simd-probe.o
objdump -d simd-probe.o
```

```c
#include <stdio.h>

static void add4(unsigned *out, const unsigned *a, const unsigned *b)
{
    __asm__ volatile ("movups (%1), %%xmm0\n\t"
                      "movups (%2), %%xmm1\n\t"
                      "paddd %%xmm1, %%xmm0\n\t"
                      "movups %%xmm0, (%0)"
                      : : "r"(out), "r"(a), "r"(b) : "memory");
}

int main(void)
{
    unsigned a[5] __attribute__((aligned(16))) = {0, 0xffffffffu, 2, 0x80000000u, 4};
    unsigned b[5] __attribute__((aligned(16))) = {0, 2, 3, 0x80000000u, 6};
    unsigned out[6] __attribute__((aligned(16))) = {90, 0, 0, 0, 0, 91};

    add4(out + 1, a + 1, b + 1);
    printf("%u %u %u %u %u %u\n", out[0], out[1], out[2], out[3], out[4], out[5]);
    return out[0] != 90 || out[1] != 1 || out[2] != 5 || out[3] != 0 ||
           out[4] != 10 || out[5] != 91;
}
```

The expected output is `90 1 5 0 10 91` with exit status zero. This fixture has no live scalar XMM values around the assembly block. Keep explicit XMM register use isolated when using this baseline workaround.
