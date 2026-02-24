# ARM64 Migration Plan - arm-migration-example

This document outlines the plan to migrate the `arm-migration-example` codebase from x86-64 (SSE2) to ARM64 (NEON).

## 1. Analysis Summary

The codebase contains several C++ files that use x86-specific SSE2 intrinsics for performance optimization. These need to be ported to ARM64 NEON.

### Affected Files

| File | x86 Intrinsics Used | ARM64 NEON Equivalent |
|---|---|---|
| `hash_operations.cpp` | `_mm_loadu_si128`, `_mm_extract_epi16` | `vld1q_u8`, `vgetq_lane_u16` |
| `matrix_operations.cpp` | `_mm_setzero_pd`, `_mm_loadu_pd`, `_mm_set_pd`, `_mm_add_pd`, `_mm_mul_pd`, `_mm_storeu_pd` | `vdupq_n_f64(0.0)`, `vld1q_f64`, `vcombine_f64`, `vaddq_f64`, `vmulq_f64`, `vst1q_f64` |
| `memory_operations.cpp` | `_mm_loadu_si128`, `_mm_storeu_si128` | `vld1q_u8`, `vst1q_u8` |
| `polynomial_eval.cpp` | `_mm_setzero_pd`, `_mm_set1_pd`, `_mm_set_pd`, `_mm_mul_pd`, `_mm_add_pd`, `_mm_storeu_pd` | `vdupq_n_f64(0.0)`, `vdupq_n_f64`, `vcombine_f64`, `vmulq_f64`, `vaddq_f64`, `vst1q_f64` |
| `string_search.cpp` | `_mm_set1_epi8`, `_mm_loadu_si128`, `_mm_cmpeq_epi8`, `_mm_movemask_epi8` | `vdupq_n_u8`, `vld1q_u8`, `vceqq_u8`, (Manual mask extraction or horizontal check) |

## 2. Migration Strategy

### Code Changes
- Use `#ifdef __aarch64__` to guard ARM64-specific code.
- Include `<arm_neon.h>` for ARM64.
- Implement NEON equivalents for each SSE2 block.
- Maintain the existing x86 and scalar fallback paths.

### Dockerfile Updates
- The base image `ubuntu:22.04` is already multi-arch and supports ARM64.
- No major changes needed to the Dockerfile, but we should ensure it builds correctly on ARM64.

## 3. Validation Plan

1. **Provision ARM VM**: Create a Google Cloud Tau T2A ARM64 VM.
2. **Build**: Run `make` or the `g++` command from the Dockerfile on the VM.
3. **Test**: Execute the `benchmark` binary and verify the output (hashes, matrix sums, etc.) matches expected results.
4. **Tear down**: Delete the VM after successful validation.

## 4. Pull Request
- Create a new branch `arm64-migration`.
- Commit all changes.
- Open a PR to the main repository.
