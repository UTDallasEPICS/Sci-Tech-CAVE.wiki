### General
The rigidbody component enables physics on the player object. This includes gravity and collision detection (though the collision mesh must be defined with another component - in this case with a [Sphere Collider](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Sphere-Collider)).

### Parameter Values
The parameters of rigidbody are [provided by Unity](https://docs.unity3d.com/ScriptReference/Rigidbody.html). 
Good starting values for the parameters are as follows:
* Mass: 1
* Drag: 0.5 (_Note!_ Changing the collider or mass will change the effect of this value)
* Angular Drag: 20 (_Note!_ Changing the collider or mass will change the effect of this value)
* Use Gravity: false (It is enabled by [StateController.cs](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/StateController.cs) at liftoff, but the starting value shouldn't matter)
* Is Kinematic: false (We want the physics engine to apply physics to this object)
* Interpolate: none (No networking involved)
* Collision Detection: discrete (There are no other moving objects with which to collide)
* Constraints: none
