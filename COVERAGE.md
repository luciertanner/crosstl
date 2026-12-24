# CrossTL coverage

Measured on commit [`22fd3af`](https://github.com/CrossGL/crosstl/commit/22fd3affb2e1692164cf82222b68c30a8e8b3f0a) at 2026-12-24T15:00:16Z (CrossTL 3.9.1) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml), which publishes this file on every push to `main` and nightly. Run `python -m tools.coverage run` to measure locally.

Every feature in a pinned upstream feature list gets a generated probe. For output, CrossTL translates a CrossGL probe to the language; for input, it imports a native probe and translates it back. The native SPIR-V probe is the module glslang compiles the GLSL probe to, and its round trip must keep the feature's instruction. The language's reference tool then validates the result:

- **supported**: the reference tool accepts the translation, which keeps the built-ins and decorations the feature needs once compiled and, where it runs, computes what the native probe computes;
- **refused**: CrossTL rejects the feature with a diagnostic;
- **wrong**: CrossTL produces output the reference tool rejects, that loses a built-in or decoration the feature needs or that computes other results, writes a placeholder comment in place of the feature, or fails without a diagnostic;
- **untested**: no probe can be built for the feature yet, or the reference tool rejects the probe itself.

Score = supported / (supported + refused + wrong). Untested features are shown separately and do not count. The CrossGL IR row covers the union of every language's output features, merged into semantic features through the SPIR-V each native probe lowers to; a semantic feature is expressible when its CrossGL probe translates correctly to at least one language that has it, or to valid SPIR-V that lowers to the same semantic feature.

The Executed column counts the compute probes that also ran on a runtime of Core's conformance harness, on the GPU or on Mesa's software drivers. A supported compute probe whose translation reads the native probe's input buffers runs next to the native probe on the same inputs, and a translation that binds other resources or writes other results is wrong. HLSL, Slang, WGSL and Rust probes run as the SPIR-V their reference compiler writes for them, and so do GLSL probes that llvmpipe's OpenGL rejects. HLSL probes also run as HLSL on Direct3D 12 WARP, and a row that ran on more than one runtime counts its probes per runtime; a probe that diverges on either is wrong. The harness has no runtime for the language of a compile-only row, so the reference tool alone decides its score; 0 means that no supported probe of the row could run. A linked count is of the GLSL graphics probes and of every GLSL ES and WebGL probe whose native probe and translation Mesa's llvmpipe compiled and linked, each stage alone as a separable program, in an OpenGL 4.5 or OpenGL ES 3.2 context; a translation the driver rejects or cannot link where the native probe links is wrong.

| Language | Direction | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| CUDA | output | 100.0 % | 733 | 0 | 0 | 0 | compile-only |
| CUDA | input | 100.0 % | 733 | 0 | 0 | 0 | compile-only |
| GLSL ES | output | 100.0 % | 550 | 0 | 0 | 7 | 438 linked in opengles-llvmpipe |
| GLSL ES | input | 100.0 % | 550 | 0 | 0 | 7 | 438 linked in opengles-llvmpipe |
| GLSL | output | 100.0 % | 619 | 0 | 0 | 0 | 402 on opengl-llvmpipe, 89 on vulkan-lavapipe; 74 linked in opengl-llvmpipe |
| GLSL | input | 100.0 % | 619 | 0 | 0 | 0 | 402 on opengl-llvmpipe, 89 on vulkan-lavapipe; 74 linked in opengl-llvmpipe |
| HIP | output | 100.0 % | 582 | 0 | 0 | 0 | compile-only |
| HIP | input | 100.0 % | 582 | 0 | 0 | 0 | compile-only |
| HLSL | output | 100.0 % | 842 | 0 | 0 | 0 | 545 on d3d12-warp, 394 on vulkan-lavapipe |
| HLSL | input | 100.0 % | 842 | 0 | 0 | 0 | 545 on d3d12-warp, 394 on vulkan-lavapipe |
| Metal | output | 100.0 % | 560 | 0 | 0 | 0 | 496 on metal-apple |
| Metal | input | 100.0 % | 560 | 0 | 0 | 0 | 496 on metal-apple |
| Mojo | output | 93.2 % | 313 | 23 | 0 | 0 | compile-only |
| Mojo | input | 83.3 % | 280 | 56 | 0 | 0 | compile-only |
| OpenCL C | output | not measured | | | | | |
| OpenCL C | input | 84.2 % | 633 | 119 | 0 | 0 | compile-only |
| Rust | output | 84.0 % | 774 | 43 | 104 | 11 | 662 on vulkan-lavapipe |
| Rust | input | 79.6 % | 733 | 183 | 5 | 11 | 640 on vulkan-lavapipe |
| Slang | output | 95.1 % | 678 | 34 | 1 | 9 | 490 on vulkan-lavapipe |
| Slang | input | 94.7 % | 675 | 38 | 0 | 9 | 489 on vulkan-lavapipe |
| SPIR-V | output | 100.0 % | 580 | 0 | 0 | 3 | 463 on vulkan-lavapipe |
| SPIR-V | input | 100.0 % | 582 | 0 | 0 | 1 | 465 on vulkan-lavapipe |
| WebGL | output | 100.0 % | 299 | 0 | 0 | 0 | 299 linked in opengles-llvmpipe |
| WebGL | input | 100.0 % | 299 | 0 | 0 | 0 | 299 linked in opengles-llvmpipe |
| WGSL | output | 100.0 % | 417 | 0 | 0 | 1 | 372 on vulkan-lavapipe |
| WGSL | input | 100.0 % | 417 | 0 | 0 | 1 | 375 on vulkan-lavapipe |
| CrossGL IR | expressiveness | 93.1 % | 1567 | 72 | 44 | 18 |  |

OpenCL C output is not measured: the OpenCL C generator has no output probes yet.

Each language also has [a page of its own](languages/index.md) with its scores by category, the translation matrix cells it is the source or target of, and its gaps.

## Translation matrix

CrossTL translates a file of one language straight to another: the source language's frontend imports it to CrossGL and the target language's code generator writes it out. A cell measures this for the features of the source's input row that the target has too, matched by the semantic feature the CrossGL IR row groups features by. CrossTL translates the source's native probe to the target in one call, and the target's reference tool checks the result as it checks the target's output row. WebGL has no storage buffers, so a cell into WebGL translates a probe of a function that reads uniform arrays instead, once the source's own tool accepts it. A feature that the source's input row leaves untested is untested in the source's cells, and so is a stage whose modes the source leaves to the pipeline while the target states them in the shader (Metal tessellation into GLSL). Where both languages lower to SPIR-V (GLSL, HLSL, Rust, Slang, SPIR-V and WGSL), the native probe and its translation also run on the same runtime and must compute the same results. No runtime here runs a Metal, CUDA, HIP, OpenCL C or Mojo probe beside a translation, so into those languages a language construct's translation runs with the target's own probe of the construct instead, and the other features are only compiled. A cell into any other language is compile-only.

Rows are source languages and columns are target languages. Each score links to the cell's gaps. A score in italics is the source's input row, which translates back into the source language (OpenCL C into HLSL), `none` marks two languages that share no feature, and an empty cell was not measured. The Coverage workflow measures the matrix nightly and whenever a push to main finds it more than 6 hours old; this one was measured on commit [`8f9baeb`](https://github.com/CrossGL/crosstl/commit/8f9baeb25852fd0be810e23b5ad4cd3ecc5e6f13) at 2026-12-24T09:11:33Z.

| Source \ Target | CUDA | GLSL ES | GLSL | HIP | HLSL | Metal | Mojo | Rust | Slang | SPIR-V | WebGL | WGSL |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| CUDA | *100.0 %* | [100.0 %](pairs/cuda-to-gles.md) | [100.0 %](pairs/cuda-to-glsl.md) | [100.0 %](pairs/cuda-to-hip.md) | [99.6 %](pairs/cuda-to-hlsl.md) | [100.0 %](pairs/cuda-to-metal.md) | [89.8 %](pairs/cuda-to-mojo.md) | [79.5 %](pairs/cuda-to-rust.md) | [100.0 %](pairs/cuda-to-slang.md) | [98.0 %](pairs/cuda-to-spirv.md) | none | [97.9 %](pairs/cuda-to-wgsl.md) |
| GLSL ES | [100.0 %](pairs/gles-to-cuda.md) | *100.0 %* | [100.0 %](pairs/gles-to-glsl.md) | [100.0 %](pairs/gles-to-hip.md) | [100.0 %](pairs/gles-to-hlsl.md) | [100.0 %](pairs/gles-to-metal.md) | [93.7 %](pairs/gles-to-mojo.md) | [97.6 %](pairs/gles-to-rust.md) | [98.5 %](pairs/gles-to-slang.md) | [100.0 %](pairs/gles-to-spirv.md) | [100.0 %](pairs/gles-to-webgl.md) | [100.0 %](pairs/gles-to-wgsl.md) |
| GLSL | [100.0 %](pairs/glsl-to-cuda.md) | [99.8 %](pairs/glsl-to-gles.md) | *100.0 %* | [100.0 %](pairs/glsl-to-hip.md) | [97.1 %](pairs/glsl-to-hlsl.md) | [100.0 %](pairs/glsl-to-metal.md) | [93.8 %](pairs/glsl-to-mojo.md) | [93.0 %](pairs/glsl-to-rust.md) | [97.6 %](pairs/glsl-to-slang.md) | [99.8 %](pairs/glsl-to-spirv.md) | [100.0 %](pairs/glsl-to-webgl.md) | [99.7 %](pairs/glsl-to-wgsl.md) |
| HIP | [100.0 %](pairs/hip-to-cuda.md) | [100.0 %](pairs/hip-to-gles.md) | [100.0 %](pairs/hip-to-glsl.md) | *100.0 %* | [99.6 %](pairs/hip-to-hlsl.md) | [99.6 %](pairs/hip-to-metal.md) | [88.8 %](pairs/hip-to-mojo.md) | [78.7 %](pairs/hip-to-rust.md) | [100.0 %](pairs/hip-to-slang.md) | [97.7 %](pairs/hip-to-spirv.md) | none | [97.9 %](pairs/hip-to-wgsl.md) |
| HLSL | [100.0 %](pairs/hlsl-to-cuda.md) | [94.6 %](pairs/hlsl-to-gles.md) | [100.0 %](pairs/hlsl-to-glsl.md) | [100.0 %](pairs/hlsl-to-hip.md) | *100.0 %* | [100.0 %](pairs/hlsl-to-metal.md) | [92.1 %](pairs/hlsl-to-mojo.md) | [86.3 %](pairs/hlsl-to-rust.md) | [97.6 %](pairs/hlsl-to-slang.md) | [97.8 %](pairs/hlsl-to-spirv.md) | [93.3 %](pairs/hlsl-to-webgl.md) | [89.3 %](pairs/hlsl-to-wgsl.md) |
| Metal | [98.6 %](pairs/metal-to-cuda.md) | [98.0 %](pairs/metal-to-gles.md) | [99.8 %](pairs/metal-to-glsl.md) | [98.6 %](pairs/metal-to-hip.md) | [99.7 %](pairs/metal-to-hlsl.md) | *100.0 %* | [84.8 %](pairs/metal-to-mojo.md) | [81.8 %](pairs/metal-to-rust.md) | [95.5 %](pairs/metal-to-slang.md) | [97.8 %](pairs/metal-to-spirv.md) | [100.0 %](pairs/metal-to-webgl.md) | [95.4 %](pairs/metal-to-wgsl.md) |
| Mojo | [77.1 %](pairs/mojo-to-cuda.md) | [68.7 %](pairs/mojo-to-gles.md) | [67.5 %](pairs/mojo-to-glsl.md) | [76.5 %](pairs/mojo-to-hip.md) | [67.8 %](pairs/mojo-to-hlsl.md) | [69.0 %](pairs/mojo-to-metal.md) | *83.3 %* | [58.0 %](pairs/mojo-to-rust.md) | [70.4 %](pairs/mojo-to-slang.md) | [65.9 %](pairs/mojo-to-spirv.md) | none | [62.1 %](pairs/mojo-to-wgsl.md) |
| OpenCL C | [95.7 %](pairs/opencl-to-cuda.md) | [98.4 %](pairs/opencl-to-gles.md) | [97.7 %](pairs/opencl-to-glsl.md) | [95.7 %](pairs/opencl-to-hip.md) | *84.2 %* | [98.6 %](pairs/opencl-to-metal.md) | [92.2 %](pairs/opencl-to-mojo.md) | [83.9 %](pairs/opencl-to-rust.md) | [94.8 %](pairs/opencl-to-slang.md) | [95.1 %](pairs/opencl-to-spirv.md) | none | [94.6 %](pairs/opencl-to-wgsl.md) |
| Rust | [89.8 %](pairs/rust-to-cuda.md) | [85.2 %](pairs/rust-to-gles.md) | [80.4 %](pairs/rust-to-glsl.md) | [90.0 %](pairs/rust-to-hip.md) | [73.3 %](pairs/rust-to-hlsl.md) | [84.2 %](pairs/rust-to-metal.md) | [78.4 %](pairs/rust-to-mojo.md) | *79.6 %* | [80.3 %](pairs/rust-to-slang.md) | [77.1 %](pairs/rust-to-spirv.md) | [85.7 %](pairs/rust-to-webgl.md) | [86.3 %](pairs/rust-to-wgsl.md) |
| Slang | [98.9 %](pairs/slang-to-cuda.md) | [97.2 %](pairs/slang-to-gles.md) | [97.7 %](pairs/slang-to-glsl.md) | [98.5 %](pairs/slang-to-hip.md) | [95.0 %](pairs/slang-to-hlsl.md) | [98.9 %](pairs/slang-to-metal.md) | [93.4 %](pairs/slang-to-mojo.md) | [89.1 %](pairs/slang-to-rust.md) | *94.7 %* | [96.8 %](pairs/slang-to-spirv.md) | [88.2 %](pairs/slang-to-webgl.md) | [96.6 %](pairs/slang-to-wgsl.md) |
| SPIR-V | [100.0 %](pairs/spirv-to-cuda.md) | [99.6 %](pairs/spirv-to-gles.md) | [100.0 %](pairs/spirv-to-glsl.md) | [100.0 %](pairs/spirv-to-hip.md) | [97.1 %](pairs/spirv-to-hlsl.md) | [100.0 %](pairs/spirv-to-metal.md) | [91.5 %](pairs/spirv-to-mojo.md) | [88.7 %](pairs/spirv-to-rust.md) | [94.7 %](pairs/spirv-to-slang.md) | *100.0 %* | [100.0 %](pairs/spirv-to-webgl.md) | [99.5 %](pairs/spirv-to-wgsl.md) |
| WebGL | [0.0 %](pairs/webgl-to-cuda.md) | [100.0 %](pairs/webgl-to-gles.md) | [100.0 %](pairs/webgl-to-glsl.md) | [0.0 %](pairs/webgl-to-hip.md) | [100.0 %](pairs/webgl-to-hlsl.md) | [100.0 %](pairs/webgl-to-metal.md) | [97.1 %](pairs/webgl-to-mojo.md) | [97.6 %](pairs/webgl-to-rust.md) | [100.0 %](pairs/webgl-to-slang.md) | [100.0 %](pairs/webgl-to-spirv.md) | *100.0 %* | [100.0 %](pairs/webgl-to-wgsl.md) |
| WGSL | [95.6 %](pairs/wgsl-to-cuda.md) | [98.4 %](pairs/wgsl-to-gles.md) | [98.4 %](pairs/wgsl-to-glsl.md) | [95.7 %](pairs/wgsl-to-hip.md) | [99.2 %](pairs/wgsl-to-hlsl.md) | [100.0 %](pairs/wgsl-to-metal.md) | [88.3 %](pairs/wgsl-to-mojo.md) | [94.7 %](pairs/wgsl-to-rust.md) | [96.5 %](pairs/wgsl-to-slang.md) | [99.2 %](pairs/wgsl-to-spirv.md) | [100.0 %](pairs/wgsl-to-webgl.md) | *100.0 %* |

## Trend

![CrossTL coverage over time per language and direction](trend.svg)

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones. Untested features are left out, and a blank cell means none of the category's features could be measured.

| Language | Direction | compute | control-flow | function | graphics | method | operator | resource | stage | type |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| CUDA | output | 31/31 | 60/60 | 512/512 | | | 34/34 | 47/47 | 1/1 | 48/48 |
| CUDA | input | 31/31 | 60/60 | 512/512 | | | 34/34 | 47/47 | 1/1 | 48/48 |
| GLSL ES | output | 41/41 | 59/59 | 225/225 | 41/41 | | 51/51 | 65/65 | 6/6 | 62/62 |
| GLSL ES | input | 41/41 | 59/59 | 225/225 | 41/41 | | 51/51 | 65/65 | 6/6 | 62/62 |
| GLSL | output | 41/41 | 59/59 | 251/251 | 69/69 | | 51/51 | 69/69 | 14/14 | 65/65 |
| GLSL | input | 41/41 | 59/59 | 251/251 | 69/69 | | 51/51 | 69/69 | 14/14 | 65/65 |
| HIP | output | 31/31 | 60/60 | 361/361 | | | 34/34 | 47/47 | 1/1 | 48/48 |
| HIP | input | 31/31 | 60/60 | 361/361 | | | 34/34 | 47/47 | 1/1 | 48/48 |
| HLSL | output | 22/22 | 62/62 | 205/205 | 63/63 | 291/291 | 50/50 | 69/69 | 14/14 | 66/66 |
| HLSL | input | 22/22 | 62/62 | 205/205 | 63/63 | 291/291 | 50/50 | 69/69 | 14/14 | 66/66 |
| Metal | output | 38/38 | 62/62 | 224/224 | 45/45 | | 51/51 | 66/66 | 7/7 | 67/67 |
| Metal | input | 38/38 | 62/62 | 224/224 | 45/45 | | 51/51 | 66/66 | 7/7 | 67/67 |
| Mojo | output | 28/28 | 47/47 | 112/135 | | | 42/42 | 31/31 | 1/1 | 52/52 |
| Mojo | input | 27/28 | 43/47 | 113/135 | | | 36/42 | 31/31 | 1/1 | 29/52 |
| OpenCL C | input | 27/31 | 55/57 | 405/515 | | | 44/44 | 46/47 | 1/1 | 55/57 |
| Rust | output | 29/29 | 54/54 | 438/584 | 64/64 | | 47/47 | 64/64 | 14/14 | 64/65 |
| Rust | input | 28/29 | 49/54 | 473/584 | 12/64 | | 45/47 | 60/64 | 5/14 | 61/65 |
| Slang | output | 37/37 | 62/62 | 310/343 | 66/67 | | 51/51 | 68/69 | 14/14 | 70/70 |
| Slang | input | 37/37 | 62/62 | 306/343 | 66/67 | | 51/51 | 69/69 | 14/14 | 70/70 |
| SPIR-V | output | 41/41 | 62/62 | 199/199 | 73/73 | | 52/52 | 69/69 | 14/14 | 70/70 |
| SPIR-V | input | 41/41 | 62/62 | 201/201 | 73/73 | | 52/52 | 69/69 | 14/14 | 70/70 |
| WebGL | output | | 58/58 | 89/89 | 12/12 | | 50/50 | 33/33 | 2/2 | 55/55 |
| WebGL | input | | 58/58 | 89/89 | 12/12 | | 50/50 | 33/33 | 2/2 | 55/55 |
| WGSL | output | 34/34 | 56/56 | 145/145 | 16/16 | | 48/48 | 59/59 | 3/3 | 56/56 |
| WGSL | input | 34/34 | 56/56 | 145/145 | 16/16 | | 48/48 | 59/59 | 3/3 | 56/56 |
| CrossGL IR | expressiveness | 41/41 | 62/62 | 1071/1187 | 73/73 | 113/113 | 52/52 | 69/69 | 14/14 | 72/72 |

## Feature lists

| Language | Feature list | Pinned at |
|---|---|---|
| CUDA | [LLVM 23.1.3 device-side CUDA Math API wrappers](https://github.com/llvm/llvm-project/blob/0d261d1ca552c95a8f007e061c787ac7132fbcbc/clang/lib/Headers/__clang_cuda_math.h) | `0d261d1ca552` |
| CUDA | [LLVM 23.1.3 CUDA intrinsic and atomic wrappers](https://github.com/llvm/llvm-project/blob/0d261d1ca552c95a8f007e061c787ac7132fbcbc/clang/lib/Headers/__clang_cuda_device_functions.h) | `0d261d1ca552` |
| CUDA | [LLVM 23.1.3 CUDA warp, cache-hinted load and store, and funnel shift intrinsics](https://github.com/llvm/llvm-project/blob/0d261d1ca552c95a8f007e061c787ac7132fbcbc/clang/lib/Headers/__clang_cuda_intrinsics.h) | `0d261d1ca552` |
| GLSL | [GLSL 4.60 specification, chapter 8 (built-in functions)](https://github.com/KhronosGroup/GLSL/blob/0099bf83b0288469917fc2e2972cb0a2b74d6711/chapters/builtinfunctions.adoc) | `0099bf83b028` |
| GLSL | [GL_EXT_shader_quad_control (quad votes)](https://github.com/KhronosGroup/GLSL/blob/0099bf83b0288469917fc2e2972cb0a2b74d6711/extensions/ext/GLSL_EXT_shader_quad_control.txt) | `0099bf83b028` |
| GLSL | [GL_KHR_shader_subgroup (section 8.18, shader invocation group functions)](https://github.com/KhronosGroup/GLSL/blob/0099bf83b0288469917fc2e2972cb0a2b74d6711/extensions/khr/GL_KHR_shader_subgroup.txt) | `0099bf83b028` |
| GLSL | [GL_NV_shader_subgroup_partitioned (partitioned subgroup operations)](https://github.com/KhronosGroup/GLSL/blob/0099bf83b0288469917fc2e2972cb0a2b74d6711/extensions/nv/GL_NV_shader_subgroup_partitioned.txt) | `0099bf83b028` |
| GLSL | [GL_KHR_shader_subgroup_rotate (subgroup rotations)](https://github.com/KhronosGroup/GLSL/blob/0099bf83b0288469917fc2e2972cb0a2b74d6711/extensions/khr/GL_KHR_shader_subgroup_rotate.txt) | `0099bf83b028` |
| HIP | [LLVM 17.0.6 device-side HIP math functions and intrinsics](https://github.com/llvm/llvm-project/blob/6009708b4367171ccdbf4b5905cb6a803753fe18/clang/lib/Headers/__clang_hip_math.h) | `6009708b4367` |
| HIP | [ROCm 5.7.1 HIP atomic functions](https://github.com/ROCm/clr/blob/1949b1621a802ffb1492616adbae6154bfbe64ef/hipamd/include/hip/amd_detail/amd_hip_atomic.h) | `1949b1621a80` |
| HIP | [ROCm 5.7.1 HIP device functions (integer intrinsics, conversions, barriers)](https://github.com/ROCm/clr/blob/1949b1621a802ffb1492616adbae6154bfbe64ef/hipamd/include/hip/amd_detail/amd_device_functions.h) | `1949b1621a80` |
| HIP | [ROCm 5.7.1 HIP warp shuffles and lane permutes](https://github.com/ROCm/clr/blob/1949b1621a802ffb1492616adbae6154bfbe64ef/hipamd/include/hip/amd_detail/amd_warp_functions.h) | `1949b1621a80` |
| HLSL | [DXC v1.9.2602.24 intrinsic table](https://github.com/microsoft/DirectXShaderCompiler/blob/d355aa8364d34df3f0822ba0de8d1dfc75ae6f48/utils/hct/gen_intrin_main.txt) | `d355aa8364d3` |
| HLSL | [DXC v1.10.2605.37 (Shader Model 6.10 preview) intrinsic table](https://github.com/microsoft/DirectXShaderCompiler/blob/c4d8f4f99aa221da58cd540bf2099a2889632ab6/utils/hct/gen_intrin_main.txt) | `c4d8f4f99aa2` |
| Metal | [Metal Shading Language 4.1 standard library, from Apple metal version 32023.918 (metalfe-32023.918.1)](https://github.com/CrossGL/crosstl/blob/22fd3affb2e1692164cf82222b68c30a8e8b3f0a/tools/coverage/features/metal.txt) | this repository |
| Mojo | [Mojo 1.2.0 std.atomic functions and Atomic methods](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/atomic/atomic.mojo) | `527d069ee11a` |
| Mojo | [Mojo 1.2.0 std.atomic public API](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/atomic/__init__.mojo) | `527d069ee11a` |
| Mojo | [Mojo 1.2.0 std.bit functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/bit/bit.mojo) | `527d069ee11a` |
| Mojo | [Mojo 1.2.0 std.bit public API](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/bit/__init__.mojo) | `527d069ee11a` |
| Mojo | [MAX 26.7.0 max.gpu.primitives.block functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/primitives/block.mojo) | `527d069ee11a` |
| Mojo | [MAX 26.7.0 max.gpu.primitives.id functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/primitives/id.mojo) | `527d069ee11a` |
| Mojo | [Mojo 1.2.0 GPU index functions max.gpu re-exports](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/_gpu/primitives/id.mojo) | `527d069ee11a` |
| Mojo | [MAX 26.7.0 max.gpu synchronization functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/sync/sync.mojo) | `527d069ee11a` |
| Mojo | [MAX 26.7.0 max.gpu.sync public API](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/sync/__init__.mojo) | `527d069ee11a` |
| Mojo | [MAX 26.7.0 max.gpu.primitives.warp functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/max/mojo/max/gpu/primitives/warp.mojo) | `527d069ee11a` |
| Mojo | [Mojo 1.2.0 std.math functions](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/math/math.mojo) | `527d069ee11a` |
| Mojo | [Mojo 1.2.0 std.math public API](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/math/__init__.mojo) | `527d069ee11a` |
| Mojo | [Mojo 1.2.0 floating-point predicates std.math re-exports](https://github.com/modular/modular/blob/527d069ee11a41ac5320af1f9402db0a66b2b868/Mojo/stdlib/std/utils/numerics.mojo) | `527d069ee11a` |
| OpenCL C | [LLVM 18.1.3 OpenCL C built-in function declarations](https://github.com/llvm/llvm-project/blob/c13b7485b87909fcf739f62cfa382b55407433c0/clang/lib/Headers/opencl-c.h) | `c13b7485b879` |
| OpenCL C | [LLVM 18.1.3 OpenCL C as_type operators and printf](https://github.com/llvm/llvm-project/blob/c13b7485b87909fcf739f62cfa382b55407433c0/clang/lib/Headers/opencl-c-base.h) | `c13b7485b879` |
| OpenCL C | [LLVM 18.1.3 OpenCL C pipe, enqueue and address-space built-ins](https://github.com/llvm/llvm-project/blob/c13b7485b87909fcf739f62cfa382b55407433c0/clang/include/clang/Basic/Builtins.def) | `c13b7485b879` |
| OpenCL C | [LLVM 18.1.3 OpenCL C keyword operators](https://github.com/llvm/llvm-project/blob/c13b7485b87909fcf739f62cfa382b55407433c0/clang/include/clang/Basic/TokenKinds.def) | `c13b7485b879` |
| Rust | [rust-gpu 0.11.0 spirv_std::arch](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch.rs) | `62401280ab4b` |
| Rust | [rust-gpu 0.11.0 spirv_std::arch, module atomics](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/atomics.rs) | `62401280ab4b` |
| Rust | [rust-gpu 0.11.0 spirv_std::arch, module barrier](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/barrier.rs) | `62401280ab4b` |
| Rust | [glam 0.34.1 BVec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/bool/bvec2.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 BVec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/bool/bvec3.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 BVec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/bool/bvec4.rs) | `f5c5a6b635c5` |
| Rust | [rust-gpu 0.11.0 spirv_std::ByteAddressableBuffer methods](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/byte_addressable_buffer.rs) | `62401280ab4b` |
| Rust | [rust-gpu 0.11.0 spirv_std::arch, module demote_to_helper_invocation_ext](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/demote_to_helper_invocation_ext.rs) | `62401280ab4b` |
| Rust | [rust-gpu 0.11.0 spirv_std::arch, module derivative](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/derivative.rs) | `62401280ab4b` |
| Rust | [glam 0.34.1 DMat2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dmat2.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 DMat3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dmat3.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 DMat4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dmat4.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 DQuat](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dquat.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 DVec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dvec2.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 DVec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dvec3.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 DVec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dvec4.rs) | `f5c5a6b635c5` |
| Rust | [num-traits 0.2.19 Float trait](https://github.com/rust-num/num-traits/blob/7ec3d41d39b28190ec1d42db38021107b3951f3a/src/float.rs) | `7ec3d41d39b2` |
| Rust | [rust-gpu 0.11.0 spirv_std::image Image and SampledImage methods](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/image.rs) | `62401280ab4b` |
| Rust | [glam 0.34.1 IVec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/i32/ivec2.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 IVec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/i32/ivec3.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 IVec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/i32/ivec4.rs) | `f5c5a6b635c5` |
| Rust | [rust-gpu 0.11.0 spirv_std debug_printf macros](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/macros/src/lib.rs) | `62401280ab4b` |
| Rust | [glam 0.34.1 Mat2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/mat2.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 Mat3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/mat3.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 Mat3A](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/mat3a.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 Mat4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/mat4.rs) | `f5c5a6b635c5` |
| Rust | [rust-gpu 0.11.0 spirv_std::arch, module mesh_shading](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/mesh_shading.rs) | `62401280ab4b` |
| Rust | [rust-gpu 0.11.0 spirv_std::float packing functions](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/float.rs) | `62401280ab4b` |
| Rust | [rust-gpu 0.11.0 spirv_std::arch, module primitive](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/primitive.rs) | `62401280ab4b` |
| Rust | [glam 0.34.1 Quat](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/quat.rs) | `f5c5a6b635c5` |
| Rust | [rust-gpu 0.11.0 spirv_std::ray_tracing RayQuery and AccelerationStructure methods](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/ray_tracing.rs) | `62401280ab4b` |
| Rust | [rust-gpu 0.11.0 spirv_std::arch, module ray_tracing](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/ray_tracing.rs) | `62401280ab4b` |
| Rust | [rust-gpu 0.11.0 spirv_std::RuntimeArray methods](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/runtime_array.rs) | `62401280ab4b` |
| Rust | [rust-gpu 0.11.0 spirv_std::arch, module subgroup](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/subgroup.rs) | `62401280ab4b` |
| Rust | [glam 0.34.1 UVec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/u32/uvec2.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 UVec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/u32/uvec3.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 UVec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/u32/uvec4.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 Vec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/vec2.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 Vec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/vec3.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 Vec3A](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/vec3a.rs) | `f5c5a6b635c5` |
| Rust | [glam 0.34.1 Vec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/vec4.rs) | `f5c5a6b635c5` |
| Slang | [Slang v2026.20 core module: HLSL-compatible built-in functions](https://github.com/shader-slang/slang/blob/d9ede2dd5836afc0e9586da18d9236b171d0faa8/source/slang/hlsl.meta.slang) | `d9ede2dd5836` |
| Slang | [Slang v2026.20 core module: core built-in functions](https://github.com/shader-slang/slang/blob/d9ede2dd5836afc0e9586da18d9236b171d0faa8/source/slang/core.meta.slang) | `d9ede2dd5836` |
| SPIR-V | [SPIR-V GLSL.std.450 extended instruction grammar](https://github.com/KhronosGroup/SPIRV-Headers/blob/496543121ce6419f23d6fa5d7194ba66c36212d2/include/spirv/unified1/extinst.glsl.std.450.grammar.json) | `496543121ce6` |
| SPIR-V | [SPIR-V core grammar (execution models, capabilities, storage classes, instructions)](https://github.com/KhronosGroup/SPIRV-Headers/blob/496543121ce6419f23d6fa5d7194ba66c36212d2/include/spirv/unified1/spirv.core.grammar.json) | `496543121ce6` |
| WebGL | [ANGLE's GLSL ES built-in function table](https://github.com/google/angle/blob/1ff891807e391d842c33d552ea26ab26b5341ef4/src/compiler/translator/builtin_function_declarations.txt) | `1ff891807e39` |
| WGSL | [Tint's WGSL built-in function definitions](https://github.com/google/dawn/blob/ff7c6960f62d4249f967a78448918eec21705a86/src/tint/lang/wgsl/wgsl.def) | `ff7c6960f62d` |

Reference tools: clang Ubuntu clang version 18.1.3 (1ubuntu1), dxc libdxcompiler.so: 1.9(5191-d355aa83)(1.9.0.5191), dxc-preview libdxcompiler.so: 1.10(5373-c4d8f4f9)(1.10.0.5373), glslangValidator Glslang Version: 11:16.6.0, hipcc HIP version: 5.7.31921-0, metal Apple metal version 32023.921 (metalfe-32023.921.6), mojo Mojo 1.2.0 (2016d0cd), naga 30.0.1, nvcc nvcc: NVIDIA (R) Cuda compiler driver, rust-gpu rust-gpu 0.11.0 (rustc 1.99.0-nightly (d453bdd8f 2026-08-14)), slangc 2026.20, spirv-as SPIRV-Tools v2026.4 ef96ed763b43b59b33b31b362f09a02b729fa1c9, spirv-dis SPIRV-Tools v2026.4 ef96ed763b43b59b33b31b362f09a02b729fa1c9, spirv-val SPIRV-Tools v2026.4 ef96ed763b43b59b33b31b362f09a02b729fa1c9, tint tint (npm webgpu 0.6.2).

## Gaps

Each row's wrong and refused features are grouped by diagnostic. A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`. Untested features are grouped by the reason no probe could measure them.

### GLSL ES output

<details>
<summary>7 untested: graphics 5, type 2</summary>

- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_EXT_clip_cull_distance` (2): `clip-distance`, `cull-distance`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_NV_fragment_shader_interlock` (2): `rasterizer-ordered-buffer`, `rasterizer-ordered-image`
- `the probe itself is rejected: ERROR: 0:10: '64-bit integer' : not supported with this profile: es`: `int64`
- `the probe itself is rejected: ERROR: 0:10: '64-bit unsigned integer' : not supported with this profile: es`: `uint64`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_OES_viewport_array`: `viewport-index`

</details>

<details>
<summary>112 supported compute probes a runtime did not run</summary>

- `on opengles-llvmpipe, its native probe is rejected by the OpenGL driver` (99): `array-of-textures-nonuniform-index`, `barycentric-coordinate`, `control-attribute`, `half`, `int16`, `int8`, `integer-promotion`, `num-subgroups`, `num-subgroups-in-helper`, `shading-rate`, `subgroup-id`, `subgroup-id-in-helper`, `subgroup-invocation-id`, `subgroup-invocation-id-in-helper`, `subgroup-size`, `subgroup-size-in-helper`, `subgroupAdd`, `subgroupAll`, `subgroupAllEqual`, `subgroupAnd`, `subgroupAny`, `subgroupBallot`, `subgroupBallotBitCount`, `subgroupBallotBitExtract`, `subgroupBallotExclusiveBitCount`, `subgroupBallotFindLSB`, `subgroupBallotFindMSB`, `subgroupBallotInclusiveBitCount`, `subgroupBarrier`, `subgroupBroadcast`, `subgroupBroadcastFirst`, `subgroupClusteredAdd`, `subgroupClusteredAnd`, `subgroupClusteredMax`, `subgroupClusteredMin`, `subgroupClusteredMul`, `subgroupClusteredOr`, `subgroupClusteredRotate`, `subgroupClusteredXor`, `subgroupElect`, `subgroupExclusiveAdd`, `subgroupExclusiveAnd`, `subgroupExclusiveMax`, `subgroupExclusiveMin`, `subgroupExclusiveMul`, `subgroupExclusiveOr`, `subgroupExclusiveXor`, `subgroupInclusiveAdd`, `subgroupInclusiveAnd`, `subgroupInclusiveMax`, `subgroupInclusiveMin`, `subgroupInclusiveMul`, `subgroupInclusiveOr`, `subgroupInclusiveXor`, `subgroupInverseBallot`, `subgroupMax`, `subgroupMemoryBarrier`, `subgroupMemoryBarrierBuffer`, `subgroupMemoryBarrierImage`, `subgroupMemoryBarrierShared`, `subgroupMin`, `subgroupMul`, `subgroupOr`, `subgroupPartitionNV`, `subgroupPartitionedAddNV`, `subgroupPartitionedAndNV`, `subgroupPartitionedExclusiveAddNV`, `subgroupPartitionedExclusiveAndNV`, `subgroupPartitionedExclusiveMaxNV`, `subgroupPartitionedExclusiveMinNV`, `subgroupPartitionedExclusiveMulNV`, `subgroupPartitionedExclusiveOrNV`, `subgroupPartitionedExclusiveXorNV`, `subgroupPartitionedInclusiveAddNV`, `subgroupPartitionedInclusiveAndNV`, `subgroupPartitionedInclusiveMaxNV`, `subgroupPartitionedInclusiveMinNV`, `subgroupPartitionedInclusiveMulNV`, `subgroupPartitionedInclusiveOrNV`, `subgroupPartitionedInclusiveXorNV`, `subgroupPartitionedMaxNV`, `subgroupPartitionedMinNV`, `subgroupPartitionedMulNV`, `subgroupPartitionedOrNV`, `subgroupPartitionedXorNV`, `subgroupQuadAll`, `subgroupQuadAny`, `subgroupQuadBroadcast`, `subgroupQuadSwapDiagonal`, `subgroupQuadSwapHorizontal`, `subgroupQuadSwapVertical`, `subgroupRotate`, `subgroupShuffle`, `subgroupShuffleDown`, `subgroupShuffleUp`, `subgroupShuffleXor`, `subgroupXor`, `uint16`, `uint8`
- `it is GLSL for Vulkan, which OpenGL does not compile` (13): `descriptor-set`, `push-constant`, `push-constant-offset`, `shared-sampler`, `specialization-array-size`, `specialization-constant`, `specialization-constant-bool`, `specialization-constant-expression`, `specialization-constant-float`, `specialization-constant-in-helper`, `specialization-constant-vector`, `specialization-workgroup-size`, `subpassLoad`

</details>

### GLSL ES input

<details>
<summary>7 untested: graphics 5, type 2</summary>

- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_EXT_clip_cull_distance` (2): `clip-distance`, `cull-distance`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_NV_fragment_shader_interlock` (2): `rasterizer-ordered-buffer`, `rasterizer-ordered-image`
- `the probe itself is rejected: ERROR: 0:10: '64-bit integer' : not supported with this profile: es`: `int64`
- `the probe itself is rejected: ERROR: 0:10: '64-bit unsigned integer' : not supported with this profile: es`: `uint64`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_OES_viewport_array`: `viewport-index`

</details>

<details>
<summary>112 supported compute probes a runtime did not run</summary>

- `on opengles-llvmpipe, its native probe is rejected by the OpenGL driver` (99): `array-of-textures-nonuniform-index`, `barycentric-coordinate`, `control-attribute`, `half`, `int16`, `int8`, `integer-promotion`, `num-subgroups`, `num-subgroups-in-helper`, `shading-rate`, `subgroup-id`, `subgroup-id-in-helper`, `subgroup-invocation-id`, `subgroup-invocation-id-in-helper`, `subgroup-size`, `subgroup-size-in-helper`, `subgroupAdd`, `subgroupAll`, `subgroupAllEqual`, `subgroupAnd`, `subgroupAny`, `subgroupBallot`, `subgroupBallotBitCount`, `subgroupBallotBitExtract`, `subgroupBallotExclusiveBitCount`, `subgroupBallotFindLSB`, `subgroupBallotFindMSB`, `subgroupBallotInclusiveBitCount`, `subgroupBarrier`, `subgroupBroadcast`, `subgroupBroadcastFirst`, `subgroupClusteredAdd`, `subgroupClusteredAnd`, `subgroupClusteredMax`, `subgroupClusteredMin`, `subgroupClusteredMul`, `subgroupClusteredOr`, `subgroupClusteredRotate`, `subgroupClusteredXor`, `subgroupElect`, `subgroupExclusiveAdd`, `subgroupExclusiveAnd`, `subgroupExclusiveMax`, `subgroupExclusiveMin`, `subgroupExclusiveMul`, `subgroupExclusiveOr`, `subgroupExclusiveXor`, `subgroupInclusiveAdd`, `subgroupInclusiveAnd`, `subgroupInclusiveMax`, `subgroupInclusiveMin`, `subgroupInclusiveMul`, `subgroupInclusiveOr`, `subgroupInclusiveXor`, `subgroupInverseBallot`, `subgroupMax`, `subgroupMemoryBarrier`, `subgroupMemoryBarrierBuffer`, `subgroupMemoryBarrierImage`, `subgroupMemoryBarrierShared`, `subgroupMin`, `subgroupMul`, `subgroupOr`, `subgroupPartitionNV`, `subgroupPartitionedAddNV`, `subgroupPartitionedAndNV`, `subgroupPartitionedExclusiveAddNV`, `subgroupPartitionedExclusiveAndNV`, `subgroupPartitionedExclusiveMaxNV`, `subgroupPartitionedExclusiveMinNV`, `subgroupPartitionedExclusiveMulNV`, `subgroupPartitionedExclusiveOrNV`, `subgroupPartitionedExclusiveXorNV`, `subgroupPartitionedInclusiveAddNV`, `subgroupPartitionedInclusiveAndNV`, `subgroupPartitionedInclusiveMaxNV`, `subgroupPartitionedInclusiveMinNV`, `subgroupPartitionedInclusiveMulNV`, `subgroupPartitionedInclusiveOrNV`, `subgroupPartitionedInclusiveXorNV`, `subgroupPartitionedMaxNV`, `subgroupPartitionedMinNV`, `subgroupPartitionedMulNV`, `subgroupPartitionedOrNV`, `subgroupPartitionedXorNV`, `subgroupQuadAll`, `subgroupQuadAny`, `subgroupQuadBroadcast`, `subgroupQuadSwapDiagonal`, `subgroupQuadSwapHorizontal`, `subgroupQuadSwapVertical`, `subgroupRotate`, `subgroupShuffle`, `subgroupShuffleDown`, `subgroupShuffleUp`, `subgroupShuffleXor`, `subgroupXor`, `uint16`, `uint8`
- `it is GLSL for Vulkan, which OpenGL does not compile` (13): `descriptor-set`, `push-constant`, `push-constant-offset`, `shared-sampler`, `specialization-array-size`, `specialization-constant`, `specialization-constant-bool`, `specialization-constant-expression`, `specialization-constant-float`, `specialization-constant-in-helper`, `specialization-constant-vector`, `specialization-workgroup-size`, `subpassLoad`

</details>

### GLSL output

<details>
<summary>54 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (22): `subgroupPartitionNV`, `subgroupPartitionedAddNV`, `subgroupPartitionedAndNV`, `subgroupPartitionedExclusiveAddNV`, `subgroupPartitionedExclusiveAndNV`, `subgroupPartitionedExclusiveMaxNV`, `subgroupPartitionedExclusiveMinNV`, `subgroupPartitionedExclusiveMulNV`, `subgroupPartitionedExclusiveOrNV`, `subgroupPartitionedExclusiveXorNV`, `subgroupPartitionedInclusiveAddNV`, `subgroupPartitionedInclusiveAndNV`, `subgroupPartitionedInclusiveMaxNV`, `subgroupPartitionedInclusiveMinNV`, `subgroupPartitionedInclusiveMulNV`, `subgroupPartitionedInclusiveOrNV`, `subgroupPartitionedInclusiveXorNV`, `subgroupPartitionedMaxNV`, `subgroupPartitionedMinNV`, `subgroupPartitionedMulNV`, `subgroupPartitionedOrNV`, `subgroupPartitionedXorNV`
- `llvmpipe's OpenGL has no mesh stage` (11): `mesh`, `mesh-cull-primitive`, `mesh-layer`, `mesh-local-invocation-index`, `mesh-output-lines`, `mesh-output-points`, `mesh-per-primitive-output`, `mesh-primitive-id`, `mesh-task-payload`, `mesh-viewport-index`, `mesh-workgroup-id`
- `llvmpipe's OpenGL has no task stage` (4): `task`, `task-local-invocation-index`, `task-payload-array`, `task-workgroup-id`
- `on opengl-llvmpipe, its native probe is rejected by the OpenGL driver` (4): `barycentric-coordinate`, `rasterizer-ordered-buffer`, `rasterizer-ordered-image`, `shading-rate`
- `llvmpipe's OpenGL has no ray-generation stage` (3): `ray-callable-data`, `ray-generation`, `ray-payload`
- `llvmpipe's OpenGL has no closest-hit stage` (2): `closest-hit`, `ray-custom-attributes`
- `llvmpipe's OpenGL has no intersection stage` (2): `intersection`, `ray-reported-attributes`
- `llvmpipe's OpenGL has no miss stage` (2): `miss`, `ray-shader-record`
- `it is GLSL for Vulkan, which OpenGL does not compile`: `subpassLoad`
- `llvmpipe's OpenGL has no any-hit stage`: `any-hit`
- `llvmpipe's OpenGL has no callable stage`: `callable`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>

### GLSL input

<details>
<summary>54 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (22): `subgroupPartitionNV`, `subgroupPartitionedAddNV`, `subgroupPartitionedAndNV`, `subgroupPartitionedExclusiveAddNV`, `subgroupPartitionedExclusiveAndNV`, `subgroupPartitionedExclusiveMaxNV`, `subgroupPartitionedExclusiveMinNV`, `subgroupPartitionedExclusiveMulNV`, `subgroupPartitionedExclusiveOrNV`, `subgroupPartitionedExclusiveXorNV`, `subgroupPartitionedInclusiveAddNV`, `subgroupPartitionedInclusiveAndNV`, `subgroupPartitionedInclusiveMaxNV`, `subgroupPartitionedInclusiveMinNV`, `subgroupPartitionedInclusiveMulNV`, `subgroupPartitionedInclusiveOrNV`, `subgroupPartitionedInclusiveXorNV`, `subgroupPartitionedMaxNV`, `subgroupPartitionedMinNV`, `subgroupPartitionedMulNV`, `subgroupPartitionedOrNV`, `subgroupPartitionedXorNV`
- `llvmpipe's OpenGL has no mesh stage` (11): `mesh`, `mesh-cull-primitive`, `mesh-layer`, `mesh-local-invocation-index`, `mesh-output-lines`, `mesh-output-points`, `mesh-per-primitive-output`, `mesh-primitive-id`, `mesh-task-payload`, `mesh-viewport-index`, `mesh-workgroup-id`
- `llvmpipe's OpenGL has no task stage` (4): `task`, `task-local-invocation-index`, `task-payload-array`, `task-workgroup-id`
- `on opengl-llvmpipe, its native probe is rejected by the OpenGL driver` (4): `barycentric-coordinate`, `rasterizer-ordered-buffer`, `rasterizer-ordered-image`, `shading-rate`
- `llvmpipe's OpenGL has no ray-generation stage` (3): `ray-callable-data`, `ray-generation`, `ray-payload`
- `llvmpipe's OpenGL has no closest-hit stage` (2): `closest-hit`, `ray-custom-attributes`
- `llvmpipe's OpenGL has no intersection stage` (2): `intersection`, `ray-reported-attributes`
- `llvmpipe's OpenGL has no miss stage` (2): `miss`, `ray-shader-record`
- `it is GLSL for Vulkan, which OpenGL does not compile`: `subpassLoad`
- `llvmpipe's OpenGL has no any-hit stage`: `any-hit`
- `llvmpipe's OpenGL has no callable stage`: `callable`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>

### HLSL output

<details>
<summary>234 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (harness-error)` (128): `AppendStructuredBuffer.Append`, `AppendStructuredBuffer.GetDimensions`, `Buffer.GetDimensions`, `Buffer.Load`, `ByteAddressBuffer.GetDimensions`, `ByteAddressBuffer.Load`, `ByteAddressBuffer.Load2`, `ByteAddressBuffer.Load3`, `ByteAddressBuffer.Load4`, `ConsumeStructuredBuffer.Consume`, `ConsumeStructuredBuffer.GetDimensions`, `RWByteAddressBuffer.GetDimensions`, `RWByteAddressBuffer.InterlockedAdd`, `RWByteAddressBuffer.InterlockedAnd`, `RWByteAddressBuffer.InterlockedCompareExchange`, `RWByteAddressBuffer.InterlockedCompareStore`, `RWByteAddressBuffer.InterlockedExchange`, `RWByteAddressBuffer.InterlockedMax`, `RWByteAddressBuffer.InterlockedMin`, `RWByteAddressBuffer.InterlockedOr`, `RWByteAddressBuffer.InterlockedXor`, `RWByteAddressBuffer.Load`, `RWByteAddressBuffer.Load2`, `RWByteAddressBuffer.Load3`, `RWByteAddressBuffer.Load4`, `RWByteAddressBuffer.Store`, `RWByteAddressBuffer.Store2`, `RWByteAddressBuffer.Store3`, `RWByteAddressBuffer.Store4`, `RWStructuredBuffer.DecrementCounter`, `RWStructuredBuffer.GetDimensions`, `RWStructuredBuffer.IncrementCounter`, `RWStructuredBuffer.Load`, `StructuredBuffer.GetDimensions`, `StructuredBuffer.Load`, `Texture1D.GetDimensions`, `Texture1D.Load`, `Texture1D.SampleCmpGrad`, `Texture1D.SampleCmpLevel`, `Texture1D.SampleCmpLevelZero`, `Texture1D.SampleGrad`, `Texture1D.SampleLevel`, `Texture1DArray.GetDimensions`, `Texture1DArray.Load`, `Texture1DArray.SampleCmpGrad`, `Texture1DArray.SampleCmpLevel`, `Texture1DArray.SampleCmpLevelZero`, `Texture1DArray.SampleGrad`, `Texture1DArray.SampleLevel`, `Texture2D.Gather`, `Texture2D.GatherAlpha`, `Texture2D.GatherBlue`, `Texture2D.GatherCmp`, `Texture2D.GatherCmpRed`, `Texture2D.GatherGreen`, `Texture2D.GatherRed`, `Texture2D.GetDimensions`, `Texture2D.Load`, `Texture2D.SampleCmpGrad`, `Texture2D.SampleCmpLevel`, `Texture2D.SampleCmpLevelZero`, `Texture2D.SampleGrad`, `Texture2D.SampleLevel`, `Texture2DArray.Gather`, `Texture2DArray.GatherAlpha`, `Texture2DArray.GatherBlue`, `Texture2DArray.GatherCmp`, `Texture2DArray.GatherCmpRed`, `Texture2DArray.GatherGreen`, `Texture2DArray.GatherRed`, `Texture2DArray.GetDimensions`, `Texture2DArray.Load`, `Texture2DArray.SampleCmpGrad`, `Texture2DArray.SampleCmpLevel`, `Texture2DArray.SampleCmpLevelZero`, `Texture2DArray.SampleGrad`, `Texture2DArray.SampleLevel`, `Texture2DArrayMS.GetDimensions`, `Texture2DArrayMS.GetSamplePosition`, `Texture2DArrayMS.Load`, `Texture2DMS.GetDimensions`, `Texture2DMS.GetSamplePosition`, `Texture2DMS.Load`, `Texture3D.GetDimensions`, `Texture3D.Load`, `Texture3D.SampleGrad`, `Texture3D.SampleLevel`, `TextureCUBE.Gather`, `TextureCUBE.GatherAlpha`, `TextureCUBE.GatherBlue`, `TextureCUBE.GatherCmp`, `TextureCUBE.GatherCmpRed`, `TextureCUBE.GatherGreen`, `TextureCUBE.GatherRed`, `TextureCUBE.GetDimensions`, `TextureCUBE.SampleCmpGrad`, `TextureCUBE.SampleCmpLevel`, `TextureCUBE.SampleCmpLevelZero`, `TextureCUBE.SampleGrad`, `TextureCUBE.SampleLevel`, `TextureCUBEArray.Gather`, `TextureCUBEArray.GatherAlpha`, `TextureCUBEArray.GatherBlue`, `TextureCUBEArray.GatherCmp`, `TextureCUBEArray.GatherCmpRed`, `TextureCUBEArray.GatherGreen`, `TextureCUBEArray.GatherRed`, `TextureCUBEArray.GetDimensions`, `TextureCUBEArray.SampleCmpGrad`, `TextureCUBEArray.SampleCmpLevel`, `TextureCUBEArray.SampleCmpLevelZero`, `TextureCUBEArray.SampleGrad`, `TextureCUBEArray.SampleLevel`, `array-of-textures`, `array-of-textures-loop-index`, `array-of-textures-nonuniform-index`, `sampled-texture`, `shared-sampler`, `texel-buffer`, `texture-1d`, `texture-1d-array`, `texture-2d-array`, `texture-3d`, `texture-argument`, `texture-cube`, `texture-cube-array`, `texture-in-helper`, `unsized-array-of-textures`
- `on vulkan-lavapipe, dxc writes no SPIR-V for it` (51): `AddUint64`, `Barrier`, `DebugBreak`, `FeedbackTexture2D.WriteSamplerFeedbackGrad`, `FeedbackTexture2D.WriteSamplerFeedbackLevel`, `FeedbackTexture2DArray.WriteSamplerFeedbackGrad`, `FeedbackTexture2DArray.WriteSamplerFeedbackLevel`, `GetGroupWaveCount`, `GetGroupWaveIndex`, `InterlockedCompareExchangeFloatBitwise`, `InterlockedCompareStoreFloatBitwise`, `IsHelperLane`, `QuadReadLaneAt`, `RWByteAddressBuffer.InterlockedAdd64`, `RWByteAddressBuffer.InterlockedAnd64`, `RWByteAddressBuffer.InterlockedCompareExchange64`, `RWByteAddressBuffer.InterlockedCompareExchangeFloatBitwise`, `RWByteAddressBuffer.InterlockedCompareStore64`, `RWByteAddressBuffer.InterlockedCompareStoreFloatBitwise`, `RWByteAddressBuffer.InterlockedExchange64`, `RWByteAddressBuffer.InterlockedExchangeFloat`, `RWByteAddressBuffer.InterlockedMax64`, `RWByteAddressBuffer.InterlockedMin64`, `RWByteAddressBuffer.InterlockedOr64`, `RWByteAddressBuffer.InterlockedXor64`, `RWTexture2DMS.GetDimensions`, `RWTexture2DMS.GetSamplePosition`, `RWTexture2DMS.Load`, `RWTexture2DMSArray.GetDimensions`, `RWTexture2DMSArray.GetSamplePosition`, `RWTexture2DMSArray.Load`, `RayQuery.CandidateClusterID`, `RayQuery.CandidateTriangleObjectPositions`, `RayQuery.CommittedClusterID`, `RayQuery.CommittedTriangleObjectPositions`, `Texture2D.GatherCmpAlpha`, `Texture2D.GatherCmpBlue`, `Texture2D.GatherCmpGreen`, `Texture2D.GatherRaw`, `Texture2DArray.GatherCmpAlpha`, `Texture2DArray.GatherCmpBlue`, `Texture2DArray.GatherCmpGreen`, `Texture2DArray.GatherRaw`, `TextureCUBE.GatherCmpAlpha`, `TextureCUBE.GatherCmpBlue`, `TextureCUBE.GatherCmpGreen`, `TextureCUBEArray.GatherCmpAlpha`, `TextureCUBEArray.GatherCmpBlue`, `TextureCUBEArray.GatherCmpGreen`, `WaveMultiPrefixCountBits`, `dx::IsDebuggerPresent`
- `on d3d12-warp, it reads a ray query, which no second run repeats` (40): `RayQuery.Abort`, `RayQuery.CandidateGeometryIndex`, `RayQuery.CandidateInstanceContributionToHitGroupIndex`, `RayQuery.CandidateInstanceID`, `RayQuery.CandidateInstanceIndex`, `RayQuery.CandidateObjectRayDirection`, `RayQuery.CandidateObjectRayOrigin`, `RayQuery.CandidateObjectToWorld3x4`, `RayQuery.CandidateObjectToWorld4x3`, `RayQuery.CandidatePrimitiveIndex`, `RayQuery.CandidateProceduralPrimitiveNonOpaque`, `RayQuery.CandidateTriangleBarycentrics`, `RayQuery.CandidateTriangleFrontFace`, `RayQuery.CandidateTriangleRayT`, `RayQuery.CandidateType`, `RayQuery.CandidateWorldToObject3x4`, `RayQuery.CandidateWorldToObject4x3`, `RayQuery.CommitNonOpaqueTriangleHit`, `RayQuery.CommitProceduralPrimitiveHit`, `RayQuery.CommittedGeometryIndex`, `RayQuery.CommittedInstanceContributionToHitGroupIndex`, `RayQuery.CommittedInstanceID`, `RayQuery.CommittedInstanceIndex`, `RayQuery.CommittedObjectRayDirection`, `RayQuery.CommittedObjectRayOrigin`, `RayQuery.CommittedObjectToWorld3x4`, `RayQuery.CommittedObjectToWorld4x3`, `RayQuery.CommittedPrimitiveIndex`, `RayQuery.CommittedRayT`, `RayQuery.CommittedStatus`, `RayQuery.CommittedTriangleBarycentrics`, `RayQuery.CommittedTriangleFrontFace`, `RayQuery.CommittedWorldToObject3x4`, `RayQuery.CommittedWorldToObject4x3`, `RayQuery.Proceed`, `RayQuery.RayFlags`, `RayQuery.RayTMin`, `RayQuery.TraceRayInline`, `RayQuery.WorldRayDirection`, `RayQuery.WorldRayOrigin`
- `on vulkan-lavapipe, it reads a clock or a ray query, which no second run repeats` (40): `RayQuery.Abort`, `RayQuery.CandidateGeometryIndex`, `RayQuery.CandidateInstanceContributionToHitGroupIndex`, `RayQuery.CandidateInstanceID`, `RayQuery.CandidateInstanceIndex`, `RayQuery.CandidateObjectRayDirection`, `RayQuery.CandidateObjectRayOrigin`, `RayQuery.CandidateObjectToWorld3x4`, `RayQuery.CandidateObjectToWorld4x3`, `RayQuery.CandidatePrimitiveIndex`, `RayQuery.CandidateProceduralPrimitiveNonOpaque`, `RayQuery.CandidateTriangleBarycentrics`, `RayQuery.CandidateTriangleFrontFace`, `RayQuery.CandidateTriangleRayT`, `RayQuery.CandidateType`, `RayQuery.CandidateWorldToObject3x4`, `RayQuery.CandidateWorldToObject4x3`, `RayQuery.CommitNonOpaqueTriangleHit`, `RayQuery.CommitProceduralPrimitiveHit`, `RayQuery.CommittedGeometryIndex`, `RayQuery.CommittedInstanceContributionToHitGroupIndex`, `RayQuery.CommittedInstanceID`, `RayQuery.CommittedInstanceIndex`, `RayQuery.CommittedObjectRayDirection`, `RayQuery.CommittedObjectRayOrigin`, `RayQuery.CommittedObjectToWorld3x4`, `RayQuery.CommittedObjectToWorld4x3`, `RayQuery.CommittedPrimitiveIndex`, `RayQuery.CommittedRayT`, `RayQuery.CommittedStatus`, `RayQuery.CommittedTriangleBarycentrics`, `RayQuery.CommittedTriangleFrontFace`, `RayQuery.CommittedWorldToObject3x4`, `RayQuery.CommittedWorldToObject4x3`, `RayQuery.Proceed`, `RayQuery.RayFlags`, `RayQuery.RayTMin`, `RayQuery.TraceRayInline`, `RayQuery.WorldRayDirection`, `RayQuery.WorldRayOrigin`
- `on d3d12-warp, its native probe did not run (harness-error)` (28): `FeedbackTexture2D.WriteSamplerFeedbackGrad`, `FeedbackTexture2D.WriteSamplerFeedbackLevel`, `FeedbackTexture2DArray.WriteSamplerFeedbackGrad`, `FeedbackTexture2DArray.WriteSamplerFeedbackLevel`, `RWByteAddressBuffer.InterlockedCompareExchange`, `RWByteAddressBuffer.InterlockedCompareExchange64`, `RWByteAddressBuffer.InterlockedCompareExchangeFloatBitwise`, `RWByteAddressBuffer.InterlockedExchange`, `RWByteAddressBuffer.InterlockedExchange64`, `RWByteAddressBuffer.InterlockedExchangeFloat`, `RWStructuredBuffer.DecrementCounter`, `RWStructuredBuffer.IncrementCounter`, `RWTexture2DMS.GetDimensions`, `RWTexture2DMS.GetSamplePosition`, `RWTexture2DMS.Load`, `RWTexture2DMSArray.GetDimensions`, `RWTexture2DMSArray.GetSamplePosition`, `RWTexture2DMSArray.Load`, `Texture2DArrayMS.GetDimensions`, `Texture2DArrayMS.GetSamplePosition`, `Texture2DArrayMS.Load`, `Texture2DMS.GetDimensions`, `Texture2DMS.GetSamplePosition`, `Texture2DMS.Load`, `descriptor-set`, `push-constant`, `push-constant-offset`, `unsized-array-of-textures`
- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (6): `WaveMatch`, `WaveMultiPrefixBitAnd`, `WaveMultiPrefixBitOr`, `WaveMultiPrefixBitXor`, `WaveMultiPrefixProduct`, `WaveMultiPrefixSum`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (5): `asfloat16`, `asint16`, `asuint16`, `dot2add`, `half`
- `on d3d12-warp, its native probe did not run (invalid)` (3): `asfloat16`, `dot2add`, `printf`

</details>

### HLSL input

<details>
<summary>234 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (harness-error)` (128): `AppendStructuredBuffer.Append`, `AppendStructuredBuffer.GetDimensions`, `Buffer.GetDimensions`, `Buffer.Load`, `ByteAddressBuffer.GetDimensions`, `ByteAddressBuffer.Load`, `ByteAddressBuffer.Load2`, `ByteAddressBuffer.Load3`, `ByteAddressBuffer.Load4`, `ConsumeStructuredBuffer.Consume`, `ConsumeStructuredBuffer.GetDimensions`, `RWByteAddressBuffer.GetDimensions`, `RWByteAddressBuffer.InterlockedAdd`, `RWByteAddressBuffer.InterlockedAnd`, `RWByteAddressBuffer.InterlockedCompareExchange`, `RWByteAddressBuffer.InterlockedCompareStore`, `RWByteAddressBuffer.InterlockedExchange`, `RWByteAddressBuffer.InterlockedMax`, `RWByteAddressBuffer.InterlockedMin`, `RWByteAddressBuffer.InterlockedOr`, `RWByteAddressBuffer.InterlockedXor`, `RWByteAddressBuffer.Load`, `RWByteAddressBuffer.Load2`, `RWByteAddressBuffer.Load3`, `RWByteAddressBuffer.Load4`, `RWByteAddressBuffer.Store`, `RWByteAddressBuffer.Store2`, `RWByteAddressBuffer.Store3`, `RWByteAddressBuffer.Store4`, `RWStructuredBuffer.DecrementCounter`, `RWStructuredBuffer.GetDimensions`, `RWStructuredBuffer.IncrementCounter`, `RWStructuredBuffer.Load`, `StructuredBuffer.GetDimensions`, `StructuredBuffer.Load`, `Texture1D.GetDimensions`, `Texture1D.Load`, `Texture1D.SampleCmpGrad`, `Texture1D.SampleCmpLevel`, `Texture1D.SampleCmpLevelZero`, `Texture1D.SampleGrad`, `Texture1D.SampleLevel`, `Texture1DArray.GetDimensions`, `Texture1DArray.Load`, `Texture1DArray.SampleCmpGrad`, `Texture1DArray.SampleCmpLevel`, `Texture1DArray.SampleCmpLevelZero`, `Texture1DArray.SampleGrad`, `Texture1DArray.SampleLevel`, `Texture2D.Gather`, `Texture2D.GatherAlpha`, `Texture2D.GatherBlue`, `Texture2D.GatherCmp`, `Texture2D.GatherCmpRed`, `Texture2D.GatherGreen`, `Texture2D.GatherRed`, `Texture2D.GetDimensions`, `Texture2D.Load`, `Texture2D.SampleCmpGrad`, `Texture2D.SampleCmpLevel`, `Texture2D.SampleCmpLevelZero`, `Texture2D.SampleGrad`, `Texture2D.SampleLevel`, `Texture2DArray.Gather`, `Texture2DArray.GatherAlpha`, `Texture2DArray.GatherBlue`, `Texture2DArray.GatherCmp`, `Texture2DArray.GatherCmpRed`, `Texture2DArray.GatherGreen`, `Texture2DArray.GatherRed`, `Texture2DArray.GetDimensions`, `Texture2DArray.Load`, `Texture2DArray.SampleCmpGrad`, `Texture2DArray.SampleCmpLevel`, `Texture2DArray.SampleCmpLevelZero`, `Texture2DArray.SampleGrad`, `Texture2DArray.SampleLevel`, `Texture2DArrayMS.GetDimensions`, `Texture2DArrayMS.GetSamplePosition`, `Texture2DArrayMS.Load`, `Texture2DMS.GetDimensions`, `Texture2DMS.GetSamplePosition`, `Texture2DMS.Load`, `Texture3D.GetDimensions`, `Texture3D.Load`, `Texture3D.SampleGrad`, `Texture3D.SampleLevel`, `TextureCUBE.Gather`, `TextureCUBE.GatherAlpha`, `TextureCUBE.GatherBlue`, `TextureCUBE.GatherCmp`, `TextureCUBE.GatherCmpRed`, `TextureCUBE.GatherGreen`, `TextureCUBE.GatherRed`, `TextureCUBE.GetDimensions`, `TextureCUBE.SampleCmpGrad`, `TextureCUBE.SampleCmpLevel`, `TextureCUBE.SampleCmpLevelZero`, `TextureCUBE.SampleGrad`, `TextureCUBE.SampleLevel`, `TextureCUBEArray.Gather`, `TextureCUBEArray.GatherAlpha`, `TextureCUBEArray.GatherBlue`, `TextureCUBEArray.GatherCmp`, `TextureCUBEArray.GatherCmpRed`, `TextureCUBEArray.GatherGreen`, `TextureCUBEArray.GatherRed`, `TextureCUBEArray.GetDimensions`, `TextureCUBEArray.SampleCmpGrad`, `TextureCUBEArray.SampleCmpLevel`, `TextureCUBEArray.SampleCmpLevelZero`, `TextureCUBEArray.SampleGrad`, `TextureCUBEArray.SampleLevel`, `array-of-textures`, `array-of-textures-loop-index`, `array-of-textures-nonuniform-index`, `sampled-texture`, `shared-sampler`, `texel-buffer`, `texture-1d`, `texture-1d-array`, `texture-2d-array`, `texture-3d`, `texture-argument`, `texture-cube`, `texture-cube-array`, `texture-in-helper`, `unsized-array-of-textures`
- `on vulkan-lavapipe, dxc writes no SPIR-V for it` (51): `AddUint64`, `Barrier`, `DebugBreak`, `FeedbackTexture2D.WriteSamplerFeedbackGrad`, `FeedbackTexture2D.WriteSamplerFeedbackLevel`, `FeedbackTexture2DArray.WriteSamplerFeedbackGrad`, `FeedbackTexture2DArray.WriteSamplerFeedbackLevel`, `GetGroupWaveCount`, `GetGroupWaveIndex`, `InterlockedCompareExchangeFloatBitwise`, `InterlockedCompareStoreFloatBitwise`, `IsHelperLane`, `QuadReadLaneAt`, `RWByteAddressBuffer.InterlockedAdd64`, `RWByteAddressBuffer.InterlockedAnd64`, `RWByteAddressBuffer.InterlockedCompareExchange64`, `RWByteAddressBuffer.InterlockedCompareExchangeFloatBitwise`, `RWByteAddressBuffer.InterlockedCompareStore64`, `RWByteAddressBuffer.InterlockedCompareStoreFloatBitwise`, `RWByteAddressBuffer.InterlockedExchange64`, `RWByteAddressBuffer.InterlockedExchangeFloat`, `RWByteAddressBuffer.InterlockedMax64`, `RWByteAddressBuffer.InterlockedMin64`, `RWByteAddressBuffer.InterlockedOr64`, `RWByteAddressBuffer.InterlockedXor64`, `RWTexture2DMS.GetDimensions`, `RWTexture2DMS.GetSamplePosition`, `RWTexture2DMS.Load`, `RWTexture2DMSArray.GetDimensions`, `RWTexture2DMSArray.GetSamplePosition`, `RWTexture2DMSArray.Load`, `RayQuery.CandidateClusterID`, `RayQuery.CandidateTriangleObjectPositions`, `RayQuery.CommittedClusterID`, `RayQuery.CommittedTriangleObjectPositions`, `Texture2D.GatherCmpAlpha`, `Texture2D.GatherCmpBlue`, `Texture2D.GatherCmpGreen`, `Texture2D.GatherRaw`, `Texture2DArray.GatherCmpAlpha`, `Texture2DArray.GatherCmpBlue`, `Texture2DArray.GatherCmpGreen`, `Texture2DArray.GatherRaw`, `TextureCUBE.GatherCmpAlpha`, `TextureCUBE.GatherCmpBlue`, `TextureCUBE.GatherCmpGreen`, `TextureCUBEArray.GatherCmpAlpha`, `TextureCUBEArray.GatherCmpBlue`, `TextureCUBEArray.GatherCmpGreen`, `WaveMultiPrefixCountBits`, `dx::IsDebuggerPresent`
- `on d3d12-warp, it reads a ray query, which no second run repeats` (40): `RayQuery.Abort`, `RayQuery.CandidateGeometryIndex`, `RayQuery.CandidateInstanceContributionToHitGroupIndex`, `RayQuery.CandidateInstanceID`, `RayQuery.CandidateInstanceIndex`, `RayQuery.CandidateObjectRayDirection`, `RayQuery.CandidateObjectRayOrigin`, `RayQuery.CandidateObjectToWorld3x4`, `RayQuery.CandidateObjectToWorld4x3`, `RayQuery.CandidatePrimitiveIndex`, `RayQuery.CandidateProceduralPrimitiveNonOpaque`, `RayQuery.CandidateTriangleBarycentrics`, `RayQuery.CandidateTriangleFrontFace`, `RayQuery.CandidateTriangleRayT`, `RayQuery.CandidateType`, `RayQuery.CandidateWorldToObject3x4`, `RayQuery.CandidateWorldToObject4x3`, `RayQuery.CommitNonOpaqueTriangleHit`, `RayQuery.CommitProceduralPrimitiveHit`, `RayQuery.CommittedGeometryIndex`, `RayQuery.CommittedInstanceContributionToHitGroupIndex`, `RayQuery.CommittedInstanceID`, `RayQuery.CommittedInstanceIndex`, `RayQuery.CommittedObjectRayDirection`, `RayQuery.CommittedObjectRayOrigin`, `RayQuery.CommittedObjectToWorld3x4`, `RayQuery.CommittedObjectToWorld4x3`, `RayQuery.CommittedPrimitiveIndex`, `RayQuery.CommittedRayT`, `RayQuery.CommittedStatus`, `RayQuery.CommittedTriangleBarycentrics`, `RayQuery.CommittedTriangleFrontFace`, `RayQuery.CommittedWorldToObject3x4`, `RayQuery.CommittedWorldToObject4x3`, `RayQuery.Proceed`, `RayQuery.RayFlags`, `RayQuery.RayTMin`, `RayQuery.TraceRayInline`, `RayQuery.WorldRayDirection`, `RayQuery.WorldRayOrigin`
- `on vulkan-lavapipe, it reads a clock or a ray query, which no second run repeats` (40): `RayQuery.Abort`, `RayQuery.CandidateGeometryIndex`, `RayQuery.CandidateInstanceContributionToHitGroupIndex`, `RayQuery.CandidateInstanceID`, `RayQuery.CandidateInstanceIndex`, `RayQuery.CandidateObjectRayDirection`, `RayQuery.CandidateObjectRayOrigin`, `RayQuery.CandidateObjectToWorld3x4`, `RayQuery.CandidateObjectToWorld4x3`, `RayQuery.CandidatePrimitiveIndex`, `RayQuery.CandidateProceduralPrimitiveNonOpaque`, `RayQuery.CandidateTriangleBarycentrics`, `RayQuery.CandidateTriangleFrontFace`, `RayQuery.CandidateTriangleRayT`, `RayQuery.CandidateType`, `RayQuery.CandidateWorldToObject3x4`, `RayQuery.CandidateWorldToObject4x3`, `RayQuery.CommitNonOpaqueTriangleHit`, `RayQuery.CommitProceduralPrimitiveHit`, `RayQuery.CommittedGeometryIndex`, `RayQuery.CommittedInstanceContributionToHitGroupIndex`, `RayQuery.CommittedInstanceID`, `RayQuery.CommittedInstanceIndex`, `RayQuery.CommittedObjectRayDirection`, `RayQuery.CommittedObjectRayOrigin`, `RayQuery.CommittedObjectToWorld3x4`, `RayQuery.CommittedObjectToWorld4x3`, `RayQuery.CommittedPrimitiveIndex`, `RayQuery.CommittedRayT`, `RayQuery.CommittedStatus`, `RayQuery.CommittedTriangleBarycentrics`, `RayQuery.CommittedTriangleFrontFace`, `RayQuery.CommittedWorldToObject3x4`, `RayQuery.CommittedWorldToObject4x3`, `RayQuery.Proceed`, `RayQuery.RayFlags`, `RayQuery.RayTMin`, `RayQuery.TraceRayInline`, `RayQuery.WorldRayDirection`, `RayQuery.WorldRayOrigin`
- `on d3d12-warp, its native probe did not run (harness-error)` (28): `FeedbackTexture2D.WriteSamplerFeedbackGrad`, `FeedbackTexture2D.WriteSamplerFeedbackLevel`, `FeedbackTexture2DArray.WriteSamplerFeedbackGrad`, `FeedbackTexture2DArray.WriteSamplerFeedbackLevel`, `RWByteAddressBuffer.InterlockedCompareExchange`, `RWByteAddressBuffer.InterlockedCompareExchange64`, `RWByteAddressBuffer.InterlockedCompareExchangeFloatBitwise`, `RWByteAddressBuffer.InterlockedExchange`, `RWByteAddressBuffer.InterlockedExchange64`, `RWByteAddressBuffer.InterlockedExchangeFloat`, `RWStructuredBuffer.DecrementCounter`, `RWStructuredBuffer.IncrementCounter`, `RWTexture2DMS.GetDimensions`, `RWTexture2DMS.GetSamplePosition`, `RWTexture2DMS.Load`, `RWTexture2DMSArray.GetDimensions`, `RWTexture2DMSArray.GetSamplePosition`, `RWTexture2DMSArray.Load`, `Texture2DArrayMS.GetDimensions`, `Texture2DArrayMS.GetSamplePosition`, `Texture2DArrayMS.Load`, `Texture2DMS.GetDimensions`, `Texture2DMS.GetSamplePosition`, `Texture2DMS.Load`, `descriptor-set`, `push-constant`, `push-constant-offset`, `unsized-array-of-textures`
- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (6): `WaveMatch`, `WaveMultiPrefixBitAnd`, `WaveMultiPrefixBitOr`, `WaveMultiPrefixBitXor`, `WaveMultiPrefixProduct`, `WaveMultiPrefixSum`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (5): `asfloat16`, `asint16`, `asuint16`, `dot2add`, `half`
- `on d3d12-warp, its native probe did not run (invalid)` (3): `asfloat16`, `dot2add`, `printf`

</details>

### Metal output

<details>
<summary>6 supported compute probes a runtime did not run</summary>

- `on metal-apple, its native probe did not run (driver-rejected)` (6): `atomic_max`, `atomic_max_explicit`, `atomic_min`, `atomic_min_explicit`, `deinterleave`, `interleave`

</details>

### Metal input

<details>
<summary>6 supported compute probes a runtime did not run</summary>

- `on metal-apple, its native probe did not run (driver-rejected)` (6): `atomic_max`, `atomic_max_explicit`, `atomic_min`, `atomic_min_explicit`, `deinterleave`, `interleave`

</details>

### Mojo output

<details>
<summary>23 gaps: 23 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target mojo) [project.translate.undeclared-function]` (17): `async_copy_arrive`, `cp_async_bulk_commit_group`, `cp_async_bulk_wait_group`, `mbarrier_arrive`, `mbarrier_arrive_expect_tx_relaxed`, `mbarrier_arrive_expect_tx_shared`, `mbarrier_init`, `mbarrier_test_wait`, `mbarrier_try_wait_parity_shared`, `named_barrier`, `named_barrier_arrive`, `s_waitcnt`, `s_waitcnt_barrier`, `scalb`, `schedule_barrier`, `umma_arrive_leader_cta`, `umma_arrive_peer_cta`
- `CrossGL has no spelling for this operation: no CrossGL warp reduction applies a function the kernel passes` (2): `warp.lane_group_reduce`, `warp.reduce`
- `CrossGL has no AMD instruction scheduling groups`: `schedule_group_barrier`
- `CrossGL has no spelling for this operation: CrossGL's compare-and-swap returns the value it found, and compare_exchange returns whether it stored and writes the value it found to its expected argument`: `Atomic.compare_exchange`
- `CrossGL has no spelling for this operation: CrossGL's lane match over the whole warp is CUDA's __match_all_sync, which also returns whether the lanes agree through a pointer`: `warp.match_all`
- `CrossGL has no spelling for this operation: no CrossGL function returns a quotient and a remainder together`: `divmod`

</details>

### Mojo input

<details>
<summary>56 gaps: 56 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call '<feature>(...)' has no CrossGL form in the importer: it drives a hardware barrier of NVIDIA GPUs that CrossGL does not have (target cgl) [project.translate.mojo-import-unsupported]` (12): `async_copy_arrive`, `cp_async_bulk_commit_group`, `cp_async_bulk_wait_group`, `mbarrier_arrive`, `mbarrier_arrive_expect_tx_relaxed`, `mbarrier_arrive_expect_tx_shared`, `mbarrier_init`, `mbarrier_test_wait`, `mbarrier_try_wait_parity_shared`, `named_barrier_arrive`, `umma_arrive_leader_cta`, `umma_arrive_peer_cta`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]` (9): `aggregate-equality`, `aggregate-inout-parameter`, `array`, `array-copy`, `array-parameter`, `indexed-compound-assignment`, `inout-argument-lvalues`, `struct-array-member`, `zero-initializer`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call '<feature>(...)' has no CrossGL form in the importer: CrossGL has no operation that combines the values of a whole block (target cgl) [project.translate.mojo-import-unsupported]` (5): `block.broadcast`, `block.max`, `block.min`, `block.prefix_sum`, `block.sum`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'Pair[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]` (3): `array-of-structs`, `struct-array-copy`, `struct-array-parameter`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'equal', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]` (3): `bool-vector-logic`, `integer-vector-comparison`, `vector-comparison`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call 'sm_id(...)' has no CrossGL form in the importer: CrossGL does not say which processor a block runs on (target cgl) [project.translate.mojo-import-unsupported]`: `sm_id`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call 'gamma(...)' has no CrossGL form in the importer: CrossGL has no gamma function (target cgl) [project.translate.mojo-import-unsupported]`: `gamma`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call 'scalb(...)' has no CrossGL form in the importer: CrossGL scales by an integer exponent only (target cgl) [project.translate.mojo-import-unsupported]`: `scalb`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo call 'named_barrier(...)' has no CrossGL form in the importer: it waits for a given number of the block's threads, and a CrossGL barrier waits for all of them (target cgl) [project.translate.mojo-import-unsupported]`: `named_barrier`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the Mojo method call 'h.join(...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `vector-constructor`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the empty subscript 'p[]' has no CrossGL form: the importer cannot tell a pointer dereference from another type's __getitem__() (target cgl) [project.translate.mojo-import-unsupported]`: `pointer-local`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'bool[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `bool-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'materialize[ORIGIN](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-struct`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'materialize[WEIGHTS](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'vec2[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `vector-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the Mojo method call 'Layout.row_major(...)' has no CrossGL form in the importer; the Mojo method call 'LayoutTensor[DType.float32, N, MutAnyOrigin, address_space = AddressSpace.SHARED].stack_allocation(...)' has no CrossGL form in the importer (target cgl`: `shared-2d-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the Mojo method call 's.width(...)' has no CrossGL form in the importer; the Mojo method call 's.widen(...)' has no CrossGL form in the importer; the Mojo method call 's.at(...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-impo`: `struct-method`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call '(v * N.N).shuffle[N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'v.shuffle[N, N, N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call '(v + N).shuffle[N, N](...)' has no Cr`: `expression-swizzle`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'Array[Float32, N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'Array[Float32, N*N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-array-size`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'Item[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `nested-member-assignment`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'float[N][N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `array-of-arrays`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'spread4(x).shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `call-result-access`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'int[N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'float[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `lvalue-increment`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'materialize[OFFSETS](...)' has no CrossGL form in the importer; the parameterized Mojo call 'table[(N - k)].shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-vector-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call 'v.shuffle[N, N, N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'v.slice[N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `swizzle`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'atomicSub', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `Atomic.fetch_sub`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'var' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target mojo) [project.translate.undeclared-function]`: `multiple-declarators`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier 'V' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target mojo) [project.translate.undeclared-identifier]`: `constant-expression`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'Real' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target mojo) [project.translate.undeclared-type]`: `type-alias`

</details>

### OpenCL C input

<details>
<summary>119 gaps: 119 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target directx) [project.translate.undeclared-function]` (36): `as_size_t`, `async_work_group_strided_copy`, `atomic_init`, `dot_4x8packed_ss_int`, `dot_4x8packed_su_int`, `dot_4x8packed_us_int`, `dot_4x8packed_uu_uint`, `dot_acc_sat`, `dot_acc_sat_4x8packed_ss_int`, `dot_acc_sat_4x8packed_su_int`, `dot_acc_sat_4x8packed_us_int`, `dot_acc_sat_4x8packed_uu_uint`, `get_fence`, `get_image_array_size`, `get_image_channel_data_type`, `get_image_channel_order`, `get_image_depth`, `get_image_dim`, `get_image_height`, `get_image_num_mip_levels`, `get_image_width`, `lgamma_r`, `read_imageh`, `read_imagei`, `read_imageui`, `shuffle`, `shuffle2`, `sub_group_non_uniform_reduce_and`, `sub_group_non_uniform_reduce_or`, `sub_group_non_uniform_reduce_xor`, `to_global`, `to_local`, `to_private`, `upsample`, `vec_step`, `write_imageh`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to '<feature>', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]` (14): `atomic_load`, `atomic_load_explicit`, `atomic_store`, `atomic_store_explicit`, `cbrt`, `erf`, `erfc`, `expm1`, `hypot`, `lgamma`, `log1p`, `remainder`, `remquo`, `tgamma`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'reserve_id_t' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]` (13): `commit_read_pipe`, `commit_write_pipe`, `is_valid_reserve_id`, `reserve_read_pipe`, `reserve_write_pipe`, `sub_group_commit_read_pipe`, `sub_group_commit_write_pipe`, `sub_group_reserve_read_pipe`, `sub_group_reserve_write_pipe`, `work_group_commit_read_pipe`, `work_group_commit_write_pipe`, `work_group_reserve_read_pipe`, `work_group_reserve_write_pipe`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to 'doubleBitsToLong', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]` (5): `as_intptr_t`, `as_long`, `as_ptrdiff_t`, `as_uintptr_t`, `as_ulong`
- `project.translate.directx-metal-math-function-unsupported: MetalMathFunctionUnsupportedError: <feature> is exact at integers and half-integers, which directx has no function for, and CrossTL does not lower it with an exact range reduction yet (target directx) [project.translate.directx-metal-math-function-unsupported]` (5): `acospi`, `asinpi`, `atan2pi`, `atanpi`, `tanpi`
- `project.translate.opencl-block-unsupported: OpenCLBlockUnsupportedError: OpenCL block literals have no CrossGL equivalent: CrossGL has no closures or function values [project.translate.opencl-block-unsupported]` (5): `enqueue_kernel`, `get_kernel_max_sub_group_size_for_ndrange`, `get_kernel_preferred_work_group_size_multiple`, `get_kernel_sub_group_count_for_ndrange`, `get_kernel_work_group_size`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL device-side enqueue event builtins have no target equivalent: create_user_event, <feature>` (4): `is_valid_event`, `release_event`, `retain_event`, `set_user_event_status`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'atomic_flag' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]` (4): `atomic_flag_clear`, `atomic_flag_clear_explicit`, `atomic_flag_test_and_set`, `atomic_flag_test_and_set_explicit`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'pipe_i32' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]` (4): `get_pipe_max_packets`, `get_pipe_num_packets`, `read_pipe`, `write_pipe`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: <feature>: HLSL output has no value for it in this function; its name would be an undeclared HLSL identifier (target directx) [project.translate.directx-lowering-unsupported]` (3): `num-subgroups-in-helper`, `subgroup-id-in-helper`, `subgroup-size-in-helper`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'ndrange_t' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]` (3): `ndrange_1D`, `ndrange_2D`, `ndrange_3D`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL device-side enqueue event builtins have no target equivalent: create_user_event`: `create_user_event`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL device-side enqueue event builtins have no target equivalent: capture_event_profiling_info, create_user_event`: `capture_event_profiling_info`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL device-side enqueue event builtins have no target equivalent: create_user_event`: `enqueue_marker`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL event/local-memory builtins require semantics not preserved by target lowering: async_work_group_copy`: `async_work_group_copy`
- `project.translate.directx-device-variable-unsupported: DeviceVariableUnsupportedError: device variable 'acc' is one object shared by every invocation, and directx output has no program-scope device memory to hold it; bind it as a buffer instead (target directx) [project.translate.directx-device-variable-unsupported]`: `device-global`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to 'absdiff', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]`: `abs_diff`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to 'addsat', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]`: `add_sat`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to 'longBitsToDouble', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]`: `as_double`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to 'madhi', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]`: `mad_hi`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to 'madsat', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]`: `mad_sat`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to 'mulhi', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]`: `mul_hi`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to 'subsat', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]`: `sub_sat`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: resource '<probe>' is volatile: HLSL has no volatile resource qualifier (DXC rejects 'volatile' on a global), and globallycoherent does not keep the compiler from merging or removing repeated accesses (target directx) [project.translate.directx-lowering-unsupported]`: `volatile-buffer`
- `project.translate.directx-private-pointer-unsupported: DirectXPrivatePointerParameterError: DirectX private pointer parameter 'absorb.q' has no provable bounded span`: `aggregate-inout-parameter`
- `project.translate.directx-private-pointer-unsupported: DirectXPrivatePointerParameterError: DirectX private pointer parameter 'grow.a' is called with both scalar and array backing objects`: `inout-argument-lvalues`
- `project.translate.directx-software-subgroup-invalid: DirectXSoftwareSubgroupError: DirectX subgroup execution barriers require checked software subgroup lowering with uniform workgroup participation`: `sub_group_barrier`
- `project.translate.directx-unnormalized-sampler-coordinates-unsupported: FixedSamplerCoordinatesUnsupportedError: fixed sampler 'u1' uses pixel coordinates (coord::pixel), which directx cannot bind: Direct3D samplers have no unnormalized coordinates, and Vulkan allows them only for single-level images sampled without LOD, offsets or comparison (target directx) [project.translate.directx-unnormaliz…`: `read_imagef`
- `project.translate.opencl-printf-value-unsupported: OpenCLPrintfValueUnsupportedError: OpenCL C printf returns an int (N, or -N on failure), and CrossGL printf, the Vulkan debug print, returns nothing, so its result cannot be read [project.translate.opencl-printf-value-unsupported]`: `printf`
- `project.translate.opencl-image-read-unsupported: OpenCLImageReadUnsupportedError: read_imagef on tex: image1d_buffer_t has no CrossGL read (a depth image read returns one float, and a buffer image is not a texture) [project.translate.opencl-image-read-unsupported]`: `texel-buffer`
- `project.translate.opencl-record-semantics-unsupported: OpenCLRecordSemanticError: OpenCL union overlapping storage access from 'f' to 'u' is unsupported for record 'Bits' in object 'b'`: `union`
- `project.translate.opencl-work-item-unsupported: OpenCLWorkItemUnsupportedError: OpenCL C get_work_dim() returns the number of dimensions the host passes to clEnqueueNDRangeKernel, which no CrossGL target exposes to a kernel [project.translate.opencl-work-item-unsupported]`: `get_work_dim`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'image2d_msaa_t' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]`: `get_image_num_samples`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'queue_t' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]`: `get_default_queue`

</details>

### Rust output

<details>
<summary>147 gaps: 43 refused, 104 wrong</summary>

Wrong, by cause ([open bug issues](https://github.com/CrossGL/crosstl/issues?q=is:issue%20is:open%20label:coverage%20label:bug%20label:backend:rust%20label:direction:output)):

- `on vulkan-lavapipe as SPIR-V from rust-gpu, the translation computes different results from the native probe` (104): `DMat3::as_mat3`, `IVec3::as_vec3`, `IVec3::as_vec3a`, `IVec3::saturating_div`, `IVec3::wrapping_add`, `IVec3::wrapping_add_unsigned`, `IVec3::wrapping_div`, `IVec3::wrapping_mul`, `IVec3::wrapping_sub`, `IVec3::wrapping_sub_unsigned`, `Mat3::add_mat3`, `Mat3::as_dmat3`, `Mat3::from_angle`, `Mat3::from_mat2`, `Mat3::from_mat4`, `Mat3::from_scale_angle_translation`, `Mat3::mul_mat3`, `Mat3::mul_transpose_vec3`, `Mat3::mul_vec3`, `Mat3::mul_vec3a`, `Mat3::sub_mat3`, `Mat3A::mul_transpose_vec3a`, `Mat4::project_point3`, `Mat4::project_point3a`, `Mat4::transform_point3`, `Mat4::transform_point3a`, `Mat4::transform_vector3`, `Mat4::transform_vector3a`, `Quat::mul_vec3`, `Quat::mul_vec3a`, `Quat::to_scaled_axis`, `Quat::xyz`, `UVec3::saturating_add_signed`, `UVec3::wrapping_add_signed`, `Vec3::abs`, `Vec3::any_orthogonal_vector`, `Vec3::any_orthonormal_vector`, `Vec3::as_dvec3`, `Vec3::as_ivec3`, `Vec3::as_uvec3`, `Vec3::ceil`, `Vec3::clamp`, `Vec3::clamp_length`, `Vec3::clamp_length_max`, `Vec3::clamp_length_min`, `Vec3::copysign`, `Vec3::cos`, `Vec3::cross`, `Vec3::div_euclid`, `Vec3::dot_into_vec`, `Vec3::exp`, `Vec3::exp2`, `Vec3::floor`, `Vec3::fract`, `Vec3::fract_gl`, `Vec3::from_array`, `Vec3::from_homogeneous`, `Vec3::from_slice`, `Vec3::lerp`, `Vec3::lerp_monotonic`, `Vec3::ln`, `Vec3::log2`, `Vec3::max`, `Vec3::midpoint`, `Vec3::min`, `Vec3::move_towards`, `Vec3::mul_add`, `Vec3::new`, `Vec3::normalize`, `Vec3::normalize_or`, `Vec3::normalize_or_zero`, `Vec3::powf`, `Vec3::project_onto`, `Vec3::project_onto_normalized`, `Vec3::recip`, `Vec3::reflect`, `Vec3::refract`, `Vec3::reject_from`, `Vec3::reject_from_normalized`, `Vec3::rem_euclid`, `Vec3::rotate_axis`, `Vec3::rotate_towards`, `Vec3::rotate_x`, `Vec3::rotate_y`, `Vec3::rotate_z`, `Vec3::round`, `Vec3::saturate`, `Vec3::select`, `Vec3::signum`, `Vec3::sin`, `Vec3::slerp`, `Vec3::smoothstep`, `Vec3::splat`, `Vec3::sqrt`, `Vec3::step`, `Vec3::to_vec3a`, `Vec3::trunc`, `Vec3::with_x`, `Vec3::with_y`, `Vec3::with_z`, `Vec3A::from_vec4`, `Vec3A::to_vec3`, `Vec4::project`, `vector_insert_dynamic`

Refused, by diagnostic:

- `CrossGL has no spelling for this operation: no CrossGL built-in computes it` (11): `IVec3::saturating_add_unsigned`, `IVec3::saturating_sub_unsigned`, `Mat2::from_mat3_minor`, `Mat2::from_mat3a_minor`, `Mat3::from_mat4_minor`, `Mat4::from_euler`, `Mat4::to_euler`, `Mat4::to_scale_rotation_translation`, `Quat::from_euler`, `Quat::to_axis_angle`, `Quat::to_euler`
- `CrossGL has no spelling for this operation: no CrossGL function returns an optional value` (8): `IVec3::checked_add`, `IVec3::checked_add_unsigned`, `IVec3::checked_div`, `IVec3::checked_manhattan_distance`, `IVec3::checked_sub`, `IVec3::checked_sub_unsigned`, `UVec3::checked_add_signed`, `Vec3::try_normalize`
- `CrossGL has no spelling for this operation: CrossGL declares a byte-address buffer as a resource, and makes none from a storage buffer or from another` (3): `ByteAddressableBuffer::as_ref`, `ByteAddressableBuffer::from_mut_slice`, `ByteAddressableBuffer::from_slice`
- `CrossGL has no spelling for this operation: no CrossGL function converts a matrix to an array` (3): `Mat4::to_cols_array`, `Mat4::to_cols_array_2d`, `Mat4::to_rows_array`
- `CrossGL has no spelling for this operation: CrossGL declares an acceleration structure as a resource, and makes none from an address` (2): `AccelerationStructure::from_u64`, `AccelerationStructure::from_vec`
- `CrossGL has no spelling for this operation: no CrossGL function converts a vector to an array` (2): `Quat::to_array`, `Vec3::to_array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray query: '<feature>' returns a 4x3 or 3x4 matrix, and glam has no non-square matrix type (target rust) [project.translate.rust-lowering-unsupported]` (2): `RayQuery::get_candidate_intersection_object_to_world`, `RayQuery::get_committed_intersection_object_to_world`
- `CrossGL has no spelling for this operation: CrossGL has no closures or function values`: `Vec3::map`
- `CrossGL has no spelling for this operation: CrossGL has no references to a matrix's columns`: `Mat4::col_mut`
- `CrossGL has no spelling for this operation: no CrossGL function changes a row of a matrix in place`: `Mat4::set_row`
- `CrossGL has no spelling for this operation: no CrossGL function changes an element of a vector in place`: `BVec3::set`
- `CrossGL has no spelling for this operation: no CrossGL function returns a float's category`: `Float::classify`
- `CrossGL has no spelling for this operation: no CrossGL function returns a float's mantissa, exponent and sign as integers`: `Float::integer_decode`
- `CrossGL has no spelling for this operation: no CrossGL function returns a vector's direction and length together`: `Vec3::normalize_and_length`
- `CrossGL has no spelling for this operation: no CrossGL function returns two vectors orthonormal to a vector`: `Vec3::any_orthonormal_pair`
- `project.translate.rust-refused: RustRefusal: type: glam has no 2x3 matrix of f32 (Mat2x3<f32>); rust-gpu shaders have square f32 and f64 matrices`: `matrix-resize`
- `project.translate.rust-shadow-sample-unsupported: ShadowSampleUnsupportedError: operation 'textureProj' on sampler2DShadow cannot be lowered to a depth comparison: CrossGL has no compare form with a level-of-detail bias for this target (HLSL SampleCmpBias needs Shader Model N.N, WGSL has no biased comparison, and the SPIR-V and Slang emitters do not lower one); sample with text`: `Image::sample_depth_reference_with_project_coordinate_with(bias)`
- `project.translate.rust-shadow-sample-unsupported: ShadowSampleUnsupportedError: operation 'texture' on sampler2DShadow cannot be lowered to a depth comparison: CrossGL has no compare form with a level-of-detail bias for this target (HLSL SampleCmpBias needs Shader Model N.N, WGSL has no biased comparison, and the SPIR-V and Slang emitters do not lower one); sample with textureC`: `Image::sample_depth_reference_with(bias)`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'demote_to_helper_invocation' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]`: `demote_to_helper_invocation`

</details>

<details>
<summary>11 untested: function 11</summary>

- `the probe itself is rejected: error: cannot cast between pointer types` (4): `IVec3::chebyshev_distance`, `Mat4::write_cols_to_slice`, `Quat::write_to_slice`, `Vec3::write_to_slice`
- `the probe itself is rejected: error: checked mul is not supported yet` (2): `IVec3::checked_mul`, `IVec3::saturating_mul`
- `the probe itself is rejected: error: Fdim not supported yet`: `Float::abs_sub`
- `the probe itself is rejected: error: Hypot not supported yet`: `Float::hypot`
- `the probe itself is rejected: error: saturating_add is not implemented yet`: `IVec3::saturating_add`
- `the probe itself is rejected: error: saturating_sub is not implemented yet`: `IVec3::saturating_sub`
- `the probe itself is rejected: error: unsupported constant of type 'u128'`: `Mat4::try_inverse`

</details>

<details>
<summary>16 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (harness-error)` (13): `ByteAddressableBuffer::load`, `ByteAddressableBuffer::load_unchecked`, `ByteAddressableBuffer::store`, `ByteAddressableBuffer::store_unchecked`, `Image::fetch_with(sample_index)`, `Image::sample_depth_reference_by_gradient`, `Image::sample_depth_reference_by_lod`, `Image::sample_depth_reference_with(grad)`, `Image::sample_depth_reference_with(lod)`, `Image::sample_depth_reference_with_project_coordinate_by_gradient`, `Image::sample_depth_reference_with_project_coordinate_by_lod`, `Image::sample_depth_reference_with_project_coordinate_with(grad)`, `Image::sample_depth_reference_with_project_coordinate_with(lod)`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`
- `on vulkan-lavapipe, its native probe did not run (invalid)`: `vector-dynamic-index`
- `on vulkan-lavapipe, the translation did not run (invalid)`: `texture-1d-array`

</details>

### Rust input

<details>
<summary>188 gaps: 183 refused, 5 wrong</summary>

Wrong, by cause ([open bug issues](https://github.com/CrossGL/crosstl/issues?q=is:issue%20is:open%20label:coverage%20label:bug%20label:backend:rust%20label:direction:input)):

- `on vulkan-lavapipe as SPIR-V from rust-gpu, the translation computes different results from the native probe` (5): `BVec3::set`, `Mat2::from_mat3_minor`, `Mat2::from_mat3a_minor`, `Mat3::from_mat4_minor`, `Mat4::set_row`

Refused, by diagnostic:

- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: the macro 'spirv_std::ray_query!' has no CrossGL translation: its expansion is not known to the importer (target cgl) [project.translate.rust-import-unsupported]` (34): `RayQuery::confirm_intersection`, `RayQuery::get_candidate_intersection_barycentrics`, `RayQuery::get_candidate_intersection_front_face`, `RayQuery::get_candidate_intersection_geometry_index`, `RayQuery::get_candidate_intersection_instance_custom_index`, `RayQuery::get_candidate_intersection_instance_id`, `RayQuery::get_candidate_intersection_object_ray_direction`, `RayQuery::get_candidate_intersection_object_ray_origin`, `RayQuery::get_candidate_intersection_object_to_world`, `RayQuery::get_candidate_intersection_primitive_index`, `RayQuery::get_candidate_intersection_shader_binding_table_record_offset`, `RayQuery::get_candidate_intersection_t`, `RayQuery::get_candidate_intersection_type`, `RayQuery::get_committed_intersection_barycentrics`, `RayQuery::get_committed_intersection_front_face`, `RayQuery::get_committed_intersection_geometry_index`, `RayQuery::get_committed_intersection_instance_custom_index`, `RayQuery::get_committed_intersection_instance_id`, `RayQuery::get_committed_intersection_object_ray_direction`, `RayQuery::get_committed_intersection_object_ray_origin`, `RayQuery::get_committed_intersection_object_to_world`, `RayQuery::get_committed_intersection_primitive_index`, `RayQuery::get_committed_intersection_shader_binding_table_record_offset`, `RayQuery::get_committed_intersection_t`, `RayQuery::get_committed_intersection_type`, `RayQuery::get_intersection_candidate_aabb_opaque`, `RayQuery::get_intersection_triangle_vertex_positions`, `RayQuery::get_ray_flags`, `RayQuery::get_ray_t_min`, `RayQuery::get_world_ray_direction`, `RayQuery::get_world_ray_origin`, `RayQuery::initialize`, `RayQuery::proceed`, `RayQuery::terminate`
- `project.translate.builtin-value-unsupported: BuiltinValueUnsupportedError: @<feature> on parameter 'positions' of '<probe>' is not a mesh input in GLSL; GLSL declares <feature> as an input of fragment, geometry, tessellation_control, tessellation_evaluation, vertex and an output of geometry, mesh, tessellation_control, tessellation_evaluation, vertex (GLSL N.N section N.` (10): `mesh-cull-primitive`, `mesh-layer`, `mesh-local-invocation-index`, `mesh-output-lines`, `mesh-output-points`, `mesh-per-primitive-output`, `mesh-primitive-id`, `mesh-task-payload`, `mesh-viewport-index`, `mesh-workgroup-id`
- `project.translate.rust-tuple-field: TupleFieldUnsupportedError: tuple field access '.N' is not supported: no rust lowering exists for tuple values (target rust) [project.translate.rust-tuple-field]` (9): `Float::integer_decode`, `Float::sin_cos`, `Mat4::to_euler`, `Mat4::to_scale_rotation_translation`, `Quat::to_axis_angle`, `Quat::to_euler`, `Vec3::any_orthonormal_pair`, `Vec3::normalize_and_length`, `Vec3::sin_cos`
- `project.translate.rust-refused: RustRefusal: Unsupported <feature> stage parameter semantic for Rust vertex stage; valid stage is fragment` (8): `base-instance`, `clip-distance`, `cull-distance`, `draw-index`, `instance-index`, `invariant-position`, `point-size`, `vertex-index`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: a geometry stage names one input primitive (layout(points|lines|... ) in), one output primitive and max_vertices (layout(points|line_strip|triangle_strip, max_vertices = N) out); generation then failed: Rust geometry stage requires maxvertexcount attribute (tar` (7): `geometry-input-lines`, `geometry-input-lines-adjacency`, `geometry-input-triangles`, `geometry-input-triangles-adjacency`, `geometry-invocations`, `geometry-output-line-strip`, `geometry-output-triangle-strip`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust constructs: #[spirv(tessellation_evaluation(triangles))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessellation_evaluation(spacing_equal))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(te` (4): `tessellation-evaluation`, `tessellation-level-input`, `tessellation-point-mode`, `tessellation-winding-cw`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: a geometry stage names one input primitive (layout(points|lines|... ) in), one output primitive and max_vertices (layout(points|line_strip|triangle_strip, max_vertices = N) out) (target rust) [project.translate.rust-lowering-unsupported]` (4): `emit_stream_vertex`, `emit_vertex`, `end_primitive`, `end_stream_primitive`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray tracing: ray_any_hit entry point '<probe>': parameter 'attributes' is neither the payload, the hit attributes nor the callable data (target rust) [project.translate.rust-lowering-unsupported]` (3): `any-hit`, `ignore_intersection`, `terminate_ray`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: entry parameter 'payload' of '<probe>' is neither a mesh output, a task payload nor a compute built-in input of its built-in's type; function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-un` (3): `task-local-invocation-index`, `task-payload-array`, `task-workgroup-id`
- `project.translate.builtin-value-unsupported: BuiltinValueUnsupportedError: @<feature> on parameter 'outer' of '<probe>' is not a tessellation_control input in GLSL; GLSL declares <feature> as an input of tessellation_evaluation and an output of tessellation_control (GLSL N.N section N.N) (target rust) [project.translate.builtin-value-unsupported]` (2): `tessellation-control`, `tessellation-patch-vertices`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: inline assembly 'asm!' is written for one instruction set, and CrossGL has no inline assembly (target cgl) [project.translate.rust-import-unsupported]` (2): `texel-buffer`, `texture-1d-array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray tracing: ray_closest_hit entry point '<probe>': parameter 'attributes' is neither the payload, the hit attributes nor the callable data (target rust) [project.translate.rust-lowering-unsupported]` (2): `closest-hit`, `ray-custom-attributes`
- `project.translate.rust-refused: RustRefusal: Unsupported Rust texture member operation <feature>` (2): `Image::fetch_with(lod)`, `Image::sample_depth_reference_with_project_coordinate_with(bias)`
- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]` (2): `demote_to_helper_invocation`, `vector_insert_dynamic`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier 'acc' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target rust) [project.translate.undeclared-identifier]` (2): `switch-case-scope`, `switch-default-position`
- `project.translate.builtin-value-unsupported: BuiltinValueUnsupportedError: @gl_Position on parameter 'positions' of '<probe>' is not a mesh input in GLSL; GLSL declares gl_Position as an input of fragment, geometry, tessellation_control, tessellation_evaluation, vertex and an output of geometry, mesh, tessellation_control, tessellation_evaluation, vertex (GLSL N.N section N.`: `mesh`
- `project.translate.builtin-value-unsupported: BuiltinValueUnsupportedError: @gl_Position on parameter 'positions' of '<probe>' is not a mesh input in GLSL; GLSL declares gl_Position as an input of fragment, geometry, tessellation_control, tessellation_evaluation, vertex and an output of geometry, mesh, tessellation_control, tessellation_evaluation, vertex (GLSL N.N section N`: `set_mesh_outputs_ext`
- `project.translate.crossgl-syntax-error: CrossGLSyntaxError: Unexpected VAR 'var' in a shader declaration`: `reserved-type-name`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: #[spirv(fragment(depth_greater))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer (target cgl) [project.translate.rust-import-unsupported]`: `conservative-depth`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: #[spirv(fragment(stencil_ref_replacing_ext))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer (target cgl) [project.translate.rust-import-unsupported]`: `stencil-export`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: the macro 'spirv_std::debug_printf!' has no CrossGL translation: its expansion is not known to the importer (target cgl) [project.translate.rust-import-unsupported]`: `debug_printf!`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: the macro 'spirv_std::debug_printfln!' has no CrossGL translation: its expansion is not known to the importer (target cgl) [project.translate.rust-import-unsupported]`: `debug_printfln!`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: workgroup memory '<probe>' passed to 'exchange': CrossGL passes it as an inout copy, which neither sees nor keeps the other invocations' writes (target cgl) [project.translate.rust-import-unsupported]`: `shared-memory-in-helper`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust constructs: #[spirv(tessellation_control(spacing_equal))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessellation_control(point_mode))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer (target cgl) [pr`: `tessellation-control-point-mode`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust constructs: #[spirv(tessellation_control(spacing_equal))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessellation_control(vertex_order_ccw))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer (target cg`: `tessellation-control-winding-ccw`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust constructs: #[spirv(tessellation_control(spacing_fraction_even))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessellation_control(vertex_order_cw))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer (ta`: `tessellation-control-spacing-fractional-even`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust constructs: #[spirv(tessellation_control(spacing_fraction_odd))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessellation_control(vertex_order_cw))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer (tar`: `tessellation-control-spacing-fractional-odd`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust constructs: #[spirv(tessellation_evaluation(isolines))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessellation_evaluation(spacing_equal))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tes`: `tessellation-domain-isolines`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust constructs: #[spirv(tessellation_evaluation(quads))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessellation_evaluation(spacing_equal))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessel`: `tessellation-domain-quads`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust constructs: #[spirv(tessellation_evaluation(triangles))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessellation_evaluation(spacing_fraction_even))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[`: `tessellation-spacing-fractional-even`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust constructs: #[spirv(tessellation_evaluation(triangles))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[spirv(tessellation_evaluation(spacing_fraction_odd))] on '<probe>': the execution mode has no CrossGL spelling in the Rust importer; #[s`: `tessellation-spacing-fractional-odd`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: '(a + n).wrapping_add' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `unsigned-wraparound`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'pow' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Float::powi`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'IdentifierNode(name=lambda)' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `condition-assignment`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'Vec4::from' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Mat4::to_cols_array_2d`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'a0.cbrt' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Float::cbrt`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'a0.classify' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Float::classify`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'a0.exp_m1' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Float::exp_m1`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'a0.is_normal' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Float::is_normal`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'a0.is_subnormal' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Float::is_subnormal`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'a0.ln_1p' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Float::ln_1p`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'a0.log10' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Float::log10`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::ByteAddressableBuffer::from_mut_slice' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::from_mut_slice`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::ByteAddressableBuffer::from_slice' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::from_slice`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::f16_to_f32' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `f16_to_f32`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::f16x2_to_vec2' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `f16x2_to_vec2`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::f32_to_f16' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `f32_to_f16`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::u16x2_to_vec2_snorm' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `u16x2_to_vec2_snorm`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::u16x2_to_vec2_unorm' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `u16x2_to_vec2_unorm`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::u8x4_to_vec4_snorm' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `u8x4_to_vec4_snorm`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::u8x4_to_vec4_unorm' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `u8x4_to_vec4_unorm`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::vec2_to_f16x2' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `vec2_to_f16x2`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::vec2_to_u16x2_snorm' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `vec2_to_u16x2_snorm`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::vec2_to_u16x2_unorm' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `vec2_to_u16x2_unorm`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::vec4_to_u8x4_snorm' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `vec4_to_u8x4_snorm`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::float::vec4_to_u8x4_unorm' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `vec4_to_u8x4_unorm`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::ray_tracing::AccelerationStructure::from_u64' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `AccelerationStructure::from_u64`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::ray_tracing::AccelerationStructure::from_vec' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `AccelerationStructure::from_vec`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'u0.index' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `RuntimeArray::index`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'u0.index_mut' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `RuntimeArray::index_mut`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'u0.read_subpass' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Image::read_subpass`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray tracing: ray_callable entry point '<probe>': parameter 'data' is neither the payload, the hit attributes nor the callable data (target rust) [project.translate.rust-lowering-unsupported]`: `callable`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray tracing: ray_intersection entry point '<probe>': parameter 'attributes' is neither the payload, the hit attributes nor the callable data (target rust) [project.translate.rust-lowering-unsupported]`: `ray-reported-attributes`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray tracing: ray_miss entry point '<probe>': parameter 'record' is neither the payload, the hit attributes nor the callable data (target rust) [project.translate.rust-lowering-unsupported]`: `ray-shader-record`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: uniform 'params': 'Params.b' is at std140 offset N, rust-gpu lays it out at offset N (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-cbuffer-vector`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: built-in gl_SampleMask is not a rust-gpu fragment input (target rust) [project.translate.rust-lowering-unsupported]`: `sample-mask-input`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: entry parameter 'payload' of '<probe>' is neither a mesh output, a task payload nor a compute built-in input of its built-in's type (target rust) [project.translate.rust-lowering-unsupported]`: `emit_mesh_tasks_ext`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: fragment entry parameter 'mask' is an output parameter; rust-gpu output is written for returned values only (target rust) [project.translate.rust-lowering-unsupported]`: `sample-mask`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: texture operation: 'texelFetch' has no spirv-std method for these operands on a Image!(2D, type=f32, sampled) image (target rust) [project.translate.rust-lowering-unsupported]`: `Image::fetch`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a.wrapping_neg' has no rust-gpu lowering for these operands; function: '(a + N).wrapping_neg' has no rust-gpu lowering for these operands; function: '().wrapping_add' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering`: `unsigned-negation`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_add' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_add`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_add_signed' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `UVec3::checked_add_signed`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_add_unsigned' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_add_unsigned`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_div' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_div`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_manhattan_distance' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_manhattan_distance`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_sub' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_sub`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_sub_unsigned' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_sub_unsigned`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.try_normalize' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Vec3::try_normalize`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_mut_slice' has no rust-gpu lowering for these operands; function: '().as_ref' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::as_ref`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_mut_slice' has no rust-gpu lowering for these operands; function: '().store' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::store`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_mut_slice' has no rust-gpu lowering for these operands; function: '().store_unchecked' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::store_unchecked`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_slice' has no rust-gpu lowering for these operands; function: '().load' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::load`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_slice' has no rust-gpu lowering for these operands; function: '().load_unchecked' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::load_unchecked`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'tex.index' has no rust-gpu lowering for these operands; function: '().sample_by_lod' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `unsized-array-of-textures`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_callable entry point '<probe>': parameter 'payload' is neither the payload, the hit attributes nor the callable data; ray tracing: ray_callable entry point '<probe>': 'CallShader' hands on 'payload', which is not a local declared once in the entry point;`: `execute_callable`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_generation entry point '<probe>': parameter 'data' is neither the payload, the hit attributes nor the callable data; ray tracing: ray_generation entry point '<probe>': 'CallShader' hands on 'data', which is not a local declared once in the entry point; ray`: `ray-callable-data`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: a geometry stage names one input primitive (layout(points|lines|... ) in), one output primitive and max_vertices (layout(points|line_strip|triangle_strip, max_vertices = N) out); generation then failed: Rust geometry stage requires maxvertexcount attribute (tar`: `geometry`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: entry parameter 'payload' of '<probe>' is neither a mesh output, a task payload nor a compute built-in input of its built-in's type; function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-un`: `task`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: entry parameter 'payload' of '<probe>' is neither a mesh output, a task payload nor a compute built-in input of its built-in's type; function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-u`: `emit_mesh_tasks_ext_payload`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: fragment entry parameter 'color' is an output parameter; rust-gpu output is written for returned values only; stage: fragment entry parameter 'extra' is an output parameter; rust-gpu output is written for returned values only (target rust) [project.translate.ru`: `multiple-render-targets`
- `project.translate.rust-refused: RustRefusal: Unsupported gl_Position stage parameter semantic for Rust vertex stage; valid stage is fragment`: `vertex`
- `project.translate.rust-refused: RustRefusal: Unsupported gl_BaseVertex stage parameter semantic for Rust codegen; expected i32 type`: `base-vertex`
- `project.translate.rust-refused: RustRefusal: Unsupported gl_FragDepth stage parameter semantic for Rust fragment stage; output-only builtin semantics cannot be used as inputs`: `fragment-depth`
- `project.translate.rust-refused: RustRefusal: Unsupported Rust texture member operation sample_depth_reference_with`: `Image::sample_depth_reference_with(bias)`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'map' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]`: `Vec3::map`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier '<probe>' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target rust) [project.translate.undeclared-identifier]`: `unsigned-switch`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier 'output' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target rust) [project.translate.undeclared-identifier]`: `reserved-global-name`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier 'x' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target rust) [project.translate.undeclared-identifier]`: `deferred-initialization`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'AccelerationStructure' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target rust) [project.translate.undeclared-type]`: `AccelerationStructure::trace_ray`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'Affine3' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target rust) [project.translate.undeclared-type]`: `Quat::from_affine3`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'Affine3A' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target rust) [project.translate.undeclared-type]`: `Quat::from_affine3a`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'Bits' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target rust) [project.translate.undeclared-type]`: `union`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'T' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target rust) [project.translate.undeclared-type]`: `generic-function`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'spirv_std_ray_tracing_AccelerationStructure' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target rust) [project.translate.undeclared-type]`: `ray-payload`

</details>

<details>
<summary>11 untested: function 11</summary>

- `the probe itself is rejected: error: cannot cast between pointer types` (4): `IVec3::chebyshev_distance`, `Mat4::write_cols_to_slice`, `Quat::write_to_slice`, `Vec3::write_to_slice`
- `the probe itself is rejected: error: checked mul is not supported yet` (2): `IVec3::checked_mul`, `IVec3::saturating_mul`
- `the probe itself is rejected: error: Fdim not supported yet`: `Float::abs_sub`
- `the probe itself is rejected: error: Hypot not supported yet`: `Float::hypot`
- `the probe itself is rejected: error: saturating_add is not implemented yet`: `IVec3::saturating_add`
- `the probe itself is rejected: error: saturating_sub is not implemented yet`: `IVec3::saturating_sub`
- `the probe itself is rejected: error: unsupported constant of type 'u128'`: `Mat4::try_inverse`

</details>

<details>
<summary>12 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (harness-error)` (9): `Image::fetch_with(sample_index)`, `Image::sample_depth_reference_by_gradient`, `Image::sample_depth_reference_by_lod`, `Image::sample_depth_reference_with(grad)`, `Image::sample_depth_reference_with(lod)`, `Image::sample_depth_reference_with_project_coordinate_by_gradient`, `Image::sample_depth_reference_with_project_coordinate_by_lod`, `Image::sample_depth_reference_with_project_coordinate_with(grad)`, `Image::sample_depth_reference_with_project_coordinate_with(lod)`
- `on vulkan-lavapipe, its native probe did not run (invalid)` (2): `Mat4::col_mut`, `vector-dynamic-index`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>

### Slang output

<details>
<summary>35 gaps: 34 refused, 1 wrong</summary>

Wrong, by cause ([open bug issues](https://github.com/CrossGL/crosstl/issues?q=is:issue%20is:open%20label:coverage%20label:bug%20label:backend:slang%20label:direction:output)):

- `on vulkan-lavapipe as SPIR-V from slangc, the translation computes different results from the native probe`: `uniform-metal-vector`

Refused, by diagnostic:

- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (25): `GetClusterID`, `GetLssPositionsAndRadii`, `GetSpherePositionAndRadius`, `InterlockedAddF16Emulated`, `InterlockedAddF16x2`, `IsLssHit`, `IsSphereHit`, `RayCurrentTime`, `ReportHitOptix`, `TraceMotionRay`, `coopVecLoad`, `coopVecLoadCoherent`, `coopVecLoadGroupshared`, `debugBreak`, `defaultGetDescriptorFromHandle`, `f32tof16_`, `getDescriptorFromDescriptorHeapEXT`, `getDescriptorFromDynamicResourceHeap`, `getDescriptorFromExplicitHeapIndex`, `getStringHash`, `loadAligned`, `makeTuple`, `nonuniform`, `storeAligned`, `usesNativeSpirvDescriptorHandle`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'CoopVec' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (6): `coopVecMatMul`, `coopVecMatMulAdd`, `coopVecMatMulAddPacked`, `coopVecMatMulPacked`, `coopVecOuterProductAccumulate`, `coopVecReduceSumAccumulate`
- `project.translate.slang-refused: SlangRefusal: Slang geometry stage must declare at most one stream output parameter`: `geometry-streams`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'Tuple' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]`: `concat`
- `project.translate.workgroup-uniform-load-unsupported: WorkgroupUniformLoadError: workgroupUniformLoad: '<probe>' is not a shared variable declared at program or stage scope for slang (target slang) [project.translate.workgroup-uniform-load-unsupported]`: `workgroupUniformLoad`

</details>

<details>
<summary>9 untested: function 9</summary>

- `needs the OptiX SDK headers, which the CUDA toolkit does not include` (8): `GetInstanceTraversable`, `GetTransformListHandle`, `GetTransformListSize`, `GetTraversableChild`, `GetTraversableInstanceId`, `GetTraversableObjectToWorld`, `GetTraversableTransformType`, `GetTraversableWorldToObject`
- `the probe itself is rejected: error: slangc exited with status -11 and no message`: `createDynamicObject`

</details>

<details>
<summary>52 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (30): `QuadAll`, `QuadAny`, `WaveMatch`, `WaveMultiBitAnd`, `WaveMultiBitOr`, `WaveMultiBitXor`, `WaveMultiMax`, `WaveMultiMin`, `WaveMultiPrefixBitAnd`, `WaveMultiPrefixBitOr`, `WaveMultiPrefixBitXor`, `WaveMultiPrefixExclusiveBitAnd`, `WaveMultiPrefixExclusiveBitOr`, `WaveMultiPrefixExclusiveBitXor`, `WaveMultiPrefixExclusiveMax`, `WaveMultiPrefixExclusiveMin`, `WaveMultiPrefixExclusiveProduct`, `WaveMultiPrefixExclusiveSum`, `WaveMultiPrefixInclusiveBitAnd`, `WaveMultiPrefixInclusiveBitOr`, `WaveMultiPrefixInclusiveBitXor`, `WaveMultiPrefixInclusiveMax`, `WaveMultiPrefixInclusiveMin`, `WaveMultiPrefixInclusiveProduct`, `WaveMultiPrefixInclusiveSum`, `WaveMultiPrefixProduct`, `WaveMultiPrefixSum`, `WaveMultiProduct`, `WaveMultiSum`, `abort`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (11): `asfloat16`, `copysign_half`, `dot2add`, `f16tof32`, `f32tof16`, `half`, `unpackHalf2x16ToHalf`, `unpackSnorm2x16ToHalf`, `unpackSnorm4x8ToHalf`, `unpackUnorm2x16ToHalf`, `unpackUnorm4x8ToHalf`
- `on vulkan-lavapipe, slangc writes no SPIR-V for it` (5): `WaveMultiPrefixCountBits`, `cudaBlockDim`, `cudaBlockIdx`, `cudaThreadIdx`, `dst`
- `on vulkan-lavapipe, it reads a clock or a ray query, which no second run repeats` (4): `clock2x32ARB`, `clockARB`, `getRealtimeClock`, `getRealtimeClockLow`
- `on vulkan-lavapipe, its native probe did not run (invalid)` (2): `InterlockedCompareExchangeFloatBitwise`, `specialization-workgroup-size`

</details>

### Slang input

<details>
<summary>38 gaps: 38 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (25): `GetClusterID`, `GetLssPositionsAndRadii`, `GetSpherePositionAndRadius`, `HitTriangleVertexPosition`, `IsLssHit`, `IsSphereHit`, `RayCurrentTime`, `ReorderThread`, `ReportHitOptix`, `TraceMotionRay`, `coopVecLoad`, `coopVecLoadCoherent`, `coopVecLoadGroupshared`, `debugBreak`, `defaultGetDescriptorFromHandle`, `f32tof16_`, `getDescriptorFromDescriptorHeapEXT`, `getDescriptorFromDynamicResourceHeap`, `getDescriptorFromExplicitHeapIndex`, `getStringHash`, `loadAligned`, `makeTuple`, `nonuniform`, `storeAligned`, `usesNativeSpirvDescriptorHandle`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'CoopVec' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (6): `coopVecMatMul`, `coopVecMatMulAdd`, `coopVecMatMulAddPacked`, `coopVecMatMulPacked`, `coopVecOuterProductAccumulate`, `coopVecReduceSumAccumulate`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang <feature> has no CrossGL atomic operation (target cgl) [project.translate.slang-import-unsupported]` (2): `InterlockedAddF16Emulated`, `InterlockedAddF16x2`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedCompareStoreFloatBitwise needs a float location (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedCompareStoreFloatBitwise`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedCompareExchangeFloatBitwise takes N arguments, not N (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedCompareExchangeFloatBitwise`
- `project.translate.slang-refused: SlangRefusal: Slang geometry stage must declare at most one stream output parameter`: `geometry-streams`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'Tuple' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]`: `concat`
- `project.translate.workgroup-uniform-load-unsupported: WorkgroupUniformLoadError: workgroupUniformLoad: '<probe>' is not a shared variable declared at program or stage scope for slang (target slang) [project.translate.workgroup-uniform-load-unsupported]`: `workgroupUniformLoad`

</details>

<details>
<summary>9 untested: function 9</summary>

- `needs the OptiX SDK headers, which the CUDA toolkit does not include` (8): `GetInstanceTraversable`, `GetTransformListHandle`, `GetTransformListSize`, `GetTraversableChild`, `GetTraversableInstanceId`, `GetTraversableObjectToWorld`, `GetTraversableTransformType`, `GetTraversableWorldToObject`
- `the probe itself is rejected: error: slangc exited with status -11 and no message`: `createDynamicObject`

</details>

<details>
<summary>51 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (30): `QuadAll`, `QuadAny`, `WaveMatch`, `WaveMultiBitAnd`, `WaveMultiBitOr`, `WaveMultiBitXor`, `WaveMultiMax`, `WaveMultiMin`, `WaveMultiPrefixBitAnd`, `WaveMultiPrefixBitOr`, `WaveMultiPrefixBitXor`, `WaveMultiPrefixExclusiveBitAnd`, `WaveMultiPrefixExclusiveBitOr`, `WaveMultiPrefixExclusiveBitXor`, `WaveMultiPrefixExclusiveMax`, `WaveMultiPrefixExclusiveMin`, `WaveMultiPrefixExclusiveProduct`, `WaveMultiPrefixExclusiveSum`, `WaveMultiPrefixInclusiveBitAnd`, `WaveMultiPrefixInclusiveBitOr`, `WaveMultiPrefixInclusiveBitXor`, `WaveMultiPrefixInclusiveMax`, `WaveMultiPrefixInclusiveMin`, `WaveMultiPrefixInclusiveProduct`, `WaveMultiPrefixInclusiveSum`, `WaveMultiPrefixProduct`, `WaveMultiPrefixSum`, `WaveMultiProduct`, `WaveMultiSum`, `abort`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (11): `asfloat16`, `copysign_half`, `dot2add`, `f16tof32`, `f32tof16`, `half`, `unpackHalf2x16ToHalf`, `unpackSnorm2x16ToHalf`, `unpackSnorm4x8ToHalf`, `unpackUnorm2x16ToHalf`, `unpackUnorm4x8ToHalf`
- `on vulkan-lavapipe, slangc writes no SPIR-V for it` (5): `WaveMultiPrefixCountBits`, `cudaBlockDim`, `cudaBlockIdx`, `cudaThreadIdx`, `dst`
- `on vulkan-lavapipe, it reads a clock or a ray query, which no second run repeats` (4): `clock2x32ARB`, `clockARB`, `getRealtimeClock`, `getRealtimeClockLow`
- `on vulkan-lavapipe, its native probe did not run (invalid)`: `specialization-workgroup-size`

</details>

### SPIR-V output

<details>
<summary>3 untested: function 3</summary>

- `alternative encoding of Frexp, chosen by the compiler`: `FrexpStruct`
- `alternative encoding of Modf, chosen by the compiler`: `ModfStruct`
- `reserved by the GLSL.std.450 specification, not a valid instruction`: `IMix`

</details>

<details>
<summary>9 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (harness-error)` (5): `OpImageDrefGather`, `OpImageQuerySamples`, `OpImageSampleDrefExplicitLod`, `OpImageSampleProjDrefExplicitLod`, `texel-buffer`
- `on vulkan-lavapipe, its native probe did not run (invalid)` (2): `pointer-arithmetic`, `pointer-local`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`
- `on vulkan-lavapipe, its native probe did not run (driver-rejected)`: `OpGroupNonUniformPartitionEXT`

</details>

### SPIR-V input

<details>
<summary>1 untested: function 1</summary>

- `reserved by the GLSL.std.450 specification, not a valid instruction`: `IMix`

</details>

<details>
<summary>9 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (harness-error)` (5): `OpImageDrefGather`, `OpImageQuerySamples`, `OpImageSampleDrefExplicitLod`, `OpImageSampleProjDrefExplicitLod`, `texel-buffer`
- `on vulkan-lavapipe, its native probe did not run (invalid)` (2): `pointer-arithmetic`, `pointer-local`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`
- `on vulkan-lavapipe, its native probe did not run (driver-rejected)`: `OpGroupNonUniformPartitionEXT`

</details>

### WGSL output

<details>
<summary>1 untested: function 1</summary>

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>

<details>
<summary>10 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (invalid)` (7): `barrier-in-loop`, `shared-2d-array`, `shared-memory`, `shared-memory-in-helper`, `shared-struct-array`, `shared-vector-array`, `specialization-array-size`
- `on vulkan-lavapipe, its native probe did not run (harness-error)` (2): `textureGatherCompare`, `textureSampleCompareLevel`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>

### WGSL input

<details>
<summary>1 untested: function 1</summary>

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>

<details>
<summary>11 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (invalid)` (7): `barrier-in-loop`, `shared-2d-array`, `shared-memory`, `shared-memory-in-helper`, `shared-struct-array`, `shared-vector-array`, `specialization-array-size`
- `on vulkan-lavapipe, its native probe did not run (harness-error)` (3): `textureGatherCompare`, `textureNumSamples`, `textureSampleCompareLevel`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>

### CrossGL IR expressiveness

<details>
<summary>116 gaps: 72 refused, 44 wrong</summary>

Wrong, by cause:

- `rust: on vulkan-lavapipe as SPIR-V from rust-gpu, the translation computes different results from the native probe` (44): `GLSL.std.450:Atan2+GLSL.std.450:Sqrt+OpFAdd+OpFDiv+OpFMul+OpFOrdGreaterThanEqual`, `OpCompositeConstruct+OpCompositeExtract+OpCompositeInsert`, `OpFAdd+OpFDiv+OpFMul`, `OpIAdd`, `OpIAdd+OpLogicalEqual+OpSLessThan+OpULessThan`, `OpIEqual+OpLogicalAnd+OpSDiv`, `OpIMul`, `OpISub`, `OpVectorInsertDynamic`, `rust/Vec3::any_orthogonal_vector`, `rust/Vec3::any_orthonormal_vector`, `rust/Vec3::as_ivec3`, `rust/Vec3::as_uvec3`, `rust/Vec3::clamp_length`, `rust/Vec3::clamp_length_max`, `rust/Vec3::clamp_length_min`, `rust/Vec3::div_euclid`, `rust/Vec3::dot_into_vec`, `rust/Vec3::fract`, `rust/Vec3::from_homogeneous`, `rust/Vec3::from_slice`, `rust/Vec3::lerp_monotonic`, `rust/Vec3::midpoint`, `rust/Vec3::move_towards`, `rust/Vec3::normalize_or`, `rust/Vec3::normalize_or_zero`, `rust/Vec3::project_onto`, `rust/Vec3::project_onto_normalized`, `rust/Vec3::reject_from`, `rust/Vec3::reject_from_normalized`, `rust/Vec3::rem_euclid`, `rust/Vec3::rotate_axis`, `rust/Vec3::rotate_towards`, `rust/Vec3::rotate_x`, `rust/Vec3::rotate_y`, `rust/Vec3::rotate_z`, `rust/Vec3::signum`, `rust/Vec3::slerp`, `rust/Vec3::smoothstep`, `rust/Vec3::with_x`, `rust/Vec3::with_y`, `rust/Vec3::with_z`, `rust/dvec3`, `rust/vec3`

Refused, by diagnostic:

- `slang: project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (18): `BuiltIn:ClusterIDNV`, `BuiltIn:CurrentRayTimeNV`, `BuiltIn:HitIsLSSNV`, `BuiltIn:HitIsSphereNV`, `BuiltIn:HitLSSPositionsNV+BuiltIn:HitLSSRadiiNV`, `BuiltIn:HitSpherePositionNV+BuiltIn:HitSphereRadiusNV`, `OpAtomicFAddEXT+OpBitwiseAnd+OpConvertPtrToU+OpIEqual`, `OpBufferPointerEXT+OpUntypedAccessChainKHR`, `OpCompositeExtract`, `OpCooperativeVectorLoadNV`, `OpTraceRayMotionNV`, `slang/debugBreak`, `slang/getDescriptorFromExplicitHeapIndex`, `slang/getStringHash`, `slang/loadAligned`, `slang/makeTuple`, `slang/storeAligned`, `slang/usesNativeSpirvDescriptorHandle`
- `mojo: project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target mojo) [project.translate.undeclared-function]` (17): `mojo/async_copy_arrive`, `mojo/cp_async_bulk_commit_group`, `mojo/cp_async_bulk_wait_group`, `mojo/mbarrier_arrive`, `mojo/mbarrier_arrive_expect_tx_relaxed`, `mojo/mbarrier_arrive_expect_tx_shared`, `mojo/mbarrier_init`, `mojo/mbarrier_test_wait`, `mojo/mbarrier_try_wait_parity_shared`, `mojo/named_barrier`, `mojo/named_barrier_arrive`, `mojo/s_waitcnt`, `mojo/s_waitcnt_barrier`, `mojo/scalb`, `mojo/schedule_barrier`, `mojo/umma_arrive_leader_cta`, `mojo/umma_arrive_peer_cta`
- `rust: CrossGL has no spelling for this operation: no CrossGL function returns an optional value` (8): `OpIAdd+OpINotEqual+OpISub+OpSLessThan+OpULessThan`, `OpIAdd+OpINotEqual+OpLogicalEqual+OpLogicalNotEqual+OpSGreaterThan+OpSLessThan`, `OpIAdd+OpINotEqual+OpLogicalEqual+OpSGreaterThan+OpSLessThan`, `OpIAdd+OpINotEqual+OpLogicalNotEqual+OpSLessThan+OpULessThan`, `OpIEqual+OpINotEqual+OpSDiv`, `OpINotEqual+OpISub+OpLogicalEqual+OpLogicalNotEqual+OpSLessThan`, `OpINotEqual+OpISub+OpLogicalEqual+OpSLessThan`, `rust/Vec3::try_normalize`
- `rust: CrossGL has no spelling for this operation: no CrossGL built-in computes it` (6): `GLSL.std.450:Atan2+GLSL.std.450:Sqrt+OpFAdd+OpFMul+OpFNegate+OpFOrdGreaterThan+OpFSub+OpIEqual+OpISub+OpUGreaterThan+OpUMod`, `GLSL.std.450:Atan2+GLSL.std.450:Sqrt+OpFAdd+OpFMul+OpFNegate+OpFOrdGreaterThan+OpIEqual+OpISub+OpUGreaterThan+OpUMod`, `GLSL.std.450:Cos+GLSL.std.450:Sin+OpFAdd+OpFMul+OpFNegate+OpFSub+OpIAdd+OpIEqual+OpISub+OpUGreaterThan+OpULessThan+OpUMod`, `GLSL.std.450:Sqrt+OpBitwiseAnd+OpBitwiseOr+OpFAdd+OpFDiv+OpFMul+OpFOrdLessThanEqual+OpFSub+OpFUnordNotEqual`, `OpCompositeConstruct+OpCompositeExtract`, `OpCompositeExtract+OpCompositeInsert`
- `slang: project.translate.undeclared-function: UndeclaredFunctionError: function 'CoopVec' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target slang) [project.translate.undeclared-function]` (4): `OpCooperativeVectorMatrixMulAddNV+OpIAdd`, `OpCooperativeVectorMatrixMulNV+OpIAdd`, `OpCooperativeVectorOuterProductAccumulateNV+OpIAdd`, `OpCooperativeVectorReduceSumAccumulateNV+OpIAdd`
- `rust: CrossGL has no spelling for this operation: CrossGL declares a byte-address buffer as a resource, and makes none from a storage buffer or from another` (3): `rust/ByteAddressableBuffer::as_ref`, `rust/ByteAddressableBuffer::from_mut_slice`, `rust/ByteAddressableBuffer::from_slice`
- `mojo: CrossGL has no spelling for this operation: no CrossGL warp reduction applies a function the kernel passes` (2): `mojo/warp.lane_group_reduce`, `mojo/warp.reduce`
- `rust: CrossGL has no spelling for this operation: no CrossGL function converts a matrix to an array` (2): `rust/Mat4::to_cols_array`, `rust/Mat4::to_rows_array`
- `rust: CrossGL has no spelling for this operation: no CrossGL function converts a vector to an array` (2): `rust/Quat::to_array`, `rust/Vec3::to_array`
- `mojo: CrossGL has no AMD instruction scheduling groups`: `mojo/schedule_group_barrier`
- `mojo: CrossGL has no spelling for this operation: CrossGL's compare-and-swap returns the value it found, and compare_exchange returns whether it stored and writes the value it found to its expected argument`: `mojo/Atomic.compare_exchange`
- `mojo: CrossGL has no spelling for this operation: CrossGL's lane match over the whole warp is CUDA's __match_all_sync, which also returns whether the lanes agree through a pointer`: `mojo/warp.match_all`
- `mojo: CrossGL has no spelling for this operation: no CrossGL function returns a quotient and a remainder together`: `mojo/divmod`
- `rust: CrossGL has no spelling for this operation: CrossGL declares an acceleration structure as a resource, and makes none from an address`: `OpConvertUToAccelerationStructureKHR`
- `rust: CrossGL has no spelling for this operation: CrossGL has no closures or function values`: `rust/Vec3::map`
- `rust: CrossGL has no spelling for this operation: no CrossGL function returns a float's mantissa, exponent and sign as integers`: `OpBitwiseAnd+OpBitwiseOr+OpIEqual+OpISub+OpShiftLeftLogical+OpShiftRightLogical`
- `rust: CrossGL has no spelling for this operation: no CrossGL function returns a vector's direction and length together`: `rust/Vec3::normalize_and_length`
- `rust: CrossGL has no spelling for this operation: no CrossGL function returns two vectors orthonormal to a vector`: `rust/Vec3::any_orthonormal_pair`
- `rust: project.translate.undeclared-function: UndeclaredFunctionError: function 'demote_to_helper_invocation' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]`: `OpDemoteToHelperInvocation`

</details>

<details>
<summary>18 untested: function 18</summary>

- `slang: needs the OptiX SDK headers, which the CUDA toolkit does not include` (8): `slang/GetInstanceTraversable`, `slang/GetTransformListHandle`, `slang/GetTransformListSize`, `slang/GetTraversableChild`, `slang/GetTraversableInstanceId`, `slang/GetTraversableObjectToWorld`, `slang/GetTraversableTransformType`, `slang/GetTraversableWorldToObject`
- `rust: the probe itself is rejected: error: cannot cast between pointer types` (4): `rust/IVec3::chebyshev_distance`, `rust/Mat4::write_cols_to_slice`, `rust/Quat::write_to_slice`, `rust/Vec3::write_to_slice`
- `rust: the probe itself is rejected: error: checked mul is not supported yet` (2): `rust/IVec3::checked_mul`, `rust/IVec3::saturating_mul`
- `rust: the probe itself is rejected: error: Fdim not supported yet`: `rust/abs_sub`
- `rust: the probe itself is rejected: error: unsupported constant of type 'u128'`: `rust/Mat4::try_inverse`
- `slang: the probe itself is rejected: error: slangc exited with status -11 and no message`: `slang/createDynamicObject`
- `spirv: reserved by the GLSL.std.450 specification, not a valid instruction`: `GLSL.std.450:IMix`

</details>
