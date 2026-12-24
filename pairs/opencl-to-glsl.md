# CrossTL translation matrix: OpenCL C to GLSL

Measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature GLSL has too straight to GLSL, and glslangValidator checked the result. The compute probes of its language constructs also ran on a runtime, compared with GLSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.7 %: 251 supported, 2 refused, 4 wrong, 0 untested.

## Gaps

<details>
<summary>6 gaps: 2 refused, 4 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from glslangValidator, the translation computes different results from the native probe` (4): `aggregate-inout-parameter`, `struct-buffer-metal-vector`, `uniform-metal-vector`, `vector-conversion`

Refused, by diagnostic:

- `project.translate.opencl-image-read-unsupported: OpenCLImageReadUnsupportedError: read_imagef on tex: image1d_buffer_t has no CrossGL read (a depth image read returns one float, and a buffer image is not a texture) [project.translate.opencl-image-read-unsupported]`: `texel-buffer`
- `project.translate.opengl-private-pointer-unsupported: OpenGLPrivatePointerParameterError: OpenGL cannot prove the private pointer view offset for 'grow.a' into backing array 'values'`: `inout-argument-lvalues`

</details>
