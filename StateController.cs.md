### General
Controls the overall state of the game, such as whether the bird is idle or flying, whether the sensor lost track of the user, or whether the game is over.

The game starts in an 'idle' state, in which it waits for a visitor to walk up to the exhibit. It goes to a 'wait' state when the sensor detects a person and indicates that the person should move their arms like a bird (via [Info Icons](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Info-Icons)). It waits for the person to move their arms like a bird before transitioning to 'liftoff' and then to a 'flying' state. The game resets when the bird crashes into an object in the scene ('gameOver'), as determined by [CollisionHandler.cs](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/CollisionHandler.cs). The game also resets if the sensor looses track of the user ('userLost').

The State Controller also fades in and out from black when resetting, using the [Canvas](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Canvas) overlay.

### Parameters
* Flight Speed: How fast the [Player Group](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Player-Group) will travel along the [Flight Path](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Flight-Path).
* Force Start Threshold: Minimum force required to liftoff (If necessary, also check the minimum number of frames required to liftoff, in the code at the end of the 'wait' state).
* Liftoff Rate: Rate at which the bird's speed increases from zero to the flight speed.
* Reset Wait Time: How long after a crash the game waits before resetting.
* Error Reset Wait Time: How long after the user is lost the game waits before resetting.
* Camera Distance: The distance the camera ([Display Cameras](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Display-Cameras)) is behind the Player Group.
* Fade Rate: Rate to fade in and out from black between states.

### Parameter Values
Good starting values for the parameters are as follows:
* Flight Speed: 10
* Force Start Threshold: 4
* Liftoff Rate: 10
* Reset Wait Time: 4
* Error Reset Wait Time: 6
* Camera Distance: 10
* Fade Rate: 1