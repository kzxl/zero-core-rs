# `zero-core`

Deterministic `#![no_std]` foundation primitives for the ZeroRust ecosystem.

## Capabilities

- **`ring_buffer`**: Lock-free cacheline-aligned SPSC ring buffer
- **`buffer`**: Zero-copy binary span readers and writers
- **`fixed_point`**: Deterministic fixed-point arithmetic (`Q16_16`)
- **`error`** & **`ffi`**: Explicit typed error model and C-ABI error constants

## Usage

```toml
[dependencies]
zero-core = { git = "https://github.com/kzxl/zero-core-rs.git", tag = "v0.1.0" }
```

Add `default-features = false` for bare-metal `#![no_std]` targets.
