# Code formatting & source encoding

This project ships a [`.clang-format`](../.clang-format) at the repository root
so new contributions have a consistent style to follow. This document explains
the style, how to apply it, and — importantly — which parts of the tree are
**deliberately excluded** and why.

## Style

`.clang-format` is based on **Google** style with a few overrides:

| Option                    | Value   |
| ------------------------- | ------- |
| `IndentWidth`             | 2       |
| `ColumnLimit`             | 100     |
| `PointerAlignment`        | `Left`  |
| `DerivePointerAlignment`  | `false` |

## Applying it

Format a single file (or the files you touched):

```sh
clang-format -i path/to/file.cpp
```

Please format **only the files you change**, and only if they fall in the
formatted scope below. Do **not** run clang-format across the whole tree — some
directories are intentionally left alone (see below), and a wholesale run will
either produce huge unrelated diffs or break the build.

## What is formatted

Formatting is applied to the first-party, UTF-8 source under:

- `src/raylib/` — the cross-platform frontend (active development; fully formatted)
- `src/common/`, `src/if/`, `src/pc88/`, `src/piccolo/` — the UTF-8 files

## What is intentionally NOT formatted

| Path | Reason |
| ---- | ------ |
| `src/zlib/` | Vendored upstream zlib. Keep it pristine for easy upstream syncs. |
| `src/win32/` | Legacy Win32/DirectX frontend, not built by CMake. Kept for history. |
| `src/devices/` FMGEN (`fmgen`, `fmgeninl`, `opna`, `opm`, `psg`, `fmtimer`) and the Z80 core (`Z80c`, `Z80Debug`, `z80diag`, `Z80_x86`, `Z80Test`) | Macro-heavy, vendored-style sub-libraries. clang-format mis-reflows them into a broken parse (class bodies get truncated), so they keep their original layout. |

## Source encoding

Most first-party sources are **UTF-8**. The original M88 code was **Shift-JIS
(CP932)**; those files have been transcoded to UTF-8 (lossless round-trip
verified) so the Japanese comments render correctly.

Two files are deliberately **kept as Shift-JIS**:

- `src/common/error.cpp`
- `src/devices/Z80Test.cpp`

They contain runtime Japanese **string literals** consumed by the win32 backend
through ANSI (`*A`) APIs; transcoding them to UTF-8 could change win32 runtime
behavior. Because clang-format assumes UTF-8, these two files are also left
unformatted (reflowing a Shift-JIS comment can shift a `0x5C` second byte to a
line position that breaks the `g++` parse).

If you add a **new** source file, author it in UTF-8 and format it.

### A note on recovered mojibake

Some of the "transcoded" files were not converted cleanly upstream: an
earlier conversion **read the Shift-JIS bytes as UTF-8 with error
replacement**, which destroyed every kanji (each lead byte became
`U+FFFD`). The result was *valid* UTF-8 whose comments read as garbage
(`//  �f�o�C�X`), so it silently passed as
"already UTF-8" and skipped the lossless transcode above.

Those files (20 of them, ~347 comment lines plus a handful of
`statusdisplay.Show` strings in `diskmgr.cpp`) were repaired by recovering
the original Japanese from each file's **clean Shift-JIS ancestor blob in
git history** — the corruption is deterministic
(`s.encode('shift_jis').decode('utf-8','replace')`), so every recovered
line was re-checked by re-applying it. Only comment and string content
changed; the code is byte-identical.

The lesson for future encoding work: **"valid UTF-8" is not "correct
UTF-8".** When touching a file that *should* contain Japanese, confirm the
Japanese actually reads correctly — don't trust `file`/`iconv` reporting
"UTF-8".

## Ignoring the reformat in `git blame`

The initial reformat and UTF-8 transcode touched many lines mechanically
without changing their meaning. Those commits are listed in
[`.git-blame-ignore-revs`](../.git-blame-ignore-revs) so `git blame` skips them
and attributes each line to the commit that last changed its *content*.

Enable it once per clone:

```sh
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

GitHub applies this file automatically in its blame view.
