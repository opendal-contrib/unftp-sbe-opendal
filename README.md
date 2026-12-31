# unftp-sbe-opendal

[![CI](https://github.com/opendal-contrib/unftp-sbe-opendal/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/unftp-sbe-opendal/actions/workflows/ci.yml)
[![Latest Version](https://img.shields.io/crates/v/unftp-sbe-opendal.svg)](https://crates.io/crates/unftp-sbe-opendal)
[![docs.rs](https://img.shields.io/docsrs/unftp-sbe-opendal.svg)](https://docs.rs/unftp-sbe-opendal)
[![Crate Downloads](https://img.shields.io/crates/d/unftp-sbe-opendal.svg)](https://crates.io/crates/unftp-sbe-opendal)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

`unftp-sbe-opendal` is an [unftp](https://crates.io/crates/libunftp) `StorageBackend` implementation for [Apache OpenDAL™](https://opendal.apache.org/), providing FTP access to any storage service supported by OpenDAL.

> **Independent community project:** This project is independently developed and released, and is community-maintained outside the Apache Software Foundation (ASF) under [`opendal-contrib`](https://github.com/opendal-contrib). It was migrated from the Apache OpenDAL™ `unftp-sbe` integration. The Apache OpenDAL PMC does not maintain, audit, endorse, provide user support, or handle security/CVE reports for this project. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

This crate can help you to access ANY storage services with the same FTP API.

## Installation

Add `unftp-sbe-opendal` from crates.io and enable the `opendal` service feature(s) you use:

```toml
[dependencies]
anyhow = "1"
libunftp = "0.27"
opendal = { version = "0.60", features = ["services-s3"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
unftp-sbe-opendal = "0.5"
```

The crate uses the released `opendal` 0.60 API and builds standalone from crates.io without an OpenDAL source checkout. See the [OpenDAL services documentation](https://opendal.apache.org/services) for the available `services-*` features and configuration.

## Compatibility

`unftp-sbe-opendal` 0.5.0 requires Rust 1.95 or newer and targets the released `opendal` 0.60 API.

| `unftp-sbe-opendal` | `opendal` |
| --- | --- |
| 0.5.0 | 0.60 |
| 0.4.6–0.4.11 | 0.59 |
| 0.4.3–0.4.5 | 0.58 |
| 0.4.2 | 0.57 |
| 0.4.1 | 0.56 |
| 0.4.0 | 0.55 |
| 0.3.0–0.3.1 | 0.54 |
| 0.2.0–0.2.1 | 0.53 |

The table lists released versions only; use the crate version matching the OpenDAL release you depend on.

## Example

```rust
use anyhow::Result;
use opendal::services;
use opendal::Operator;
use unftp_sbe_opendal::OpendalStorage;

#[tokio::main]
async fn main() -> Result<()> {
    // Create any service desired
    let op = Operator::from_iter::<services::S3>(
        [
            ("bucket".to_string(), "my_bucket".to_string()),
            ("access_key_id".to_string(), "my_access_key".to_string()),
            ("secret_access_key".to_string(), "my_secret_key".to_string()),
            ("endpoint".to_string(), "my_endpoint".to_string()),
            ("region".to_string(), "my_region".to_string()),
        ],
    )?;

    // Wrap the operator with `OpendalStorage`
    let backend = OpendalStorage::new(op);

    // Build the actual unftp server
    let server = libunftp::ServerBuilder::new(Box::new(move || backend.clone())).build()?;

    // Start the server
    server.listen("0.0.0.0:0").await?;

    Ok(())
}
```

## URI registration

`OpendalStorage::new` accepts any `opendal::Operator`, including operators created from a service scheme with `Operator::via_iter` or `Operator::from_uri`. These constructors resolve the scheme through the global `opendal::OperatorRegistry`:

```rust
use opendal::Operator;
use unftp_sbe_opendal::OpendalStorage;

fn main() -> opendal::Result<()> {
    opendal::install_default();
    // Requires the `services-fs` feature on `opendal`.
    // Point `root` at a writable directory for the FTP root.
    let op = Operator::via_iter(
        "fs",
        [("root".to_string(), "/tmp/opendal-ftp".to_string())],
    )?;

    let backend = OpendalStorage::new(op);
    let _ = backend;
    Ok(())
}
```

With the `opendal` facade, enabled `services-*` features and the enabled process-wide defaults are installed automatically before `main` when the default `auto-register-services` feature is enabled. If you disable that feature or use a `staticlib` build where constructors may be omitted, call `opendal::install_default()` before creating an operator from a URI or scheme. `opendal::init_default_registry()` registers the enabled services and layers only. `opendal::OperatorRegistry::get().schemes()` returns the currently registered schemes.

When using the split `opendal-core` and `opendal-service-*` crates, only `memory` is registered by default. Register the service crate explicitly; for example:

```rust
use opendal_core::Operator;
use opendal_core::OperatorRegistry;
use opendal_service_fs::register_fs_service;

fn main() -> opendal_core::Result<()> {
    register_fs_service(OperatorRegistry::get());
    let op = Operator::from_uri("fs:///tmp/opendal-ftp")?;
    let _ = op;
    Ok(())
}
```

## Documentation

See the API documentation on [docs.rs](https://docs.rs/unftp-sbe-opendal/).

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attribution notices.

Apache OpenDAL, OpenDAL, and Apache are either registered trademarks or trademarks of the Apache Software Foundation.
