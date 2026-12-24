# CrossTL translation matrix: HIP to WGSL

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HIP probe whose feature WGSL has too straight to WGSL, and naga checked the result. The compute probes of its language constructs also ran on a runtime, compared with WGSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.9 %: 231 supported, 1 refused, 4 wrong, 0 untested.

## Gaps

<details>
<summary>5 gaps: 1 refused, 4 wrong</summary>

Wrong, by cause:

- `Entry point compute_main at Compute is invalid` (3): `local-invocation-index-in-helper`, `num-subgroups-in-helper`, `subgroup-id-in-helper`
- `on vulkan-lavapipe as SPIR-V from naga, the translation computes different results from the native probe`: `texture-1d`

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support direct builtin identifier(s) in helper function builtin_value: WaveGetLaneIndex(); pass builtin values through entry-point parameters instead`: `subgroup-invocation-id-in-helper`

</details>
