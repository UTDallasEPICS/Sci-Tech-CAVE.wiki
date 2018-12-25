### General
To get usable information from the raw sensor data, we use the [Nuitrack SDK](https://nuitrack.com/). These scripts gather the raw depth sensor data and provide the skeletal information.

The necessary scripts that must be attached to the game object are:
* NuitrackManager.cs
* CurrentUserTracker.cs

In the Nuitrack Manager, make sure the Depth, Color, User Tracker, and Skeleton Tracker modules are on.

### License
The free download of Nuitrack includes a 3-minute trial period for testing. The final exhibit will require a license key for running an unlimited duration. _Note: The license key for Nuitrack is tied to the hardware on which it is activated._