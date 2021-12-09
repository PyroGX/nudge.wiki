* [`acceptableApplicationBundleIDs`](optionalFeatures#acceptableapplicationbundleids---type-array-default-value--required-no)
* [`aggressiveUserExperience`](optionalFeatures#aggressiveuserexperience---type-boolean-default-value-true-required-no)
* [`asyncronousSoftwareUpdate`](optionalFeatures#asyncronoussoftwareupdate---type-boolean-default-value-true-required-no)
* [`attemptToFetchMajorUpgrade`](optionalFeatures#attempttofetchmajorupgrade---type-boolean-default-value-true-required-no)
* [`majorUpgradeAppPath`](optionalFeatures#majorupgradeapppath---type-string-default-value--required-no)
* [`enforceMinorUpdates`](optionalFeatures#enforceminorupdates---type-boolean-default-value-true-required-no)
* [Example (JSON)](optionalFeatures#example-json)
* [Example (Mobile Configuration)](optionalFeatures#example-mobile-configuration)

#### `acceptableApplicationBundleIDs` - Type: Array, Default Value: [], Required: No
**v1.1.0 and higher only**

Disables Nudge's re-activation logic for the listed applications.  If one of the specified applications is foremost, Nudge will not reactivate itself. (This feature does not work for Nudge's initial activation.)
* Xcode is forced added to the `acceptableApplicationsList` when Nudge is running in debug mode.

#### `aggressiveUserExperience` - Type: Boolean, Default Value: True, Required: No
**v1.1.0 and higher only**

When disabled, Nudge will not hide all [non-acceptableApplicationBundleIDs](optionalFeatures#acceptableapplicationbundleids---type-array-default-value--required-no) after the [requiredInstallationDate](osVersionRequirements#requiredinstallationdate---type-string-for-json-or-date-for-profile-default-value--required-yes) or [allowedDeferrals](userExperience#alloweddeferrals---type-integer-default-value-1000000).

#### `asyncronousSoftwareUpdate` - Type: Boolean, Default Value: True, Required: No
When disabled, Nudge will wait for Software Update to finish downloading (if any) updates before showing its UI.

#### `attemptToFetchMajorUpgrade` - Type: Boolean, Default Value: True, Required: No
**v1.1.0 and higher only**

#### `majorUpgradeAppPath` - Type: String, Default Value: "", Required: No
**v1.1.3 and higher only**

The full path to a standalone macOS installer for a major upgrade.

##### Real-world Examples

| No. | Desired<br/>Behavior | macOS Account Type* | [`userInterface : actionButtonPath`](https://github.com/macadmins/nudge/wiki/userInterface#actionbuttonpath---type-string-default-value-) | [`optionalFeatures : attemptToFetchMajorUpgrade`](https://github.com/macadmins/nudge/wiki/optionalFeatures#attempttofetchmajorupgrade---type-boolean-default-value-true-required-no) | [`osVersionRequirements : majorUpgradeAppPath`](https://github.com/macadmins/nudge/wiki/osVersionRequirements#majorupgradeapppath---type-string-default-value--required-no) |
|---|---|---|---|---|---|
| 1 | Execute custom [Munki Self Service](https://github.com/munki/munki/wiki/Munki-Links) or [Jamf Self Service](https://docs.jamf.com/10.30.0/jamf-pro/administrator-guide/Jamf_Self_Service_for_macOS_URL_Schemes.html) policy  | Administrator<br/><br/>Standard User | Munki:<br/>`"actionButtonPath": "munki://updates",`<br/><br/>Jamf Pro:<br/>`"actionButtonPath": "jamfselfservice://content?entity=policy&id=1&action=execute",` | Ignored due to `actionButtonPath` | Ignored due to `actionButtonPath` |
| 2 | Launch pre-cached macOS standalone installer  | Administrator  | Not included / Removed  | `false` | `/Applications/Install macOS Monterey.app` |
| 3 | Cache and launch macOS standalone installer  | Administrator | Not included / Removed | `true` | `/Applications/Install macOS Monterey.app` | 

###### Notes

*For [Mac computers with Apple silicon](https://support.apple.com/en-us/HT211814), the user must be a [Volume Owner](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e/web#dep409564e88). (See also: [Schedule an OS Update](https://developer.apple.com/documentation/devicemanagement/schedule_an_os_update))

1. When using [`userInterface : actionButtonPath`](/userInterface#actionbuttonpath---type-string-default-value-), you will lose the dynamic capability for updateDevice supporting minor / major upgrades, so it will be up to your separate tool to handle this logic.
2. Requires a major macOS installer to be pre-cached and for the user to have local administrative rights
3. Leverages `softwareupdate --fetch-full-installer` to download the macOS standalone installer and requires the user to have local administrative rights

#### `enforceMinorUpdates` - Type: Boolean, Default Value: True, Required: No
When enabled, Nudge will enforce minor updates. This should likely **never** be disabled.

### Example (JSON)
```json
{
  "optionalFeatures": {
    "acceptableApplicationBundleIDs": [
      "us.zoom.xos"
    ],
    "asyncronousSoftwareUpdate": true,
    "attemptToFetchMajorUpgrade": true,
    "enforceMinorUpdates": true
  },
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
          <key>acceptableApplicationBundleIDs</key>
          <array>
            <string>us.zoom.xos</string>
          </array>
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