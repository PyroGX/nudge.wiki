* [allowDeferrals](optionalFeatures#alloweddeferrals---type-integer-default-value-1000000)
* [allowedDeferralsUntilForcedSecondaryQuitButton](optionalFeatures#alloweddeferralsuntilforcedsecondaryquitbutton---type-integer-default-value-14)
* [attemptToFetchMajorUpgrade - not currently implemented](optionalFeatures#attempttofetchmajorupgrade---type-boolean-default-value-true)
* [iconDarkPath](optionalFeatures#icondarkpath---type-string-default-value-)
* [iconLightPath](optionalFeatures#iconlightpath---type-string-default-value-)
* [maxRandomDelayInSeconds](optionalFeatures#maxrandomdelayinseconds---type-integer-default-value-1200)
* [noTimers](optionalFeatures#notimers---type-boolean-default-value-false)
* [randomDelay](optionalFeatures#randomdelay---type-boolean-default-value-false)
* [screenShotDarkPath](optionalFeatures#screenshotdarkpath---type-string-default-value-)
* [screenShotLightPath](optionalFeatures#screenshotlightpath---type-string-default-value-)
* [simpleMode](optionalFeatures#simplemode---type-boolean-default-value-false)
* [Example (JSON)](optionalFeatures#example-json)
* [Example (Mobile Configuration) - not currently implemented](optionalFeatures#example-mobile-configuration)

#### allowedDeferrals - Type: Integer, Default Value: 1000000
The amount of times a user can defer Nudge in the current user session before the "aggressive user experience" is enabled.

**Note **
The deferral count is only tied to the active Nudge session. If a user closes out of Nudge and the LaunchAgent re-triggers, the deferral count will re-start.

#### allowedDeferralsUntilForcedSecondaryQuitButton - Type: Integer, Default Value: 14
The amount of times a user can defer Nudge in the current user session before the both quit buttons need to be actioned.

**Note **
The deferral count is only tied to the active Nudge session. If a user closes out of Nudge and the LaunchAgent re-triggers, the deferral count will re-start.

#### attemptToFetchMajorUpgrade - Type: Boolean, Default Value: True
When a major upgrade is required, Nudge will attempt to download it through the `softwareupdate` binary.

**Note**
This feature is currently not implemented.

#### iconDarkPath - Type: String, Default Value: ""
A path to a local jpg, png, icns that contains the icon for dark mode. This will replace the Apple logo on the left side of Nudge.

#### iconLightPath - Type: String, Default Value: ""
A path to a local jpg, png, icns that contains the icon for light mode. This will replace the Apple logo on the left side of Nudge.

#### maxRandomDelayInSeconds - Type: Integer, Default Value: 1200
The maximum amount of delay Nudge will utilize before launching the UI. This is useful if you do not want your users to all receive the Nudge prompt at the exact time of the LaunchAgent.

**Note**
This functionality only applies when also enabling `randomDelay`

#### noTimers - Type: Boolean, Default Value: False
This will disable all functionality related to the [userExperience](https://github.com/macadmins/nudge/wiki/userExperience) preference domain.

#### randomDelay - Type: Boolean, Default Value: False
Enables an initial delay Nudge before launching the UI. This is useful if you do not want your users to all receive the Nudge prompt at the exact time of the LaunchAgent.

#### screenShotDarkPath - Type: String, Default Value: ""
A path to a local jpg, png, icns that contains the screen shot for dark mode. This will replace the Big Sur logo on the lower right side of Nudge.

#### screenShotLightPath - Type: String, Default Value: ""
A path to a local jpg, png, icns that contains the screen shot for light mode. This will replace the Big Sur logo on the lower right side of Nudge.
#### simpleMode - Type: Boolean, Default Value: False
Enables Nudge to launch in the simplified user experience

### Example (JSON)
```json
{
    "optionalFeatures": {
        "allowedDeferrals": 1000000,
        "allowedDeferralsUntilForcedSecondaryQuitButton": 14,
        "attemptToFetchMajorUpgrade": true,
        "iconDarkPath": "/somewhere/logoDark.png",
        "iconLightPath": "/somewhere/logoLight.png",
        "maxRandomDelayInSeconds": 1200,
        "noTimers": false,
        "randomDelay": false,
        "screenShotDarkPath": "/somewhere/screenShotDark.jpg",
        "screenShotLightPath": "/somewhere/screenShotLight.jpg",
        "simpleMode": false
    }
}
```

### Example (Mobile Configuration)
TODO:
