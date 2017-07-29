Most of the time, all changes within this tool should be able to be undone/redone using Unity's `Edit -> Undo/Redo` (or equivalent keyboard shortcuts). However, undoing certain operations seems to throw exceptions...sometimes.

For example, it seems like clicking on the Bezier Curve's Cog icon and then clicking `Reset`, followed by an undo and then a redo, causes an error to occur. This is a rather edge-case, however, and should not be a problem for most users.

However, if things every go terribly wrong (like the Scene view goes blank), it is possible to rescue the failing curve while preserving the points. To do so, delete `Bezier Curve` component, **not the GameObject it's on!** Then create a new `Bezier Curve` component. It should pick up all of the points that were its children before. The order may be scrambled, but it's better than losing every point.

If you do discover such a problem, please, *please* create a new issue here. That should never happen.