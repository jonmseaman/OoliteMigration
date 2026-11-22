# Group `src/` by subsystem

Status: **Prepare**. Not ready for an executor until Jon moves it to "Tasks".

Base: the stack tip. Make the branch with `git town append feature/src-layout` after making sure the latest tip is selected.

## Why

`src/Core/` holds about 120 class stems at its top level. Sound, OpenGL, maths, the HUD, the
universe and the resource loader all sit side by side, and the only folders are `Entities`,
`Scripting`, `Materials`, `OXPVerifier`, `Debug` and `Tables`. `Core` itself says nothing: it is
everything except `oofnd` and five SDL files.

## Done checks

Every stage also needs `./mk.sh build dev`, `tests/run.sh unit` and `tests/run.sh component --cpp`
to pass, with no test's code edited (see "Test build files" below).

| Stage | Command (from `oolite-dev`) | Fails before because |
|---|---|---|
| 1 | `python3 tools/check-src-layout.py --self-test` | the tool doesn't exist |
| 2 to 13 | `python3 tools/check-src-layout.py --folder <Folder>` | that folder's files are still in `src/Core` |
| 14 | `python3 tools/check-src-layout.py` | `src/Core/` still exists |
| 15 | `python3 tools/check-src-layout.py --layering` | an include crosses a layer that isn't listed as an exception |

## Target layout

`src/Core/` goes away. Its folders move up one level to sit beside `oofnd/` and `SDL/`:

```
src/
  oofnd/        unchanged (platform-free foundation library)
  Base/         Foundation, Types, EnumFlags, EnumTable, FunctionAttributes, Description,
                ValueType, CallByName, Demangle, CPUInfo, CPUInfoEndian, Headless, Logging,
                LoggingExtended, LogIndentScope, LogOutputHandler, LogHeader, ProfilingStopwatch
  Maths/        Maths, MathsBase, FastArithmetic, Vector, HPVector, Quaternion, Matrix,
                BoundingBox, Triangle, Voxel, PointMaths, legacy_random
  Util/         Cache, CacheManager, AsyncWorkManager, PriorityQueue, ProbabilitySet,
                RegExpMatcher, EncodingConverter, StringParsing, StringExpander, StringWidth,
                IsNumberLiteral, XMLExtensions, PListParsing, PListGameTypes
  Geometry/     Octree, MeshToOctreeConverter, CollisionRegion
  Sound/        Sound, SoundSource, SoundSourcePool, BasicSoundReferencePoint, MusicController,
                SpeechSynthesizer, SpeechSynthesizer_espeak, SpeechSynthesizer_none
    OpenAL/     OpenAL, OpenALController, ALSound, ALBufferedSound, ALStreamedSound,
                ALSoundChannel, ALSoundDecoder, ALSoundMixer, ALMusic
  Graphics/     OpenGL, OpenGLCheck, OpenGLOnly, MacroOpenGL, OpenGLExtensionManager,
                OpenGLExtensionPointers, OpenGLMatrixManager, OpenGLStateManager,
                GraphicsResetManager, Drawable, Mesh, PlanetDrawable, PlanetData, SkyDrawable,
                PolygonSprite, TextureSprite, TextureScaling, ConvertCubeMapToLatLong,
                DebugGLDrawing, FullScreenController
  Materials/  the current Core/Materials, unchanged inside
  UI/           HeadUpDisplay, GuiDisplayGen, Crosshairs
  Input/        JoystickManager, JoystickProfile, MouseInteractionMode
  Game/         Universe, UniverseVirtualMembers, GameController, AI, AIGraphViz, Character,
                Trumble, ShipRegistry, ShipLibraryDescriptions, ShipGroup, RoleSet,
                EquipmentType, Commodities, CommodityMarket, SystemDescriptionManager,
                ConvertSystemDescriptions, ConstToString, ProbabilisticTextureManager
  Resources/    ResourceManager, OXZManager, DataFromOXZFile, ManifestProperties
  OXPVerifier/  the current Core/OXPVerifier, unchanged inside
  Entities/     the current Core/Entities, plus EntityEnums and EntityFilterPredicate
  Scripting/    the current Core/Scripting (with poc/)
  Debug/        the current Core/Debug
  Tables/       the current Core/Tables
  SDL/          unchanged: main, MyOpenGLView(+Input), SDLJoystickManager, SaveEXRSnapshot,
                OOResourcesWin/
  meson/        unchanged (per-OS meson fragments)
```

### Layers

From bottom to top. A folder may include its own layer and the layers below it:

1. `oofnd`
2. `Base`
3. `Maths`
4. `Util`
5. `Sound`, `Graphics` (with `Materials`), `Geometry`, `Input`
6. `Entities`, `Game`, `UI`, `Resources`, `Scripting`, `Debug`, `Tables`, `SDL`

Layer 6 is one tangle today (Universe, entities, scripting and the HUD all include each other).
This plan doesn't untangle it; [dependency-injection.md](dependency-injection.md) is the work that
would.

Known crossings from layers 2–5 upward, found by reading the `#include` lines. Stage 15 starts
with these as its exception list:

| File | Includes | Default taken |
|---|---|---|
| `Octree.cpp` | `OpenGL.h`, `DebugGLDrawing.h` (debug drawing) | Geometry → Graphics allowed |
| `FullScreenController` | `MyOpenGLView.h` | file goes in Graphics; Graphics → SDL listed as an exception |
| `Drawable.h` | `Texture.h` | not a crossing, because Materials sits under Graphics |
| `OpenGLOnly.h` | `<SDL3/…>` | system header, not a crossing |
| `GameController.cpp`, `LogOutputHandler.cpp` | `<SDL3/…>` | system header, not a crossing |

These sound generic but include `Universe.h`, `PlayerEntity.h`, `OOScript.h` or `MyOpenGLView.h`,
so they are filed in layer 6, not in `Util`: ResourceManager, ConstToString,
SystemDescriptionManager, ProbabilisticTextureManager, Crosshairs, Character, Trumble.

## How the move works

Every source folder adds itself with `oolite_includes += include_directories('.')`, and every
`#include` is a bare file name (`#include "ShipEntity.h"`). So moving a file changes **no
`#include` line**. It changes only build lists and a few path strings.

Per folder (stages 2 to 13), in two commits:

1. **The move alone**: `git mv` of that folder's files, with no content edit to any moved file in
   that commit, so git sees each one as a 100 % rename. This keeps `git log --follow`, blame and
   upstream cherry-picks working through rename detection.
2. **The build edit**:
   - a new `src/<Folder>/meson.build` in the style of the current `src/Core/Entities/meson.build`
     (`oolite_sources += files(...)`, then `oolite_includes += include_directories('.')`);
   - the names taken out of `src/Core/meson.build`;
   - a `subdir('<Folder>')` in `src/meson.build`, in layer order;
   - the `'Core/…'` paths in `tests/unit/core/meson.build` (109 lines at the base);
   - the paths in `tests/check_debug_monitor_guards.py` and `.clang-format-ignore`
     (`UniverseVirtualMembers.h`).

The existing subfolders (`Entities`, `Scripting`, `Debug`, `Tables`, and `Materials` and
`OXPVerifier` under their new parents) move as whole directories, in the same two-commit way.

Other paths to change:

- `meson.build` (root): `subdir('src/Core/Scripting/poc')` and the icosmesh output path for
  `PlanetData`.
- `.clang-tidy`: comments naming `src/Core`.
- Doc comments in tests that say `src/Core/X.h` (about 180 files). They are comments in `tests/`,
  so they stay as they are in this plan; see Decisions.
- The workspace repo: `CLAUDE.md`'s exemplar path (`oolite-dev/src/Core/OOColor.*`, already
  stale since the OO-prefix drop), and any doc in `docs/` that names `src/Core`. These are Jon's to
  record after the merge.

## Stages

| # | Stage | Contents |
|---|---|---|
| 1 | Check tool | `tools/check-src-layout.py` and `tools/src-layout.tsv` (stem → folder, one row per stem above). `--folder X` checks every stem filed under X is at `src/X/`. With no flag, it also checks that `src/Core/` is gone and that every `.h`/`.cpp` under `src/` (except `oofnd/`, `meson/`) is listed. `--layering` reads `#include "…"` lines and checks them against the layers and the exception list. `--self-test` runs it on a fixture tree. Python 3, standard library only. |
| 2 | Base | |
| 3 | Maths | |
| 4 | Util | |
| 5 | Geometry | |
| 6 | Sound, Sound/OpenAL | |
| 7 | Graphics, Graphics/Materials | |
| 8 | Input | |
| 9 | UI | |
| 10 | Game | |
| 11 | Resources, Resources/OXPVerifier | |
| 12 | Entities (+ EntityEnums, EntityFilterPredicate) | |
| 13 | Scripting, Debug, Tables | |
| 14 | Remove `src/Core/` | the emptied `meson.build`, the `subdir('Core')` |
| 15 | Layering check on | `--layering` added to `tests/run.sh unit` |

Stages 2–13 are mechanical and one stage per iteration. Stage 1 and the layer list in stage 15 are
design work.

## Decisions

- **`Core` goes; its folders move up to `src/`.** Once everything in `Core` is in a subfolder,
  `Core` is one level that says nothing, and `src/<Folder>` reads better in paths, logs and
  `tests/unit/core/meson.build`. The cost is upstream: OoliteProject's layout is `src/Core`,
  `src/SDL`, `src/Cocoa`. The fork already renamed every file (the OO prefix drop), so upstream
  ports already depend on git's rename detection. Pure-rename commits keep that working. Git's
  *directory*-rename detection won't help, because one folder splits into many.
- **`SDL` stays a folder (`src/SDL/`) and is not spread into `src/`.** It is five files and the
  Windows resources: the window, input, joystick backend, EXR snapshot and `main`. Spreading them
  into `src/` would put loose files beside the subsystem folders, which is what this plan removes
  from `Core`. It isn't a clean platform layer: 32 files outside it include `MyOpenGLView.h`. So
  renaming it to `Platform/` is left until something like
  [dependency-injection.md](dependency-injection.md) puts an interface in front of the view.
- **Folder names are single English words** (`Base`, not `Foundation`, which would read like
  `oofnd` or `Foundation.h`).
- **Every basename stays unique across `src/`**, because the include path is flat. It is today;
  the stage-1 tool checks it.
- **Test build files are edited, test code is not.** The `'Core/…'` source paths in
  `tests/unit/core/meson.build` and the scan paths in `tests/check_debug_monitor_guards.py` change
  with the move; no test source changes. Doc comments in tests that name `src/Core/…` are left
  stale rather than edited, and can be swept in their own commit if Jon wants.
- **Not in this plan:** splitting `Entities/` (into `Player/`, `Ships/`, `Effects/`,
  `Celestial/`) and `Scripting/` (into `Engine/`, `Bindings/`), and dropping the `OO` prefix still
  on `Scripting/` file names. Each is its own follow-up once this lands.

## Interactions

- [dependency-injection.md](dependency-injection.md) plans `src/Core/GameServices.h`. If this plan
  lands first, that file is `src/Game/GameServices.h`.
- Branches that add or move files under `src/Core/` conflict in `meson.build` lists. Rebasing one
  onto this is a matter of moving the file and its list entry; the stage-1 tool says where.
