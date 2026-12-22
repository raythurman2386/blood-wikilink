# wikilink

This is a standalone Blood library package (`package.blood` + `.blood` files). It is pure Blood
(`caps: []`) with no runtime dependencies; `verify` is a test-only dependency from `.Blood`.

- Language/API reference: `README.md` and the doc comments in `wikilink.blood` / `anchors.blood`.
- Run `blood check`, `blood test`, and `blood lint wikilink` after edits (all auto-sync disk).
- `blood guide` covers syntax and rules; `blood guide std` lists stdlib signatures.
- Property tests live in `property_tests.blood` and use `verify.property` with shrinking.
- `parity_tests.blood` pins outputs against Muninn's `muninn-core/src/wikilink.rs` and fuzz corpus
  fixtures; keep its byte offsets and edge cases in sync with the Rust module.
- No backward-compatibility or crypto concerns apply: this package performs no I/O and has no
  dependencies beyond `std` at runtime.
