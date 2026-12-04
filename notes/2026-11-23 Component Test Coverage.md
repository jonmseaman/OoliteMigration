# Component Test Coverage

Measured 2026-11-23 on `feature/contract-tests` (`caa098b19`), macOS arm64, Homebrew clang 23.1.5.
These numbers go stale; rerun them rather than quoting them.

## How to get it

```bash
./mk.sh build coverage                 # build/meson_coverage: dev + -Dsource_coverage=true
tests/run.sh coverage                  # every component test, one merged profile
tests/run.sh coverage -k s6_           # some tests
tests/run.sh coverage --per-test       # each test alone, adds by-test.tsv (slower)
open build/meson_coverage/coverage/html/index.html
```

Output in `build/meson_coverage/coverage/`: `summary.txt` (llvm-cov report), `by-file.tsv` (most
uncovered first), `by-test.tsv` (lines each test reaches, per file), `html/`, `component.lcov`
(for an editor gutter; CLion's own Run with Coverage is documented for CMake only). Only `src/` is
reported. llvm-cov's "N functions have mismatched data" warning comes from test-local functions
such as `main` that differ between programs; `src/` totals are the same against any one program.

## Numbers

All 33 component tests: 28 OK, 5 expected failures, none unexpected.

| | covered | total | % |
|---|---:|---:|---:|
| `src/` lines | 43,647 | 128,780 | 33.9 |
| `src/` functions | 3,758 | 9,711 | 38.7 |

| directory | lines | % |
|---|---:|---:|
| `src/Core/Entities` | 49,905 | 36.3 |
| `src/Core` | 39,270 | 37.9 |
| `src/Core/Scripting` | 18,407 | 32.6 |
| `src/oofnd` | 6,933 | 46.9 |
| `src/Core/Materials` | 6,580 | 7.9 |
| `src/Core/OXPVerifier` | 3,074 | 0.0 |
| `src/Core/Debug` | 2,171 | 1.6 |
| `src/SDL` | 1,997 | 37.5 |

**Booting is most of it.** `test_boot` alone reaches 25,489 lines; every other program reaches
24–32k. The union is 43.6k, so each scenario adds only a few thousand lines past start-up.
`test_contract_delivery` adds the most (31.7k), then the tutorial and key tests.

## Unreachable headless (by design, not gaps)

GL, shaders, textures, rendering and sound decoding are behind the GL trap or have no device:
`EntityShaderBindings`, `DefaultShaderSynthesizer`, `ShaderMaterial/Program/Uniform`,
`TextureScaling`, `ConcreteTexture`, `PixMap*`, `PolygonSprite`, `OpenGL*`, `ALSound*`, most of
`HeadUpDisplay` (9.7%), `PlanetTextureGenerator`, `drawImmediate` everywhere. Also outside the
component tier's reach: the joystick (`PlayerEntityStickMapper` 0%, `StickProfile` 0.8%), the TCP
debug console (`DebugMonitor`, `DebugTCPConsoleClient`, `JSConsole` 0%), the OXP verifier (a separate
run mode, 0%), `Http` and most of `OXZManager` (6.2%, network).

## Findings about the existing tests

- **S1, S2, S3 and S7 never fire a weapon.** `ShipEntity::fireMainWeapon`, `behaviour_attack_target`
  and `respondToAttackFrom` are unreached in each, so "police kills pirate", "pirate attacks target
  registers attacker" and "hostile spawn drives ship into attack" pass without the event they name.
  S1 reaches fewer lines (24,461) than `test_boot` does.
- **S4 never fires a missile.** `ShipEntity::fireMissile` and `fireMissileWithIdentifier` are unreached
  in every test; S4's pirate and trader never fight.
- Fighting actually happens in S6, S8, `test_ship_attacks`, `test_laser_fires`, `test_mining_laser`,
  the census and the contract test.
- These are written as smoke tests ("tolerant invariants") and pass as such. Whether their names should
  change or they should assert the event is Jon's call.

## Unreached gameplay (the gaps worth tests)

Never-called functions, from `llvm-cov report -show-functions`:

- **Market and shipyard**: `PlayerEntity::tryBuyingCommodity`, `trySellingCommodity`, `buySelectedItem`,
  `tryBuyingItem`, the market sorters, `buySelectedShip`, `priceForShipKey`, `tradeInValue`,
  `doTradeIn`, `setGuiToShipyardScreen`, `setGuiToMarketInfoScreen`, `StationEntity::generateShipyard`.
- **Docking clearance and autopilot**: `requestDockingClearance`, `performDockingRequest`,
  `cancelDockingRequest`, `engageAutopilotToStation`, `performAutopilotUpdates`,
  `penaltyForUnauthorizedDocking`, `StationEntity::acceptDockingClearanceRequestFrom`,
  `dockingInstructionsForShip`, `DockEntity::pullInShipIfPermitted`. NPCs never dock or launch
  (`ShipEntity::enterDock`/`leaveDock` unreached). The contract test docks by `dockPlayer()`.
- **Stations reacting**: `launchPolice`, `launchDefenseShip`, `launchEscort`, `launchScavenger`,
  `launchPirateShip`, `launchShuttle`, `increaseAlertLevel`, `StationEntity::collideWithShip`.
- **Law and bounty**: `PlayerEntity::collectBountyFor`, `markAsOffender`, `getFined`, `setBounty`;
  `ShipEntity::markAsOffender`.
- **Player harm and death**: `PlayerEntity::takeEnergyDamage`, `takeHeatDamage`, `takeScrapeDamage`,
  `takeInternalDamage`, `launchEscapeCapsule`, `showGameOver`, `performDeadUpdates`,
  `Universe::handleGameOver`.
- **Wormholes and NPC jumps**: all of `WormholeEntity::update`, `suckInShip`, misjump;
  `ShipEntity::enterWitchspace`, `leaveWitchspace`, `enterWormhole`;
  `Universe::setUpWitchspace`, `setUpUniverseFromMisjump`; `PlayerEntity::enterGalacticWitchspace`,
  `enterWormhole`. The player's own jump is reached (contract test).
- **Contracts beyond cargo**: `addPassenger`, `addParcel`, `removePassenger/Parcel/Contract`, the
  passenger and parcel reputation functions, `setGuiToManifestScreen`.
- **Saving**: `savePlayer`, `writePlayerToPath`, `nativeSavePlayer`, `quicksavePlayer`,
  `autosavePlayer` (loading is reached); `ShipEntityLoadRestore` 0%.
- **Weapons and defence**: ECM (`fireECM`, `noticeECM` on both classes), mines and cascade
  (`launchMine`, `launchCascadeMine`, `becomeEnergyBlast`), missiles (above), `dumpCargo`, scooping
  (`canScoop`, `scoopIn`, `scoopUp`), collisions (`collideWithShip`, `CollisionRegion` 30.7%),
  cloaking.
- **NPC behaviours**: of `ShipEntity`'s `behaviour_*`, only idle, tumble, fly-to-destination,
  formation, attack, flee, evasive and fly-to-target-six run; never intercept, close-with, broadside,
  dogfight, running defence, land on planet, fly through navpoints, track as turret, tractored.
  `ShipEntityAI.cpp` (legacy AI actions) is at 7.2%, 15 of 161 functions.
- **Script engine**: `OOJSEngineTimeManagement` 1.5% (time limiter, time acceleration);
  `PlayerEntityLegacyScriptEngine` 19.2%; `OOJSStation`'s launch, alert, shipyard and market setters;
  `OOJSSystem`'s legacy add-ships family, `addPlanet`/`addMoon`, `sendAllShipsAway`;
  `OOJSPlayer` messages and reputation.

## Scenario backlog

Ordered by gameplay weight × lines unlocked × how directly a headless test can check it. Each is a
`Game::scenario`/`Game::docked` program against `oo_component.hpp`, like `test_contract_delivery`.

1. **Buy and sell at the market.** Docked at Lave: buy 10 t food through the market screen keys,
   credits fall by the price, hold grows; sell it back; buying past a full hold is refused; buying
   narcotics then launching raises legal status.
2. **Docking clearance and the docking computer.** In flight near the main station: request
   clearance (granted, `playerRequestedDockingClearance`/`playerDockingClearanceGranted` events),
   engage the docking computer, simulate until docked; docking without clearance fines the player;
   a fugitive is refused.
3. **Save and reload.** Docked: change credits, cargo, equipment, a mission variable and legal
   status; save; load into a fresh game; compare. Covers `writePlayerToPath` and the round trip.
4. **Bounty and offender status.** Spawn a pirate with a bounty, kill it with the player's laser:
   credits rise by the bounty, kill count and rating move. Shoot a police ship: player becomes an
   offender and police target the player.
5. **Station defence.** Fire on the main station: alert level rises, defence ships and police launch,
   they attack the player.
6. **Player damage and death.** Take laser hits until shields then energy fail: internal damage
   breaks equipment; energy to zero ends in game over with no error; with an escape pod, the capsule
   launches and the player is rescued at a station with insurance.
7. **Make S1–S4 assert their event**, or rename them (needs Jon): police fires on the pirate, the
   pirate's target has it as attacker, the missile is fired and is what kills.
8. **NPC traffic docks and launches.** A trader spawned near the station requests docking, enters
   the dock and leaves the universe; a ship launches from the station queue.
9. **Wormholes.** Spawn a ship, order `exitSystem`: it makes a wormhole; the player follows into it and
   arrives with the ship nearby. Misjump puts the player in interstellar space.
10. **Passenger and parcel contracts**, on time and late, as the cargo case does.
11. **ECM against a missile.** An NPC fires a missile at the player; firing ECM destroys it.
12. **Scooping.** Destroy a cargo-carrying trader, scoop the canister with a fuel scoop, manifest grows;
    fuel-scoop near the sun refills fuel and raises cabin temperature; too close is heat damage.
13. **Shipyard.** Buy a new ship with trade-in: credits, ship class and the equipment carried over.
14. **Outfitting.** Buy and sell equipment from the equip-ship screen; a missile goes on a pylon.
15. **Script timing.** A JS timer and a frame callback fire at the right game times under time
    acceleration; the script time limiter stops a runaway script.
16. **Legacy plist script.** A fixture script (ours, in `tests/component/fixtures`) using legacy
    actions and conditions runs through `PlayerEntityLegacyScriptEngine`.
17. **Galactic hyperdrive.** Jump to the next galaxy: galaxy number, system and market change.
18. **Mines.** Energy bomb/Q-mine cascade destroys nearby ships and spares the player at range.
