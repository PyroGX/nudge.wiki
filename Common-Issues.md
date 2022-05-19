# Common issues that admins experience weekly

## Help, my paragraph and text changes are not showing up in the UI.
Nudge is a multi-linguistic application. Nudge needs to understand what language you are targeting, through the use of the [_language](https://github.com/macadmins/nudge/wiki/updateElements#_language---type-string-default-value-) key. Please ensure you are deploying this key in either your mobile configuration file or JSON.

## Configuration profile set for Nudge to use a JSON file, but the JSON configuration isn't being applied.
Nudge won't be able to read the settings from your JSON configuration file if the plist used to build your configuration profile is invalid. Please ensure your plist is properly validated by running `plutil -lint /path/to/profile`.
Here's an example of a valid plist with the minimum required `PayloadType` and `json-url` keys:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>PayloadType</key>
	<string>com.github.macadmins.Nudge</string>
	<key>json-url</key>
	<string>https://example.com/nudge.json</string>
</dict>
</plist>
```
Here's what this example plist looks like when uploaded into an `Application & Custom Settings` configuration profile in Jamf Pro:

<img width="1348" alt="Screen Shot 2022-03-25 at 4 18 33 PM" src="https://user-images.githubusercontent.com/3372960/160213793-3f08ddfa-52ae-46bd-acd4-d1169f113ace.png">

## Jamf configuration profile not being recognized
Make sure the preference domain is set to `com.github.macadmins.Nudge` and not to `com.github.macadmins.Nudge.json`

## Over-configuring Nudge

[_Some_ Mac Admins](https://github.com/dan-snelson) tend to over-configure Nudge. The following examples are designed to show a bare-minimum configuration; if this meets your needs, you're done.

Note how only two settings — `requiredInstallationDate` and `requiredMinimumOSVersion` — are required to prompt users to update.

### Deadline in the past / Greater than released OS

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/nudge_minimum_configuration_past_deadline.png" width="900"> |
|:--:|
| **Nudge**: Deadline in the past / Greater than released OS |

<details>
<summary>Click to view configuration Nudge's configuration for Deadline in the past / Greater than released OS</summary>
<p>

#### Plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>osVersionRequirements</key>
    <array>
      <dict>
        <key>requiredInstallationDate</key>
        <string>2021-09-15T00:00:00Z</string>
        <key>requiredMinimumOSVersion</key>
        <string>12.99</string>
      </dict>
    </array>
  </dict>
</plist>
```

#### Jamf Pro

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/jamf_pro_form_editor_minimum_configuration_after_deadline.png" width="900"> |
|:--:|
| **Jamf Pro Form Editor**: Deadline in the past / Greater than released OS |

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/jamf_pro_plist_preview_minimum_configuration_after_deadline.png" width="900"> |
|:--:|
| **Jamf Pro Plist Preview**: Deadline in the past / Greater than released OS |

</p>
</details>

<hr width="900" />

### Deadline in the future / Greater than released OS

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/nudge_minimum_configuration_before_deadline.png" width="900"> |
|:--:|
| **Nudge**: Deadline in the future / Greater than released OS |

<details>
<summary>Click to view configuration Nudge's configuration for Deadline in the future / Greater than released OS</summary>
<p>

#### Plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>osVersionRequirements</key>
    <array>
      <dict>
        <key>requiredInstallationDate</key>
        <string>2022-05-26T00:00:00Z</string>
        <key>requiredMinimumOSVersion</key>
        <string>12.99</string>
      </dict>
    </array>
  </dict>
</plist>
```

#### Jamf Pro

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/jamf_pro_form_editor_minimum_configuration_before_deadline.png" width="900"> |
|:--:|
| **Jamf Pro Form Editor**: Deadline in the future / Greater than released OS |

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge_Wiki/jamf_pro_plist_preview_minimum_configuration_before_deadline.png" width="900"> |
|:--:|
| **Jamf Pro Plist Preview**: Deadline in the future / Greater than released OS |

</p>
</details>
