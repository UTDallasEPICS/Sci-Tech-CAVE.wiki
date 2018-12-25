### General
The animator contains CustomAnimatorController, a custom [Animator Controller](https://docs.unity3d.com/Manual/Animator.html) with states for idling and user control. [AnimationController.cs](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/AnimationController.cs) triggers the states and sets their parameters.

Uses the following free asset package from the Unity Asset Store:
* [Living Birds](https://assetstore.unity.com/packages/3d/characters/animals/living-birds-15649)

_Note: Some assets, though not included in the asset package, are located in the same folder as the asset package for simplicity:_
* _Assets/Birds/animations/CustomAnimatorController.controller_
* _Assets/Birds/animations/BodyMask.mask_
* _Assets/Birds/animations/LeftWingMask.mask_
* _Assets/Birds/animations/RightWingMask.mask_

### CustomAnimatorController
This is a custom Unity asset that defines the animation states and transitions between them. There are multiple states for various idling animations; there is a landing animation and a flying animation.

The asset contains custom triggers, for triggering the next animation, as well as parameters for blending between animations for some variation.

Lastly, this custom Animation Controller has four layers:
* One has full control of all bones. This is for the idling animations.
* The other three are for use during user control. They are for blending between the user-controlled wings and other animations.
    * Two have a mask for the left and right wing, respectively.
    * The final layer has a mask excluding the wings, as well as parent bones of the wings that would move the wings during one of the animations.