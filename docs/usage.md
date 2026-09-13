# Usage

## Prerequisites

- Rust stable toolchain (1.98+), Cargo。

## Build

```bash
cargo build --release
```

## Test

```bash
./quality-gate.sh
cargo test --all-features
```

## Run

```bash
./target/release/img2pdf --input <images-dir> --output out.pdf
```

`Cargo.lock` is committed; release builds use `--locked` when upgrading.