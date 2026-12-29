# unftp-sbe-opendal

[![CI](https://github.com/opendal-contrib/unftp-sbe-opendal/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/unftp-sbe-opendal/actions/workflows/ci.yml)
[![Latest Version](https://img.shields.io/crates/v/unftp-sbe-opendal.svg)](https://crates.io/crates/unftp-sbe-opendal)
[![Crate Downloads](https://img.shields.io/crates/d/unftp-sbe-opendal.svg)](https://crates.io/crates/unftp-sbe-opendal)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

`unftp-sbe-opendal` is an [unftp](https://crates.io/crates/unftp) `StorageBackend` implementation for [Apache OpenDAL™](https://opendal.apache.org/) (community-supported).

> **Note:** This project is maintained by members of the Apache OpenDAL™ community as a community-supported integration under [`opendal-contrib`](https://github.com/opendal-contrib). It is developed and released independently outside the Apache Software Foundation (ASF) release process. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

This crate can help you to access ANY storage services with the same FTP API.

## Installation

Add `unftp-sbe-opendal` from crates.io and enable the `opendal` service features you use:

```toml
[dependencies]
anyhow = "1"
libunftp = "0.27"
opendal = { version = "0.60", features = ["services-s3"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
unftp-sbe-opendal = "0.5"
```

The crate uses released `opendal` 0.60 and builds standalone from crates.io without an OpenDAL source checkout.

## Example

```rust
use anyhow::Result;
use opendal::services;
use opendal::Operator;
use unftp_sbe_opendal::OpendalStorage;

#[tokio::main]
async fn main() -> Result<()> {
    // Create any service desired
    let op = opendal::Operator::from_iter::<services::S3>(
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

## Documentation

See the API documentation on [docs.rs](https://docs.rs/unftp-sbe-opendal/).

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attribution notices.

Apache OpenDAL, OpenDAL, and Apache are either registered trademarks or trademarks of the Apache Software Foundation.
