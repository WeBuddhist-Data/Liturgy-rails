# Vendored from WeBuddhist-Data/rails-template

`linter-root-text/` and `parser-root-text/` are vendored copies of the
WeBuddhist library toolchain, not original work in this vault.

| | |
|---|---|
| Source | https://github.com/WeBuddhist-Data/rails-template |
| Path | `4-SYSTEM/scripts/{linter,parser}-root-text/` |
| Pinned at | `3445ae95499cbf2a08860174f2497a88b1a7acb8` (local checkout HEAD) |
| Vendored | 2026-12-03 |

The template itself pins Nalanda-texts-rails `3ec0e1bc` (2026-11-03). Each
folder's own `UPSTREAM.md` is the template's, copied unchanged, and lists the
upstream history (durchens, footnote types, footnotes by position, odd-space
normalisation, plain-string notes).

Re-sync with `4-SYSTEM/scripts/vendor_sync.sh`, which diffs the working copy
against the template at any ref. Every `FORK(liturgy-rails)` comment marks a
local delta; re-apply them after a `fetch`.

## History

- 2026-08-26: first vendored from WeBuddhist/bodhisattvacharyavatara-rails
  `10ca665f`, with three local forks (below).
- 2026-11-17: replaced with the rails-template copy. Forks 1 and 3 are now
  upstream; fork 2 is re-applied; fork 4 is new. On the 677 linted notes the
  new linter fails no note the old one passed, and drops the old `^n-n-n`
  heading and Nepali `lang_tag` errors. The parser's output is byte-identical
  on 670 of 677 notes. In the other 7 Tibetan root texts a no-break space
  (U+00A0) after a shad is now a plain space. Lengths and spans are unchanged,
  but the content no longer equals the live edition byte for byte until those
  texts are re-pushed. The 15 `<small>` runs also produce
  `<stem>.yigchungs.json` annotations now; nothing here uploads them yet.
- 2026-12-03: updated to the template's current version. Only the linter changed: a heading
  with no blank line before and after it is now an error (one text here has one).

## Local forks

The liturgy corpus is 103 short independent texts, not one long treatise,
and its notes are stamped by `block_ids.py` with a hierarchical id scheme
(`^k-j-n`).

1. ~~`REF_RE` accepted at most one hyphen.~~ Fixed upstream.
2. **Heading without a blank line before it** (`parser.py`, `_extract_blocks`).
   Upstream splits blocks on blank lines only, so such a heading is swallowed
   into the previous block, leaking raw `^id` and `##` markup into the
   uploaded content. Silent — no warning. The fork makes every heading its own
   block. Still needed; not fixed upstream.
3. ~~`<small>…</small>` (yigchung) measured into content.~~ Fixed upstream,
   and better: the tags are dropped and each run becomes a yigchung annotation.
4. **Indic joiners** (`durchen.py`, both copies, kept byte-identical).
   Upstream's `normalize_spaces` drops every ZWNJ/ZWJ (U+200C/U+200D). In
   Nepali a joiner right after a virama is orthography: र्‍य (eyelash ra) and
   भगवान्‌ले (visible halant). Dropping them changed the content of 26 Nepali
   translations (60 joiners) and how those words render. The fork keeps a
   joiner that follows a virama, and the linter no longer warns about it. Every
   other invisible character is still dropped.
5. **Colophon sections** (`parser.py`, `BACK_MATTER_HEADINGS`). Every non-verse block under
   a མཇུག་བྱང heading is `back_matter`, whatever its id. Not in the template.

Forks 2 and 4 are arguably upstream bugs and should be offered back to the
template rather than carried forever.

## Callers

`build_edition` now returns
`(out_path, edition, headings, yig_path, yigchungs, dur_path, durchens, fn_path, footnotes)`,
and `_build_content_and_segmentation` returns a 6-tuple. `liturgy_payloads.py`,
`translation_payloads.py`, `content_patch_payloads.py` and `inbox_diff.py`
index `[1]` / `[0]` instead of unpacking a pair. The old `_headings` key in the
edition dict is gone.
