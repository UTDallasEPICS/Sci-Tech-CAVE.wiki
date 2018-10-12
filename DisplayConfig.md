### General Info
Display config files tell the software how to set up the cameras in the game world so that when rendered everything looks correct from the user's perspective. To do this, it reads information describing position, size, and rotation of each display (in the case of a projector this is the projected area) from various files.

### Loading priority
The Camera Controller loads display configuration files in the following priority. It will use the information contained in the first file found.

1. `DisplayConfig.test.json` used for development purposes and is **NOT** tracked in Git
2. `DisplayConfig.json` the exhibit's actual configuration
3. `DisplayConfig.default.json` a default fallback in the event the actual config hasn't been setup

### File Structure
The file consists of a json array of display objects.

Each object has the following format:
* `height` The height of the display in meters
* `width` The width of the display in meters
* `centerPosition` The position of the center of the display
    * `x` horizontal offset
    * `y` vertical offset
    * `z` horizontal offset
* `direction` The rotation of the display
