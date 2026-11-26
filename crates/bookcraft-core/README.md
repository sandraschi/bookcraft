# `bookcraft-core` (L1 Calibre Library Engine)

Pure-Rust, UI-agnostic core engine for **BookCraft**:

- **Calibre SQLite Access**: Read-only `metadata.db` queries plus `IMMEDIATE`-transaction mutations registering Calibre's `title_sort` and `uuid4` functions (works alongside a running Calibre GUI without `calibredb` lock errors).
- **Automatic Backups & Trash Recovery**: Timestamped backups under `%LOCALAPPDATA%\BookCraft\backups` before writes and recoverable `remove-book` moves (unless `--permanent`).
- **Full-Text Search, Conversion & HTML Ingest**: Queries `full-text-search.db` when present, invokes `ebook-convert` without overwriting existing outputs, and converts saved HTML pages into Markdown artifacts.
- **Path Confinement**: Enforces `--root` / `BOOKCRAFT_ROOT` boundaries against `..` traversal.
