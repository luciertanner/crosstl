# CrossTL translation matrix: WGSL to Rust

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 94.7 %: 339 supported, 8 refused, 11 wrong, 1 untested.

## Gaps

<details>
<summary>19 gaps: 8 refused, 11 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from naga and rust-gpu, the translation computes different results from the native probe` (6): `integer-literal-limits`, `signed-division`, `signed-shift`, `uniform-integer`, `uniform-integer-vector`, `vector-shift`
- `error[E0384]: cannot assign to immutable argument '<probe>'` (5): `barrier-in-loop`, `shared-memory`, `shared-memory-in-helper`, `shared-struct-array`, `shared-vector-array`

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'float[N][N]' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `array-of-arrays`, `shared-2d-array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'atomicSub' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `atomicSub`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'atomicCompareExchangeWeak' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `atomic-compare-exchange`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: storage buffer '<probe>': its Aligned elements have the std430 array stride N, rust-gpu lays them out with stride N (target rust) [project.translate.rust-lowering-unsupported]`: `struct-buffer-metal-vector`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: uniform 'params': 'Params.b' is at std140 offset N, rust-gpu lays it out at offset N (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-std140-vector`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: uniform 'params': 'Params.m column N' is at std140 offset N, rust-gpu lays it out at offset N (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-matrix3`
- `project.translate.rust-refused: RustRefusal: type: glam has no 2x3 matrix of f32 (Mat2x3<f32>); rust-gpu shaders have square f32 and f64 matrices`: `matrix-resize`

</details>

<details>
<summary>1 untested: function 1</summary>

- `untested in the wgsl input row: the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>
