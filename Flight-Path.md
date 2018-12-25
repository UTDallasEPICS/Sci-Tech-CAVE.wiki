### General

The flight path is a fixed Bezier spline along which the [Player Group](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Player-Group) will travel (followed by the [Display Cameras](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Display-Cameras)).

### Design

The flight path must not intersect objects or let objects occlude a large portion of the view at any point. The flight path mimics a somewhat realistic bird flight and goes through interesting points in the environment.

Since the birds move relative to the player group and not world space, it is important that the path not have any sharp turns. Sharp turns would demonstrate a large difference between world space and the local space of the player group (which moves along the spline), so they would make the movement seem unnatural.

### BGCurve ([Documentation](http://www.bansheegz.com/BGCurve/) | [Unity Asset Store](https://assetstore.unity.com/packages/tools/utilities/bg-curve-59043))

The BGCurve component makes it easy to edit the spline with its custom user interface integrated into Unity.

Two Cursors (_BGCcCursor_) are used to move the camera and player group along the spline (_BGCcCursorChangeLinear_). We can also easily perform the associated math, such as computing the spline's total distance, with this component (_BGCcMath_).

[StateController.cs](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/StateController.cs) sets the initial positions of the cursors at startup.