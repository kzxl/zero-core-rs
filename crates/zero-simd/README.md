# `zero-simd`

Hardware-intrinsic SIMD microkernels, fast math, activations, normalization, RoPE, and quantization primitives (`#![no_std]` capable).

## Modules

- `fast_math`: Fast transcendental approximations
- `microkernel`: Architecture-tuned AVX2/FMA and NEON inner loops
- `norm`: RMSNorm / LayerNorm kernels
- `quant`: Quantized integer unpacking and dot products
- `rope`: Rotary positional embedding transforms

## Usage

```toml
[dependencies]
zero-simd = { git = "https://github.com/kzxl/zero-core-rs.git", tag = "v0.1.0" }
```
