# ZeroCore [Rust]

> **Deterministic `#![no_std]` foundation primitives, lock-free concurrency, hardware-intrinsic SIMD kernels, and the `ZEXT v1` C-ABI plugin contract for the [ZeroRust](https://github.com/kzxl/ZeroRust) ecosystem.**

[![Crates](https://img.shields.io/badge/Crates-4-0284c7.svg)](Cargo.toml)
[![no_std](https://img.shields.io/badge/no__std-compatible-success.svg)](crates/zero-core)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Crates Overview

| Crate | Capabilities | Target Environments |
| :--- | :--- | :--- |
| **[`zero-core`](crates/zero-core)** | `#![no_std]` lock-free SPSC ring buffer, zero-copy binary span readers/writers, `Q16_16` fixed-point math, unified error model | Bare-metal MCUs, RT Linux, Windows |
| **[`zero-concurrency`](crates/zero-concurrency)** | Lock-free concurrent primitives, atomics, bounded channels, and worker coordination utilities | Embedded RT & desktop background workers |
| **[`zero-ext-abi`](crates/zero-ext-abi)** | Stable C-ABI VTable contract, panic firewall (`ZEXT_ERR_PANIC`), `manifest.json` parser & lazy OS-aware loader ([`EXTENSION_STANDARD.md`](docs/EXTENSION_STANDARD.md)) | Lean core apps & native/FFI extension plugins |
| **[`zero-simd`](crates/zero-simd)** | Hardware-intrinsic AVX2/FMA and NEON microkernels, fast math, activations, normalization, RoPE, quantization (`#![no_std]` capable) | Vectorized compute & imaging pipelines |

---

## Installation

Add only the crate(s) you need in `Cargo.toml`:

```toml
[dependencies]
zero-core = { git = "https://github.com/kzxl/zero-core-rs.git", tag = "v0.1.0" }
zero-concurrency = { git = "https://github.com/kzxl/zero-core-rs.git", tag = "v0.1.0" }
zero-simd = { git = "https://github.com/kzxl/zero-core-rs.git", tag = "v0.1.0" }
zero-ext-abi = { git = "https://github.com/kzxl/zero-core-rs.git", tag = "v0.1.0", default-features = false, features = ["loader"] }
```

---

## Build & Test

```powershell
cargo test --workspace
```

---

## License

Licensed under the [MIT License](LICENSE).
