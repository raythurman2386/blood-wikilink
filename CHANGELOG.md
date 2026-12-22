# Changelog

## 0.1.0

Initial release.

- `WikiLink` (`start`, `end`, `target`, `heading`, `alias`) with `label()` / `label_or()`. Embeds
  (`![[file]]`) keep `start` at the inner `[[` so callers can inspect the preceding `!`.
- `parse_links` for Obsidian-style wikilinks, with fence and inline-code skipping, escapes,
  aliases, headings, self-links and ASCII case-insensitive `.md` stripping.
- `unclosed_link` completion query detection.
- `headings` / `heading_offset` for ATX headings outside fences.
- `block_anchors` / `block_offset` / `jump_offset` / `valid_block_id` for block references.
- Unit tests, Muninn fuzz-corpus parity fixtures and `verify.property` shrinking property tests.
