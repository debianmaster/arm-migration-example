# ARM64 Migration Plan

This document outlines the strategy for migrating the `arm-migration-example` codebase from x86-64 (SSE2) to ARM64 (NEON).

## Affected Files

| File | Issue | Severity | Recommended Action |
|---|---|---|---|
| `matrix_operations.cpp` | SSE2 intrinsics (`__m128d`, etc.) | HIGH | Replace with NEON `float64x2_t` equivalents. |
| `hash_operations.cpp` | SSE2 intrinsics (`__m128i`, etc.) | HIGH | Replace with NEON `uint8x16_t` equivalents. |
| `memory_operations.cpp` | SSE2 intrinsics (`__m128i`, etc.) | HIGH | Replace with NEON `uint8x16_t` equivalents. |
| `polynomial_eval.cpp` | SSE2 intrinsics (`__m128d`, etc.) | HIGH | Replace with NEON `float64x2_t` equivalents. |
| `string_search.cpp` | SSE2 intrinsics (`__m128i`, `_mm_movemask_epi8`) | HIGH | Replace with NEON `uint8x16_t` and horizontal comparison. |
| `Dockerfile` | x86-specific comments/assumptions | LOW | Update comments and ensure multi-arch compatibility. |

## Migration Strategy

### 1. Header Guards and Includes
In each affected C++ file, we will update the header section:
```cpp
#if defined(__x86_64__)
#include <immintrin.h>
#define USE_SIMD 1
#define USE_X86_SIMD 1
#elif defined(__aarch64__)
#include <arm_neon.h>
#define USE_SIMD 1
#define USE_ARM_NEON 1
#else
#define USE_SIMD 0
#endif
```

### 2. SIMD Mapping

#### Double Precision (Matrix Ops, Polynomial Eval)
- `__m128d` -> `float64x2_t`
- `_mm_setzero_pd()` -> `vdupq_n_f64(0.0)`
- `_mm_loadu_pd(ptr)` -> `vld1q_f64(ptr)`
- `_mm_add_pd(a, b)` -> `vaddq_f64(a, b)`
- `_mm_mul_pd(a, b)` -> `vmulq_f64(a, b)`
- `_mm_storeu_pd(ptr, v)` -> `vst1q_f64(ptr, v)`

#### Integer/Byte Operations (Hash, Memory, String Search)
- `__m128i` -> `uint8x16_t` (or `uint16x8_t` etc. depending on context)
- `_mm_loadu_si128(ptr)` -> `vld1q_u8((const uint8_t*)ptr)`
- `_mm_storeu_si128(ptr, v)` -> `vst1q_u8((uint8_t*)ptr, v)`
- `_mm_set1_epi8(c)` -> `vdupq_n_u8(c)`
- `_mm_cmpeq_epi8(a, b)` -> `vceqq_u8(a, b)`
- `_mm_movemask_epi8(v)` -> Use `vgetq_lane_u64` on a narrowed result or horizontal check.

### 3. Validation Plan
1. Provision a Google Cloud Tau T2A ARM VM.
2. Copy the migrated code to the VM.
3. Build the application using `g++`.
4. Run the benchmark and verify the output (hashes, matrix sums, etc.) matches expected values.
5. Tear down the VM.

### 4. Pull Request
Once validated, create a PR with the changes.
