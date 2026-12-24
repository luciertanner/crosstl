# CrossTL translation matrix: OpenCL C to Mojo

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 92.2 %: 213 supported, 16 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>18 gaps: 16 refused, 2 wrong</summary>

Wrong, by cause:

- `use of unknown declaration 'ptr'` (2): `buffer-in-helper`, `shared-memory-in-helper`

Refused, by diagnostic:

- `project.translate.mojo-refused: MojoRefusal: Mojo dereference: operand of type ptr<f32> is not a pointer, and Mojo dereferences only a pointer, with p[]` (7): `buffer-element-argument`, `inout-argument-lvalues`, `inout-parameter`, `out-parameter-forwarding`, `pointer-arithmetic`, `pointer-local`, `void-return`
- `project.translate.mojo-refused: MojoRefusal: Mojo dereference: operand of type ptr<i32> is not a pointer, and Mojo dereferences only a pointer, with p[]` (3): `conditional-side-effect`, `indexed-compound-assignment`, `loop-condition-call`
- `project.translate.mojo-refused: MojoRefusal: Mojo workgroup-shared scalar 'cell': only shared arrays have a Mojo spelling, a stack_allocation in AddressSpace.SHARED` (3): `atomic-add`, `atomic-compare-exchange`, `atomic-min-max`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to '<feature>', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]` (2): `atomic_load`, `atomic_store`
- `project.translate.mojo-refused: MojoRefusal: Mojo dereference: operand of type ptr<Pair> is not a pointer, and Mojo dereferences only a pointer, with p[]`: `aggregate-inout-parameter`

</details>
