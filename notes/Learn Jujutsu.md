From Claude:

I've confirmed the current jj flags. Next I'm checking whether `oolite-dev` has submodules, 
since jj handles them poorly, and then I'll write the tutorial.

This tutorial targets jj **0.47.1**, the version `brew install jj` gives you today. jj changes between releases, so if a flag doesn't match, `jj help <command>` is the authority. I've written it but haven't run it.

## How jj thinks (read this first)

- **Your working copy is a commit.** No staging area and no `git add`. Every `jj` command first saves your edits into the current commit, called `@`.
- **You start new work with `jj new`.** It creates an empty commit on top and moves you into it. `jj describe -m` sets a commit message. `jj commit -m` does both: describes `@`, then starts a new commit.
- **Change IDs stay the same when commits are rewritten.** `jj log` shows a change ID (letters, e.g. `kpqx`) and a commit ID (hex). Rebasing or amending changes the commit ID but keeps the change ID. Refer to commits by change ID.
- **Bookmarks are git branches.** They move when their commit is rewritten, but **not** when you `jj new`. You move them yourself.
- **Editing a commit rebases everything above it.** Edit the bottom of a stack and every descendant is rebased at once, including side branches.
- **A conflict doesn't stop anything.** It's saved inside the commit, shown in `jj log`, and you fix it whenever you choose.
- **Everything can be undone.** `jj undo` reverses any command, and `jj op log` lists every past state of the repo.

## Setup

```bash
brew install jj
```

```bash
jj config set --user user.name "Jon Seaman"
```

```bash
jj config set --user user.email "<your email>"
```

## Exercise: a sample stack with a local "GitHub"

**1. Make a remote and a repo.** A bare git repo stands in for GitHub:

```bash
mkdir ~/jj-sandbox && cd ~/jj-sandbox && git init --bare remote.git && jj git init repo && cd repo && jj git remote add origin ../remote.git
```

`jj git init` creates a colocated repo by default, meaning there's a normal `.git` next to jj's data. `git log` still works there.

**2. Make trunk:**

```bash
echo base > a.txt
jj commit -m "base"
jj bookmark create main -r @-
jj git push -b main
```

If the push refuses because `main` is a new bookmark, run `jj bookmark track main --remote=origin` and push again.

**3. Build a three-step stack.** This is jj's version of `git town append`:

```bash
jj new main -m "step 1: add line A"
echo "line A" >> a.txt
jj bookmark create step-1

jj new -m "step 2: change A"
sed -i '' 's/line A/line A2/' a.txt
jj bookmark create step-2

jj new -m "step 3: add b"
echo b > b.txt
jj bookmark create step-3

jj log
```

**4. Add a side branch off step 2**, like your `feature/*` branches:

```bash
jj new step-2 -m "feature: add c"
echo c > c.txt
jj bookmark create feature-c
jj log
```

`jj log` should now show a fork in the graph.

**5. Edit the bottom of the stack:**

```bash
jj edit step-1
sed -i '' 's/line A/line X/' a.txt
jj log
```

Step 1 now has "line X", but step 2 rewrote "line A". So `step-2` and everything above it (`step-3`, `feature-c`) show **conflict**, and jj carried on without stopping.

**6. Resolve the conflict:**

```bash
jj new step-2
cat a.txt
```

jj writes conflict markers into the file: `<<<<<<<`, then a `%%%%%%%` section showing a diff, then `+++++++` showing a snapshot, then `>>>>>>>`. Edit `a.txt` down to just `line X2`, then:

```bash
jj squash
jj log
```

`jj squash` folds the fix into its parent, `step-2`. The conflict is gone from step 2, step 3 and the side branch together.

**7. Get it wrong on purpose, then undo:**

```bash
jj abandon step-3
jj undo
jj op log
```

`jj op restore <operation-id>` takes the repo back to any earlier state in the op log.

**8. Upstream moves on (the `git town sync` equivalent):**

```bash
jj new main -m "upstream change"
echo upstream > u.txt
jj bookmark set main -r @
jj git push -b main

jj rebase -s step-1 -o main
jj log
```

`-s step-1` moves step 1 and every descendant, the side branch included. In real use you'd run `jj git fetch` first and rebase onto `trunk()`, which jj sets to `main@origin`.

**9. Push the stack, rewrite it, push again:**

```bash
jj git push -b step-1 -b step-2 -b step-3 -b feature-c
jj edit step-2
echo tweak >> a.txt
jj git push --tracked
```

The second push is effectively a force-push. jj refuses it if the remote bookmark has moved since your last fetch, which is the same protection as `--force-with-lease`.

## Git Town → jj

|Git Town|jj|
|---|---|
|`git town append X`|`jj new <parent>` then `jj bookmark create X`|
|`git town set-parent`|`jj rebase -s X -o <new-parent>`|
|`git town sync --stack`|`jj git fetch`, then `jj rebase -s <bottom> -o 'trunk()'`, then `jj git push --tracked`|
|`git town continue`|Not needed: fix conflicts whenever you choose (`jj new <commit>`, edit, `jj squash`)|
|`git town undo`|`jj undo`|
|`git town branch`|`jj log` (it shows your mutable commits as a graph)|

## Other commands you'll use

- `jj st`, `jj diff`, `jj show <rev>`: what changed.
- `jj squash -i`: choose which parts to fold into the parent. `jj squash --from X --into Y` moves changes between any two commits.
- `jj split -r X`: split a commit in two.
- `jj absorb`: sends each edited line in `@` to whichever commit in the stack last touched it. Very handy for fixups.
- `jj new -A X` / `jj new -B X`: insert a new commit after or before X, mid-stack.
- `jj bookmark move X --to @`: move a bookmark forward after `jj new`.
- Revsets, used with `-r`: `@` is the current commit and `@-` its parent. `X::` is X and its descendants; `::X` is X and its ancestors. `trunk()` is the remote main, and `mutable()` is everything you're still allowed to rewrite.

## Pitfalls

- **New files are tracked automatically.** Anything not in `.gitignore` gets snapshotted, so keep build directories ignored.
- **Don't run `git rebase` or `git commit` in a colocated repo while you're learning.** Read-only git commands are fine, and jj imports git's changes, but mixing the two gets confusing. Git will also usually show a "detached HEAD"; that's normal.
- **jj won't let you rewrite commits already in `main@origin` or in tags.** `--ignore-immutable` overrides that; don't use it casually.

When you try it on `oolite-dev`, use a scratch clone: `oolite-dev` has no submodules, so jj will handle it fine, but your `tools/series` scripts read Git Town's parent settings, which jj never writes.