# CrossTL translation matrix: WGSL to GLSL

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature GLSL has too straight to GLSL, and glslangValidator checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.4 %: 371 supported, 6 refused, 0 wrong, 1 untested.

## Gaps

<details>
<summary>6 gaps: 6 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.opengl-workgroup-pointer-unsupported: OpenGLWorkgroupPointerError: OpenGL cannot reassign workgroup pointer '<probe>'` (5): `barrier-in-loop`, `shared-memory`, `shared-memory-in-helper`, `shared-struct-array`, `shared-vector-array`
- `project.translate.opengl-refused: OpenGLRefusal: OpenGL atomicCompareExchangeWeak requires a storage buffer or shared target`: `atomic-compare-exchange`

</details>

<details>
<summary>1 untested: function 1</summary>

- `untested in the wgsl input row: the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>
