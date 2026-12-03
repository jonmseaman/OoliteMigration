# Upstream PRs since the migration began

The fork's first migration commit is dated 2026-09-05. This list covers every PR merged into
`OoliteProject/oolite` `master` since then, plus the PRs still open, so each one can be reviewed for
whether the seriesb stack keeps its behaviour. Sources: `gh pr list -R OoliteProject/oolite`, and
`git log --first-parent upstream/master` up to `4bb1f53de` (fetched 2026-11-10).

Since Sync 3 (2026-11-26) the stack's base is #768 `43e8ca45c`, rebased onto upstream `master` `433dcff73` (#767, squash-merged 2026-11-25); `seriesb/000a` is deleted and `000b`'s parent is `master`. Since Sync 4 (2026-12-02) step 002 also merges upstream `master` `aa84cd937` (#798, #832, #834), which #768 has not been rebased onto. Every PR up to #834 is therefore already in the code the
stack starts from; the question for those is whether the conversion steps keep their behaviour.
Steps use the numbers after T076's renumbering (old 019–025 are now 018–024). "Where" names the
step that converts or carries the PR's code and the test that pins it, where one exists. Step
numbers come from `series/review/placement-018-023.md` and the replay entries in `plan.md` Notes.
Each PR has a review document in [`series/upstream-review/`](series/upstream-review/README.md)
(reviewed 2026-11-10 at `oolite-dev` `518520d43`); the Reviewed column links it.

## Merged

| PR | Merged | Author | Title | In the stack | Where | Reviewed |
|--:|---|---|---|---|---|---|
| #734 | 2026-09-05 | mcarans | Fix all compiler warnings | base | converted by every step | [ ] [doc](series/upstream-review/pr-734.md) |
| #730 | 2026-09-06 | mcarans | Split MyOpenGLView into two | base | converted with `MyOpenGLView` (010–016) | [ ] [doc](series/upstream-review/pr-730.md) |
| #735 | 2026-09-07 | mcarans | Replace more Win32 code | base | converted (010–016) | [ ] [doc](series/upstream-review/pr-735.md) |
| #736 | 2026-09-07 | mcarans | Wrap clang pragma in `#ifdef __clang__` | base | converted | [ ] [doc](series/upstream-review/pr-736.md) |
| #717 | 2026-09-10 | mcarans | Switch to `--filesystem=/dev/input:ro` | base | flatpak manifest; 021 changes that manifest's QuickJS-ng source | [ ] [doc](series/upstream-review/pr-717.md) |
| #369 | 2026-09-12 | dybal | Allow installing equipment once an incompatible item has been removed | base | `test_OoliteEquipmentControlScript` at 009 | [ ] [doc](series/upstream-review/pr-369.md) |
| #737 | 2026-09-15 | mcarans | Rename OOCocoa to OOFoundation | base | naming kept 004–016; comment follow-ups on 004–009 | [ ] [doc](series/upstream-review/pr-737.md) |
| #740 | 2026-09-15 | mcarans | Remember last saved game and go to it when loading commander | base | 014; `lastsaveNameIsRememberedInTheDefaults` | [ ] [doc](series/upstream-review/pr-740.md) |
| #742 | 2026-09-17 | mcarans | Fix `decodeButtonEvent` warning on GCC (decoding in `OOSDLJoystickManager`) | base | layout kept from 003; `test_OOJoystickDecoding` at 010 | [ ] [doc](series/upstream-review/pr-742.md) |
| #744 | 2026-09-19 | mcarans | Remove usage of an undocumented Microsoft API | base | 011 | [ ] [doc](series/upstream-review/pr-744.md) |
| #745 | 2026-09-20 | mcarans | Add missing selectors | base | Objective-C selectors; retired with the classes that use them (008–016) | [ ] [doc](series/upstream-review/pr-745.md) |
| #747 | 2026-09-23 | mcarans | Common SDL3 `stringToClipboard`; Linux mouse control in line with Windows | base | 011; `copyUrlKey` test | [ ] [doc](series/upstream-review/pr-747.md) |
| #748 | 2026-09-23 | mcarans | Fix includes so include sorting doesn't break anything | base | include order 016; maths headers 018; `test_OOOpenGLOnly` at 009; `OOOpenGLOnly.h` Linux fix at 024 | [ ] [doc](series/upstream-review/pr-748.md) |
| #749 | 2026-09-24 | mcarans | clang-format code only | base | AnyKeyPressed reads at 014; layout redone by 023 | [ ] [doc](series/upstream-review/pr-749.md) |
| #751 | 2026-09-24 | mcarans | Add a clang-format workflow | base | CI on every step (T058); every step 003–024 passes clang-format 22 | [ ] [doc](series/upstream-review/pr-751.md) |
| #758 | 2026-10-09 | mcarans | Clang 23 and deployment build fixes | base | deployment build gated at every step from 011 on | [ ] [doc](series/upstream-review/pr-758.md) |
| #765 | 2026-10-17 | mcarans | Fix Windows build and make GNUstep versions consistent | base | GNUstep removed at 009; Windows build gated at every step | [ ] [doc](series/upstream-review/pr-765.md) |
| #756 | 2026-10-25 | mcarans | Debug monitor enabled in release build | base | `OO_DEBUG_MONITOR_ENABLED` guards 006–015; `check_debug_monitor_guards.py` from 021 | [ ] [doc](series/upstream-review/pr-756.md) |
| #766 | 2026-10-26 | hobleyd | Native Apple Silicon macOS build: app bundle, DMG installer and CI | base | macOS code converted 010, 012, 013 (MSAA renderbuffer), 016; packaging 022. macOS not verified | [ ] [doc](series/upstream-review/pr-766.md) |
| #778 | 2026-10-27 | stickleprojects | AppImage: set `LIB_DIR=/usr/lib64` on Fedora | base | reverted upstream by #782 | [ ] [doc](series/upstream-review/pr-778.md) |
| #774 | 2026-10-29 | stickleprojects | Fix blank game window after splash on Linux/X11 (#773) | base | 011 (splash window) | [ ] [doc](series/upstream-review/pr-774.md) |
| #781 | 2026-10-29 | hobleyd | macOS: keep the high-resolution Dock icon; document Developer ID signing | base | macOS bundle files (022). macOS not verified | [ ] [doc](series/upstream-review/pr-781.md) |
| #780 | 2026-11-01 | hobleyd | Use engine-neutral JavaScript names outside the scripting layer | base | carried through every step; `test_EntityScriptEvents` at 016 | [ ] [doc](series/upstream-review/pr-780.md) |
| #782 | 2026-11-01 | stickleprojects | CI: stop building the AppImage on Fedora; revert #778 | base | CI only | [ ] [doc](series/upstream-review/pr-782.md) |
| #783 | 2026-11-03 | phkb | Joystick control of GUI screens | ported | 022 (`022-upstream-28ceaaba0-ports`), with unit tests for each behaviour | [ ] [doc](series/upstream-review/pr-783.md) |
| #784 | 2026-11-04 | mcarans | Include documentation in builds | base | present at HEAD | [ ] [doc](series/upstream-review/pr-784.md) |
| #785 | 2026-11-04 | phkb | Add the missing Commander's Log page to Oolite RS; fix a typo | base | present at HEAD | [ ] [doc](series/upstream-review/pr-785.md) |
| #786 | 2026-11-05 | phkb | Move more text into `descriptions.plist` for localisation | base | present at HEAD | [ ] [doc](series/upstream-review/pr-786.md) |
| #787 | 2026-11-05 | hobleyd | Fix intermittent macOS snapshot test failures | base | present at HEAD | [ ] [doc](series/upstream-review/pr-787.md) |
| #788 | 2026-11-05 | mcarans | Release only deployment builds; include the documentation zip in releases | base | CI; release trigger narrowed by the fork's 977698a93 | [ ] [doc](series/upstream-review/pr-788.md) |
| #789 | 2026-11-05 | phkb | Add missing info to various Oolite RS pages | base (stack's base commit) | documentation only | [ ] [doc](series/upstream-review/pr-789.md) |
| #792 | 2026-11-08 | hobleyd | Build the documentation with typst only, and make it optional | base (since Sync 2) | merged into every step by hand on 2026-11-11; `post_build.sh` reads `build_docs` as `${13}`, and as `${12}` from 026, where the GNUstep argument goes | [ ] [doc](series/upstream-review/pr-792.md) |
| #827 | 2026-11-19 | mcarans | Use curl wrapper to add GitHub token when in CI | base (since Sync 3) | CI and install scripts; merged into 026 and 029 by hand, and 026's own unit-tests-windows job dropped its `~/.curlrc` token lines the same way | |
| #767 | 2026-11-25 | hobleyd | Replace SpiderMonkey 1.8.5 with QuickJS-ng behind `-Djs_engine=quickjs` | base (since Sync 3; was `seriesb/000a`) | carried through every step | [doc](series/upstream-review/pr-767.md) |
| #798 | 2026-11-29 | hobleyd | Only define `sReallyRandomInited` when assertions are enabled | 002 (Sync 4, merged from upstream `master`) | `legacy_random`; 017 already had the same guard, and now takes upstream's comment too | |
| #832 | 2026-11-29 | phkb | Update contributors | 002 (Sync 4) | `Doc/contributors.txt` | |
| #834 | 2026-12-02 | hobleyd | Build with quickjs-ng 0.18.0 (#833) | 002 (Sync 4) | `OOJSInterruptHandlerArg` in `OOJavaScriptEngine.h` (after `OOJSEngineCore.h` from 010; a `using` alias at 032); 021–032 fetch the v0.18.0 tarball in the wrap-file and the flatpak manifest (002–020: flatpak `tag: v0.18.0`); JS test `arrived/30-compat.js` (time limiter) passes at 032 | |

## Open (as of 2026-11-10; #767 merged 2026-11-25)

| PR | Opened | Author | Title | Relation to the stack | Review |
|--:|---|---|---|---|---|
| #768 | 2026-10-21 | hobleyd | Make QuickJS-ng the only JavaScript engine; remove SpiderMonkey | `seriesb/000b` at `43e8ca45c` (on upstream `master` since 25 Nov), parent of step 2; its binding, with the 9 Nov fixes, is carried through every step | [doc](series/upstream-review/pr-768.md) |
| #771 | 2026-10-21 | hobleyd | SDL_GPU renderer, opt-in with `-Drenderer=sdl_gpu` | not in the stack | [doc](series/upstream-review/pr-771.md) |
| #772 | 2026-10-22 | hobleyd | Test more of the game: in-game JavaScript tests, a longer smoke test and a wider parity probe | not in the stack | [doc](series/upstream-review/pr-772.md) |
| #794 | 2026-11-06 | hobleyd | Add a key bindings screen on '9' | not in the stack | [doc](series/upstream-review/pr-794.md) |
| #738 | 2026-09-13 | mcarans | Rebased Rescaling Experiment IV | not in the stack | [doc](series/upstream-review/pr-738.md) |

## The stack's own PRs (opened 2026-11-14)

Steps 1–28 are open upstream as draft PRs #799–#826, step N as #(798+N), titled `[C++ NN/28] …`,
and tracked in issue #790 (its table's PR column). Upstream has no stack branches and the fork has no
push access there, so each PR goes from `jonmseaman:seriesb/0NN-…` into `master`, and its Files tab
holds #767, #768 and every earlier step. Each body opens with the step's own diff (the fork's
compare view against the previous step) and its size; `tools/series/stack_prs.py` writes the bodies.
They were opened before #767 and #768 merged, with steps 25–28 unverified, on Jon's call (2026-11-14):
the stack is rebased again when #767 and #768 settle, and a force-push to the fork updates each PR.

| Step | Branch | PR |
|--:|---|---|
| 1 | `seriesb/001-random-seed-env` | [#799](https://github.com/OoliteProject/oolite/pull/799), closed 2026-11-18; dropped from the stack |
| 2 | `seriesb/002-safety-net` | [#800](https://github.com/OoliteProject/oolite/pull/800) |
| 3 | `seriesb/003-objcpp-switch` | [#801](https://github.com/OoliteProject/oolite/pull/801) |
| 4 | `seriesb/004-oofnd-core` | [#802](https://github.com/OoliteProject/oolite/pull/802) |
| 5 | `seriesb/005-typed-accessors` | [#803](https://github.com/OoliteProject/oolite/pull/803) |
| 6 | `seriesb/006-foundation-wave-1` | [#804](https://github.com/OoliteProject/oolite/pull/804) |
| 7 | `seriesb/007-foundation-wave-2` | [#805](https://github.com/OoliteProject/oolite/pull/805) |
| 8 | `seriesb/008-selector-families` | [#806](https://github.com/OoliteProject/oolite/pull/806) |
| 9 | `seriesb/009-leaf-conversions` | [#807](https://github.com/OoliteProject/oolite/pull/807) |
| 10 | `seriesb/010-module-conversions` | [#808](https://github.com/OoliteProject/oolite/pull/808) |
| 11 | `seriesb/011-first-slices` | [#809](https://github.com/OoliteProject/oolite/pull/809) |
| 12 | `seriesb/012-shipentity-slices` | [#810](https://github.com/OoliteProject/oolite/pull/810) |
| 13 | `seriesb/013-universe-player-slices` | [#811](https://github.com/OoliteProject/oolite/pull/811) |
| 14 | `seriesb/014-facade-deletions` | [#812](https://github.com/OoliteProject/oolite/pull/812) |
| 15 | `seriesb/015-entity-facade` | [#813](https://github.com/OoliteProject/oolite/pull/813) |
| 16 | `seriesb/016-objc-runtime-out` | [#814](https://github.com/OoliteProject/oolite/pull/814) |
| 17 | `seriesb/017-gcc-build` | [#815](https://github.com/OoliteProject/oolite/pull/815) |
| 18 | `seriesb/018-develop-fixes` | [#816](https://github.com/OoliteProject/oolite/pull/816) |
| 19 | `seriesb/019-source-hygiene` | [#817](https://github.com/OoliteProject/oolite/pull/817) |
| 20 | `seriesb/020-tests-and-tooling` | [#818](https://github.com/OoliteProject/oolite/pull/818) |
| 21 | `seriesb/021-c-as-cxx` | [#819](https://github.com/OoliteProject/oolite/pull/819) |
| 22 | `seriesb/022-upstream-28ceaaba0-ports` | [#820](https://github.com/OoliteProject/oolite/pull/820) |
| 23 | `seriesb/023-google-style-format` | [#821](https://github.com/OoliteProject/oolite/pull/821) |
| 24 | `seriesb/024-post-conversion-fixes` | [#822](https://github.com/OoliteProject/oolite/pull/822) |
| 25 | `seriesb/025-libcurl-http` | [#823](https://github.com/OoliteProject/oolite/pull/823) |
| 26 | `seriesb/026-migration-completion` | [#824](https://github.com/OoliteProject/oolite/pull/824) |
| 27 | `seriesb/027-modern-cpp` | [#825](https://github.com/OoliteProject/oolite/pull/825) |
| 28 | `seriesb/028-upstream-772-tests` | [#826](https://github.com/OoliteProject/oolite/pull/826) |
