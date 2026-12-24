# CrossTL translation matrix: SPIR-V to WGSL

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native SPIR-V probe whose feature WGSL has too straight to WGSL, and naga checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.5 %: 375 supported, 2 refused, 0 wrong, 1 untested.

## Gaps

<details>
<summary>2 gaps: 2 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.wgsl-numeric-type-unsupported: WGSLNumericTypeUnsupportedError: WGSL target cannot represent N-bit integer type 'int64_t': WGSL scalars are bool, i32, u32, f32 and f16 (WGSL section N.N), and narrowing the value would change its range and precision (target wgsl) [project.translate.wgsl-numeric-type-unsupported]` (2): `integer-literal-limits`, `unsigned-switch`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `OpGroupNonUniformElect`

</details>
