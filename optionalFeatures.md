* [attemptToFetchMajorUpgrade - not currently implemented](optionalFeatures#attempttofetchmajorupgrade---type-boolean-default-value-true)
* [asyncronousSoftwareUpdate](optionalFeatures#asyncronoussoftwareupdate---type-boolean-default-value-true-required-no)
* [enforceMinorUpdates](optionalFeatures#enforceminorupdates---type-boolean-default-value-true-required-no)
* [Example (JSON)](optionalFeatures#example-json)
* [Example (Mobile Configuration) - not currently implemented](optionalFeatures#example-mobile-configuration)

#### attemptToFetchMajorUpgrade - Type: Boolean, Default Value: False, Required: No
When a major upgrade is required, Nudge will attempt to download it through the `softwareupdate` binary.

**Note**: This feature is currently not implemented.

#### asyncronousSoftwareUpdate - Type: Boolean, Default Value: True, Required: No
When enabled Nudge will wait for Software Update to finish downloading (if any) updates before showing the UI

#### enforceMinorUpdates - Type: Boolean, Default Value: True, Required: No
When enabled, Nudge will enforce minor updates. This should likely never be disabled.

### Example (JSON)
```json
{
    "optionalFeatures": {
        "attemptToFetchMajorUpgrade": true,
        "asyncronousSoftwareUpdate": true,
        "enforceMinorUpdates": true
    }
}
```

### Example (Mobile Configuration)
TODO:
