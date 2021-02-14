* [allowDeferrals](userExperience#alloweddeferrals---type-integer-default-value-1000000)
* [allowedDeferralsUntilForcedSecondaryQuitButton](userExperience#alloweddeferralsuntilforcedsecondaryquitbutton---type-integer-default-value-14)
* [approachingRefreshCycle](userExperience#approachingrefreshcycle---type-integer-default-value-6000)
* [approachingWindowTime](userExperience#approachingwindowtime---type-integer-default-value-72)
* [elapsedRefreshCycle](userExperience#elapsedrefreshcycle---type-integer-default-value-6000)
* [imminentRefeshCycle](userExperience#imminentrefeshcycle---type-integer-default-value-600)
* [imminentWindowTime](userExperience#imminentwindowtime---type-integer-default-value-24)
* [initialRefreshCycle](userExperience#initialrefreshcycle---type-integer-default-value-18000)
* [maxRandomDelayInSeconds](userExperience#maxrandomdelayinseconds---type-integer-default-value-1200)
* [noTimers](userExperience#notimers---type-boolean-default-value-false)
* [nudgeRefreshCycle](userExperience#nudgerefreshcycle---type-integer-default-value-60)
* [randomDelay](userExperience#randomdelay---type-boolean-default-value-false)
* [Example (JSON)](userExperience#example-json)
* [Example (Mobile Configuration) - not currently implemented](userExperience#example-mobile-configuration)

#### allowedDeferrals - Type: Integer, Default Value: 1000000
The amount of times a user can defer Nudge (change it from the currently active window) in the current user session before the "aggressive user experience" is enabled.

**Note: ** The deferral count is only tied to the active Nudge session. If a user closes out of Nudge and the LaunchAgent re-triggers, the deferral count will re-start.

#### allowedDeferralsUntilForcedSecondaryQuitButton - Type: Integer, Default Value: 14
The amount of times a user can defer Nudge (change it from the currently active window) in the current user session before the both quit buttons need to be actioned.

**Note: **The deferral count is only tied to the active Nudge session. If a user closes out of Nudge and the LaunchAgent re-triggers, the deferral count will re-start.

#### approachingRefreshCycle - Type: Integer, Default Value: 6000
The amount of time in seconds Nudge will use as a timer to refresh the user interface if it is not the currently active window.

This key is directly tied to its partner key `approachingWindowTime` to know when to trigger this timer.

#### approachingWindowTime - Type: Integer, Default Value: 72
The amount of time in hours Nudge will use to determine that the `requiredInstallationDate` is "approaching".

#### elapsedRefreshCycle - Type: Integer, Default Value: 6000
The amount of time in seconds Nudge will use as a timer to refresh the user interface if it is not the currently active window.

This key is triggered once the `requiredInstallationDate` has expired.

#### imminentRefeshCycle - Type: Integer, Default Value: 600
The amount of time in seconds Nudge will use as a timer to refresh the user interface if it is not the currently active window.

This key is directly tied to its partner key `imminentWindowTime` to know when to trigger this timer.

#### imminentWindowTime - Type: Integer, Default Value: 24
The amount of time in hours Nudge will use to determine that the `requiredInstallationDate` is "imminent".

#### initialRefreshCycle - Type: Integer, Default Value: 18000
The amount of time in seconds Nudge will use as a timer to refresh the user interface if it is not the currently active window.

This key is triggered for all Nudge launches until the `approachingWindowTime` has been passed.

#### maxRandomDelayInSeconds - Type: Integer, Default Value: 1200
The maximum amount of delay Nudge will utilize before launching the UI. This is useful if you do not want your users to all receive the Nudge prompt at the exact time of the LaunchAgent.

**Note: **This functionality only applies when also enabling `randomDelay`

#### noTimers - Type: Boolean, Default Value: False
This will disable _all_ functionality related to the [userExperience](https://github.com/macadmins/nudge/wiki/userExperience) preference domain.

#### nudgeRefreshCycle - Type: Integer, Default Value: 60
The amount of time in seconds Nudge will use as its core timer to refresh all the core code paths.

**Note: **While you can lower this setting, it could make Nudge _too_ aggressive. Be mindful of decreasing this value.

#### randomDelay - Type: Boolean, Default Value: False
Enables an initial delay Nudge before launching the UI. This is useful if you do not want your users to all receive the Nudge prompt at the exact time of the LaunchAgent.

### Example (JSON)
```json
{
    "userExperience": {
        "allowedDeferrals": 1000000,
        "allowedDeferralsUntilForcedSecondaryQuitButton": 14,
        "approachingRefreshCycle": 6000,
        "approachingWindowTime": 72,
        "elapsedRefreshCycle": 300,
        "imminentRefeshCycle": 600,
        "imminentWindowTime": 24,
        "initialRefreshCycle": 18000,
        "maxRandomDelayInSeconds": 1200,
        "noTimers": false,
        "nudgeRefreshCycle": 60,
        "randomDelay": false
    }
}
```

### Example (Mobile Configuration)
TODO: