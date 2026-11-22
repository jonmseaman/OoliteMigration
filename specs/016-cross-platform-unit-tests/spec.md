# 016 — Unit tests on macOS and Linux

**Branch:** `oolite-dev` `feature/cross-platform-unit-tests` (child of `seriesb/029-cpp-component-tests`)
· **Phase:** 5, item 1 · **Plan:** this file

## Goal

`tests/run.sh unit` (suites `oofnd`, `core`, `headers`) and `tests/run.sh component` build and pass
on macOS arm64 and Linux x64, locally and in CI, as they do on Windows.

## Requirements

- **FR-001** `meson.build` builds the `oofnd`, `core` and `headers` suites on every OS. The
  Windows-only `PATH` test setup stays Windows-only.
- **FR-002** Where an LP64/POSIX difference is the game's, fix it in `src/` so POSIX behaves as
  Windows does (no test edit).
- **FR-003** Test sources use portable equivalents for `<process.h>`, `_putenv_s`, `_getpid` and
  winsock (shared helper `tests/support/oo_test_env.hpp`). Every assertion keeps its meaning. Each
  edited file is in the ledger (CLAUDE.md rule 1, standard-equivalent exception).
- **FR-004** Assertions that hold only on Windows are guarded to Windows, in the narrowest scope,
  with a reason in the ledger (Jon, 2026-11-20: "Mark them Windows-only").
- **FR-005** CI runs `tests/run.sh unit` and `tests/run.sh component` on `build-macos`,
  `build-ubuntu` (GCC) and `build-fedora` (Clang), with no `continue-on-error`.

## Verification

- Before: `meson test -C build/meson_dev --list | grep -q 'oofnd\|core'` exits 1 on macOS.
- After: `./mk.sh build dev && tests/run.sh unit && tests/run.sh component` exit 0 on macOS; the CI
  legs above are green (run URLs under *Results*).

## Test-change ledger

| File | Edit | Kind | Reason |
|---|---|---|---|

## Decisions

- **Branch name `feature/cross-platform-unit-tests`, not `seriesb/0NN`.** The `seriesb/*` numbers are
  the linear upstream series; this is a feature off 029, like the other `feature/*` children.
- **`test_thread`'s 15-byte truncation is excluded on macOS only**, not guarded to Windows: it holds on
  Windows and Linux. This is the narrow reading of FR-004.

## Results
