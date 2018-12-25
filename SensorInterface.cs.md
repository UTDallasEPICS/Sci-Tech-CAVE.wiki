### General
This class takes the raw skeleton data supplied by the [Nuitrack SDK](https://nuitrack.com/) (imported via the [Nuitrack Scripts](https://github.com/utdEPICS/Sci-Tech-CAVE/wiki/Nuitrack-Scripts)) and converts it into arm angles and extensions. In doing so it also performs some filtering and error correction of the data (smoothing out noise, prevent the user's arms from jumping).

### Usage
If a user is detected, calling ProcessSkeleton with the user skeleton passed will return a UserData object that contians the filtered and converted data for arm angles and extension.

### UserData
* leftArmAngle and rightArmAngle
  * These values are the angle of the user's arms, with positive values being above the horizontal and negative values being below the horizontal. **Note:** The value is reported in degrees not radians
* leftArmExtension and rightArmExtension
  * These values are the percent that the user has extended their arm. With 1.0 corresponding to a fully outstretched arm, and 0.0 corresponding to fully retracted arm.