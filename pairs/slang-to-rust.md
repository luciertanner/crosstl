# CrossTL translation matrix: Slang to Rust

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Slang probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 89.1 %: 419 supported, 46 refused, 5 wrong, 0 untested.

## Gaps

<details>
<summary>51 gaps: 46 refused, 5 wrong</summary>

Wrong, by cause:

- `Before SPIR-V N.N, Index must be a constant instruction`: `QuadReadLaneAt`
- `[VUID-StandaloneSpirv-OpEntryPoint-N] Entry-point has conflicting output location assignment at location N, component N`: `multiple-render-targets`
- `error[E0405]: cannot find trait 'IArithmetic' in this scope`: `generic-function`
- `error[E0425]: cannot find type 'float16_t' in this scope`: `half`
- `the translation loses Decoration.Flat`: `flat-interpolation`

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: a geometry stage names one input primitive (layout(points|lines|... ) in), one output primitive and max_vertices (layout(points|line_strip|triangle_strip, max_vertices = N) out); stage: geometry entry point '<probe>' takes parameters or returns a value; rust-gpu o` (7): `geometry-input-lines`, `geometry-input-lines-adjacency`, `geometry-input-triangles`, `geometry-input-triangles-adjacency`, `geometry-invocations`, `geometry-output-line-strip`, `geometry-output-triangle-strip`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: '<feature>' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (3): `divide`, `dst`, `fabs`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]` (3): `task-local-invocation-index`, `task-payload-array`, `task-workgroup-id`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'f16vec2' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (3): `unpackHalf2x16ToHalf`, `unpackSnorm2x16ToHalf`, `unpackUnorm2x16ToHalf`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: resource: 'img' (image2D<unknown>) has no spirv-std Image! type; function: 'imageStore' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (3): `array-of-images`, `read-write-image`, `storage-image`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: built-in: '<feature>' is used by name, and the rust-gpu output binds no entry-point parameter for it (target rust) [project.translate.rust-lowering-unsupported]` (2): `IsHelperLane`, `helper-invocation`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'f16vec4' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `unpackSnorm4x8ToHalf`, `unpackUnorm4x8ToHalf`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage buffer '<probe>': its Rows elements have the std430 array stride N, rust-gpu lays them out with stride N (target rust) [project.translate.rust-lowering-unsupported]` (2): `buffer-row-major-array`, `buffer-row-major-matrix`
- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]` (2): `ReportHitOptix`, `f32tof16_`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]`: `DispatchMesh`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]`: `task`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: built-in SV_PointCoord is not a rust-gpu fragment input (target rust) [project.translate.rust-lowering-unsupported]`: `point-coordinate`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: type ConstantBuffer<...>: built-in type template with no Rust spelling (target rust) [project.translate.rust-lowering-unsupported]`: `push-constant`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'half2' has no rust-gpu lowering for these operands; function: 'asfloat16' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `asfloat16`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: global: 'img' is written, and rust-gpu has no mutable statics; type RWBuffer<...>: built-in type template with no Rust spelling (target rust) [project.translate.rust-lowering-unsupported]`: `storage-texel-buffer`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_closest_hit entry point '<probe>': 'CallShader' hands on 'payload', which is the incoming_ray_payload variable; ray tracing: 'CallShader' takes the shader index as a constant generic parameter of execute_callable, which needs an integer literal (target r`: `CallShader`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: resource: 'img' (image1D<unknown>) has no spirv-std Image! type; function: 'imageStore' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `storage-image-1d`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: resource: 'img' (image2DArray<unknown>) has no spirv-std Image! type; function: 'imageStore' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `storage-image-array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: resource: 'img' (image3D<unknown>) has no spirv-std Image! type; function: 'imageStore' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `storage-image-3d`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: resource: 'tex' (Buffer<vec4>) is not lowered to a rust-gpu resource binding; type Buffer<...>: built-in type template with no Rust spelling; function: 'tex.Load' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `texel-buffer`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: a geometry stage names one input primitive (layout(points|lines|... ) in), one output primitive and max_vertices (layout(points|line_strip|triangle_strip, max_vertices = N) out); stage: geometry entry point '<probe>' takes parameters or returns a value; rust-gpu o`: `geometry`
- `project.translate.rust-refused: RustRefusal: type: glam has no 2x3 matrix of f32 (Mat2x3<f32>); rust-gpu shaders have square f32 and f64 matrices`: `matrix-resize`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedAddF16x2 has no CrossGL atomic operation (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedAddF16x2`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedCompareStoreFloatBitwise needs a float location (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedCompareStoreFloatBitwise`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedCompareExchangeFloatBitwise takes N arguments, not N (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedCompareExchangeFloatBitwise`
- `project.translate.structured-layout-unsupported: StructuredLayoutUnsupportedError: buffer_dimensions with a stride output: the buffer outp declares no buffer layout, and the rust buffer rules are not modelled (target rust) [project.translate.structured-layout-unsupported]`: `runtime-array-length`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'Tuple' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]`: `concat`
- `project.translate.workgroup-uniform-load-unsupported: WorkgroupUniformLoadError: workgroupUniformLoad: '<probe>' is not a shared variable declared at program or stage scope for rust (target rust) [project.translate.workgroup-uniform-load-unsupported]`: `workgroupUniformLoad`

</details>
