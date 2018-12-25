### General
The Player Controller takes the information from [SensorInterface.cs](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/SensorInterface.cs) to calculate the forces acting on the bird besides gravity. This provides user-controlled movement based on arm movement and in-game factors. The goal is easy and intuitive control.

### Parameters
The included parameters are as follows:
* Flap Thrust Scale: Determines how much force is applied when a user makes a downward flapping motion with their arms.
* Lift Scale: Determines how much lift is applied to the bird based on its forward speed and the position of its wings.
* Vert Drag Scale: Determines the value of an extra (velocity-based) vertical drag component. This is meant to counteract extreme vertical speeds caused by the innately unbalanced vertical forces, making the bird easier to control.
* Torque Dampen Pos Factor: Scales the position-based dampening to keep the bird upright. Determines the amount of torque that should be applied. The Z (roll) axis is the most important component that affects control. This combines with the effects of the angular drag (velocity-based) of the [Rigidbody](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Rigidbody) to produce optimal damped-oscillation.
* Apply Lift: Debug control to test the effects of lift on the bird.
* Apply Thrust: Debug control to test the effects of wing thrust on the bird.
* Apply Wing Forces: Whether to apply the forces calculated by the Player Controller. Set to true by [StateController.cs](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/StateController.cs) at liftoff.

### Parameter Values
Good starting values for the parameters are as follows:
* Flap Thrust Scale: 2
* Lift Scale
* Vert Drag Scale: 0 (Or small value; experimental)
* Torque Dampen Pos Factor: <0.02, 0.12, 0.02>
* Apply Lift: true
* Apply Thrust: true
* Apply Wing Forces: true (Set by StateController.cs)