# Bitcoin indexing library in Rust

[![CI](https://github.com/romanz/bindex-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/romanz/bindex-rs/actions)
[![crates.io](https://img.shields.io/crates/v/bindex.svg)](https://crates.io/crates/bindex)

See [slides](https://docs.google.com/presentation/d/1Zez-6DApKRu59kke4i_g9jwxQlaFKKRpOPdYFYsFXfA/) for more details.

Bitcoin Core 31 is required for efficient indexing and querying.

## Usage

[![asciicast](https://asciinema.org/a/yFjcbagORZNMtoOPikw0kUlC9.svg)](https://asciinema.org/a/yFjcbagORZNMtoOPikw0kUlC9)

By default, `bindex-cli` connects to Bitcoin Core on localhost using the default
RPC/REST port for the selected network. To connect to a remote node, pass the
Bitcoin Core HTTP base URL and, if required, RPC credentials:

```sh
bindex-cli --db-path ./db \
  --rpc-url http://node.example.com:8332 \
  --rpc-user myuser \
  --rpc-password mypassword
```

For HTTPS endpoints using a private CA, pass the CA certificate:

```sh
bindex-cli --db-path ./db \
  --rpc-url https://node.example.com:8332 \
  --rpc-user myuser \
  --rpc-password mypassword \
  --rpc-ca-cert ./ca.pem
```

For local lab setups only, certificate verification can be disabled with
`--rpc-insecure-skip-tls-verify`.

Bitcoin Core must be started with REST support enabled:

```ini
rest=1
```
