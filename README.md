# rustfk

A Rust workspace for discovering and communicating with FieldKit devices, querying device and portal APIs, and transferring recorded data.

> This project is experimental and not production-ready.

## Features

- Discover FieldKit devices over multicast UDP
- Query device status
- Log in to the FieldKit portal
- Download firmware
- Initiate and manage data synchronization
- Transfer records to a local `fk-data` directory
- Decode FieldKit protobuf messages

## Workspace structure

- `cli/` - command-line interface
- `libs/discovery/` - device discovery over UDP
- `libs/protos/` - protobuf schemas and generated types
- `libs/query/` - device and FieldKit portal API clients
- `libs/store/` - local data storage and migrations
- `libs/sync/` - data synchronization and transfer handling

## Requirements

- Rust 1.70 or newer
- Cargo
- [Just](https://github.com/casey/just) for the optional task runner

## Build

```bash
cargo build --workspace
```

## Test

```bash
cargo test --workspace
```

Or, with Just:

```bash
just
```

## CLI

List the available commands:

```bash
cargo run -p cli -- --help
```

Available commands:

```text
query-device
query-portal
sync
```

### Query a portal

Set your FieldKit credentials:

```bash
export FK_EMAIL="you@example.com"
export FK_PASSWORD="your-password"
cargo run -p cli -- query-portal
```

### Discover and sync devices

```bash
cargo run -p cli -- sync
```

You can also specify a device directly:

```bash
cargo run -p cli -- sync \
  --discover-device-id DEVICE_ID \
  --discover-ip 192.168.1.100
```

Downloaded data is stored in `fk-data/`.

## Environment and logging

Set `RUST_LOG` to control tracing:

```bash
RUST_LOG=debug cargo run -p cli -- sync
```

## License

No license is currently declared for this repository.
