# Clion git tip

## See only one branch's own commits

**Compare with Current** always shows two panes, one for each direction, and has no setting to hide
one. When one side is always empty, either drag the divider up to collapse the top pane, or skip
Compare and filter the main Log tab with a range:

1. Open the Git tool window's **Log** tab.
2. **Branch** filter → **Select…**, then type `old..new`, for example
   `seriesb/028-upstream-772-tests..seriesb/029-cpp-component-tests`.

You get one list: the commits on `new` that are not on `old`. (Range syntax needs a recent CLion; if
it isn't accepted, fall back to collapsing the pane.)

## Make the log fill the screen

- **⇧⌘'**: Maximize Tool Window, with the Git window focused. Press again to restore. Also under
  **Window → Active Tool Window → Maximize Tool Window**.
- **⋮ (Options) → View Mode → Window**: the Git tool window becomes its own window; use the green
  button for macOS full screen. **View Mode → Dock Pinned** puts it back.
- **⇧⌘F12**: hide all tool windows, for when the log is open in the editor area.
- Newer versions: right-click the **Log** tab (or its ⋮ menu) → **Open in Editor Tab**, if present.
