# ARM Migration Plan - arm-migration-example

This document outlines the plan to migrate the `arm-migration-example` codebase from x86-64 (SSE2) to ARM64 (NEON).

## Affected Files and Issues

| File | Issue | Severity | Recommended Change |
|---|---|---|---|
| `hash_operations.cpp` | SSE2 intrinsics (`_mm_loadu_si128`, `_mm_extract_epi16`) | HIGH | Replace with NEON `vld1q_u8` and `vgetq_lane_u16`. |
| `matrix_operations.cpp` | SSE2 double precision (`_mm_add_pd`, `_mm_mul_pd`, etc.) | HIGH | Replace with NEON `float64x2_t` and `vaddq_f64`, `vmulq_f64`. |
| `memory_operations.cpp` | SSE2 memory ops (`_mm_loadu_si128`, `_mm_storeu_si128`) | HIGH | Replace with NEON `vld1q_u8` and `vst1q_u8`. |
| `polynomial_eval.cpp` | SSE2 double precision (`_mm_set1_pd`, `_mm_mul_pd`, etc.) | HIGH | Replace with NEON `vdupq_n_f64`, `vmulq_f64`, etc. |
| `string_search.cpp` | SSE2 string search (`_mm_cmpeq_epi8`, `_mm_movemask_epi8`) | HIGH | Replace with NEON `vceqq_u8`. `_mm_movemask_epi8` will be implemented using a horizontal reduction or bit manipulation. |
| `Dockerfile` | x86-64 specific build assumptions | MEDIUM | Ensure multi-arch base image (already verified) and add ARM-specific compiler flags if needed. |

## Migration Strategy

1.  **Code Changes**:
    *   Add `#ifdef __aarch64__` blocks to include `<arm_neon.h>`.
    *   Implement NEON versions of the optimized paths.
    *   Maintain existing x86 and scalar fallback paths.
2.  **Dockerfile Updates**:
    *   Verify base image (done).
    *   Ensure build command works on ARM64.
3.  **Validation**:
    *   Provision a Google Cloud Tau T2A ARM VM.
    *   Build and run the benchmark to verify correctness and performance.
4.  **Pull Request**:
    *   Create a branch `arm64-migration`.
    *   Commit changes and open PR.

## NEON Mapping Reference

| SSE2 | NEON Equivalent |
|---|---|
| `__m128i` | `uint8x16_t` / `int32x4_t` |
| `__m128d` | `float64x2_t` |
| `_mm_loadu_si128` | `vld1q_u8` |
| `_mm_storeu_si128` | `vst1q_u8` |
| `_mm_setzero_pd` | `vdupq_n_f64(0.0)` |
| `_mm_set1_pd` | `vdupq_n_f64` |
| `_mm_add_pd` | `vaddq_f64` |
| `_mm_mul_pd` | `vmulq_f64` |
| `_mm_cmpeq_epi8` | `vceqq_u8` |
| `_mm_movemask_epi8` | Custom implementation (e.g., using `vgetq_lane_u8` or horizontal add) |
