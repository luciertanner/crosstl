<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# GLSL ES

Measured on commit [`22fd3af`](https://github.com/CrossGL/crosstl/commit/22fd3affb2e1692164cf82222b68c30a8e8b3f0a) at 2026-12-24T15:00:16Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 550 | 0 | 0 | 7 | 438 linked in opengles-llvmpipe | glslangValidator (Glslang Version: 11:16.6.0) |
| input | 100.0 % | 550 | 0 | 0 | 7 | 438 linked in opengles-llvmpipe | glslangValidator (Glslang Version: 11:16.6.0) |

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 41/41 | 41/41 |
| control-flow | 59/59 | 59/59 |
| function | 225/225 | 225/225 |
| graphics | 41/41 | 41/41 |
| operator | 51/51 | 51/51 |
| resource | 65/65 | 65/65 |
| stage | 6/6 | 6/6 |
| type | 62/62 | 62/62 |

## Translation pairs

The cells of the translation matrix that translate GLSL ES straight to another language or another language straight to it, measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| GLSL ES | CUDA | [100.0 %](../pairs/gles-to-cuda.md) | 253 | 0 | 0 | 2 | compile-only |
| GLSL ES | GLSL | [100.0 %](../pairs/gles-to-glsl.md) | 550 | 0 | 0 | 7 | compile-only |
| GLSL ES | HIP | [100.0 %](../pairs/gles-to-hip.md) | 254 | 0 | 0 | 2 | compile-only |
| GLSL ES | HLSL | [100.0 %](../pairs/gles-to-hlsl.md) | 393 | 0 | 0 | 7 | compile-only |
| GLSL ES | Metal | [100.0 %](../pairs/gles-to-metal.md) | 397 | 0 | 0 | 6 | compile-only |
| GLSL ES | Mojo | [93.7 %](../pairs/gles-to-mojo.md) | 224 | 14 | 1 | 2 | compile-only |
| GLSL ES | Rust | [97.6 %](../pairs/gles-to-rust.md) | 408 | 9 | 1 | 5 | compile-only |
| GLSL ES | Slang | [98.5 %](../pairs/gles-to-slang.md) | 445 | 7 | 0 | 7 | compile-only |
| GLSL ES | SPIR-V | [100.0 %](../pairs/gles-to-spirv.md) | 482 | 0 | 0 | 7 | compile-only |
| GLSL ES | WebGL | [100.0 %](../pairs/gles-to-webgl.md) | 22 | 0 | 0 | 0 | compile-only |
| GLSL ES | WGSL | [100.0 %](../pairs/gles-to-wgsl.md) | 367 | 0 | 0 | 2 | compile-only |
| CUDA | GLSL ES | [100.0 %](../pairs/cuda-to-gles.md) | 255 | 0 | 0 | 2 | compile-only |
| GLSL | GLSL ES | [99.8 %](../pairs/glsl-to-gles.md) | 552 | 1 | 0 | 7 | compile-only |
| HIP | GLSL ES | [100.0 %](../pairs/hip-to-gles.md) | 256 | 0 | 0 | 2 | compile-only |
| HLSL | GLSL ES | [94.6 %](../pairs/hlsl-to-gles.md) | 388 | 22 | 0 | 7 | compile-only |
| Metal | GLSL ES | [98.0 %](../pairs/metal-to-gles.md) | 402 | 8 | 0 | 9 | compile-only |
| Mojo | GLSL ES | [68.7 %](../pairs/mojo-to-gles.md) | 167 | 76 | 0 | 2 | compile-only |
| OpenCL C | GLSL ES | [98.4 %](../pairs/opencl-to-gles.md) | 247 | 4 | 0 | 2 | compile-only |
| Rust | GLSL ES | [85.2 %](../pairs/rust-to-gles.md) | 380 | 61 | 5 | 5 | compile-only |
| Slang | GLSL ES | [97.2 %](../pairs/slang-to-gles.md) | 458 | 13 | 0 | 7 | compile-only |
| SPIR-V | GLSL ES | [99.6 %](../pairs/spirv-to-gles.md) | 467 | 2 | 0 | 7 | compile-only |
| WebGL | GLSL ES | [100.0 %](../pairs/webgl-to-gles.md) | 299 | 0 | 0 | 0 | compile-only |
| WGSL | GLSL ES | [98.4 %](../pairs/wgsl-to-gles.md) | 361 | 6 | 0 | 2 | compile-only |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Untested, by reason:

- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_EXT_clip_cull_distance` (2): `clip-distance`, `cull-distance`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_NV_fragment_shader_interlock` (2): `rasterizer-ordered-buffer`, `rasterizer-ordered-image`
- `the probe itself is rejected: ERROR: 0:10: '64-bit integer' : not supported with this profile: es`: `int64`
- `the probe itself is rejected: ERROR: 0:10: '64-bit unsigned integer' : not supported with this profile: es`: `uint64`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_OES_viewport_array`: `viewport-index`

### Input

Untested, by reason:

- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_EXT_clip_cull_distance` (2): `clip-distance`, `cull-distance`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_NV_fragment_shader_interlock` (2): `rasterizer-ordered-buffer`, `rasterizer-ordered-image`
- `the probe itself is rejected: ERROR: 0:10: '64-bit integer' : not supported with this profile: es`: `int64`
- `the probe itself is rejected: ERROR: 0:10: '64-bit unsigned integer' : not supported with this profile: es`: `uint64`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_OES_viewport_array`: `viewport-index`
