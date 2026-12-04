# CLion setup for Oolite JavaScript

Status: **not done**. These are the steps to make CLion understand the game's scripts
(`Resources/Scripts`, `Resources/AIs`, `DebugOXP`). Paths are relative to `oolite-dev`.

The repo was checked on 2026-11-21 (`feature/google-test`). The CLion behaviour described below
comes from how JetBrains IDEs work in general and hasn't been tested in this project. Check the
settings names against your CLion version.

## The problem

A script's top-level `this` is the script object (`this.name`, `this.ship`,
`this.shipDied = function …`). CLion doesn't know that. In a plain script file it treats top-level
`this` as the global object, flags it as "Top-level 'this' expression", and can't resolve
`this.ship`, `worldScripts[...]` or `PriorityAIController`. There is no file-level `@this`
annotation; `@this` only works on functions.

What the repo has today:

- No `.d.ts` and no `jsconfig.json`. The only list of the script environment is the `globals`
  block in `.eslintrc.json`.
- `.idea/` is gitignored, so the IDE settings below are per-machine.
- `.eslintrc.json` loads `plugins: ["es-x"]`, but `eslint-plugin-es-x` is in neither
  `package.json` nor `node_modules`, so ESLint fails to start until it is installed.
- There is no JS API reference in the repo. The API is defined by the C++ bindings in
  `src/Core/Scripting/OOJS*.cpp` (about 90 files).

## 1. A type declaration file (the real fix)

CLion indexes any `.d.ts` inside the project. Because top-level `this` resolves to the global
object, declaring the script-object members as globals types `this.name`, `this.ship` and the
rest. Put the file where the game never loads it, e.g. `tools/js-types/oolite-script-env.d.ts`:

```ts
// IDE-only description of Oolite's script environment. Not loaded by the game.

interface Vector3D { x: number; y: number; z: number;
  add(v: Vector3D): Vector3D; subtract(v: Vector3D): Vector3D;
  distanceTo(v: Vector3D | Entity): number; /* … */ }
interface Entity { position: Vector3D; isValid: boolean; /* … */ }
interface Ship extends Entity { displayName: string; primaryRole: string; /* … */ }

interface PriorityAIController {
  setParameter(key: string, value: any): void;
  setCommunicationsRole(role: string): void;
  setPriorities(priorities: object[]): void;
  conditionInCombat(): boolean;
  configurationStationValidateTarget(): void;
  behaviourStationLaunchDefenseShips(): void;
  // …
}

// Top-level `this` in a script is the global object, so these type this.name, this.ship, …
declare var name: string;
declare var author: string;
declare var version: string;
declare var ship: Ship;

declare var worldScripts: {
  "oolite-libPriorityAI": { PriorityAIController: new (ship: Ship) => PriorityAIController };
  [scriptName: string]: any;
};
declare var player: any;
declare var system: any;
declare function log(...args: any[]): void;
// …the rest of the globals listed in .eslintrc.json
```

Drawback: world, ship and AI script members all share one global namespace. That's enough for
completion, but looser than the real runtime.

A complete file could be generated from the property and method tables in
`src/Core/Scripting/OOJS*.cpp`. `PriorityAIController`'s methods come from
`Resources/Scripts/oolite-priorityai.js`.

## 2. Turn off browser libraries

**Settings › Languages & Frameworks › JavaScript › Libraries:** untick the HTML/DOM libraries.
Otherwise the global object is `Window`, and names like `name` and `close` resolve to browser APIs
(and clash with `declare var name` above).

## 3. Language version

On the same JavaScript page, set **ECMAScript 2015**. That matches `parserOptions.ecmaVersion` in
`.eslintrc.json`. The `es-x` rules there ban most later features except `let`, `const` and
destructuring.

## 4. ESLint

**Code Quality Tools › ESLint › Automatic configuration.** The inspection profile already has
`Eslint` enabled. First install the missing plugin (on a feature branch, since it edits
`package.json`):

```bash
npm install --save-dev eslint-plugin-es-x
```

## 5. Scope the noisy inspections to the scripts

1. **Settings › Appearance & Behavior › Scopes:** add a scope "Oolite scripts" with
   `file:Resources//*.js||file:DebugOXP//*.js`.
2. **Editor › Inspections:** for that scope, turn off:
   - "Top-level 'this' expression" (Alt+Enter on the warning jumps to it)
   - "'var' used instead of 'let' or 'const'" (the bundled scripts use `var` on purpose)

The declaration file is what makes `worldScripts[...]` and `PriorityAIController` resolve.
Steps 2–5 cut down the false warnings.

## Related

- [[2026-11-15 TypeScript Scripting Assessment]]
- [[Clion git tip]]
