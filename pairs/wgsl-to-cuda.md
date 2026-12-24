# CrossTL translation matrix: WGSL to CUDA

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature CUDA has too straight to CUDA, and nvcc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 95.6 %: 219 supported, 10 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>10 gaps: 10 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.cuda-lowering-unsupported: CudaLoweringRefused: CUDA cannot lower N constructs: function: call to 'atomicLoad', a built-in function of another shading language that CUDA does not define and the program does not declare; function: call to 'atomicStore', a built-in function of another shading language that CUDA does not define and the program does` (4): `atomic-add`, `atomic-compare-exchange`, `atomic-exchange`, `atomic-min-max`
- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'float[N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target cuda) [project.translate.array-constructor-unsupported]` (3): `barrier-in-loop`, `shared-memory`, `shared-memory-in-helper`
- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'Pair[N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target cuda) [project.translate.array-constructor-unsupported]`: `shared-struct-array`
- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'float[N][N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target cuda) [project.translate.array-constructor-unsupported]`: `shared-2d-array`
- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'vec4[N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target cuda) [project.translate.array-constructor-unsupported]`: `shared-vector-array`

</details>
