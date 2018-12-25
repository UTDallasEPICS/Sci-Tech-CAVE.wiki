### General
The bird's collision bounds are approximated with a sphere. It gives the [CollisionHandler.cs](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/CollisionHandler.cs) information to determine when the bird has crashed.

_Note: The collider also affects physics interaction, like how drag and torque are applied._

### Parameter Values
The parameters are [defined by Unity](https://docs.unity3d.com/Manual/class-SphereCollider.html). Good starting values are as follows:
* Center: <0, 0.045, 0.0015>
* Radius: 0.023
