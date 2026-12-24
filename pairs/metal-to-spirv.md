# CrossTL translation matrix: Metal to SPIR-V

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. The compute probes of its language constructs also ran on a runtime, compared with SPIR-V's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.8 %: 441 supported, 7 refused, 3 wrong, 0 untested.

## Gaps

<details>
<summary>10 gaps: 7 refused, 3 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe, the translation binds other resources than the native probe`: `unsized-array-of-textures`
- `the translation calls no NMax and tests no operand for NaN`: `max3`
- `the translation calls no NMin and tests no operand for NaN`: `min3`

Refused, by diagnostic:

- `project.translate.vulkan-builtin-unsupported: SPIRVBuiltinLoweringError: Cannot lower call to 'atomicCompareExchangeWeak' to SPIR-V: it is neither a declared function nor a built-in with a SPIR-V lowering` (3): `atomic-compare-exchange`, `atomic_compare_exchange_weak`, `atomic_compare_exchange_weak_explicit`
- `project.translate.unsupported-feature: UnsupportedSPIRVFeatureError: SPIR-V requires a concrete fixed-array extent for local variable s; could not resolve 'N * N'`: `constant-array-size`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: Constructor mat2 expected N components but got N (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `buffer-row-major-matrix`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: Constructor mat3x2 expected N components but got N (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `buffer-row-major-non-square`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: Constructor mat2 expected N components but got N; Constructor mat2 expected N components but got N (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `buffer-row-major-array`

</details>
