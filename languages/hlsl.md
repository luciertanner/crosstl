<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# HLSL

Measured on commit [`22fd3af`](https://github.com/CrossGL/crosstl/commit/22fd3affb2e1692164cf82222b68c30a8e8b3f0a) at 2026-12-24T15:00:16Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/directx.rst) describes how CrossTL translates HLSL.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 842 | 0 | 0 | 0 | 545 on d3d12-warp, 394 on vulkan-lavapipe | dxc (libdxcompiler.so: 1.9(5191-d355aa83)(1.9.0.5191)) |
| input | 100.0 % | 842 | 0 | 0 | 0 | 545 on d3d12-warp, 394 on vulkan-lavapipe | dxc (libdxcompiler.so: 1.9(5191-d355aa83)(1.9.0.5191)) |

## Feature lists

- [DXC v1.9.2602.24 intrinsic table](https://github.com/microsoft/DirectXShaderCompiler/blob/d355aa8364d34df3f0822ba0de8d1dfc75ae6f48/utils/hct/gen_intrin_main.txt), pinned at `d355aa8364d3`
- [DXC v1.10.2605.37 (Shader Model 6.10 preview) intrinsic table](https://github.com/microsoft/DirectXShaderCompiler/blob/c4d8f4f99aa221da58cd540bf2099a2889632ab6/utils/hct/gen_intrin_main.txt), pinned at `c4d8f4f99aa2`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 22/22 | 22/22 |
| control-flow | 62/62 | 62/62 |
| function | 205/205 | 205/205 |
| graphics | 63/63 | 63/63 |
| method | 291/291 | 291/291 |
| operator | 50/50 | 50/50 |
| resource | 69/69 | 69/69 |
| stage | 14/14 | 14/14 |
| type | 66/66 | 66/66 |

## Translation pairs

The cells of the translation matrix that translate HLSL straight to another language or another language straight to it, measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| HLSL | CUDA | [100.0 %](../pairs/hlsl-to-cuda.md) | 251 | 0 | 0 | 0 | compile-only |
| HLSL | GLSL ES | [94.6 %](../pairs/hlsl-to-gles.md) | 388 | 22 | 0 | 7 | compile-only |
| HLSL | GLSL | [100.0 %](../pairs/hlsl-to-glsl.md) | 455 | 0 | 0 | 0 | yes |
| HLSL | HIP | [100.0 %](../pairs/hlsl-to-hip.md) | 252 | 0 | 0 | 0 | compile-only |
| HLSL | Metal | [100.0 %](../pairs/hlsl-to-metal.md) | 392 | 0 | 0 | 0 | compile-only |
| HLSL | Mojo | [92.1 %](../pairs/hlsl-to-mojo.md) | 209 | 16 | 2 | 0 | compile-only |
| HLSL | Rust | [86.3 %](../pairs/hlsl-to-rust.md) | 486 | 70 | 7 | 0 | yes |
| HLSL | Slang | [97.6 %](../pairs/hlsl-to-slang.md) | 518 | 10 | 3 | 0 | yes |
| HLSL | SPIR-V | [97.8 %](../pairs/hlsl-to-spirv.md) | 452 | 8 | 2 | 0 | yes |
| HLSL | WebGL | [93.3 %](../pairs/hlsl-to-webgl.md) | 14 | 1 | 0 | 0 | compile-only |
| HLSL | WGSL | [89.3 %](../pairs/hlsl-to-wgsl.md) | 411 | 49 | 0 | 1 | yes |
| CUDA | HLSL | [99.6 %](../pairs/cuda-to-hlsl.md) | 275 | 0 | 1 | 0 | yes |
| GLSL ES | HLSL | [100.0 %](../pairs/gles-to-hlsl.md) | 393 | 0 | 0 | 7 | compile-only |
| GLSL | HLSL | [97.1 %](../pairs/glsl-to-hlsl.md) | 428 | 0 | 13 | 0 | yes |
| HIP | HLSL | [99.6 %](../pairs/hip-to-hlsl.md) | 276 | 0 | 1 | 0 | yes |
| Metal | HLSL | [99.7 %](../pairs/metal-to-hlsl.md) | 398 | 1 | 0 | 0 | yes |
| Mojo | HLSL | [67.8 %](../pairs/mojo-to-hlsl.md) | 154 | 62 | 11 | 0 | yes |
| Rust | HLSL | [73.3 %](../pairs/rust-to-hlsl.md) | 373 | 111 | 25 | 0 | yes |
| Slang | HLSL | [95.0 %](../pairs/slang-to-hlsl.md) | 516 | 11 | 16 | 0 | yes |
| SPIR-V | HLSL | [97.1 %](../pairs/spirv-to-hlsl.md) | 431 | 0 | 13 | 0 | yes |
| WebGL | HLSL | [100.0 %](../pairs/webgl-to-hlsl.md) | 258 | 0 | 0 | 0 | compile-only |
| WGSL | HLSL | [99.2 %](../pairs/wgsl-to-hlsl.md) | 357 | 1 | 2 | 1 | yes |
