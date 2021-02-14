* [forceScreenShotIcon](userInterface#forcescreenshoticon---type-boolean-default-value-false)
* [iconDarkPath](userInterface#icondarkpath---type-string-default-value-)
* [iconLightPath](userInterface#iconlightpath---type-string-default-value-)
* [screenShotDarkPath](userInterface#screenshotdarkpath---type-string-default-value-)
* [screenShotLightPath](userInterface#screenshotlightpath---type-string-default-value-)
* [simpleMode](userInterface#simplemode---type-boolean-default-value-false)
* [updateElements](https://github.com/macadmins/nudge/wiki/userInterface#updateelements---type-array-default-value-)
* [Example (JSON)](userInterface#example-json)
* [Example (Mobile Configuration) - not currently implemented](userInterface#example-mobile-configuration)

#### forceScreenShotIcon - Type: Boolean, Default Value: False
Force the built-in ScreenShot icon to render in the UI if a ScreenShot path is not passed.

#### iconDarkPath - Type: String, Default Value: ""
A path to a local jpg, png, icns that contains the icon for dark mode. This will replace the Apple logo on the left side of Nudge.

#### iconLightPath - Type: String, Default Value: ""
A path to a local jpg, png, icns that contains the icon for light mode. This will replace the Apple logo on the left side of Nudge.

#### screenShotDarkPath - Type: String, Default Value: ""
A path to a local jpg, png, icns that contains the screen shot for dark mode. This will replace the Big Sur logo on the lower right side of Nudge.

#### screenShotLightPath - Type: String, Default Value: ""
A path to a local jpg, png, icns that contains the screen shot for light mode. This will replace the Big Sur logo on the lower right side of Nudge.

#### simpleMode - Type: Boolean, Default Value: False
Enables Nudge to launch in the simplified user experience

#### updateElements - Type: Array, Default Value: []
An array of strings, enabling further customization to the Nudge UI. Please see the [updateElements wiki article](https://github.com/macadmins/nudge/wiki/updateElements) for more information.

### Example (JSON)
```json
{
    "userInterface": {
        "forceScreenShotIcon": false,
        "iconDarkPath": "/somewhere/logoDark.png",
        "iconLightPath": "/somewhere/logoLight.png",
        "screenShotDarkPath": "/somewhere/screenShotDark.jpg",
        "screenShotLightPath": "/somewhere/screenShotLight.jpg",
        "simpleMode": false,
        "updateElements": []
    }
}
```

### Example (Mobile Configuration)
TODO: