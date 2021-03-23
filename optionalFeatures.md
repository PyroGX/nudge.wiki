* [`attemptToFetchMajorUpgrade` - not currently implemented](optionalFeatures#attempttofetchmajorupgrade---type-boolean-default-value-true)
* [`asyncronousSoftwareUpdate`](optionalFeatures#asyncronoussoftwareupdate---type-boolean-default-value-true-required-no)
* [`enforceMinorUpdates`](optionalFeatures#enforceminorupdates---type-boolean-default-value-true-required-no)
* [Example (JSON)](optionalFeatures#example-json)
* [Example (Mobile Configuration)](optionalFeatures#example-mobile-configuration)

#### `attemptToFetchMajorUpgrade` - Type: Boolean, Default Value: False, Required: No
When a major upgrade is required, Nudge will attempt to download it through the `softwareupdate` binary.

**Note**: This feature is currently not implemented.

#### `asyncronousSoftwareUpdate` - Type: Boolean, Default Value: True, Required: No
When disabled, Nudge will wait for Software Update to finish downloading (if any) updates before showing the UI

#### `enforceMinorUpdates` - Type: Boolean, Default Value: True, Required: No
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
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>PayloadContent</key>
    <array>
      <dict>
        <key>PayloadDescription</key>
        <string>Configures optionalFeatures preferences</string>
        <key>PayloadDisplayName</key>
        <string>Nudge Preferences</string>
        <key>PayloadIdentifier</key>
        <string>com.github.macadmins.Nudge.preferences.example.optionalFeatures</string>
        <key>PayloadOrganization</key>
        <string></string>
        <key>PayloadType</key>
        <string>com.github.macadmins.Nudge</string>
        <key>PayloadUUID</key>
        <string>CA02957C-7472-446B-9F77-3E0414405556</string>
        <key>PayloadVersion</key>
        <integer>1</integer>
        <key>optionalFeatures</key>
        <dict>
          <key>asyncronousSoftwareUpdate</key>
          <true/>
          <key>attemptToFetchMajorUpgrade</key>
          <true/>
          <key>enforceMinorUpdates</key>
          <true/>
        </dict>
      </dict>
    </array>
    <key>PayloadDescription</key>
    <string>Configures Nudge application</string>
    <key>PayloadDisplayName</key>
    <string>Nudge</string>
    <key>PayloadIdentifier</key>
    <string>com.github.macadmins.Nudge.example.optionalFeatures</string>
    <key>PayloadOrganization</key>
    <string>Nudge</string>
    <key>PayloadScope</key>
    <string>System</string>
    <key>PayloadType</key>
    <string>Configuration</string>
    <key>PayloadUUID</key>
    <string>2F54F734-132D-4539-B583-F1DCF23DB5EB</string>
    <key>PayloadVersion</key>
    <integer>1</integer>
  </dict>
</plist>
```