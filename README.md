# SigmaOS-emacs-wrapping-theme-directory

Emacs wrapping theme directory for SigmaOS — theme/asset registry mapping theme names to resource paths.

- **Category:** Text Editors
- **Engine:** text_editor
- **Language:** Rust

## Build & Test

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

Minimal registry component (`src/lib.rs` + `src/main.rs`); tests in
`tests/`.

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
