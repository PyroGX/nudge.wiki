* [`actionButtonPath`](userInterface#actionbuttonpath---type-string-default-value-nil)
* [`fallbackLanguage`](userInterface#fallbacklanguage---type-string-default-value-en)
* [`forceFallbackLanguage`](userInterface#forcefallbacklanguage---type-boolean-default-value-false)
* [`forceScreenShotIcon`](userInterface#forcescreenshoticon---type-boolean-default-value-false)
* [`iconDarkPath`](userInterface#icondarkpath---type-string-default-value-)
* [`iconLightPath`](userInterface#iconlightpath---type-string-default-value-)
* [`screenShotDarkPath`](userInterface#screenshotdarkpath---type-string-default-value-)
* [`screenShotLightPath`](userInterface#screenshotlightpath---type-string-default-value-)
* [`showDeferralCount`](userInterface#showdeferralcount---type-boolean-default-value-true)
* [`simpleMode`](userInterface#simplemode---type-boolean-default-value-false)
* [`singleQuitButton`](userInterface#singlequitbutton---type-boolean-default-value-false)
* [`updateElements`](https://github.com/macadmins/nudge/wiki/userInterface#updateelements---type-array-default-value-)
* [Example (JSON)](userInterface#example-json)
* [Example (Mobile Configuration)](userInterface#example-mobile-configuration)

#### `actionButtonPath` - Type: String, Default Value: nil
**v1.1.0 and higher only**

A path to a URI for opening alternative actions, like [Jamf Self Service](https://docs.jamf.com/10.30.0/jamf-pro/administrator-guide/Jamf_Self_Service_for_macOS_URL_Schemes.html) items or [Munki Self Service](https://github.com/munki/munki/wiki/Munki-Links) items.
* When using this key, you will lose the dynamic capability for `updateDevice` supporting minor / major upgrades, so it will be up to your separate tool to handle this logic.

Do not pass an empty string with this key or you will get the following error in the nudge logs
> actionButtonPath contains empty string - actionButton will be unable to trigger any action required for major upgrades

_NOTE: As of 1.1.6 (Mar 15, 2022) `actionButtonPath` should be configured under [osVersionRequirements](https://github.com/macadmins/nudge/wiki/osVersionRequirements#actionbuttonpath---type-string-default-value-nil)_

#### `fallbackLanguage` - Type: String, Default Value: "en"
The language to revert to if no localizations are available for the device's current language.

#### `forceFallbackLanguage` - Type: Boolean, Default Value: False
Force the custom localizations to the value of `fallbackLanguage`.

#### `forceScreenShotIcon` - Type: Boolean, Default Value: False
Force the built-in ScreenShot icon to render in the UI if a ScreenShot path is not passed.

#### `iconDarkPath` - Type: String, Default Value: ""
A URI to a remote or local jpg, png, icns file that contains the icon for dark mode. This will replace the Apple logo on the left side of Nudge.

**In Nudge v1.1.12.81495 and higher you can use base64 strings for `iconDarkPath`**
>Some MDMs have issues deplyoying larger mdm profiles > 1MB, so please run your pngs through https://tinypng.com/ to compress them
>Run base64 cli and convert to a string base64 -b 100000000 < ~Downloads/tinified/screenShotDark.png | pbcopy
>Added them to your management file and prefixed the base64 encoded string with `data:image/png;base64,`
>Ensure there is no extra lines on the preferences

#### `iconLightPath` - Type: String, Default Value: ""
A URI to a remote or local jpg, png, icns file that contains the icon for light mode. This will replace the Apple logo on the left side of Nudge.

**In Nudge v1.1.12.81495 and higher you can use base64 strings for `iconLightPath`**
>Some MDMs have issues deplyoying larger mdm profiles > 1MB, so please run your pngs through https://tinypng.com/ to compress them
>Run base64 cli and convert to a string base64 -b 100000000 < ~Downloads/tinified/screenShotDark.png | pbcopy
>Added them to your management file and prefixed the base64 encoded string with `data:image/png;base64,`
>Ensure there is no extra lines on the preferences

#### `screenShotDarkPath` - Type: String, Default Value: ""
A URI to a remote or local jpg, png, icns file that contains the screen shot for dark mode. This will replace the Big Sur logo on the lower right side of Nudge. For example, you may want to show different images for Big Sur and Monterey:

<img width="780" alt="BS-Update-Dark" src="https://user-images.githubusercontent.com/6446802/174131425-539fac66-1c3d-4302-93d1-df6fd18793f3.png">
<img width="780" alt="Monterey-Nudge-Dark" src="https://user-images.githubusercontent.com/6446802/174131329-cecec0ea-c390-4cd2-916a-9a84118d2e10.png">

**In Nudge v1.1.12.81495 and higher you can use base64 strings for `screenShotDarkPath`**
>Some MDMs have issues deplyoying larger mdm profiles > 1MB, so please run your pngs through https://tinypng.com/ to compress them
>Run base64 cli and convert to a string base64 -b 100000000 < ~Downloads/tinified/screenShotDark.png | pbcopy
>Added them to your management file and prefixed the base64 encoded string with `data:image/png;base64,`
>Ensure there is no extra lines on the preferences


#### `screenShotLightPath` - Type: String, Default Value: ""
A URI to a remote or local jpg, png, icns file that contains the screen shot for light mode. This will replace the Big Sur logo on the lower right side of Nudge. For example, you may want to show different images for Big Sur and Monterey:

![BigSur-Nudge-Light](https://user-images.githubusercontent.com/6446802/174131065-bf77b84f-dc0d-4c5f-aeec-56fbfb69440a.png)
<img width="780" alt="Monterey-Nudge-Light" src="https://user-images.githubusercontent.com/6446802/174131074-e799a2b2-f7e0-4258-9440-a89fc1b284f7.png">


**In Nudge v1.1.12.81495 and higher you can use base64 strings for `screenShotLightPath`**
>Some MDMs have issues deplyoying larger mdm profiles > 1MB, so please run your pngs through https://tinypng.com/ to compress them
>Run base64 cli and convert to a string base64 -b 100000000 < ~Downloads/tinified/screenShotDark.png | pbcopy
>Added them to your management file and prefixed the base64 encoded string with `data:image/png;base64,`
>Ensure there is no extra lines on the preferences

#### `showDeferralCount` - Type: Boolean, Default Value: True
**v1.1.0 and higher only**
Enables the deferral count in simpleMode and standardMode. Defaults to true to maintain v1.0 compatibility.

**Note**: While you can disable the deferral count, the deferral count behavior logic will still apply. This may confuse your users. Be mindful of disabling this setting.

#### `simpleMode` - Type: Boolean, Default Value: False
Enables Nudge to launch in the simplified user experience

#### `singleQuitButton` - Type: Boolean, Default Value: False
Only display one quit button regardless of proximity to the due date

#### `updateElements` - Type: Array, Default Value: []
A list of dictionaries, enabling further customization to the Nudge UI. Please see the [updateElements wiki article](https://github.com/macadmins/nudge/wiki/updateElements) for more information.

### Example (JSON)
```json
{
  "userInterface": {
    "actionButtonPath": "munki://updates",
    "fallbackLanguage": "en",
    "forceFallbackLanguage": false,
    "forceScreenShotIcon": false,
    "iconDarkPath": "/somewhere/logoDark.png",
    "iconLightPath": "https://somewhere/dir/logoLight.png",
    "screenShotDarkPath": "/somewhere/screenShotDark.png",
    "screenShotLightPath": "https://somewhere/dir/screenShotLight.png",
    "showDeferralCount": true,
    "simpleMode": false,
    "singleQuitButton": false,
    "updateElements": []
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
        <string>Configures userInterface preferences</string>
        <key>PayloadDisplayName</key>
        <string>Nudge Preferences</string>
        <key>PayloadIdentifier</key>
        <string>com.github.macadmins.Nudge.preferences.example.userInterface</string>
        <key>PayloadOrganization</key>
        <string></string>
        <key>PayloadType</key>
        <string>com.github.macadmins.Nudge</string>
        <key>PayloadUUID</key>
        <string>CA02957C-7472-446B-9F77-3E0414405556</string>
        <key>PayloadVersion</key>
        <integer>1</integer>
        <key>userInterface</key>
        <dict>
          <key>actionButtonPath</key>
          <string>munki://updates</key>
          <key>fallbackLanguage</key>
          <string>en</string>
          <key>forceFallbackLanguage</key>
          <false/>
          <key>forceScreenShotIcon</key>
          <false/>
          <key>iconDarkPath</key>
          <string>/somewhere/logoDark.png</string>
          <key>iconLightPath</key>
          <string>https://somewhere/dir/logoLight.png</string>
          <key>screenShotDarkPath</key>
          <string>/somewhere/screenShotDark.png</string>
          <key>screenShotLightPath</key>
          <string>https://somewhere/dir/screenShotLight.png</string>
          <key>showDeferralCount</key>
          <true/>
          <key>simpleMode</key>
          <false/>
          <key>singleQuitButton</key>
          <false/>
          <key>updateElements</key>
          <array/>
      </dict>
    </array>
    <key>PayloadDescription</key>
    <string>Configures Nudge application</string>
    <key>PayloadDisplayName</key>
    <string>Nudge</string>
    <key>PayloadIdentifier</key>
    <string>com.github.macadmins.Nudge.example.userInterface</string>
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