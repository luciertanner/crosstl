# CrossTL translation matrix: HLSL to WGSL

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature WGSL has too straight to WGSL, and naga checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 89.3 %: 411 supported, 49 refused, 0 wrong, 1 untested.

## Gaps

<details>
<summary>49 gaps: 49 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support CrossGL resource type sampler1DArray yet; split texture/sampler/storage bindings are required` (6): `Texture1DArray.GetDimensions`, `Texture1DArray.Load`, `Texture1DArray.Sample`, `Texture1DArray.SampleBias`, `Texture1DArray.SampleGrad`, `Texture1DArray.SampleLevel`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support CrossGL texture function textureCompareGrad yet` (6): `Texture1D.SampleCmpGrad`, `Texture1DArray.SampleCmpGrad`, `Texture2D.SampleCmpGrad`, `Texture2DArray.SampleCmpGrad`, `TextureCUBE.SampleCmpGrad`, `TextureCUBEArray.SampleCmpGrad`
- `project.translate.wgsl-texture-operand-unsupported: TextureOperandUnsupportedError: 'textureCompare' is a depth comparison with a level-of-detail bias, which wgsl output cannot carry: WGSL's textureSampleCompare takes no bias (WGSL section N.N) (target wgsl) [project.translate.wgsl-texture-operand-unsupported]` (6): `Texture1D.SampleCmpBias`, `Texture1DArray.SampleCmpBias`, `Texture2D.SampleCmpBias`, `Texture2DArray.SampleCmpBias`, `TextureCUBE.SampleCmpBias`, `TextureCUBEArray.SampleCmpBias`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target only lowers textureCompareLod() when the explicit LOD operand is literal N because textureSampleCompareLevel samples mip level N` (4): `Texture2D.SampleCmpLevel`, `Texture2DArray.SampleCmpLevel`, `TextureCUBE.SampleCmpLevel`, `TextureCUBEArray.SampleCmpLevel`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target requires textureCompareLod() to use a shadow/depth texture resource` (4): `Texture1D.SampleCmpLevel`, `Texture1D.SampleCmpLevelZero`, `Texture1DArray.SampleCmpLevel`, `Texture1DArray.SampleCmpLevelZero`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support storage buffer helper buffer_dimensions yet` (3): `RWStructuredBuffer.GetDimensions`, `StructuredBuffer.GetDimensions`, `runtime-array-length`
- `project.translate.wgsl-half-float-unsupported: HalfFloatUnsupportedError: the bit cast '<feature>' of a half value: WGSL f16 needs the optional shader-f16 feature (WGSL section N.N.N) (target wgsl) [project.translate.wgsl-half-float-unsupported]` (2): `asint16`, `asuint16`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support AppendStructuredBuffer resources yet` (2): `AppendStructuredBuffer.Append`, `AppendStructuredBuffer.GetDimensions`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target requires textureCompare() to use a shadow/depth texture resource` (2): `Texture1D.SampleCmp`, `Texture1DArray.SampleCmp`
- `project.translate.relative-vertex-id-unsupported: RelativeVertexIdUnsupportedError: gl_RelativeVertexID (Direct3D SV_VertexID): vertex entry point '<probe>' reads it, which excludes the draw's base vertex while the target's vertex index includes it, and WGSL has no base vertex built-in value to subtract; declare source_options={'zero_base_vertex': True} if every draw has a zero base v`: `vertex-index`
- `project.translate.wgsl-atomic-unsupported: WGSLAtomicLoweringError: WGSL target cannot lower this atomic access: atomicAdd takes N arguments in WGSL; got N`: `atomic-add`
- `project.translate.wgsl-atomic-unsupported: WGSLAtomicLoweringError: WGSL target cannot lower this atomic access: atomicCompareExchange takes N arguments in WGSL; got N`: `atomic-compare-exchange`
- `project.translate.wgsl-atomic-unsupported: WGSLAtomicLoweringError: WGSL target cannot lower this atomic access: atomicExchange takes N arguments in WGSL; got N`: `atomic-exchange`
- `project.translate.wgsl-atomic-unsupported: WGSLAtomicLoweringError: WGSL target cannot lower this atomic access: atomicMax takes N arguments in WGSL; got N`: `atomic-min-max`
- `project.translate.wgsl-atomic-unsupported: WGSLAtomicLoweringError: WGSL target cannot lower this atomic access: outp is atomic f32 memory; WGSL has atomic<i32> and atomic<u32> only (WGSL section N.N.N)`: `InterlockedExchange`
- `project.translate.wgsl-foreign-builtin-call: WGSLForeignBuiltinCallError: WGSL target cannot lower the call to buffer_increment_counter(): buffer_increment_counter is a built-in function of another language, and WGSL declares no built-in function of that name (target wgsl) [project.translate.wgsl-foreign-builtin-call]`: `RWStructuredBuffer.IncrementCounter`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support ConsumeStructuredBuffer resources yet`: `ConsumeStructuredBuffer.GetDimensions`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support CrossGL resource type sampler2DMSArray yet; split texture/sampler/storage bindings are required`: `Texture2DArrayMS.Load`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support CrossGL resource type samplerBuffer yet; split texture/sampler/storage bindings are required`: `Buffer.Load`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support direct builtin identifier(s) in helper function builtin_value: WaveGetLaneCount(); pass builtin values through entry-point parameters instead`: `subgroup-size-in-helper`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support direct builtin identifier(s) in helper function builtin_value: WaveGetLaneIndex(); pass builtin values through entry-point parameters instead`: `subgroup-invocation-id-in-helper`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target requires storage image resource img to name its texel format: @texel(unorm, vec4) leaves the channel width to the bound view, and a WGSL storage texture declares one texel format (WGSL section N.N.N)`: `unorm-storage-image`
- `project.translate.wgsl-texture-bias-unsupported: WGSLTextureBiasUnsupportedError: WGSL target cannot lower texture() with a bias on obj: textureSampleBias has no overload for texture_1d<f32>; it takes 2D, 2D array, 3D, cube and cube array textures (target wgsl) [project.translate.wgsl-texture-bias-unsupported]`: `Texture1D.SampleBias`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `WaveIsFirstLane`

</details>
