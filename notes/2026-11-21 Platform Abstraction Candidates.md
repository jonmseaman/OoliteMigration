# Platform abstraction candidates (for later)

Status: **not planned**. This lists platform-specific code in `oolite-dev/src` that could move behind
a `src/platform/` layer. It also records four places where macOS or arm64 has no code path at
all. `src/` has 138 platform `#if`s in 41 files; vendored C lives in `third_party/` and is out of
scope (rule 7).

The survey was done on 2026-11-18. References were rechecked on 2026-11-21 against `oolite-dev`
`c0ad49b0c` (`cleanup/comment-formatting`). Everything here comes from reading the code; nothing
was built or run. Paths are relative to `oolite-dev/src`. Re-locate before planning one.

## Candidates, highest payoff first

| # | Candidate | Where | Shape |
|---|---|---|---|
| 1 | **HDR output** | `#if OOLITE_WINDOWS` in 7 files: `SDL/MyOpenGLView.h:315,479`; `SDL/MyOpenGLView.cpp:318` (prefs), `:566` (MessageBox), `:1027` (detection); `Core/Universe.cpp:5015,11601,11798`; `Core/Entities/PlayerEntity.cpp:9302,9536`; `Core/Entities/PlayerEntityControls.cpp:172,3713,4221`; `Core/Scripting/OOJSOolite.cpp:216,288`; `SDL/main.cpp:247` | An `oo::HdrSettings` class with a `supported()` check, so callers ask about the capability rather than the OS. Detection already uses portable SDL (`SDL_PROP_DISPLAY_HDR_ENABLED_BOOLEAN`); only the `MessageBox` is Win32. macOS EDR could then use the same path. |
| 2 | **Window quirks** | In `SDL/MyOpenGLView.cpp`: HWND capture `:286` and the `GWL_STYLE` hack `:731`; the Linux hide/recentre in `toggleScreenMode` `:932`; macOS having no window surface `:260`, swap-interval vsync `:334`, and front-buffer snapshots `:1284,1346`; `GetKeyState` for Shift `:1269`; the window icon `:302`. Also `ChangeDisplaySettingsEx` in `Core/GameController.cpp:827` | `oo::platform::WindowQuirks` with one `.cpp` per OS: `afterCreate(SDL_Window*)`, `afterFullscreenChange()`, `restoreDesktopMode()`, `setVSync()`, `beginSnapshotRead()` / `endSnapshotRead()`. It holds the HWND. |
| 3 | **Debug-console sockets** | `Core/Debug/DebugTCPConsoleClient.cpp:128` (`using Socket = SOCKET`), the Win32 shim half at `:131`, the POSIX half at `:175`, `WSAStartup` at `:463` | Move it out as an RAII `oo::net::TcpSocket`. This is the cleanest one: the abstraction already exists, it is just in the wrong file. |
| 4 | **Sleep and clocks** | `Sleep()` vs `sleep_for` duplicated in `Core/GameController.cpp:546` and `DebugTCPConsoleClient.cpp:632`; a private QPC / `clock_gettime` `MonotonicTime()` in `Core/Scripting/OOJavaScriptEngine.cpp:679`, copied in `Scripting/poc/OOJavaScriptEnginePoc.cpp:305`; `timeGetTime` / QPC / `gettimeofday` in `Core/ProfilingStopwatch.h:82,101` | One `oo::time::sleepFor(seconds)`, keeping the Windows `Sleep` because `sleep_for` steps in 15.6 ms there. Everything else uses the existing `oo::date::monotonicSeconds()` (`oofnd/Date.hpp:77`). |
| 5 | **Efficiency mode (EcoQoS)** | `GameController::setEcoQoS` `Core/GameController.cpp:300` (`SetPriorityClass` `:318`); focus events hooked only on Windows, `SDL/MyOpenGLView+Input.cpp:911` | `oo::platform::setEfficiencyMode(bool)`, using a QoS class on macOS and `setpriority` on Linux. The focus handling then becomes unconditional. |
| 6 | **System info** | `Core/CPUInfo.cpp`: Windows/Linux-only guard `:114`, x86 `cpuid` asm `:124`, `CPUDescription` `:139`, `SystemMemoryStatus` `:160` (`GlobalMemoryStatusEx` / `sysinfo`), `operatingSystemFullVersion` `:191` (registry). `Core/LogHeader.cpp:66-90` (`CPU_TYPE_STRING` / `OS_TYPE_STRING` macros), `:150` | `oo::platform::SystemInfo` holding CPU brand, architecture, RAM, OS name and version; macOS uses `sysctlbyname`. `CPUCount` (`:107`) duplicates `oo::process::processorCount()` (`oofnd/Process.hpp:112`). |
| 7 | **Paths and environment** | Executable directory found per OS in `SDL/main.cpp` (`readlink` `:164`, `_NSGetExecutablePath` `:183`, and the Windows branch above them); `USERPROFILE` vs `HOME` in `Core/ResourceManager.cpp:679`; `LogBasePath()` in `Core/LogOutputHandler.cpp:306`; `/proc/self/cmdline` in `oofnd/Defaults.hpp:635`. Three getenv paths: `oo::process::env` (`oofnd/Process.hpp:132`), `PathEnvironment::processGetenv` (`oofnd/ResourcePaths.hpp:124`), and `SDL_getenv` (`LogOutputHandler.cpp:311`, `ResourceManager.cpp:679`, `MyOpenGLView.cpp:439`, `main.cpp:129`) | Extend `oo::PathEnvironment` (`oofnd/ResourcePaths.hpp:92`), which already has a `Platform` enum and an injectable getenv, with `executableDirectory()`, `logsDirectory()` and `commandLine()`. This is the exemplar for the rest, and tests can fake it. |
| 8 | **Files can't be replaced while open** | Sounds are released before OXZ changes on Windows: `Core/Entities/PlayerEntity.cpp:2464`, `Core/OXZManager.cpp:1370`, `Core/Entities/PlayerEntitySound.cpp:258` | `constexpr bool oo::platform::kCanReplaceOpenFiles`, which names the reason instead of the OS. |
| 9 | **Open a file in the default app** | `ShellExecute` `Core/OXPVerifier/OXPVerifier.cpp:812` vs `system("cat …")` `:823` | `oo::platform::openWithDefaultApp(path)`, using `ShellExecute`, `open` or `xdg-open`. |
| 10 | **Message boxes** | The `OO_SHOW_MSG` macro in `SDL/main.cpp:104` (stdout fallback `:200`); `MessageBox` in `SDL/MyOpenGLView.cpp:566` | Use `SDL_ShowMessageBox` instead; no platform code is needed. |
| 11 | **GL entry points** | `wglGetProcAddress` for ARB functions in `Core/OpenGLExtensionManager.cpp:683,703,750` | `SDL_GL_GetProcAddress` works on every OS, so the guard could go. |
| 12 | **Win32 declarations in oofnd headers** | Hand-written `extern "C"` Win32 declarations in `oofnd/Thread.hpp:40`, `Process.hpp:51`, `ResourcePaths.hpp:85` and `Defaults.hpp:85` (`MultiByteToWideChar` is declared twice). `fsync` / `_commit` is duplicated in `FileSystem.hpp:431` and `LogFile.hpp:254`; `localtime_s` / `localtime_r` appears in `Date.hpp:109`, `Defaults.hpp:328` and `Log.hpp:167` | Move the implementations into per-OS `.cpp` files. The declarations were only there to keep `<windows.h>` out of headers, so they disappear. |
| 13 | **Key-map file choice** | Two selectors that disagree: `KeyMappingsFileName()` `Core/Entities/PlayerEntityKeyMapper.cpp:154` and `MyOpenGLView::initKeyMappingData()` `SDL/MyOpenGLView+Input.cpp:40` | One `oo::platform::keyMappingsFileName()`. |

**Suggested layout:** `src/platform/` with interface headers in `namespace oo::platform` and
`windows/`, `posix/`, `macos/`, `linux/` implementation files. The existing
`src/meson/{darwin,linux,windows}/meson.build` would pick the files. Use free functions where there
is no state, and classes only where there is state: the socket, the HWND for window quirks, and
the HDR settings.

**Separate cleanup:** `OOLITE_SDL` is always 1, because `Core/GameController.cpp:754` raises
`#error` otherwise. Its 21 guards are dead and can simply be deleted.

## macOS and arm64 gaps

These come from reading the code; none were reproduced by running the game.

- **Key mappings.** `KeyMappingsFileName()` returns `""` on macOS, while `initKeyMappingData()`
  loads the Linux map there. `Resources/Config/keymappings_mac.json5` exists, but no code names
  it.
- **Log directory.** `LogBasePath()` has no macOS branch, so logs go to `./Logs`. Since
  `main.cpp` changes into the bundle's `Contents/`, that puts them inside the app bundle.
- **Command-line defaults.** `Defaults::processArguments()` reads `/proc/self/cmdline` on every
  non-Windows OS, and macOS doesn't have it. It looks like the argument domain is always empty
  there.
- **CPU and memory info.** `LogHeader.cpp` has no `__aarch64__` / `__arm64__` case, so Apple
  Silicon logs "unknown little-endian architecture". `CPUDescription` uses x86 `cpuid`, so it
  won't assemble on Linux arm64.

## Re-survey

From `oolite-dev`:

```bash
git grep -nE '^\s*#\s*(if|ifdef|ifndef|elif).*(_WIN32|WIN32|__APPLE__|__linux__|OOLITE_WINDOWS|OOLITE_LINUX|OOLITE_MACOS|OOLITE_SDL)' -- src
```

## Things to keep in mind

- **Upstream shape.** An upstream change to a block that moved lands in a different file, which
  costs merges. That cost is lowest for the clusters upstream rarely touches: sockets, system info
  and paths.
- **Windows verification.** The Windows implementations only compile on Windows, so a macOS
  build doesn't check them. Each move needs the MSYS2 build and the unit tests run there.
- **Naming.** New code goes in `namespace oo` with no `OO` prefix, following the current rename
  sweep (for example `OODebugTCPConsoleClient` became `DebugTCPConsoleClient`).
- **Tests.** Injecting a platform the way `PathEnvironment` does lets headless component tests
  fake the OS.
