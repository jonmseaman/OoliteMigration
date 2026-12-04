# Vector3D and Quaternion index access: sending the fix to upstream's QuickJS branch

**Date** 2026-11-24 · **Fork fix** `oolite-dev` `fix/js-vector-index` (`e2a4ab720`), merged into
`feature/hangar-view` · **Upstream target** [OoliteProject/oolite#767](https://github.com/OoliteProject/oolite/pull/767)
(head `hobleyd:quickjs-poc`), carried into [#768](https://github.com/OoliteProject/oolite/pull/768)
(head `hobleyd:quickjs-default`)

## The bug

Under SpiderMonkey, `v[0]`, `v[1]` and `v[2]` on a `Vector3D` read and write `x`, `y` and `z`, and
`q[0]` to `q[3]` on a `Quaternion` read and write `w`, `x`, `y` and `z`. Nothing documents this; it
happens because of how the class hooks are written. `VectorGetProperty`/`VectorSetProperty` in
`OOJSVector.m` take any integer property id (`JSID_IS_INT`) and switch on it, and the tinyids
`kVector_x`, `kVector_y`, `kVector_z` are 0, 1, 2. So `v[0]` reaches the same case as `v.x`.
`OOJSQuaternion.m` works the same way with `kQuaternion_w` to `kQuaternion_z` = 0 to 3.

The QuickJS-ng binding in #767 defines only the named accessors (`JS_CGETSET_MAGIC_DEF2("x", …)`).
In it, `v[0]` is `undefined`, and arithmetic on it gives NaN. #768 moves those files over the
SpiderMonkey ones unchanged, so it has the same gap.

**How it showed up:** Norby's ReverseControl (`oolite.oxp.Norby.ReverseControl.oxz`) has a frame
callback, `ReverseControl_FCB` in `Scripts/reversecontrol.js`. Each frame it copies
`player.ship.orientation` and the ship's `vectorForward`, `vectorRight` and `vectorUp` into arrays
by index, turns them with plain arithmetic, and assigns the result back at line 604:
`ps.orientation = lastQuat`. With the indices undefined it assigned `[NaN, NaN, NaN, NaN]`. The
player's orientation and then its position became NaN, and the view went black (the HUD showed
"NaNm") while the game ran on. It only happens on frames where the add-on turns the ship (inertia,
or reversed controls in the side views), so it looked intermittent. The JS stack at the NaN write
named the add-on; an `Entity::setOrientation` backtrace showed the write coming from
`OOJSFrameCallbacksInvoke`.

## The fix

Add index accessors that share the named ones' getter, setter and magic, with no flags, so they are
not enumerable. `Object.keys()` on the QuickJS binding then still answers `x,y,z` / `w,x,y,z`; the
fork's unit tests pin that. Under SpiderMonkey the integer ids were never defined properties either.
What `Object.keys()` answered there is not checked, so confirm it before adding the "indices not
enumerated" lines below. QuickJS turns the digit strings
`"0"` to `"3"` into integer atoms (`JS_NewAtomStr`), so `v[0]` finds them. The patch against #767
(`hobleyd:quickjs-poc`) follows. For #768 the same hunks apply to
`src/Core/Scripting/OOJSVector.m` and `OOJSQuaternion.m`, the files' paths after the move.

```diff
--- a/src/Core/Scripting/QuickJS/OOJSVector.m
+++ b/src/Core/Scripting/QuickJS/OOJSVector.m
@@ -87,6 +87,11 @@
     JS_CGETSET_MAGIC_DEF2("x", VectorGetProperty, VectorSetProperty, kVector_x, OOJS_PROP_READWRITE_CB),
     JS_CGETSET_MAGIC_DEF2("y", VectorGetProperty, VectorSetProperty, kVector_y, OOJS_PROP_READWRITE_CB),
     JS_CGETSET_MAGIC_DEF2("z", VectorGetProperty, VectorSetProperty, kVector_z, OOJS_PROP_READWRITE_CB),
+    // v[0], v[1], v[2]: SpiderMonkey passed a numeric property id to VectorGetProperty/SetProperty,
+    // where kVector_x/y/z are 0/1/2, so v[0] was v.x. Expansions rely on it. Not enumerable, as before.
+    JS_CGETSET_MAGIC_DEF2("0", VectorGetProperty, VectorSetProperty, kVector_x, 0),
+    JS_CGETSET_MAGIC_DEF2("1", VectorGetProperty, VectorSetProperty, kVector_y, 0),
+    JS_CGETSET_MAGIC_DEF2("2", VectorGetProperty, VectorSetProperty, kVector_z, 0),
 };
--- a/src/Core/Scripting/QuickJS/OOJSQuaternion.m
+++ b/src/Core/Scripting/QuickJS/OOJSQuaternion.m
@@ -76,6 +76,12 @@
     JS_CGETSET_MAGIC_DEF2("x", QuaternionGetProperty, QuaternionSetProperty, kQuaternion_x, OOJS_PROP_READWRITE_CB),
     JS_CGETSET_MAGIC_DEF2("y", QuaternionGetProperty, QuaternionSetProperty, kQuaternion_y, OOJS_PROP_READWRITE_CB),
     JS_CGETSET_MAGIC_DEF2("z", QuaternionGetProperty, QuaternionSetProperty, kQuaternion_z, OOJS_PROP_READWRITE_CB),
+    // q[0] to q[3]: SpiderMonkey passed a numeric property id to QuaternionGetProperty/SetProperty,
+    // where kQuaternion_w/x/y/z are 0-3, so q[0] was q.w. Expansions rely on it. Not enumerable, as before.
+    JS_CGETSET_MAGIC_DEF2("0", QuaternionGetProperty, QuaternionSetProperty, kQuaternion_w, 0),
+    JS_CGETSET_MAGIC_DEF2("1", QuaternionGetProperty, QuaternionSetProperty, kQuaternion_x, 0),
+    JS_CGETSET_MAGIC_DEF2("2", QuaternionGetProperty, QuaternionSetProperty, kQuaternion_y, 0),
+    JS_CGETSET_MAGIC_DEF2("3", QuaternionGetProperty, QuaternionSetProperty, kQuaternion_z, 0),
 };
```

The same patch, with full context, is in `.agent-tmp/upstream-patch/vector-index.patch`. That
folder is scratch, so copy the patch somewhere durable if you want to keep it.

**One difference from SpiderMonkey:** there, an integer id outside the range (`v[3]`, `q[4]`) fell
through to `OOJSReportBadPropertySelector` and threw. With this patch it is `undefined`. No
expansion should depend on that error. If the maintainers want it kept, the alternative is an
exotic `get_own_property` hook on the two classes, which is more code for no gain in practice.

## Tests to add upstream

#767 tests its binding with JS scripts that check results against the SpiderMonkey
implementation: `src/Core/Scripting/QuickJS/poc/tests/vector.js` and `quaternion.js`, each with
`check(label, actual, expected)`. Suggested additions:

```js
// vector.js, inside runTests()
var vi = new Vector3D(1.5, -2, 3.25);
check("index 0 reads x", vi[0], 1.5);
check("index 1 reads y", vi[1], -2);
check("index 2 reads z", vi[2], 3.25);
vi[0] = 7; vi[1] = 8; vi[2] = 9;
check("index writes", vi.toString(), "(7, 8, 9)");
check("indices not enumerated", Object.keys(vi).join(), "x,y,z");

// quaternion.js, inside runTests()
var qi = new Quaternion(0.5, -0.5, 0.25, 0.75);
check("index 0 reads w", qi[0], 0.5);
check("index 3 reads z", qi[3], 0.75);
qi[0] = 1; qi[1] = 0; qi[2] = 0; qi[3] = 0;
check("index writes", qi.w + "," + qi.x + "," + qi.y + "," + qi.z, "1,0,0,0");
check("indices not enumerated", Object.keys(qi).join(), "w,x,y,z");
```

Before sending, run them under SpiderMonkey as well (on `master`, or with #767's build option off).
That confirms the expected values really are SpiderMonkey's. The fork's own coverage is the
component test `tests/component/test_vector_index.cpp`. It includes a case that repeats
ReverseControl's index-based turn and checks the orientation stays finite.

## How to send it

#768 is built on #767's branch, so the fix belongs on #767 (`hobleyd:quickjs-poc`), and #768
picks it up when it is rebased. There are two ways:

1. **A pull request into the PR's branch (preferred).** It gives the author a commit to merge, and
   the review discussion stays on GitHub. Do it in a separate clone, not in `oolite-dev`. The
   `seriesb/000a`/`000b` branches there are observed mirrors that are never edited (hard rule 3),
   and the `hobleyd` remote's push URL is set to `no-push` on purpose.

   ```bash
   git clone https://github.com/jonmseaman/oolite.git oolite-upstream-fix
   ```

   ```bash
   cd oolite-upstream-fix && git remote add hobleyd https://github.com/hobleyd/oolite.git && git fetch hobleyd quickjs-poc
   ```

   ```bash
   git switch -c quickjs-vector-index hobleyd/quickjs-poc
   ```

   Apply the patch (`git apply /path/to/vector-index.patch`) and add the test lines above. Build
   with QuickJS on and run the poc tests the way #767's description says. Then commit, push to your
   fork, and open the PR against `hobleyd`'s branch:

   ```bash
   git push -u origin quickjs-vector-index
   ```

   ```bash
   gh pr create --repo hobleyd/oolite --base quickjs-poc --head jonmseaman:quickjs-vector-index --title "QuickJS: Vector3D and Quaternion components by index, as under SpiderMonkey"
   ```

2. **A review comment on #767** with the patch and the explanation above, if the author would
   rather apply it themselves.

Either way, a short message on #767 helps. A draft:

> Under SpiderMonkey `v[0]`/`q[0]` read and write `v.x`/`q.w`: the class property hooks switch on
> any integer id, and the tinyids are 0..2 / 0..3. Expansions use it. Norby's ReverseControl copies
> `player.ship.orientation` and the basis vectors by index in a frame callback, and on QuickJS it
> writes `[NaN, NaN, NaN, NaN]` back, which blacks out the view. The binding defines only the named
> accessors. This adds non-enumerable `"0"`..`"2"` / `"0"`..`"3"` accessors that share the named
> ones' getter, setter and magic, so `Object.keys()` is unchanged. Tests are added to
> `poc/tests/vector.js` and `quaternion.js`.

## Worth checking at the same time

The same SpiderMonkey quirk applies to every class whose `getProperty` hook switched on
`JSID_TO_INT`: entities, ships, the system, the player and others. In theory `ship[0]` read that
class's first property. Vector3D and Quaternion are the only ones scripts index on purpose, so this
patch is limited to them. A search of the expansion corpus for `orientation[`, `position[` and
`vector…[` would show whether any add-on indexes other objects.
