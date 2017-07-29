This page covers how to use the Bezier Curve tool in Unity. This does not discuss how to get code working with the curve or make the curve do anything; it only discusses some of the minutia of using the tool in the Scene view and the Inspector.

# Creating a Curve
There are two options for getting a curve into the scene:
+ Starting from the Toolbar, `GameObject -> Create Other -> Bezier Curve`. If you'd rather use the Hierarchy, you can also use `Create -> Create Other -> Bezier Curve`. This will create a new GameObject and attach a simple circle using a Bezier Curve. This is great if you want a nice example.
+ If you'd rather use an existing object, you can add a the `BezierCurve` component a GameObject. This will create an empty curve without any points.


[[/images/BezierCurveExample.png|Default curve]]
*(Default curve generated with first method. View original image for full size.)*

# Editing the Curve
At this point, it should be fairly intuitive. Select the parent curve object, and then you can manipulate the curve's points. You can click and drag the various handles for existing points.

Alternatively, the inspector can be used for greater control over the points' positions. Furthermore, there are many controls that can only be accessed from the Inspector. (Please refer to the code itself or the tooltips for the most up-to-date information. This is only intended as a brief overview.)

| Name | Description |
| --- | --- |
| Resolution | The number of mid-points calculated for each pair of Bezier points. As of this writing, it is *only* used for calculating the curve's length\*. Therefor, higher resolutions increase processing load in the editor and whenever the curve's length is changed. |
| Close | Closes the bezier curve, linking the first point with the last. |
| Draw Color | Color of the curve in the editor. This means nothing in Play Mode. |
| Points | We'll get to this one. |

 \*This is only partially true; within the editor, `Resolution` is used when displaying the curve. However, this computation isn't used during runtime, which is where it counts.

# Point Management
In the inspector, there are a few more buttons that are slightly less intuitive:

| Symbol | Description |
| --- | --- |
| X | Delete point, connecting any points above and below deleted point together. |
| /\ | Move point up, reordering the points in the curve. |
| \\/ | Move point down, reordering the points in the curve. |

All points have a `Handle Type` field. These limit what can be done with the handles. It's probably best that you experiment with them yourself. There are also Vector3 fields for the points and their two handles, but these should be self-explanatory.

Finally, the `Add Point` button lies at the bottom of the Inspector window. This will place a new point after the last one at the curve's origin.

# How Points Work
With the Bezier Curves from this tool, individual points are stored using GameObjects that are children of the master curve object. These can be selected and manipulated like any other GameObject. You are not limited to editing just one point when selected to a point, either; it is possible to continue editing the entire curve from within the scene view.

One of the main uses of selecting an individual point is to be able to use Unity's Transform handles on it, in order to constrain movement to an axis/plane.

Note that points do *not* need to children of the curve; this is merely for convenience. It is entirely possible, however, to stick points onto other objects. While this is not too efficient (the length will have to be recalculated every time the curve is referenced by code), it could be useful.

# On Undoing Changes
Most of the time, all changes within this tool should be able to be undone/redone using Unity's `Edit -> Undo/Redo` (or equivalent keyboard shortcuts). However, undoing certain operations seems to throw exceptions...sometimes.