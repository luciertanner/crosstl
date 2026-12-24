# CrossTL translation matrix: GLSL to Rust

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native GLSL probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 93.0 %: 436 supported, 31 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>33 gaps: 31 refused, 2 wrong</summary>

Wrong, by cause:

- `Capability StorageImageMultisample is required when using multisampled storage image`: `imageSamples`
- `[VUID-StandaloneSpirv-OpEntryPoint-N] Entry-point has conflicting output location assignment at location N, component N`: `multiple-render-targets`

Refused, by diagnostic:

- `project.translate.rust-refused: RustRefusal: Rust mesh stage requires outputtopology attribute` (10): `mesh-cull-primitive`, `mesh-layer`, `mesh-local-invocation-index`, `mesh-output-lines`, `mesh-output-points`, `mesh-per-primitive-output`, `mesh-primitive-id`, `mesh-task-payload`, `mesh-viewport-index`, `mesh-workgroup-id`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: global: 'payload' is written, and rust-gpu has no mutable statics (target rust) [project.translate.rust-lowering-unsupported]` (5): `any-hit`, `closest-hit`, `miss`, `ray-custom-attributes`, `ray-shader-record`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: texture operation: '<feature>' reads with a texel offset, and spirv-std's image operands have no Offset (target rust) [project.translate.rust-lowering-unsupported]` (3): `textureGradOffset`, `textureLodOffset`, `textureOffset`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: built-in: 'gl_HelperInvocation' is used by name, and the rust-gpu output binds no entry-point parameter for it (target rust) [project.translate.rust-lowering-unsupported]`: `helper-invocation`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'float16_t' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `half`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'fwidth_coarse' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `fwidthCoarse`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'fwidth_fine' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `fwidthFine`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: global: 'attributes' is written, and rust-gpu has no mutable statics (target rust) [project.translate.rust-lowering-unsupported]`: `ray-reported-attributes`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: global: 'data' is written, and rust-gpu has no mutable statics (target rust) [project.translate.rust-lowering-unsupported]`: `callable`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage buffer 'b1': its Rows_row_major elements have the std430 array stride N, rust-gpu lays them out with stride N (target rust) [project.translate.rust-lowering-unsupported]`: `buffer-row-major-matrix`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage buffer 'b2': its Rows_row_major elements have the std430 array stride N, rust-gpu lays them out with stride N (target rust) [project.translate.rust-lowering-unsupported]`: `buffer-row-major-array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'equal' has no rust-gpu lowering for these operands; function: 'notEqual' has no rust-gpu lowering for these operands; function: 'any' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `bool-vector-logic`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_generation entry point '<probe>': 'CallShader' hands on a value that is not a variable; global: 'data' is written, and rust-gpu has no mutable statics; ray tracing: 'CallShader' hands on '?', which is not a ray tracing entry parameter of the function (ta`: `ray-callable-data`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_generation entry point '<probe>': 'TraceRay' hands on a value that is not a variable; global: 'payload' is written, and rust-gpu has no mutable statics; ray tracing: 'TraceRay' with N arguments has no rust-gpu lowering (target rust) [project.translate.r`: `ray-payload`
- `project.translate.rust-refused: RustRefusal: Rust mesh stage requires outputtopology attribute`: `mesh`
- `project.translate.rust-refused: RustRefusal: type: glam has no 2x3 matrix of f32 (Mat2x3<f32>); rust-gpu shaders have square f32 and f64 matrices`: `matrix-resize`

</details>
