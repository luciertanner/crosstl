# CrossTL translation matrix: SPIR-V to Slang

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native SPIR-V probe whose feature Slang has too straight to Slang, and slangc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 94.7 %: 461 supported, 16 refused, 10 wrong, 0 untested.

## Gaps

<details>
<summary>26 gaps: 16 refused, 10 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from slangc, the translation binds other resources than the native probe` (8): `num-subgroups`, `num-subgroups-in-helper`, `subgroup-id`, `subgroup-id-in-helper`, `subgroup-invocation-id`, `subgroup-invocation-id-in-helper`, `subgroup-size`, `subgroup-size-in-helper`
- `on vulkan-lavapipe as SPIR-V from slangc, the translation is rejected by the runtime` (2): `OpGroupNonUniformQuadAllKHR`, `OpGroupNonUniformQuadAnyKHR`

Refused, by diagnostic:

- `project.translate.slang-refused: SlangRefusal: Slang tessellation factor built-ins <feature> and <feature> require an explicit patch constant function return value using SV_TessFactor and SV_InsideTessFactor` (7): `tessellation-control`, `tessellation-control-point-mode`, `tessellation-control-spacing-fractional-even`, `tessellation-control-spacing-fractional-odd`, `tessellation-control-winding-ccw`, `tessellation-level-input`, `tessellation-patch-output`
- `project.translate.slang-refused: SlangRefusal: Slang tessellation_evaluation stage requires a domain attribute` (4): `tessellation-domain-isolines`, `tessellation-domain-quads`, `tessellation-evaluation`, `tessellation-patch-input`
- `project.translate.slang-refused: SlangRefusal: Unsupported <feature> stage parameter semantic for Slang codegen; expected uint type` (4): `base-instance`, `layer`, `sample-mask-input`, `viewport-index`
- `project.translate.slang-refused: SlangRefusal: Slang geometry stage must declare at most one stream output parameter`: `geometry-streams`

</details>
