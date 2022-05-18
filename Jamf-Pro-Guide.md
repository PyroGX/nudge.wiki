# Deploying and Configuring Nudge with Jamf Pro

## Contents
- [Presentations](#presentations)
- [Plan Your Deployment Stategy](#plan-your-deployment-stategy)
- [Configuration Methods](#configuration-methods)
- [Packages](#packages)
- [Smart Group](#smart-group)
- [Configuration Profile](#configuration-profile)
- [Policy](#policy)
- [Title Editor](#title-editor)
- [General Resources](#general-resources)

---

## Presentations

- JNUC 2021
  - ["Nudge" users to keep macOS up-to-date with Jamf Pro](https://rumble.com/vnqm8k-nudge-users-to-keep-macos-up-to-date-with-jamf-pro.html)
  - [Nudge v1.1.0 Features](https://rumble.com/vlsp5h-nudge-v1.1.0-features.html)
- MacAdmins Campfire Sessions 2021
  - [Updating macOS - a Nudge in the right direction](https://psumac2021.sched.com/event/iLZU/updating-macos-a-nudge-in-the-right-direction)

---

## Plan Your Deployment Strategy

### Understanding Nudge
Ensure you understand what Nudge _is_ and what Nudge is **not**:

> Nudge is an multi-linguistic application, offering custom user deferrals, which **strongly encourages** macOS updates. Written in Swift 5.5 and SwiftUI 5.2, Nudge will only work on macOS Big Sur 11 and later.
>
> Rather than trying to install updates via the macOS built-in `softwareupdate` binary, Nudge prompts users to install updates via Apple approved / tested methods: **System Preferences > Software Update** and major application upgrades via the standalone macOS installer (i.e., Install macOS Monterey.app).

While Nudge will compare a Mac's currently installed version of macOS to the value you set for Nudge's `requiredMinimumOSVersion`, before deploying Nudge to computers with Jamf Pro, review the computers' **Inventory > Software Updates** to ensure the update users are being prompted to install is available.

---

## Configuration Methods
### Configuration Profile vs. Local JSON

Carefully review [Nudge Preferences](https://github.com/macadmins/nudge/wiki/Preferences) and determine if deploying either a Configuration Profile (the standard approach, Option No. 2) or local JSON (a non-standard approach, Option No. 3) will best meet your needs. 

| Option | Nudge.app | LaunchAgent | Preference |
|--------|-----------|-------------|------------|
| <center>1</center> | <center><img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PKG%20icon.png" width="100"></center> <br /> Nudge-1.1.6.x.pkg | | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Firefox%20icon.png" width="100">  <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Terminal%20icon.png" width="100"> <br /> <center>Local Testing</center> |
|  <center>2</center> | <center><img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PKG%20icon.png" width="100"></center> <br /> Nudge-1.1.6.x.pkg | <center><img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PKG%20icon.png" width="100"> <br /> Nudge_LaunchAgent-1.0.0.pkg </center> | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Jamf%20Pro%20icon.png" width="100">  <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Configuration%20Profile%20icon.png" width="100"> <br /> <center>Jamf Pro JSON Schema</center> |
|  <center>3</center> | <center><img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PKG%20icon.png" width="100"></center> <br /> Nudge-1.1.6.x.pkg | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Terminal%20icon.png" width="100"> <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/PLIST%20icon.png" width="100"> <br /> <center>Nudge Post-install script</center> | <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Terminal%20icon.png" width="100"> <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/JSON%20icon.png" width="100"> <br /> <center>Nudge Post-install script</center> |

#### Option No. 1: Local Testing

**Option No. 1** is when you are first testing Nudge; see: [Local JSON > Proof-of-concept](https://github.com/dan-snelson/Nudge-Post-install/wiki/1.-Introduction#local-json).
	
When you're satisfied with your Nudge configuration on your local test Mac, it's time to deploy to your testing group.

<hr width="50%" />

#### Option No. 2: Configuration Profile (Standard Approach)

Every release of Nudge includes a [`LaunchAgent` package](https://github.com/macadmins/nudge/blob/main/README.md#scheduling-nudge-to-run), which we see in **Option No. 2**. This `LaunchAgent` will open Nudge every 30 minutes — on the hour and half-past the hour.  You will still need to deploy the Nudge app itself,  and with this option, a [Jamf Pro JSON Schema to deploy a Configuration Profile](#configuration-profile) for Nudge's settings.
- If you deploy a standard Configuration Profile, **it must be signed** or it *will be* modified by Jamf Pro. (See: [Creating a Signing Certificate Using Jamf Pro's Built-in CA to Use for Signing Configuration Profiles and Packages](https://www.jamf.com/jamf-nation/articles/649/).)

<hr width="50%" />

#### Option No. 3: Nudge Post-install Script (Non-standard Approach)

**Option No. 3** leverages the [Nudge Post-install](https://github.com/dan-snelson/Nudge-Post-install/wiki) script deployed via the Jamf Pro Script Payload to create:
- LaunchAgent: Opens Nudge 
- LaunchDaemon: Redirect Logs
- Local JSON: Configures Nudge
- Hides Nudge: Finder & Launchpad
- Reset function: Policy Script Parameter

> **Note:** All support for this workflow should be asked in the MacAdmin's Slack [#nudge-post-install](https://slack.com/app_redirect?channel=C02KPHZ7MDX) channel or by opening an [issue](https://github.com/dan-snelson/Nudge-Post-install/issues). Also, you should be comfortable editing scripts when using this option.


The remainder of this article focuses on the standard approach to configure Nudge, **Option No. 2**.


---

## Packages

Nudge is updated frequently and the latest version is always available from [Nudge Releases](https://github.com/macadmins/nudge/releases).

Using [Jamf Pro Package Management](https://docs.jamf.com/10.35.0/jamf-pro/documentation/Package_Management.html) as a guide, upload the required Nudge .PKGs:
- Nudge-1.1.6.x.pkg
- Nudge_LaunchAgent-1.0.0.pkg

---

## Smart Group

Using the Jamf Pro Administrator's Guide [Smart Groups](https://docs.jamf.com/10.38.0/jamf-pro/documentation/Smart_Groups.html) as a guide, create the following Smart Groups:

### Update Smart: Nudge

| And / Or | | Criteria | Operator | Value | |
|----------|-|----------|----------|-------|-|
| | ( | Application Title | is | `Nudge.app` | |
| and | | Application Version | is not | `1.1.6.81355 ` | ) |
| or | | Application Title | does not have | `Nudge.app` | |
| and | | Operating System Version | greater than or equal | `11.0.1` | |

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Update%20Smart%20Nudge.png" width="900">

---

## Configuration Profile
### Using the Jamf Pro JSON Schema to deploy a Configuration Profile for Nudge

#### Resources
- [Managing Settings for Computer Applications using JSON Schema and Jamf Pro](https://docs.jamf.com/technical-papers/jamf-pro/json-schema/10.26.0/Introduction.html)
- [Jamf Pro JSON Schema for Nudge v1.1.0](https://rumble.com/vmr44w-jamf-pro-json-schema-for-nudge-v1.1.0.html) (1:34; no audio)

#### Procedure
1. Log in to Jamf Pro
1. Click **Computers** at the top of the page
1. Click **Configuration Profiles**
1. Click **New** <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Icon_New_Button.png" height="18">
1. Use the **General** payload to configure basic settings, including:
	- **Name:** `Nudge`
	- **Description:** `Configures Nudge to company standards`
	- **Site:** (Select an appropriate [Site](https://docs.jamf.com/10.38.0/jamf-pro/documentation/Sites.html))
	- **Category:** (Select an appropriate [Category](https://docs.jamf.com/10.38.0/jamf-pro/documentation/Categories.html))
	- **Level:** `Computer Level`
	- **Distribution Method:** `Install Automatically`
1. Use the **Applications & Custom Settings** payload and select **External Applications**
1. Click **Add** in the upper right corner
1. Choose **Custom Schema** as Source, then enter `com.github.macadmins.Nudge` as Preference Domain
1. Click **Add Schema** and paste in the entire contents of [Jamf Pro JSON Schema for Nudge](https://raw.githubusercontent.com/macadmins/nudge/main/Schema/jamf/com.github.macadmins.Nudge.json)
1. Click **Save** to display a list of configurable settings
1. Add values to the managed keys to customize the app settings
	- You can view the plist of keys and values by clicking the **Plist preview** button
	- See [Nudge Preferences](https://github.com/macadmins/nudge/wiki/Preferences) for detailed information
1. Click the **Scope** tab and configure the scope of the profile
1. Click **Save**

When you save the settings, Jamf Pro automatically distributes the configured properties to the target computers.

#### Basic Configuration Profile
<details>
<summary>Nudge Basic Configuration Profile</summary>
<p>

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge%20Basic%20Configuration%20Profile%20(macOS%20Big%20Sur).png" width="900" />

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge%20Basic%20Configuration%20Profile%20(macOS%20Monterey).png" width="900" />

Screencast: [Nudge Basic Configuration Profile](https://rumble.com/vpud1u-nudge-basic-configuration-profile.html) (0:51; no audio)

**Jamf Pro > Configuration Profiles > Nudge > Application & Custom Settings > External Applications > Preference Domain Properties > Plist preview**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>osVersionRequirements</key>
    <array>
      <dict>
        <key>requiredInstallationDate</key>
        <string>2021-11-01T23:00:00Z</string>
        <key>requiredMinimumOSVersion</key>
        <string>11.7</string>
        <key>targetedOSVersionsRule</key>
        <string>11</string>
      </dict>
      <dict>
        <key>requiredInstallationDate</key>
        <string>2021-11-22T23:00:00Z</string>
        <key>requiredMinimumOSVersion</key>
        <string>12.2</string>
        <key>targetedOSVersionsRule</key>
        <string>12</string>
      </dict>
    </array>
    <key>userInterface</key>
    <dict>
      <key>iconDarkPath</key>
      <string>/System/Library/PreferencePanes/SoftwareUpdate.prefPane/Contents/Resources/SoftwareUpdate.icns</string>
      <key>iconLightPath</key>
      <string>/System/Library/PreferencePanes/SoftwareUpdate.prefPane/Contents/Resources/SoftwareUpdate.icns</string>
      <key>showDeferralCount</key>
      <true/>
      <key>updateElements</key>
      <array>
        <dict>
          <key>_language</key>
          <string>en</string>
          <key>actionButtonText</key>
          <string>actionButtonText</string>
          <key>customDeferralButtonText</key>
          <string>customDeferralButtonText</string>
          <key>informationButtonText</key>
          <string>informationButtonText</string>
          <key>oneDayDeferralButtonText</key>
          <string>oneDayDeferralButtonText</string>
          <key>oneHourDeferralButtonText</key>
          <string>oneHourDeferralButtonText</string>
          <key>mainContentHeader</key>
          <string>mainContentHeader</string>
          <key>mainContentNote</key>
          <string>mainContentNote</string>
          <key>mainContentSubHeader</key>
          <string>mainContentSubHeader</string>
          <key>mainContentText</key>
          <string>mainContentText</string>
          <key>mainHeader</key>
          <string>mainHeader</string>
          <key>primaryQuitButtonText</key>
          <string>primaryQuitButtonText</string>
          <key>secondaryQuitButtonText</key>
          <string>secondaryQuitButtonText</string>
          <key>subHeader</key>
          <string>subHeader</string>
        </dict>
      </array>
    </dict>
  </dict>
</plist>
```

</p>
</details>



---

## Policy

Using the Jamf Pro Administrator's Guide [Policies](https://docs.jamf.com/10.35.0/jamf-pro/documentation/About_Policies.html) as a guide, add the following policy to Jamf Pro:

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge%201.1.1.x%20Policy.png" width="900">

### Nudge (1.1.5.x)
#### Options
- **General**
	- Display Name: Nudge (1.1.5.x)
	- Trigger: Recurring Check-in
	- Execution Frequency: Ongoing
- **Packages**
	- Nudge-1.1.5.x.pkg
	- Nudge_LaunchAgent-1.0.0.pkg
- **Maintenance**
	- Update Inventory 

#### Scope
- **Targets:** Update Smart: Nudge
- **Limitations:** No Limitations
- **Exclusions:** No Exclusions

---

## Title Editor

[Title Editor](https://docs.jamf.com/title-editor/documentation/About_Title_Editor.html#concept-5508) is a Jamf-hosted service that extends Patch Management services in Jamf Pro to provide custom software titles, override existing patch definitions, and create custom patch definitions. This feature allows organizations to automate and monitor the maintenance of application updates.

> **NOTE:** Jamf now offers a [Patch Management Software Title](https://docs.jamf.com/10.35.0/jamf-pro/documentation/Patch_Management_Software_Titles.html#ID-00021990) for Nudge. 

The following instructions presume you have already completed [Setting Up Title Editor in Jamf Pro](https://docs.jamf.com/title-editor/documentation/Setting_Up_Title_Editor_in_Jamf_Pro.html):
1. Manually save the [Nudge Patch Definition](#nudge-patch-definition-thanks-colorenz)
1. [Login to Title Editor](https://docs.jamf.com/title-editor/documentation/Logging_in_to_Title_Editor.html)
1. [Import a Patch Definitions from a JSON file](https://docs.jamf.com/title-editor/documentation/Importing_Patch_Definitions_from_a_JSON_File.html)
1. [Subscribe to an External Patch Definition](https://docs.jamf.com/title-editor/documentation/Subscribing_to_External_Patch_Definitions.html)
1. Create Jamf Pro [Patch Policies](https://docs.jamf.com/10.33.0/jamf-pro/administrator-guide/Patch_Policies.html) as desired

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge-Patch-Definition-00001.png" width="900" alt="Import Software Title" title="Import Software Title" /> |
|:--:|
| **Jamf Title Editor: Import Software Title** |

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge-Patch-Definition-00002.png" width="900" alt="GitHub Nudge Patch Management Software Title" title="GitHub Nudge Patch Management Software Title" /> |
|:--:|
| **Jamf Title Editor: GitHub Nudge Patch Management Software Title** |

| <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge-Patch-Definition-00003.png" width="900" alt="GitHub Nudge Patch Management Software Title: Patches" title="GitHub Nudge Patch Management Software Title: Patches" /> |
|:--:|
| **Jamf Title Editor: GitHub Nudge Patch Management Software Title: Patches** |

### Nudge Patch Definition

Thanks, [@colorenz](https://github.com/colorenz)!

<details>
<summary>Nudge Patch Definition JSON</summary>
<p>

```JSON
{
    "name": "Github Nudge",
    "publisher": "Github Nudge",
    "appName": null,
    "bundleId": null,
    "lastModified": "2021-11-29T16:34:09Z",
    "currentVersion": "1.1.3.11292021162608",
    "id": "GithubNudge",
    "requirements": [
        {
            "and": true,
            "name": "Application Bundle ID",
            "operator": "is",
            "value": "com.github.macadmins.Nudge",
            "type": "recon"
        }
    ],
    "patches": [
        {
            "version": "1.1.3.11292021162608",
            "releaseDate": "2021-11-29T00:00:00Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.1.3.11292021162608",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.1.3.11292021162608",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        },
        {
            "version": "1.1.3.11232021144641",
            "releaseDate": "2021-11-23T00:00:00Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.1.3.11232021144641",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.1.3.11232021144641",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        },
        {
            "version": "1.1.2.10212021172015",
            "releaseDate": "2021-10-27T23:06:20Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.1.2.10212021172015",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.1.2.10212021172015",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        },
        {
            "version": "1.1.1.09202021202238",
            "releaseDate": "2021-09-20T00:00:00Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.1.1.09202021202238",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.1.1.09202021202238",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        },
        {
            "version": "1.1.1.09082021120759",
            "releaseDate": "2021-09-08T00:00:00Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.1.1.09082021120759",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.1.1.09082021120759",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        },
        {
            "version": "1.1.0.08262021142007",
            "releaseDate": "2021-08-26T00:00:00Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.1.0.08262021142007",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.1.0.08262021142007",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        },
        {
            "version": "1.1.0.08262021121922",
            "releaseDate": "2021-08-26T00:00:00Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.1.0.08262021121922",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.1.0.08262021121922",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        },
        {
            "version": "1.0.0.05062021124623",
            "releaseDate": "2021-05-06T00:00:00Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.0.0.05062021124623",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.0.0.05062021124623",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        },
        {
            "version": "1.0.0.04292021134143",
            "releaseDate": "2021-04-29T00:00:00Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.0.0.04292021134143",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.0.0.04292021134143",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        },
        {
            "version": "1.0.0.03242021182514",
            "releaseDate": "2021-03-24T00:00:00Z",
            "standalone": true,
            "minimumOperatingSystem": "11.0",
            "reboot": false,
            "killApps": [
                {
                    "bundleId": "com.github.macadmins.Nudge",
                    "appName": "Nudge"
                }
            ],
            "components": [
                {
                    "name": "Nudge",
                    "version": "1.0.0.03242021182514",
                    "criteria": [
                        {
                            "and": true,
                            "name": "Application Bundle ID",
                            "operator": "is",
                            "value": "com.github.macadmins.Nudge",
                            "type": "recon"
                        },
                        {
                            "and": true,
                            "name": "Application Version",
                            "operator": "is",
                            "value": "1.0.0.03242021182514",
                            "type": "recon"
                        }
                    ]
                }
            ],
            "capabilities": [
                {
                    "and": true,
                    "name": "Operating System Version",
                    "operator": "greater than",
                    "value": "11.0",
                    "type": "recon"
                }
            ],
            "dependencies": []
        }
    ],
    "extensionAttributes": []
}
```

</p>
</details>





---

## General Resources

- [Feature Requests & Technical Issues](https://github.com/macadmins/nudge/issues)
- [MacAdmin's Slack #nudge](https://slack.com/app_redirect?channel=CDUU7DJQ2)
- [Creating Launch Daemons and Agents](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html)
  - [Timed Jobs Using launchd](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/ScheduledJobs.html#//apple_ref/doc/uid/10000172i-CH1-SW1)

### Reference Images

- [Examples of the User Interface](https://github.com/macadmins/nudge/blob/main/README.md#examples-of-the-user-interface)

### Reference Configuration Profiles

#### Single Language (Thanks, [@emily](https://github.com/smashism).)
<details>
<summary>Single Language Example</summary>
<p>

```XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>PayloadContent</key>
	<array>
		<dict>
			<key>PayloadContent</key>
			<dict>
				<key>com.github.macadmins.Nudge</key>
				<dict>
					<key>Forced</key>
					<array>
						<dict>
							<key>mcx_preference_settings</key>
							<dict>
								<key>optionalFeatures</key>
								<dict>
									<key>acceptableApplicationBundleIDs</key>
									<array>
										<string>us.zoom.xos</string>
										<string>com.apple.iWork.Keynote</string>
										<string>com.apple.Keynote</string>
										<string>com.microsoft.Powerpoint</string>
										<string>com.cisco.webexmeetingsapp</string>
										<string>com.webex.meetingmanager</string>
										<string>Cisco-Systems.Spark</string>
									</array>
									<key>aggressiveUserExperience</key>
									<true/>
									<key>attemptToFetchMajorUpgrade</key>
									<true/>
									<key>enforceMinorUpdates</key>
									<true/>
								</dict>
								<key>osVersionRequirements</key>
								<array>
									<dict>
										<key>aboutUpdateURL</key>
										<string>https://support.apple.com/HT212872</string>
										<key>requiredInstallationDate</key>
										<string>2021-10-29T17:00:00Z</string>
										<key>requiredMinimumOSVersion</key>
										<string>11.6.1</string>
										<key>targetedOSVersionsRule</key>
										<string>11</string>
									</dict>
									<dict>
										<key>aboutUpdateURL</key>
										<string>https://support.apple.com/HT212869</string>
										<key>requiredInstallationDate</key>
										<string>2021-10-29T17:00:00Z</string>
										<key>requiredMinimumOSVersion</key>
										<string>12.0.1</string>
										<key>targetedOSVersionsRule</key>
										<string>12</string>
									</dict>
								</array>
								<key>userExperience</key>
								<dict/>
								<key>userInterface</key>
								<dict>
									<key>iconDarkPath</key>
									<string>/path/to/image.png</string>
									<key>iconLightPath</key>
									<string>/path/to/other-image.png</string>
									<key>showDeferralCount</key>
									<true/>
									<key>singleQuitButton</key>
									<true/>
									<key>updateElements</key>
									<array>
										<dict>
											<key>_language</key>
											<string>en</string>
											<key>mainContentText</key>
											<string>Hey there! \n\nWe noticed this Mac has available software updates. Keeping macOS up-to-date is an important part in keeping devices and data secure.\n\nPlease update this Mac by clicking the Update Device button to install the available updates.</string>
											<key>mainHeader</key>
											<string>This Mac requires a security update</string>
											<key>subHeader</key>
											<string>A friendly reminder from IT ❤️</string>
										</dict>
									</array>
								</dict>
							</dict>
						</dict>
					</array>
				</dict>
			</dict>
			<key>PayloadDisplayName</key>
			<string>Custom Settings</string>
			<key>PayloadIdentifier</key>
			<string> </string>
			<key>PayloadOrganization</key>
			<string> </string>
			<key>PayloadType</key>
			<string> </string>
			<key>PayloadUUID</key>
			<string> </string>
			<key>PayloadVersion</key>
			<integer>1</integer>
		</dict>
	</array>
	<key>PayloadDescription</key>
	<string></string>
	<key>PayloadDisplayName</key>
	<string>Nudge OS Update Settings</string>
	<key>PayloadEnabled</key>
	<true/>
	<key>PayloadIdentifier</key>
	<string> </string>
	<key>PayloadOrganization</key>
	<string> </string>
	<key>PayloadRemovalDisallowed</key>
	<true/>
	<key>PayloadScope</key>
	<string>System</string>
	<key>PayloadType</key>
	<string>Configuration</string>
	<key>PayloadUUID</key>
	<string> </string>
	<key>PayloadVersion</key>
	<integer>1</integer>
</dict>
</plist>
```

</p>
</details>

#### Two Languages (Thanks, [@colorenz](https://github.com/colorenz).)
<details>
<summary>Two Languages Example</summary>
<p>

```XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>optionalFeatures</key>
    <dict>
      <key>aggressiveUserExperience</key>
      <false/>
      <key>asyncronousSoftwareUpdate</key>
      <false/>
      <key>attemptToFetchMajorUpgrade</key>
      <false/>
      <key>enforceMinorUpdates</key>
      <true/>
    </dict>
    <key>osVersionRequirements</key>
    <array>
      <dict>
        <key>aboutUpdateURL</key>
        <string>https://excample.com</string>
        <key>requiredInstallationDate</key>
        <string>2021-11-10T00:00:00Z</string>
        <key>requiredMinimumOSVersion</key>
        <string>11.6.1</string>
        <key>targetedOSVersions</key>
        <array/>
        <key>targetedOSVersionsRule</key>
        <string>default</string>
      </dict>
    </array>
    <key>userExperience</key>
    <dict>
      <key>allowUserQuitDeferrals</key>
      <true/>
      <key>allowedDeferrals</key>
      <integer>30</integer>
      <key>allowedDeferralsUntilForcedSecondaryQuitButton</key>
      <integer>30</integer>
      <key>approachingRefreshCycle</key>
      <integer>3600</integer>
      <key>elapsedRefreshCycle</key>
      <integer>3600</integer>
      <key>imminentRefreshCycle</key>
      <integer>3600</integer>
      <key>imminentWindowTime</key>
      <integer>24</integer>
      <key>initialRefreshCycle</key>
      <integer>18000</integer>
      <key>maxRandomDelayInSeconds</key>
      <integer>3600</integer>
      <key>noTimers</key>
      <false/>
      <key>randomDelay</key>
      <true/>
    </dict>
    <key>userInterface</key>
    <dict>
      <key>fallbackLanguage</key>
      <string/>
      <key>forceFallbackLanguage</key>
      <false/>
      <key>forceScreenShotIcon</key>
      <false/>
      <key>iconDarkPath</key>
      <string>/Users/Shared/example.png</string>
      <key>iconLightPath</key>
      <string>/Users/Shared/example.png</string>
      <key>showDeferralCount</key>
      <true/>
      <key>simpleMode</key>
      <false/>
      <key>singleQuitButton</key>
      <true/>
      <key>updateElements</key>
      <array>
        <dict>
          <key>_language</key>
          <string>de</string>
          <key>actionButtonText</key>
          <string>Gerät aktualisieren</string>
          <key>customDeferralButtonText</key>
          <string>Zeitpunkt wählen</string>
          <key>informationButtonText</key>
          <string>Mehr Informationen</string>
          <key>oneDayDeferralButtonText</key>
          <string>Ein Tag</string>
          <key>oneHourDeferralButtonText</key>
          <string>Eine Stunde</string>
          <key>mainContentHeader</key>
          <string>Dein Gerät wird während dieses Updates neu gestartet</string>
          <key>mainContentNote</key>
          <string>Wichtiger Hinweis</string>
          <key>mainContentSubHeader</key>
          <string>Aktualisierungen können ca. 30 Minuten dauern.</string>
          <key>mainContentText</key>
          <string>Um das Update zu starten, klicke auf die Schaltfläche Gerät aktualisieren und befolge die angegebenen Schritte.\n\nEs kann notwendig sein, dass das Gerät nach Installation des Updates noch einmal neugestartet werden muss.\n\nBitte lies dir vorher weitere Informationen zur Update Installation unter Mehr Informationen durch.</string>
          <key>mainHeader</key>
          <string>Dein Gerät benötigt Sicherheitsupdates</string>
          <key>primaryQuitButtonText</key>
          <string>Später aktualisieren</string>
          <key>secondaryQuitButtonText</key>
          <string>Verstanden</string>
          <key>subHeader</key>
          <string/>
        </dict>
        <dict>
          <key>_language</key>
          <string>en</string>
          <key>actionButtonText</key>
          <string>Update Device</string>
          <key>customDeferralButtonText</key>
          <string>Custom reminder</string>
          <key>informationButtonText</key>
          <string>More Info</string>
          <key>oneDayDeferralButtonText</key>
          <string>One Day</string>
          <key>oneHourDeferralButtonText</key>
          <string>One Hour</string>
          <key>mainContentHeader</key>
          <string>Your device will restart during this update</string>
          <key>mainContentNote</key>
          <string>Important Notes</string>
          <key>mainContentSubHeader</key>
          <string>Updates can take around 30 minutes to complete</string>
          <key>mainContentText</key>
          <string>To start the update, click the Update Device button and follow the steps shown.\nIt may be necessary to restart the device after installing the update.</string>
          <key>mainHeader</key>
          <string>Moin! Your device needs security updates</string>
          <key>primaryQuitButtonText</key>
          <string>Later</string>
          <key>secondaryQuitButtonText</key>
          <string>I understand</string>
          <key>subHeader</key>
          <string/>
        </dict>
      </array>
    </dict>
  </dict>
</plist>
```

</p>
</details>