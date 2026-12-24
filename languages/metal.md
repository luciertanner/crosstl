<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# Metal

Measured on commit [`22fd3af`](https://github.com/CrossGL/crosstl/commit/22fd3affb2e1692164cf82222b68c30a8e8b3f0a) at 2026-12-24T15:00:16Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/metal.rst) describes how CrossTL translates Metal.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 560 | 0 | 0 | 0 | 496 on metal-apple | metal (Apple metal version 32023.921 (metalfe-32023.921.6)) |
| input | 100.0 % | 560 | 0 | 0 | 0 | 496 on metal-apple | metal (Apple metal version 32023.921 (metalfe-32023.921.6)) |

## Feature lists

- [Metal Shading Language 4.1 standard library, from Apple metal version 32023.918 (metalfe-32023.918.1)](https://github.com/CrossGL/crosstl/blob/22fd3affb2e1692164cf82222b68c30a8e8b3f0a/tools/coverage/features/metal.txt), kept in this repository

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 38/38 | 38/38 |
| control-flow | 62/62 | 62/62 |
| function | 224/224 | 224/224 |
| graphics | 45/45 | 45/45 |
| operator | 51/51 | 51/51 |
| resource | 66/66 | 66/66 |
| stage | 7/7 | 7/7 |
| type | 67/67 | 67/67 |

## Translation pairs

The cells of the translation matrix that translate Metal straight to another language or another language straight to it, measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| Metal | CUDA | [98.6 %](../pairs/metal-to-cuda.md) | 287 | 4 | 0 | 0 | compile-only |
| Metal | GLSL ES | [98.0 %](../pairs/metal-to-gles.md) | 402 | 8 | 0 | 9 | compile-only |
| Metal | GLSL | [99.8 %](../pairs/metal-to-glsl.md) | 438 | 1 | 0 | 3 | yes |
| Metal | HIP | [98.6 %](../pairs/metal-to-hip.md) | 288 | 4 | 0 | 0 | compile-only |
| Metal | HLSL | [99.7 %](../pairs/metal-to-hlsl.md) | 398 | 1 | 0 | 0 | yes |
| Metal | Mojo | [84.8 %](../pairs/metal-to-mojo.md) | 229 | 36 | 5 | 0 | compile-only |
| Metal | Rust | [81.8 %](../pairs/metal-to-rust.md) | 336 | 73 | 2 | 2 | yes |
| Metal | Slang | [95.5 %](../pairs/metal-to-slang.md) | 421 | 16 | 4 | 0 | yes |
| Metal | SPIR-V | [97.8 %](../pairs/metal-to-spirv.md) | 441 | 7 | 3 | 0 | yes |
| Metal | WebGL | [100.0 %](../pairs/metal-to-webgl.md) | 15 | 0 | 0 | 3 | compile-only |
| Metal | WGSL | [95.4 %](../pairs/metal-to-wgsl.md) | 351 | 14 | 3 | 1 | yes |
| CUDA | Metal | [100.0 %](../pairs/cuda-to-metal.md) | 274 | 0 | 0 | 0 | compile-only |
| GLSL ES | Metal | [100.0 %](../pairs/gles-to-metal.md) | 397 | 0 | 0 | 6 | compile-only |
| GLSL | Metal | [100.0 %](../pairs/glsl-to-metal.md) | 428 | 0 | 0 | 0 | compile-only |
| HIP | Metal | [99.6 %](../pairs/hip-to-metal.md) | 274 | 0 | 1 | 0 | compile-only |
| HLSL | Metal | [100.0 %](../pairs/hlsl-to-metal.md) | 392 | 0 | 0 | 0 | compile-only |
| Mojo | Metal | [69.0 %](../pairs/mojo-to-metal.md) | 180 | 79 | 2 | 0 | compile-only |
| OpenCL C | Metal | [98.6 %](../pairs/opencl-to-metal.md) | 279 | 2 | 2 | 0 | compile-only |
| Rust | Metal | [84.2 %](../pairs/rust-to-metal.md) | 356 | 43 | 24 | 2 | compile-only |
| Slang | Metal | [98.9 %](../pairs/slang-to-metal.md) | 439 | 4 | 1 | 0 | compile-only |
| SPIR-V | Metal | [100.0 %](../pairs/spirv-to-metal.md) | 425 | 0 | 0 | 9 | compile-only |
| WebGL | Metal | [100.0 %](../pairs/webgl-to-metal.md) | 262 | 0 | 0 | 0 | compile-only |
| WGSL | Metal | [100.0 %](../pairs/wgsl-to-metal.md) | 359 | 0 | 0 | 1 | compile-only |
