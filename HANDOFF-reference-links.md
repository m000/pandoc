# Handoff: unindented link reference definitions in CommonMark output

This file is a working note, not part of the change. **Drop the commit that
adds it before opening a pull request.** The pull request has to be a single
commit.

## State

- Branch `fix-reference-links-after-list`, based on upstream `main` at 4347b78
  (pandoc 3.14).
- First commit: the fix in `src/Text/Pandoc/Writers/Markdown.hs` and the
  command test `test/command/commonmark-reference-links-after-list.md`.
- **Nothing was compiled or run.** The machine that produced the patch had no
  GHC, cabal or stack. The expected outputs in the test were derived from the
  output of the released pandoc 3.14, with the two-space indent removed by
  hand.
- No upstream issue or pull request exists yet.

## The bug

With `--reference-links`, the output of `-t gfm`, `-t commonmark` and
`-t commonmark_x` is not stable under a round trip when a bullet list is the
last block before the link reference definitions.

    printf -- '- [a], one.\n- [b], two.\n\n[a]: https://example.org/a\n[b]: https://example.org/b\n' > q.md
    pandoc q.md  -f gfm -t gfm --reference-links > q1.md
    pandoc q1.md -f gfm -t gfm --reference-links > q2.md
    diff q1.md q2.md

The first pass writes a tight list, followed by the definitions indented by
two spaces. The second pass writes a loose list (blank lines between the
items). Later passes are stable.

`pandoc q1.md -f gfm -t native` shows the items as `Para`. With the indent of
the definitions removed, it shows them as `Plain`.

Observed with pandoc 3.9 and 3.14:

- Unstable: `gfm`, `commonmark`, `commonmark_x`, with `--reference-location`
  `document`, `section` and `block`. Nested bullet lists and task lists
  included.
- Stable: `markdown`, `markdown_strict`, `markdown_phpextra`, `markdown_mmd`.
- Stable: ordered lists (their content column is 3 or more, above the indent
  of 2), and definition lists in `commonmark_x`.
- With another block between the list and the definitions (a paragraph, an
  HTML comment), `document` and `section` are stable. `block` is not, since
  the definitions directly follow the list block.

## Root cause

All in `src/Text/Pandoc/Writers/Markdown.hs`, line numbers as of 4347b78:

- `keyToMarkdown` (282-289) writes each definition as `nest 2 $ hang 2 ...`.
  The indent is old (around 2007) and the history gives no reason for it.
- `notesAndRefs` (350-365) emits the definitions after a blank line. It is
  called after the body in `pandocToMarkdown` (259-260), after each top-level
  block for `EndOfBlock` (376-377), and before a header for `EndOfSection`
  (529-530). None of the call sites knows what the previous block was.
- `gfm`, `commonmark` and `commonmark_x` all go through `writeCommonMark` of
  this module (`src/Text/Pandoc/Writers.hs:217-219`), with
  `envVariant == Commonmark`.
- The reader is correct. After `- `, the content column of the item is 2. A
  line indented to that column after a blank line continues the item, and the
  blank line makes the list loose. markdown-it in CommonMark mode parses the
  first-pass output the same way.

## The fix, and what was rejected

Chosen: for the CommonMark variant, write the definitions at column 0. A
definition at column 0 after a blank line closes every open list, so one
change covers the three formats and the three reference locations. The
Markdown variant keeps its indent, so the existing tests (3615, 3619, 3630,
3674, 3701, 5495, `test/Tests/Writers/Markdown.hs`, all `-t markdown`) should
not change. No existing test covers commonmark or gfm with
`--reference-links`.

Checked with the released 3.14: unindented definitions after a bullet list
read back as a tight list, also when a long title wraps onto an indented
continuation line (`hang 2`).

Rejected:

- A separator (`commentSep`, the `<!-- -->` the writer already puts between a
  list and an indented code block) before the definitions. It needs to know
  the previous top-level block, which the end-of-document and `EndOfSection`
  paths do not have, so it means new writer state, and handling of a Div that
  ends with a list. It also adds a comment to the output in a common case, and
  without `raw_html` a `&nbsp;` paragraph.
- Removing the indent only after a list: same detection problem, no gain.
- A reader change: it would break the CommonMark list rules.

Trade-off to state in the pull request: every user of `--reference-links`
with gfm or commonmark output sees the definitions move from a two-space
indent to column 0. The maintainer may prefer the separator.

## To do

1.  Build, and run the tests:

        cabal test --ghc-option=-Werror

    or only the relevant groups first:

        cabal test --test-options='-p command'
        cabal test --test-options='-p Markdown'

    Check that the patch compiles without warnings (`asks`, `envVariant` and
    `Commonmark` should already be in scope), that the new test passes, and
    that no other test changes. Fix the expected outputs of the new test if
    current `main` renders them differently from 3.14.
2.  Run the reproduction above with the built binary, for `gfm`,
    `commonmark` and `commonmark_x`, and for the three reference locations.
3.  Add the AI disclosure to the commit message (see below), and check the
    author identity of the commit.
4.  Drop the commit that adds this file. Rebase on current `main`.
5.  Open an issue with the reproduction, then the pull request with
    "Closes #NNNN." in the commit message.

## Upstream conventions

From `CONTRIBUTING.md` and `.github/pull_request_template.md`:

- One commit. Summary line of about 50 characters, body wrapped at 78 or less.
  Subject prefix names the component, as in "Commonmark writer: ...".
- A test with the change. No changelog or version edits.
- AI use must be disclosed in the commit message. "We do not accept PRs from
  autonomous AI agents." This patch was written with Claude Code and has to
  say so, after a human has built, tested and reviewed it. Recent upstream
  commits use a `Co-Authored-By:` trailer for this, some with a sentence in
  the body.
- Search the existing issues first. Related, but not the same:
  - #9663 (closed, not planned): shows the indented definitions after a list
    in commonmark output, and complains only about the list formatting.
  - #6928 (open): shortcut reference links in commonmark output.
