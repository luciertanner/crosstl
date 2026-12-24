# CrossTL translation matrix: Slang to WGSL

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Slang probe whose feature WGSL has too straight to WGSL, and naga checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 96.6 %: 375 supported, 7 refused, 6 wrong, 1 untested.

## Gaps

<details>
<summary>13 gaps: 7 refused, 6 wrong</summary>

Wrong, by cause:

- `incorrect type passed to workgroupUniformLoad`: `workgroupUniformLoad`
- `on vulkan-lavapipe as SPIR-V from slangc and naga, the translation computes different results from the native probe`: `QuadReadLaneAt`
- `the translation loses Decoration.Centroid`: `centroid-interpolation`
- `the translation loses Decoration.Flat`: `flat-interpolation`
- `the translation loses Decoration.NoPerspective`: `noperspective-interpolation`
- `the translation loses Decoration.Sample, Capability.SampleRateShading`: `sample-interpolation`

Refused, by diagnostic:

- `project.translate.wgsl-foreign-builtin-call: WGSLForeignBuiltinCallError: WGSL target cannot lower the call to <feature>(): <feature> is a built-in function of another language, and WGSL declares no built-in function of that name (target wgsl) [project.translate.wgsl-foreign-builtin-call]` (2): `fabs`, `rint`
- `project.translate.relative-vertex-id-unsupported: RelativeVertexIdUnsupportedError: gl_RelativeVertexID (Direct3D SV_VertexID): vertex entry point '<probe>' reads it, which excludes the draw's base vertex while the target's vertex index includes it, and WGSL has no base vertex built-in value to subtract; declare source_options={'zero_base_vertex': True} if every draw has a zero base v`: `vertex-index`
- `project.translate.specialization-constant-unsupported: SpecializationConstantError: an array is sized by 'count', which follows a specialization constant; WGSL takes an override-expression element count only for the store type of a var<workgroup> (WGSL, Array Types) (target WGSL) [project.translate.specialization-constant-unsupported]`: `specialization-array-size`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support direct builtin identifier(s) in helper function builtin_value: WaveGetLaneCount(); pass builtin values through entry-point parameters instead`: `subgroup-size-in-helper`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support direct builtin identifier(s) in helper function builtin_value: WaveGetLaneIndex(); pass builtin values through entry-point parameters instead`: `subgroup-invocation-id-in-helper`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support storage buffer helper buffer_dimensions yet`: `runtime-array-length`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `WaveIsFirstLane`

</details>
