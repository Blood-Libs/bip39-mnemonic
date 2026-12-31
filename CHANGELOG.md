# Changelog

All notable changes to `bip39_mnemonic` (`Blood-Libs/bip39-mnemonic`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Constants, `WordCount` & Error Taxonomy (`error.blood`):**
  - BIP-0039 specification constants (`WORDLIST_LEN = 2048`, `MIN_WORD_COUNT = 12`,
    `MAX_WORD_COUNT = 24`, `MIN_ENTROPY_BYTES = 16`, `MAX_ENTROPY_BYTES = 32`,
    `MAX_PHRASE_BYTES = 215`, `SEED_LEN = 64`, `PBKDF2_ROUNDS = 2048`,
    `WORDLIST_ENGLISH_SHA256_HEX`).
  - `@derive(Copy, Eq, Hash, Show)` `WordCount` (`Words12`..`Words24`) and `Bip39Error`
    (`BadWordCount`, `UnknownWord`, `BadEntropyBitCount`, `InvalidChecksum`, `BufferTooSmall`,
    `InvalidWordIndex`).
- **Official BIP-39 English Wordlist (`wordlist.blood`):**
  - All 2,048 official words (`"abandon"` = `0` .. `"zoo"` = `2047`) stored in a compact
    `15.2 KiB` static byte + offset + 27-entry first-letter jump table with zero runtime
    initialization and verified SHA-256
    `2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`.
  - Zero-allocation `word_by_index`, `word_len_by_index`, `write_word_by_index`,
    first-letter-indexed binary search `index_of_word` / `index_of_word_str`,
    `PrefixRange` / `PrefixCursor`, `prefix_range`, `words_by_prefix_count`,
    `words_by_prefix_indices_into`, owned `words_by_prefix`, and `wordlist_sha256`.
- **Zero-Allocation Mnemonic Codec (`mnemonic.blood`):**
  - Compact 50-byte `@derive(Copy, Eq, Hash)` `Mnemonic` (`[u16; 24]` + `u8`) with redacted
    `Show` implementation (`"Mnemonic(English, N words)"`) that never leaks words.
  - Single-pass bit-accumulator `from_entropy`, `from_word_indices`, `to_entropy_into`,
    `to_entropy`, `format_phrase_into`, `to_phrase`, `checksum`, `word_index`, `word_at`,
    `phrase_len`.
  - Single-pass ASCII whitespace & UTF-8 ideographic space (`U+3000`) `parse`, `parse_str`,
    `parse_without_checksum_check`, and `validate_phrase` matching `bip39 3.0.0` error
    precedence (`BadWordCount` before `UnknownWord`).
- **Optimized PBKDF2-HMAC-SHA512 Seed Derivation (`seed.blood`):**
  - Zero-allocation `to_seed_into`, `to_seed`, `to_seed_str`, `phrase_to_seed_into`,
    `phrase_to_seed`, and `raw_phrase_to_seed_into`.
  - Precomputed `ipad`/`opad` SHA-512 chaining states, explicit `simd<u64, 2>` message
    schedule, register-only native `u64` inner/outer iteration loop for rounds `2..=2048`,
    and DSE-proof `volatile_zero` stack scrubbing.
- **Verification Suite (`bip39_tests.blood`, `budget_property_tests.blood`):**
  - 57 BIR VM tests covering all 24 official Trezor / BIP-0039 test vectors, 15-word and
    21-word vectors, complete 2,048-word ordering & SHA-256 verification, prefix autocomplete,
    whitespace / `U+3000` splitting, error precedence, PBKDF2 key/salt block boundaries, 6
    `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and zero-trap fuzzing.
