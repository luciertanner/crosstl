# CrossTL translation matrix: HLSL to Mojo

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 92.1 %: 209 supported, 16 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>18 gaps: 16 refused, 2 wrong</summary>

Wrong, by cause:

- `cannot implicitly convert 'SIMD[.int32, N]' value to 'SIMD[.uint32, N]'`: `countbits`
- `use of unknown declaration 'float16'; did you mean 'Float16'?`: `half`

Refused, by diagnostic:

- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (cell: int) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become kernel locals, and cons` (3): `atomic-add`, `atomic-compare-exchange`, `atomic-min-max`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (tile: float[N]) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become kernel locals, and` (3): `barrier-in-loop`, `shared-memory`, `shared-memory-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter lidx has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `local-invocation-index`, `local-invocation-index-in-helper`
- `project.translate.rule-inexpressible: RuleInexpressibleError: the signed ++ used as a value cannot be rewritten with wrapping arithmetic for mojo, whose code generator passes inout parameters by value; write it as a separate statement (target mojo) [project.translate.rule-inexpressible]` (2): `condition-assignment`, `lvalue-increment`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no append or consume buffer: AppendStructuredBuffer obj needs a hidden element counter, and structured-buffer counters are not available in Mojo, whose kernels receive buffers as plain pointers`: `AppendStructuredBuffer.Append`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (tile: Pair[N]) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become kernel locals, and`: `shared-struct-array`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (tile: float[N][N]) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become kernel locals,`: `shared-2d-array`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (tile: vec4[N]) has no Mojo spelling; only uniform values, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which become kernel locals, and`: `shared-vector-array`
- `project.translate.mojo-refused: MojoRefusal: Mojo resource array binding count must resolve to a compile-time integer, got 'N'`: `constant-array-size`
- `project.translate.mojo-refused: MojoRefusal: Unsupported Mojo buffer counter call buffer_increment_counter on RWStructuredBuffer obj; structured-buffer counters are not available in Mojo, whose kernels receive buffers as plain pointers`: `RWStructuredBuffer.IncrementCounter`

</details>
