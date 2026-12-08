# Storytold Beta Readiness TODO - BookCraft

**Target:** Submit to https://getartcraft.com/beta (Tier A Candidate #5 - Pure-Rust ebook library manager & converter)
**Audited:** 2026-11-21 (7.1k LOC, 46 tests, zero external sibling path deps)
**Reference:** `mcp-central-docs/integrations/storytold-artcraft/BETA_CANDIDATES.md`

---

## Already In Place
- [x] `LICENSE-MIT`, `LICENSE-APACHE`, `AGENTS.md`
- [x] Zero external `../sibling` path dependencies (fresh-clone safe)
- [x] 46 unit/integration tests

---

## P0 - Hard Submission Blockers (Must Complete Before Beta Form)

- [ ] **Legal & governance files**
  - [ ] Add `NOTICE` (explicit non-affiliation disclaimer).
  - [ ] Add `ATTRIBUTION.md` (all crate and font/icon asset licenses).
  - [ ] Verify `Cargo.lock` against Storytold `standards/licences.md` SPDX allowlist (zero GPL/LGPL/AGPL linked or bundled).
- [ ] **RFC-0029 trademark & naming hygiene (`docs/feature-names.md`)**
  - Create `docs/feature-names.md`.
  - Scrub "Calibre" from user-facing UI labels, menus, and primary README pitch ("Full-power Calibre library manager" -> "pure-Rust ebook library manager"). Keep Calibre `metadata.db` import/interoperability framed strictly as factual file-format interop.
- [ ] **Add `xtask` (`cargo xtask ci`)**: `fmt --check`, `clippy --all-targets -- -D warnings` (`#![forbid(unsafe_code)]`, `unwrap_used`, `expect_used`, `panic`), `cargo test`, layering check, and license allowlist check.
- [ ] **Add GitHub Actions CI & Release workflows (`.github/workflows/ci.yml`, `release.yml`)**
  - Matrix build + test on `ubuntu-latest`, `macos-latest`, `windows-latest`.
  - Release workflow publishes cross-platform native binaries + `SHA256SUMS.txt`.
- [ ] **Add `packaging/env.sh`**.

## P1 - Core Feature Depth & Documentation

- [ ] **Add `docs/target-app-parity.md` and `docs/gaps.md`** (honest Implemented / Partial / Planned matrix: EPUB/PDF/MOBI/CBZ/AZW3 ingest, metadata editing, cover management, full-text search, format conversion, e-reader sync).
- [ ] **Raise test floor to >= 50 tests** (currently 46; add conversion/corrupt-EPUB/hostile-input invariant tests per RFC-0071).
- [ ] **Sync `AGENTS.md`** with `storytold/craft-contrib/standards/app-agents.md` (RFC-0072).

## P2 - Polish, Accessibility & Evidence

- [ ] **Real desktop UI screenshots (dark + light modes)** in `docs/images/` linked from `README.md` (currently 0 images committed; show cover shelf + metadata editor + search).
- [ ] **Accessibility check (RFC-0014)**: keyboard navigation across book list/shelf/metadata fields, high-contrast light mode.
- [ ] **Clean fresh-clone build**: verify `cargo xtask ci` and `--smoke` on a fresh checkout.
- [ ] **Submit** 4-field form at https://getartcraft.com/beta (App name, Email, Repo URL, Description).
