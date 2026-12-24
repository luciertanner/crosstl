# CrossTL translation matrix: WGSL to HLSL

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature HLSL has too straight to HLSL, and dxc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.2 %: 357 supported, 1 refused, 2 wrong, 1 untested.

## Gaps

<details>
<summary>3 gaps: 1 refused, 2 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from naga and dxc, the translation computes different results from the native probe`: `uniform-std140-vector`
- `the translation loses Decoration.DescriptorSet`: `descriptor-set`

Refused, by diagnostic:

- `project.translate.directx-refused: DirectXRefusal: DirectX atomicCompareExchangeWeak requires writable buffer or groupshared storage`: `atomic-compare-exchange`

</details>

<details>
<summary>1 untested: function 1</summary>

- `untested in the wgsl input row: the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>
