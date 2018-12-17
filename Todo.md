### Todo
* \---

### Possible Todo
* Extra polish: slight wind trail effect on the edges of the wings
* Extra polish: slight moving wind particle or volume effect (screen-wide)
* Extra polish: Make some tunable parameters accessible from a configuration file that does not get packaged by Unity, so that one may change parameters without using the Unity editor and rebuilding the project (may be useful, for example, if the placement of physical displays may change)
* Sensor data is very noisy and erroneous. Add better smoothing and interpolation. Several options: Interpolate the (currently limited) 30fps data, figure out how to configure Nuitrack to use the sensor at its max. 60fps, double check the angle calculation (it has some strange erroneous, repeated holes / patterns in it)
* It is easy to fly off the screen. Is it part of the challenge to stay on screen? Or does this make the exhibit too difficult? If the latter, add some mechanism to nudge the bird toward the center of the screen when it goes past the edge.
* Currently, the liftoff threshold force must be exceeded a certain number of frames in order to take off. This makes it nearly impossible to take off if the frame rate is very low. This shouldn't be an issue since the VR experience shouldn't be run at low frame rates due to usability and immersion. If it becomes an issue, one may want to either make the number of frames a tunable parameter or make the above-threshold force exceed a specified amount of time, rather than number of frames. (StateController.cs line 144, "if (thrustFrameCount >= 6)")
* Extra polish: Show some notification when the sensor looses track of the user (StateController.cs line 168)
* Extra polish: tune the vertical drag (PlayerContoller.cs) so that is it more difficult to reach high speeds (it's velocity-based) (Currently, it is difficult to fly upward again once you are falling quickly)
* Extra polish: Throughout the project (esp. PlayerController.cs) many values are fixed, explicitly set, or clamped. Dampen the values instead for more realistic motion.
* Extra polish: Improve wing visual control. Make a smaller user motion equate to a larger wing motion.
* Extra polish: Improve wing visual control. Sometimes the wings jump or lag behind the user. 