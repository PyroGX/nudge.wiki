* [attemptToFetchMajorUpgrade - not currently implemented](optionalFeatures#attempttofetchmajorupgrade---type-boolean-default-value-true)
* [asyncronousSoftwareUpdate](optionalFeatures#asyncronousSoftwareUpdate)
* [enforceMinorUpdates](optionalFeatures#enforceMinorUpdates)
* [Example (JSON)](optionalFeatures#example-json)
* [Example (Mobile Configuration) - not currently implemented](optionalFeatures#example-mobile-configuration)

#### attemptToFetchMajorUpgrade - Type: Boolean, Default Value: True, Required: No
When a major upgrade is required, Nudge will attempt to download it through the `softwareupdate` binary.

**Note**: This feature is currently not implemented.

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
