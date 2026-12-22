# wikilink

Obsidian-style `[[target]]`, `[[target|alias]]`, `[[target#heading]]` and `[[#local]]` parsing for
Markdown sources, written in pure Blood (`caps: []`, no FFI, no `unsafe`, no runtime dependencies).

The behavior mirrors Muninn's `wikilink` module:

- Links inside fenced code blocks and inline code spans are ignored.
- A backslash escapes the next UTF-8 scalar.
- Byte offsets (`start`, `end`) point at the original source, so editors can replace links in
  place without re-scanning.
- A trailing `.md` suffix is stripped from targets with ASCII case-insensitive matching.
- Headings and aliases are trimmed; empty headings and aliases become `.None`.
- Self links (`[[#Local]]`) are kept with an empty target.
- Embeds (`![[file]]`) are returned as links starting at the inner `[[`; the `!` is the byte at
  `start - 1` (see [Embeds and backlinks](#embeds-and-backlinks)).

## Fit in the Blood ecosystem

- Blood's first-party `md` package parses CommonMark/GFM and renders HTML or terminal output, but
  has no Obsidian wikilink, heading-jump or block-reference layer. `wikilink` fills that gap as
  an external, source-preserving scanner usable on raw Markdown or alongside `md`; it does not
  duplicate CommonMark parsing, rendering or vault I/O.
- It is a direct Blood port of Muninn's MIT-licensed `muninn-core::wikilink` Rust module, with
  parity tests over Muninn's unit cases and fuzz-corpus fixtures. Keeping identical byte offsets and
  edge-case rules lets the Rust and Blood implementations share one fixture set.
- It is the first package in Muninn's planned Markdown vault suite (this wikilink scanner, then
  frontmatter and Kanban packages). Vault policy (path resolution, attachment/embed handling,
  backlink indexing and caching) stays in callers.
- The top-level `wikilink` name is deliberate. Blood only lets packages share a dotted prefix when
  they come from one repository, and fetched external packages cannot nest under a local package
  such as Blood's official `md` package. A `md.wikilink` package is rejected whenever `md` is in
  the same workspace; `wikilink` works beside `md` and leaves future suite packages free to choose
  names owned by their own repositories.

## Install

```sh
blood pkg add github:raythurman2386/blood-wikilink@v0.1.0 --name wikilink
```

`--name wikilink` matches the package's declared name; `blood pkg add` otherwise infers the
dependency name from the repository basename. If the repository is named `wikilink`, the flag can
be omitted.

Or use a local checkout while developing:

```sh
blood pkg add ../blood-wikilink --name wikilink
```

## Public API

```blood
namespace wikilink

pub struct WikiLink {
    pub start: u64
    pub end: u64
    pub target: str
    pub heading: Option<str>
    pub alias: Option<str>
}

pub fn WikiLink.label(l: WikiLink) -> str
pub fn WikiLink.label_or(l: WikiLink, fallback: str) -> str

pub fn parse_links(source: str) -> Vec<WikiLink>

pub fn unclosed_link(source: str, caret: u64) -> Option<(u64, str)>

pub fn headings(source: str) -> Vec<(u64, str)>
pub fn heading_offset(source: str, heading: str) -> Option<u64>

pub fn block_anchors(source: str) -> Vec<(u64, str)>
pub fn block_offset(source: str, id: str) -> Option<u64>
pub fn jump_offset(source: str, fragment: str) -> Option<u64>
pub fn valid_block_id(id: str) -> bool
```

### `parse_links`

Returns every wikilink in source order. `start` is the byte offset of the opening `[[`; `end` is
the byte offset just past the closing `]]`.

```blood
let links = wikilink.parse_links("[[Note#Part|the part]] and [[#Local]]")
assert links.len() == 2
assert links[0].target == "Note"
assert links[0].heading == .Some("Part")
assert links[0].alias == .Some("the part")
assert links[0].label() == "the part"
assert links[1].target == ""
assert links[1].label() == "Local"
```

Parsing details:

- Line endings: LF and CRLF are both accepted; line offsets still count every source byte.
- A fence opens on a line whose first non-whitespace byte is three or more backticks or tildes.
  It closes on a line starting with the same marker and run length (trailing whitespace allowed).
  A longer or shorter marker run does not close it.
- Inline code: a run of N backticks is skipped through the next exact run of N backticks. An
  unclosed run is skipped as ticks and scanning continues.
- Escapes: `\[[Not a link]]` is inert; `\\[[Is a link]]` is not (the second backslash is
  escaped).
- Targets keep inner characters; only leading and trailing whitespace is trimmed. The suffix
  check is for one `.md` at the end, compared ASCII case-insensitively.
- A link with an empty target is kept only when it has a non-empty heading (`[[#Heading]]`).
- Duplicate links are preserved; deduplicate by `(start, end)` or by caller policy if needed.

### Labels

`label()` returns the alias when present, otherwise a non-empty target, otherwise the heading,
otherwise the empty string. `label_or(fallback)` returns that label unless it is empty, in which
case it returns `fallback` (for example a localized "link this note").

```blood
let link = wikilink.parse_links("[[Target#Part|shown]]")[0]
assert link.label() == "shown"
let local = wikilink.parse_links("[[#Local]]")[0]
assert local.label() == "Local"
let empty = wikilink.WikiLink { start: 0, end: 4, target: "", heading: .None, alias: .None }
assert empty.label() == ""
assert empty.label_or("Link this note") == "Link this note"
```

### Embeds and backlinks

`parse_links` is syntax-only. An Obsidian embed (`![[pic.png]]`) is reported like any other link,
with `start` at the inner `[[`; the `!` is the byte at `start - 1`, so callers can tell embeds from
plain links:

```blood
let src = "![[pic.png]] and [[Note|shown]]"
let links = wikilink.parse_links(src)
assert links.len() == 2
assert links[0].target == "pic.png"
assert links[0].start == 1 && src.byte(links[0].start - 1) == 33
assert links[1].target == "Note" && links[1].start == 17
```

Backlinks and outgoing links belong to the caller: group parsed links by `target` using your own
path/case policy, skip local links with an empty target (or handle them within the current note),
and use `start`/`end` to rewrite source in place. Vault traversal, path resolution, attachment
policy and caching are intentionally outside this package.

### Completion: `unclosed_link`

Finds the `[[` that opens an unterminated wikilink containing `caret` (a byte offset):

```blood
let src = "text [[ind"
assert wikilink.unclosed_link(src, src.len()) == .Some((5, "ind"))
```

- `caret` is clamped to `source.len()`; a caret that is not on a UTF-8 boundary returns `.None`.
- Fenced code blocks, inline code spans, escapes and complete `[[links]]` are skipped.
- A caret on a fence opener returns `.None`.
- Headings, aliases and closing brackets are not note-name queries: a query containing `#`,
  `|` or `]` (or a newline) returns `.None`.
- The returned query is the text between the opening `[[` and `caret`.

### Headings

`headings` returns every top-level ATX heading outside fenced code as `(line_offset, text)`.
Opening hashes (`#` to `######`) and an optional closing hash sequence are removed, matching
CommonMark's whitespace rule (`## Title ##` -> `Title`, `## C#` -> `C#`). Setext headings and
indented code blocks are not recognized.

`heading_offset(source, heading)` trims the query, removes leading `#` characters, and returns
the first heading whose text matches ASCII case-insensitively (`eq_ignore_ascii_case`: `Café`
matches `café`, `CAFÉ` does not).

### Block references

A block id is ASCII letters, digits and `-` only (`valid_block_id`).

- A trailing ` ^id` at the end of a line anchors to the start of that line.
- A line whose trimmed content is `^id` anchors to the previous non-blank line outside fences
  (or to its own line if there is none).

`block_anchors` returns `(anchor_offset, id)` in source order. `block_offset(source, id)` accepts
the id with or without leading `^` and returns the first matching anchor. `jump_offset` chooses
the block lookup for fragments starting with `^` and heading lookup otherwise:

```blood
let src = "A paragraph ^alpha\n\n- [ ] Fix the sync bug ^card-7f2\n"
assert wikilink.block_offset(src, "alpha") == .Some(0)
assert wikilink.jump_offset(src, "^card-7f2") == .Some(20)
assert wikilink.jump_offset("# Top\n", "Top") == .Some(0)
```

## Parity notes and limitations

- Offsets are byte offsets into valid UTF-8. Indexing a `str` at `start`/`end` is safe because
  every returned offset is on a character boundary.
- Heading matching is ASCII case-insensitive (same as Muninn's `eq_ignore_ascii_case`).
- `.md` suffix stripping is ASCII case-insensitive.
- Trimming uses Blood's Unicode `trim`, matching Rust's `str::trim`.
- This package only parses source; it does not render Markdown, resolve links across a vault,
  or read files. Callers own vault lookup, path rules and caching.
- Fences follow the simple marker/run rule above rather than the full CommonMark fence grammar
  (for example, info strings are allowed and ignored, but indentation inside fences is not
  interpreted).
- Property tests use [`verify`](https://github.com/anomalyco/blood/tree/main/pkg/verify) as a
  test-only dependency; the library itself has no runtime dependencies.

## Testing

```sh
blood check
blood test
blood lint wikilink
```

The test suite includes:

- `wikilink_tests.blood`: code spans, fences, escapes, aliases, headings, `.md` stripping,
  whitespace, Unicode offsets, CRLF.
- `anchors_tests.blood`: completion queries, caret bounds/UTF-8, ATX headings, closing hashes,
  block anchors, fences.
- `property_tests.blood`: `verify.property` shrinking properties over generated Markdown
  fragments, arbitrary valid UTF-8, fence/inline-code isolation, heading/anchor consistency,
  well-formed link round-trips and arbitrary caret positions.
- `parity_tests.blood`: Muninn fuzz-corpus fixtures (`links.md`, `headings.md`, `unclosed.md`)
  with pinned byte offsets, plus embed markers, CRLF anchors and escaped UTF-8 parity cases.

## License

MIT. See [LICENSE](LICENSE). The parser mirrors Muninn's `muninn-core/src/wikilink.rs`,
Copyright (c) 2026 Muninn contributors (MIT). This is an independent compatibility library, not
affiliated with or endorsed by Obsidian.
