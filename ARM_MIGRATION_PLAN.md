# ARM64 Migration Plan - arm-migration-example

This document outlines the plan to migrate the `arm-migration-example` codebase from x86-64 (SSE2) to ARM64 (NEON).

## 1. Analysis Summary

The codebase contains several performance-critical operations optimized with x86 SSE2 intrinsics. These need to be ported to ARM NEON while maintaining a scalar fallback for other architectures.

### Affected Files
- `hash_operations.cpp`: Uses SSE2 for chunked hashing.
- `matrix_operations.cpp`: Uses SSE2 for double-precision matrix multiplication.
- `memory_operations.cpp`: Uses SSE2 for fast memory copy.
- `polynomial_eval.cpp`: Uses SSE2 for double-precision polynomial evaluation.
- `string_search.cpp`: Uses SSE2 for SIMD-accelerated string searching.
- `Dockerfile`: Needs to be verified for ARM64 compatibility.

## 2. Migration Strategy

### Code Changes
For each affected file, we will:
1. Include `<arm_neon.h>` when `__aarch64__` is defined.
2. Define a `USE_NEON_SIMD` macro.
3. Implement NEON versions of the SIMD paths using `#elif USE_NEON_SIMD`.
4. Ensure NEON lane indices are compile-time constants.

### Mapping Table

| x86 SSE2 | ARM NEON Equivalent |
|---|---|
| `__m128d` | `float64x2_t` |
| `__m128i` | `uint8x16_t` / `int32x4_t` |
| `_mm_setzero_pd` | `vdupq_n_f64(0.0)` |
| `_mm_set1_pd` | `vdupq_n_f64(val)` |
| `_mm_loadu_pd` | `vld1q_f64(ptr)` |
| `_mm_storeu_pd` | `vst1q_f64(ptr, vec)` |
| `_mm_add_pd` | `vaddq_f64(a, b)` |
| `_mm_mul_pd` | `vmulq_f64(a, b)` |
| `_mm_loadu_si128` | `vld1q_u8(ptr)` |
| `_mm_storeu_si128` | `vst1q_u8(ptr, vec)` |
| `_mm_set1_epi8` | `vdupq_n_u8(val)` |
| `_mm_cmpeq_epi8` | `vceqq_u8(a, b)` |
| `_mm_movemask_epi8` | Custom implementation using `vgetq_lane_u64` or horizontal reduction |

### Dockerfile Updates
- The base image `ubuntu:22.04` is already multi-arch.
- Ensure build flags are appropriate for ARM64 (e.g., `-march=armv8-a`).

## 3. Validation Plan

1. **Provision ARM VM**: Use Google Cloud Tau T2A (ARM64).
2. **Build**: Run `g++` with appropriate flags on the VM.
3. **Test**: Execute the `benchmark` binary and verify:
   - Correctness (Hash values, matrix sums, search counts).
   - Performance (Compare NEON vs Scalar if possible).
4. **Cleanup**: Teardown the VM.

## 4. Pull Request
- Create a branch `arm64-migration`.
- Commit changes with clear messages.
- Open PR against the main branch.
