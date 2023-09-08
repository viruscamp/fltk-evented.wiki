- `#![feature(doc_cfg)]` allow add `#[doc(cfg(windows))]` to an item and add target/feature mark to docs
  ```rust
  #[cfg(feature = "tokio")]
  #[doc(cfg(feature = "tokio"))]
  mod asynch;
  ```
- `#![feature(doc_auto_cfg)]` auto generate `![doc(cfg(...))]` 

So we add a build cfg only for docs.rs which uses nightly rustc which enables unstable feature doc_auto_cfg and doc_cfg.
```rust
#![cfg_attr(docsrs, feature(doc_auto_cfg))]

#[cfg(any(feature = "tokio", feature = "async-std"))]
mod asynch;
#[cfg(any(feature = "tokio", feature = "async-std"))]
pub use asynch::AsyncListener;
```

```toml
[package.metadata.docs.rs]
features = ["tokio"]
rustdoc-args = ["--cfg", "docsrs"]
```

Check it with:
```shell
cargo doc --features tokio --open -Zunstable-options --config build.rustdocflags=[\"--cfg\",\"docsrs\"]

RUSTFLAGS="--cfg=docsrs" RUSTDOCFLAGS="--cfg=docsrs" cargo +nightly doc --open
```