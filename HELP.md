# BookCraft Help & Operator Guide

Full-power pure-Rust Calibre library manager (`bookcraft-core` L1, `bookcraft-mcp` L2 CLI/MCP, `bookcraft-app` L3 egui desktop shelf). All three surfaces execute through `bookcraft_core::dispatch` so CLI, MCP, and GUI never disagree.

## 1. Get Started

1. **Point at Your Calibre Library**: Set `BOOKCRAFT_LIBRARY` (or pass `--library "D:\Books\Calibre Library"`). BookCraft validates that the target SQLite database is a genuine Calibre `metadata.db` before touching anything.
2. **Launch the Desktop Shelf**: Run `bookcraft-app` (or `cargo run -p bookcraft-app`) to browse covers, read excerpts in-shelf, filter/search, and run multi-select bulk updates across 11 views.
3. **Inspect & Search from CLI**:
   ```powershell
   bookcraft-cli --library "D:\Books\Calibre Library" status
   bookcraft-cli --library "D:\Books\Calibre Library" search --query "dune"
   bookcraft-cli --library "D:\Books\Calibre Library" grep --pattern "blacksmith"
   ```
4. **Edit Safely**: Every mutation (`update`, `add-book`, `remove-book`, `rename`, `bulk-update`) runs inside an `IMMEDIATE` SQLite transaction with a 30-second busy timeout and takes an automatic timestamped backup of `metadata.db` under `%LOCALAPPDATA%\BookCraft\backups` first.
5. **Convert or Ingest**: Use `convert` (requires Calibre's `ebook-convert` on `PATH` or `BOOKCRAFT_EBOOK_CONVERT`) to convert formats without ever overwriting existing files, or `ingest --html` to turn a saved HTML page into Markdown.

## 2. Safety Guarantees

- **No `calibredb` Lock Conflicts**: Direct SQLite access with Calibre's own `title_sort`/`uuid4` trigger functions lets BookCraft operate even while Calibre Desktop is running.
- **Automatic Backups**: Timestamped `metadata.db` (+ full-text index) backups are created automatically before writes (reused within 120 seconds); `bookcraft-cli backup --force` forces a fresh snapshot on demand.
- **Recoverable Deletes**: `remove-book` moves book folders to the trash area beside backups; only `--permanent` permanently deletes files.
- **Optional Path Confinement**: Set `BOOKCRAFT_ROOT` (or `--root DIR`) to enforce that all library, input, and output paths resolve beneath that root (blocking `..` traversal).
- **Non-Destructive Conversion**: Output files never overwrite existing files (`<title>-2.<ext>` is chosen automatically on collision).

## 3. CLI & MCP Reference

- **30 MCP Tools (`bookcraft-cli mcp`)**: Exposes `book_status`, `book_list`, `book_search`, `book_info`, `book_grep`, `book_stats`, `book_schema`, `book_backup`, `book_update`, `book_add`, `book_remove`, `book_add_format`, `book_remove_format`, `book_rename`, `book_duplicates`, `book_series_gaps`, `book_unread`, `book_reading_stats`, `book_export`, `book_excerpt`, `book_open`, `book_random`, `book_collection_*`, `book_bulk_update`, `book_convert`, `book_ingest`, and `book_init` (dotted aliases `book.*` also accepted).
- **Environment Variables**: `BOOKCRAFT_LIBRARY`, `BOOKCRAFT_ROOT`, `BOOKCRAFT_EBOOK_CONVERT`.

## 4. Crate & Deep Documentation

- Crate Docs: [bookcraft-core](crates/bookcraft-core/README.md) · [bookcraft-mcp](crates/bookcraft-mcp/README.md) · [bookcraft-app](crates/bookcraft-app/README.md)
- Reference Docs: [docs/PRD.md](docs/PRD.md) · [docs/TOOLS.md](docs/TOOLS.md) · [docs/UI_PARITY.md](docs/UI_PARITY.md) · [docs/PARITY.md](docs/PARITY.md)
