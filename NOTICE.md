# NOTICE

`bip39_mnemonic` (`Blood-Libs/bip39-mnemonic`) is an independent, clean-room pure Blood
implementation of the **Bitcoin BIP-0039 (Mnemonic code for generating deterministic keys)**
specification (<https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki>), providing
the official 2,048-word English wordlist, zero-allocation entropy <-> mnemonic encoding and
parsing, prefix autocomplete, and zero-allocation 2,048-round PBKDF2-HMAC-SHA512 seed
derivation.

## Upstream Reference Studied

- **Project:** `rust-bitcoin/rust-bip39` (crate `bip39` `3.0.0`)
  - **Repository:** <https://github.com/rust-bitcoin/rust-bip39>
  - **Crates.io `bip39 3.0.0` VCS SHA (`.cargo_vcs_info.json`):** `4f182f06ce7ed707b547dbecc20128373200a89a`
  - **Upstream Git `HEAD` inspected:** `6b46ba7bdc49a23c4046be0e54e613b505afd722`
  - **Original Author:** Steven Roose `<steven@stevenroose.org>` and `rust-bip39` contributors
  - **Original License:** `CC0-1.0` (Creative Commons Zero v1.0 Universal — Public Domain Dedication)

## Specifications, Wordlist & Official Test Vectors Verified

- **Bitcoin BIP-0039 Specification:**
  - Official English 2,048-word list (`english.txt`, strict lexicographical order `"abandon"`
    = `0` .. `"zoo"` = `2047`), SHA-256 verified as
    `2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`.
  - All 5 official entropy widths: `128`, `160`, `192`, `224`, and `256` bits corresponding to
    `12`, `15`, `18`, `21`, and `24` mnemonic words with `4`, `5`, `6`, `7`, and `8` SHA-256
    checksum bits respectively.
  - All **24 official Trezor / BIP-0039 English test vectors**
    (<https://github.com/trezor/python-mnemonic/blob/master/vectors.json>): entropy, canonical
    English mnemonic phrase, and 64-byte PBKDF2-HMAC-SHA512 master seed with passphrase
    `"TREZOR"` verified byte-for-byte.
  - **RFC 2104 / RFC 8018 PBKDF2-HMAC-SHA512:** `2,048` iterations, salt
    `"mnemonic" || passphrase`, `64`-byte derived key, supporting both short (`<= 128` B) and
    long (`> 128` B, e.g. 24-word mnemonics up to 215 B) passwords as well as arbitrary-length
    passphrases.

## Upstream Compatibility Notes (`bip39 3.0.0`)

- `bip39 3.0.0` supports `#![no_std]` with `default-features = false`, depending solely on
  `bitcoin_hashes` (`default-features = false`) with zero `rand` / `getrandom` /
  `unicode-normalization` dependencies. In that configuration, `Language::English`,
  `Mnemonic::from_entropy`, `Mnemonic::parse_in_normalized`, `Mnemonic::to_entropy_array`,
  `Mnemonic::checksum`, `fmt::Display`, and `Mnemonic::to_seed_normalized` all compile cleanly
  to both Linux x86_64 and freestanding `wasm32-unknown-unknown` with **0 host imports**.
- `bip39_mnemonic` achieves full BIP-39 English parity in pure Blood (`caps: []`, `0 unsafe`,
  `0` external dependencies) with proven `@budget(max_heap_allocs: 0)` execution across
  wordlist lookup, prefix search, entropy encoding, phrase parsing, formatting, validation,
  and full 2,048-round PBKDF2-HMAC-SHA512 seed derivation.

This repository contains no Rust source code copied verbatim from any upstream crate; all
Blood source files are original implementations written in Blood `v0.0.26` and licensed under
the Apache License, Version 2.0 (see `LICENSE`).
