### General
The Animation Controller takes information from [SensorInterface.cs](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/SensorInterface.cs) to set the animation of the wings based on the user's arm position. When the bird is idle (a user is not in control), the Animation Controller randomizes the animation state of the bird for more natural movement.

Animation states and transitions are defined in the [Animator](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Animator). Based on input from [StateController.cs](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/StateController.cs), the Animation Controller smoothly transitions (separately from the Animator) between these two behaviors.
