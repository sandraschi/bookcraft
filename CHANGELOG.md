# Changelog

All notable changes to BookCraft. Dates are real clock dates, not guesses.

## 0.5.1 - 2026-12-31

- Fixed, data loss: Calibre emptied libraries that BookCraft had created with `init`. New libraries are now built from the schema of your installed Calibre and keep their books. If you made a library with an older BookCraft, do not open it in Calibre; BookCraft refuses to write to it and tells you how to move it. The book files themselves are safe.
- `init` now needs an installed Calibre.
- Fixed: The programs start on a Windows without the Visual C++ runtime. Before, they needed `VCRUNTIME140.dll` and did not start on a fresh Windows.
- Fixed: No black console window beside the app.
- MCP server: works with clients on an older protocol version.
- New: a Windows installer.

### Fixed

- **Data loss: Calibre emptied libraries created by `init`.** They carried no schema version, so
  Calibre took them for new files and rebuilt the database without the books. `init` now builds
  the library from the schema of the installed Calibre. Checked with Calibre 9.20: it opens the
  new library, sees the book, and BookCraft reads what Calibre then writes.
- Libraries made by the old `init` are refused for writing, with the way to move them. Reading
  still works. Their book files are in the library folder and are not affected.

### Changed

- `init` needs an installed Calibre. Without one it stops and leaves no files behind.

### Known

- BookCraft writes to the database while Calibre is open. That is by design (see the README), but
  Calibre may still hold old values of the same book and write them back.

## 0.5.0 - 2026-11-05

The beautiful update. All crates bumped to 0.5.0; no protocol changes (30 MCP tools).

### Added

- **Cover art in the shelf:** `cover_rgba` decodes and thumbnails covers in L1; the
  Library detail pane shows the cover beside a large title, author, series, formats
  and star rating. Textures are cached per book.
- **In-shelf reading:** new Read view with chapter prev/next navigation over the
  `excerpt` verb, one-click from any book card.
- **Multi-select bulk work:** checkbox marks in the Library list, Trash-marked in one
  pass, and one click carries the marks into Manage for bulk edits.
- **Warm paper-and-amber theme** across the whole shelf, with larger titles.

### Notes

- Covers are decoded from the library's own `cover.jpg` files; nothing is downloaded.
- Non-image or missing covers simply show no art - no placeholder boxes, no errors.

## 0.4.0 - 2026-11-05

Phase B: catalog management and take-out. All crates bumped to 0.4.0.

### Added

- **Catalog (`catalog.rs`):** `rename` for tags/authors/series/publishers (merge-safe,
  sorts recomputed), `duplicates`, `series_gaps`, `unread`, `reading_stats`,
  `collection_save`/`list`/`run`/`delete` (smart saved searches outside the library).
- **Take-out (`extract.rs`):** `export` to CSV/JSON, `excerpt` with paginated EPUB
  chapters (real OPF/manifest/spine parsing) and TXT windows, `open` in the system
  viewer, `random` pick with filters.
- **Bulk:** `bulk_update` applies one field map to many books in a single transaction
  (all-or-nothing), plus `init` to bootstrap a fresh library.
- **L2:** 15 new CLI verbs and MCP tools (30 total). **L3:** Catalog and Share views,
  bulk update in Manage, extended `--smoke`.
- 45 tests green, including an OPF regression test for the multi-item manifest bug
  found live, and fixture libraries built from the shared verbatim Calibre schema
  (`src/schema.sql`).

## 0.3.0 - 2026-11-05

The write path. BookCraft is now a full manager, not a read-only subset. All crates
bumped to 0.3.0.

### Why

`calibredb` refuses every local operation while any Calibre program runs, which on a
lived-in machine is always. BookCraft therefore writes SQL itself instead of shelling
out: one IMMEDIATE transaction per op, 30-second busy timeout, Calibre's own
`title_sort`/`uuid4` functions registered for its triggers, and a timestamped backup
outside the library first. Verified against the live Calibre 9 schema and triggers.

### Added

- **`write` module (L1):** `update` (title, authors, tags, series, series_index,
  publisher, rating 0-5, isbn, languages, comments, pubdate, identifiers),
  `add_book` (file or `--empty`, duplicate policy, automerge), `remove_book`
  (trash by default, `--permanent` deletes), `add_format`, `remove_format`,
  `backup`, `schema`.
- **Conventions code:** Calibre title-sort (article move, live-verified), author-sort,
  Windows-safe path building, microsecond UTC stamps, pubdate validation.
- **L2:** 7 new CLI verbs and 7 new MCP tools (15 total), `--force` backup flag,
  `--set key=value` parsing with scalar coercion.
- **L3:** Manage view (update/add/remove/backup). Covers still render as paths only.
- **EPIPE safety:** closed stdout exits quietly instead of panicking.
- **`book_info` now also returns `uuid`, `sort`, `author_sort`, `last_modified`.**

### Verified

- 34 tests pass (7 new write-path tests against fixtures with the verbatim live DDL
  and triggers).
- Live round-trip on a copy of the real 10,346-book Calibre 9 schema: add, update of
  10 fields, info read-back, remove. No fixture-only claims.

## 0.2.0 - 2026-11-05

L3 desktop shelf. All crates bumped to 0.2.0; no L1/L2 behavior changes.

### Added

- **`bookcraft-app` (L3):** eframe/egui desktop shelf (egui 0.37) with Status, Library,
  Search, Grep, Stats, Convert and Ingest views. Every view calls `BookApp::dispatch`,
  which is `bookcraft_core::dispatch` in-process: no child process, no port, no JSON-RPC.
- **`--smoke` headless checks:** fixture library plus read/grep/ingest parity assertions
  against the core bus, with artifact content checks. Exit 0 on success.
- **Parity tests:** `app_dispatch_matches_core_dispatch` (GUI path returns byte-identical
  payloads to the core for status/list/search/info/grep/stats), missing-library payload
  test, ingest script-rejection test. 27 tests total, all green.

### Known limits (honest)

- Covers render as paths, not images - no image decoding crate yet.
- The list views cap at 100 books; refinement (pagination) is open.
- No `egui_kittest` golden screenshots yet; parity is asserted on payloads, not pixels.

## 0.1.0 - 2026-11-05

Initial L1 + L2 implementation (Wave-2 craft, `craft-fleet-rebuild` PLAN #8).

### Added

- **L1 `bookcraft-core`**
  - `library.rs`: read-only Calibre access (`SQLITE_OPEN_READ_ONLY`, busy timeout, schema
    probe on open). `list`, `search`, `detail`, `stats`, and `grep` with
    `full-text-search.db:books_text` first and a metadata/title/description fallback that
    reports which engine answered.
  - `convert.rs`: discovers `ebook-convert` via `BOOKCRAFT_EBOOK_CONVERT`, `PATH`, then the
    standard install roots (no author-machine path). Validates the target format, never
    overwrites an existing output, and returns the real output path and byte count.
  - `ingest.rs`: deterministic HTML -> Markdown (front matter, `<title>` extraction, script /
    style / noscript removal, block-aware tag stripping, entity decoding), 16 MiB input cap.
  - `dispatch(op, args)`: one bus shared by CLI and MCP; `--root`/`BOOKCRAFT_ROOT` confinement
    with `..`-safe lexical checks.
- **L2 `bookcraft-cli`**
  - `status`, `list`, `search`, `info`, `grep`, `stats`, `convert`, `ingest`, `tools`, `mcp`;
    `--json` on every verb; exit code 1 on error.
  - Hand-rolled MCP 2026-07-28 stdio loop with 8 tools and dotted/underscore name aliases.
- 24 tests (19 core + 5 L2).

### Fixed during verification

- Calibre's `data.name` omits the file extension; format files were reported as missing.
  `data_path()` now resolves `<name>.<format>` and a regression fixture mirrors Calibre's
  real naming.
- `strip_html_tags` inserted a space before closing punctuation (`Arrakis .`); tag
  boundaries now only add a space between words.

### Verified

- `cargo clippy --workspace --all-targets --all-features -- -D warnings` clean.
- `cargo test --workspace`: 24 passed.
- `cargo fmt --all --check` clean.
- MCP stdio probe: 5/5 stdout lines JSON, 0 non-JSON, 8 tools listed.
- Live read-only run against a 10,346-book Calibre library: status, stats, list, search,
  info, full-text grep, EPUB -> TXT conversion (98,388 bytes, 3.3 s); `metadata.db`
  mtime unchanged.

### Not included (deliberate)

- No L3 desktop app.
- No Democraft recipe registration in this repo; recipes belong in `democraft-mcp`.
- No live Readly scraping (that remains `readly-mcp`); only saved-HTML ingest.
