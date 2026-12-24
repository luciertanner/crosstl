<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# WGSL

Measured on commit [`22fd3af`](https://github.com/CrossGL/crosstl/commit/22fd3affb2e1692164cf82222b68c30a8e8b3f0a) at 2026-12-24T15:00:16Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/wgsl.rst) describes how CrossTL translates WGSL.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 417 | 0 | 0 | 1 | 372 on vulkan-lavapipe | naga (30.0.1) |
| input | 100.0 % | 417 | 0 | 0 | 1 | 375 on vulkan-lavapipe | naga (30.0.1) |

## Feature lists

- [Tint's WGSL built-in function definitions](https://github.com/google/dawn/blob/ff7c6960f62d4249f967a78448918eec21705a86/src/tint/lang/wgsl/wgsl.def), pinned at `ff7c6960f62d`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 34/34 | 34/34 |
| control-flow | 56/56 | 56/56 |
| function | 145/145 | 145/145 |
| graphics | 16/16 | 16/16 |
| operator | 48/48 | 48/48 |
| resource | 59/59 | 59/59 |
| stage | 3/3 | 3/3 |
| type | 56/56 | 56/56 |

## Translation pairs

The cells of the translation matrix that translate WGSL straight to another language or another language straight to it, measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| WGSL | CUDA | [95.6 %](../pairs/wgsl-to-cuda.md) | 219 | 10 | 0 | 0 | compile-only |
| WGSL | GLSL ES | [98.4 %](../pairs/wgsl-to-gles.md) | 361 | 6 | 0 | 2 | compile-only |
| WGSL | GLSL | [98.4 %](../pairs/wgsl-to-glsl.md) | 371 | 6 | 0 | 1 | yes |
| WGSL | HIP | [95.7 %](../pairs/wgsl-to-hip.md) | 222 | 10 | 0 | 0 | compile-only |
| WGSL | HLSL | [99.2 %](../pairs/wgsl-to-hlsl.md) | 357 | 1 | 2 | 1 | yes |
| WGSL | Metal | [100.0 %](../pairs/wgsl-to-metal.md) | 359 | 0 | 0 | 1 | compile-only |
| WGSL | Mojo | [88.3 %](../pairs/wgsl-to-mojo.md) | 204 | 22 | 5 | 0 | compile-only |
| WGSL | Rust | [94.7 %](../pairs/wgsl-to-rust.md) | 339 | 8 | 11 | 1 | yes |
| WGSL | Slang | [96.5 %](../pairs/wgsl-to-slang.md) | 360 | 8 | 5 | 1 | yes |
| WGSL | SPIR-V | [99.2 %](../pairs/wgsl-to-spirv.md) | 375 | 3 | 0 | 1 | yes |
| WGSL | WebGL | [100.0 %](../pairs/wgsl-to-webgl.md) | 15 | 0 | 0 | 0 | compile-only |
| CUDA | WGSL | [97.9 %](../pairs/cuda-to-wgsl.md) | 229 | 0 | 5 | 0 | yes |
| GLSL ES | WGSL | [100.0 %](../pairs/gles-to-wgsl.md) | 367 | 0 | 0 | 2 | compile-only |
| GLSL | WGSL | [99.7 %](../pairs/glsl-to-wgsl.md) | 378 | 1 | 0 | 1 | yes |
| HIP | WGSL | [97.9 %](../pairs/hip-to-wgsl.md) | 231 | 1 | 4 | 0 | yes |
| HLSL | WGSL | [89.3 %](../pairs/hlsl-to-wgsl.md) | 411 | 49 | 0 | 1 | yes |
| Metal | WGSL | [95.4 %](../pairs/metal-to-wgsl.md) | 351 | 14 | 3 | 1 | yes |
| Mojo | WGSL | [62.1 %](../pairs/mojo-to-wgsl.md) | 144 | 79 | 9 | 0 | yes |
| OpenCL C | WGSL | [94.6 %](../pairs/opencl-to-wgsl.md) | 228 | 9 | 4 | 0 | yes |
| Rust | WGSL | [86.3 %](../pairs/rust-to-wgsl.md) | 333 | 29 | 24 | 1 | yes |
| Slang | WGSL | [96.6 %](../pairs/slang-to-wgsl.md) | 375 | 7 | 6 | 1 | yes |
| SPIR-V | WGSL | [99.5 %](../pairs/spirv-to-wgsl.md) | 375 | 2 | 0 | 1 | yes |
| WebGL | WGSL | [100.0 %](../pairs/webgl-to-wgsl.md) | 257 | 0 | 0 | 0 | compile-only |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Untested, by reason:

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

### Input

Untested, by reason:

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`
