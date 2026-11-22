# Sublime Merge Review Searches

Paste one line into Sublime Merge's search to see one step's own commits: the commits on the step's
branch that are not on the branch below it.

The order follows the commit graph, not Git Town's parent records. The graph goes
028 → 031 → 032 → 029 → 030, but Git Town still says 028 → 029 → 030 → 031 → 032.

## The seriesb stack

| Step | Search                                                                                                  |
| ---: | ------------------------------------------------------------------------------------------------------- |
| 000b | `branch:seriesb/000b-upstream-768-quickjs-only and not branch:seriesb/000a-upstream-767-quickjs-option` |
|  002 | `branch:seriesb/002-safety-net and not branch:seriesb/000b-upstream-768-quickjs-only`                   |
|  003 | `branch:seriesb/003-objcpp-switch and not branch:seriesb/002-safety-net`                                |
|  004 | `branch:seriesb/004-oofnd-core and not branch:seriesb/003-objcpp-switch`                                |
|  005 | `branch:seriesb/005-typed-accessors and not branch:seriesb/004-oofnd-core`                              |
|  006 | `branch:seriesb/006-foundation-wave-1 and not branch:seriesb/005-typed-accessors`                       |
|  007 | `branch:seriesb/007-foundation-wave-2 and not branch:seriesb/006-foundation-wave-1`                     |
|  008 | `branch:seriesb/008-selector-families and not branch:seriesb/007-foundation-wave-2`                     |
|  009 | `branch:seriesb/009-leaf-conversions and not branch:seriesb/008-selector-families`                      |
|  010 | `branch:seriesb/010-module-conversions and not branch:seriesb/009-leaf-conversions`                     |
|  011 | `branch:seriesb/011-first-slices and not branch:seriesb/010-module-conversions`                         |
|  012 | `branch:seriesb/012-shipentity-slices and not branch:seriesb/011-first-slices`                          |
|  013 | `branch:seriesb/013-universe-player-slices and not branch:seriesb/012-shipentity-slices`                |
|  014 | `branch:seriesb/014-facade-deletions and not branch:seriesb/013-universe-player-slices`                 |
|  015 | `branch:seriesb/015-entity-facade and not branch:seriesb/014-facade-deletions`                          |
|  016 | `branch:seriesb/016-objc-runtime-out and not branch:seriesb/015-entity-facade`                          |
|  017 | `branch:seriesb/017-gcc-build and not branch:seriesb/016-objc-runtime-out`                              |
|  018 | `branch:seriesb/018-develop-fixes and not branch:seriesb/017-gcc-build`                                 |
|  019 | `branch:seriesb/019-source-hygiene and not branch:seriesb/018-develop-fixes`                            |
|  020 | `branch:seriesb/020-tests-and-tooling and not branch:seriesb/019-source-hygiene`                        |
|  021 | `branch:seriesb/021-c-as-cxx and not branch:seriesb/020-tests-and-tooling`                              |
|  022 | `branch:seriesb/022-upstream-28ceaaba0-ports and not branch:seriesb/021-c-as-cxx`                       |
|  023 | `branch:seriesb/023-google-style-format and not branch:seriesb/022-upstream-28ceaaba0-ports`            |
|  024 | `branch:seriesb/024-post-conversion-fixes and not branch:seriesb/023-google-style-format`               |
|  025 | `branch:seriesb/025-libcurl-http and not branch:seriesb/024-post-conversion-fixes`                      |
|  026 | `branch:seriesb/026-migration-completion and not branch:seriesb/025-libcurl-http`                       |
|  027 | `branch:seriesb/027-modern-cpp and not branch:seriesb/026-migration-completion`                         |
|  028 | `branch:seriesb/028-upstream-772-tests and not branch:seriesb/027-modern-cpp`                           |
|  031 | `branch:seriesb/031-third-party and not branch:seriesb/028-upstream-772-tests`                          |
|  032 | `branch:seriesb/032-cleanup and not branch:seriesb/031-third-party`                                     |
|  029 | `branch:seriesb/029-cpp-component-tests and not branch:seriesb/032-cleanup`                             |
|  030 | `branch:seriesb/030-json5-data-files and not branch:seriesb/029-cpp-component-tests`                    |

## The whole stack

| Range | Search |
|---|---|
| 002–030 (everything above upstream's PRs) | `branch:seriesb/030-json5-data-files and not branch:seriesb/000b-upstream-768-quickjs-only` |
| Upstream's #767 and #768 | `branch:seriesb/000b-upstream-768-quickjs-only and not branch:master` |

## Feature branches

| Branch | Search |
|---|---|
| `cpplint` | `branch:feature/cpplint and not branch:seriesb/028-upstream-772-tests` |
| `feature-flag-dump-planet-info` | `branch:feature/feature-flag-dump-planet-info and not branch:seriesb/028-upstream-772-tests` |
| `ship-library-perf` | `branch:feature/ship-library-perf and not branch:feature/dev-container` |
| `retire-oofnd-part1` | `branch:feature/retire-oofnd-part1 and not branch:seriesb/032-cleanup` |
| `cleanup/comment-formatting` | `branch:cleanup/comment-formatting and not branch:feature/retire-oofnd-part1` |

`dev-container`, `double-wide-support` and `visual-studio-build` still sit on the stack from before
the 2026-11-12 rewrite, so a search against their Git Town parents (025 and 026) lists the whole old
stack, not just their own commits. Restack them first.

While the stack is being restacked onto the new 000a/000b, 002 can sit on an old 000b. The 002 row
then also lists #767/#768's commits until 002 is moved.
