# Scoop Bucket — NorthStar Prime (`scoop-northstarprime`)

Official [Scoop](https://scoop.sh/) bucket for open-source MIT Windows developer CLIs built by **NorthStar Prime** (Portland, OR).

## Quick Install (Windows)

```powershell
scoop bucket add northstarprime https://github.com/andrewwhitecog-tech/scoop-northstarprime
scoop install nsp-quietrun nsp-drop-sorter nsp-dir-fts nsp-privacy-scrub nsp-media-check nsp-safe-archive nsp-gpu-guard nsp-doc-check nsp-bill-guard nsp-emergency-binder nsp-table-clean
```

## Included MIT Tools (Python 3.10+ stdlib-only, Zero Bloat)

| Package | Commands | Version | What It Does |
|---|---|---|---|
| **`nsp-quietrun`** | `quietrun`, `nsp-quietrun` | `1.1.0` | Zero-window-flash Windows subprocess & Python runner (`CREATE_NO_WINDOW`, `BelowNormal` priority, UTF-8 I/O, JSON receipts). |
| **`nsp-drop-sorter`** | `drop-sorter`, `nsp-drop-sorter` | `1.1.1` | SHA-256 verified, symlink-safe, zero-overwrite, 1-command undoable folder & desktop drop-zone sorter. |
| **`nsp-dir-fts`** | `dir-fts`, `nsp-dir-fts` | `1.1.0` | Fast read-only SQLite FTS5 multi-drive project & directory cataloger with safe query quoting & credential scrubbing. |
| **`nsp-privacy-scrub`** | `privacy-scrub`, `nsp-privacy-scrub` | `1.0.0` | Offline lossless JPEG/PNG/WebP photo GPS & EXIF metadata scrubber, PII/secret/home-path auditor, and non-destructive clean-copy exporter. |
| **`nsp-media-check`** | `media-check`, `nsp-media-check` | `1.0.0` | Free offline EBU R128 loudness & true-peak meter, A/V sync & decode checker, 5-keyframe contact sheet builder, and WCAG/BBC SRT/VTT caption auditor. |
| **`nsp-safe-archive`** | `safe-archive`, `nsp-safe-archive` | `1.0.0` | SHA-256 read-back verified, symlink-safe, zero-overwrite lossless folder & photo archiver with bundled standalone `undo_restore.py`. |
| **`nsp-gpu-guard`** | `gpu-guard`, `nsp-gpu-guard` | `1.0.0` | Zero-dependency local multi-GPU & CPU workstation lease governor with atomic locks, dead-PID auto-reaping, TTL expiry, and display-GPU thermal/VRAM guard. |
| **`nsp-doc-check`** | `doc-check`, `nsp-doc-check` | `1.0.0` | Offline plain-language readability (Flesch-Kincaid), WCAG HTML accessibility, and broken internal link auditor for docs, guides, and static websites. |
| **`nsp-bill-guard`** | `bill-guard`, `nsp-bill-guard` | `1.0.0` | Zero-bank-login offline subscription, free-trial, recurring bill & prepaid credit expiry radar with RFC 5545 `.ics` calendar alarms and offline HTML dashboard. |
| **`nsp-emergency-binder`** | `emergency-binder`, `nsp-emergency-binder` | `1.0.0` | 100% offline printable household & caregiver emergency binder builder generating print-ready fridge sheets & cut-out wallet ICE cards. |
| **`nsp-table-clean`** | `table-clean`, `nsp-table-clean` | `1.0.0` | 100% offline messy CSV/TSV cleaner fixing BOMs, encodings, delimiters, ragged rows, and duplicates with clean CSV/JSON and WCAG HTML table exports. |

## More Free & Offline Creator Software

- Full Software Hub: [northstarprime.net/software/](https://northstarprime.net/software/?utm_source=scoop&utm_medium=readme&utm_campaign=fresh_start_20261213&utm_content=scoop_bucket_readme)
- 60+ Free Instant Browser Games: [northstarprime.net/play/](https://northstarprime.net/play/?utm_source=scoop&utm_medium=readme&utm_campaign=fresh_start_20261213&utm_content=scoop_bucket_play)
