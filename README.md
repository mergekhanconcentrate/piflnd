> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Tari Crypto

![](https://github.com/tari-project/tari-crypto/workflows/Security%20audit/badge.svg)
![](https://github.com/tari-project/tari-crypto/workflows/Clippy/badge.svg)
[![Coverage Status](https://coveralls.io/repos/github/tari-project/tari-crypto/badge.svg?branch=main)](https://coveralls.io/github/tari-project/tari-crypto?branch=main)

This crate is part of the [Tari Cryptocurrency](https://tari.com) project.

Key features of this library include:

- Pedersen commitments
- Schnorr Signatures
- Generic Public and Secret Keys
- no-std support

The `tari_crypto` crate makes extensive use of the excellent [Dalek](https://github.com/dalek-cryptography/curve25519-dalek)
libraries. The default implementation for Tari ECC is the [Ristretto255 curve](https://ristretto.group).

# Feature flags
### bulletproofs_plus
Adds support for rangeproofs using the tari bulletproof plus library.
### serde
Adds serialization and deserialization support for all structs using the serde library.
### borsh
Adds serialization and deserialization support for all structs using the borsh library.
### precomputed_tables
Uses optimized precomputed tables for calculations. This is faster than straightforward calculations, but the tables require a large amount of memory, which is not ideal for small no_std devices.

# WASM and FFI support
External WASM and FFI wrappers for TariCrypto are available here:
WASM: https://github.com/tari-project/tari-crypto-wasm
FFI: https://github.com/tari-project/tari-crypto-ffi

# Benchmarks

To run the benchmarks:

    $ cargo bench

The benchmarks use Criterion and produce nice graphs if you have gnuplot installed.

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
