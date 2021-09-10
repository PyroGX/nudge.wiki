# Deploying and Configuring Nudge with Jamf Pro

## Contents
- [Before You Begin](#before-you-begin)
- [Plan Your Deployment Stategy](#plan-your-deployment-stategy)
- [Nudge Packages](#nudge-packages)
- Nudge Configuration
	- [Configuration Profile](#nudge-configuration-configuration-profile)
	- [JSON](#nudge-configuration-json)
- [General Resources](#general-resources)
	- [Reference Images](#reference-images)
	- [Presentations](#presentations)

---

## Before You Begin

To help ensure you understand how to best leverage Nudge with Jamf Pro, before you begin deploying Nudge, please first review the following articles:
- [README](https://github.com/macadmins/nudge/blob/main/README.md)
- [[Getting Started|Getting Started]]

---

## Plan Your Deployment Stategy

### Understanding Nudge
Ensure you understand what Nudge _is_ and what Nudge is **not**:

> Nudge is application for enforcing macOS updates, written in Swift 5.5 and SwiftUI 5.2. In order to use the newest features of Swift, Nudge will only work on macOS 11.0 and higher.
> 
> Major application upgrades are achieved via a standalone installer (i.e., Install macOS Monterey.app).

While Nudge will compare a Mac's currently installed version of macOS to the value of `requiredMinimumOSVersion`, before deploying Nudge to computers with Jamf Pro, review the computers' **Inventory > Software Updates** to ensure the update users are being prompted to install is available.

Beginning with **Nudge 1.1.0**, Mac Admins can leverage `userInterface : actionButtonPath` to execute a [Jamf Pro policy](https://docs.jamf.com/10.30.0/jamf-pro/administrator-guide/Jamf_Self_Service_for_macOS_URL_Schemes.html).

```json
"userInterface": {
	"actionButtonPath": "jamfselfservice://content?entity=policy&id=1&action=execute",
```

To open **System Preferences > Software Update** (i.e., Nudge v1.0.0 behavior), [delete the entire `actionButtonPath` line](https://github.com/dan-snelson/Nudge-Post-install/blob/main/Nudge-Post-install.bash#L319).

### Configuration Profiles vs. JSON

Carefully review [Nudge Preferences](https://github.com/macadmins/nudge/wiki/Preferences) and determine if deploying a [Configuration Profile](#nudge-configuration-configuration-profile) or [JSON](#nudge-configuration-json) will best meet your needs. 

A Configuration Profile can be created by using the [Jamf Pro JSON Schema for Nudge](https://github.com/macadmins/nudge/blob/development/Schema/jamf/com.github.macadmins.Nudge.json), allowing Jamf Pro administrators to change values via the Jamf Pro GUI.

If you deploy a standard Configuration Profile, **it must be signed** or it will be modified by Jamf Pro. (See: [Creating a Signing Certificate Using Jamf Pro's Built-in CA to Use for Signing Configuration Profiles and Packages](https://www.jamf.com/jamf-nation/articles/649/).)

---

## Nudge Packages

Nudge is updated frequently and the latest version is always available from [Nudge Releases](https://github.com/macadmins/nudge/releases).

Using [Jamf Pro Package Managment](https://docs.jamf.com/10.29.0/jamf-pro/administrator-guide/Package_Management.html) as a guide, upload the desired Nudge .PKGs. (See [Nudge functionality overview](https://github.com/macadmins/nudge#nudge-functionality-overview) to determine which .PKGs you require.)

---

## Nudge Configuration: Configuration Profile
### Using the Jamf Pro JSON Schema to deploy a Configuration Profile for Nudge

#### Resources
- [Managing Settings for Computer Applications using JSON Schema and Jamf Pro](https://docs.jamf.com/technical-papers/jamf-pro/json-schema/10.26.0/Introduction.html)
- [Screencast](https://rumble.com/vij4vl-jamf-pro-json-schema-for-nudge.html) (1:38; no audio)

#### Procedure
1. Log in to Jamf Pro
1. Click **Computers** at the top of the page
1. Click **Configuration Profiles**
1. Click **New** <img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Icon_New_Button.png" height="18">
1. Use the **General** payload to configure basic settings, including:
	- Name: Nudge
	- Description: Configures Nudge to company standards 
	- Site: Select an appropriate Site
	- Category: Select an appropriate Category
	- Level: **Computer Level**
	- Distribution Method: **Install Automatically**
1. Use the **Applications & Custom Settings** payload and select **External Applications**
1. Click **Add** in the upper right corner
1. Choose **Custom Schema** as Source, then enter `com.github.macadmins.nudge` as Preference Domain
1. Click **Add Schema** and paste in the entire contents of [Jamf Pro JSON Schema for Nudge](https://raw.githubusercontent.com/macadmins/nudge/development/Schema/jamf/com.github.macadmins.Nudge.json)
1. Click **Save** to display a list of configurable settings
1. Add values to the managed keys to customize the app settings
	- You can view the plist of keys and values by clicking the **Plist preview** button.
1. Click the **Scope** tab and configure the scope of the profile
1. Click **Save**

When you save the settings, Jamf Pro automatically distributes the configured properties to the target computers.


---

## Nudge Configuration: JSON
### Using the Jamf Pro Script Payload to deploy JSON for Nudge

#### Smart Groups

Using the Jamf Pro Administrator's Guide [Smart Groups](https://docs.jamf.com/10.29.0/jamf-pro/administrator-guide/Smart_Groups.html) as a guide, create the following Smart Groups:
##### Nudge

| And / Or | | Criteria | Operator | Value | |
|----------|-|----------|----------|-------|-|
| | | Application Title | is | `Nudge.app` | |

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Smart%20Group%20Nudge.png" width="900">

<hr width="33%">

##### Update Smart: Nudge

| And / Or | | Criteria | Operator | Value | |
|----------|-|----------|----------|-------|-|
| | ( | Application Title | is | `Nudge.app` | |
| and | | Application Version | is not | `1.1.1.09082021120759` | ) |
| or | | Application Title | does not have | `Nudge.app` | |
| and | | Operating System Version | greater than or equal | `11.0` | |

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Update%20Smart%20Nudge.png" width="900">

<hr width="900">

#### Script

Using the Jamf Pro Administrator's Guide [Scripts](https://docs.jamf.com/10.29.0/jamf-pro/administrator-guide/Scripts.html) as a guide, add the [Nudge Post-install](https://github.com/dan-snelson/Nudge-Post-install/blob/main/README.md) script to Jamf Pro:
##### Jamf Pro Script Parameter Labels

- Parameter 4: Authorization Key
- Parameter 5: Reverse Domain Name Notation (i.e., `org.churchofjesuschrist`)
- Parameter 6: Required Minimum OS Version (i.e., `11.5.2`)
- Parameter 7: Required Installation Date & Time (i.e., `2021-08-18T23:00:00Z`)
- Parameter 8: Configuration Files to Reset (i.e., `None (blank) | All | JSON | LaunchAgent | LaunchDaemon`)

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge%20Post-install%20Jamf%20Pro%20Script%20Parameter%20Labels.png" width="900">

<hr width="900">

#### Policies

Using the Jamf Pro Administrator's Guide [Policies](https://docs.jamf.com/10.29.0/jamf-pro/administrator-guide/Policies.html) as a guide, add the following polcies to Jamf Pro:

##### Overview

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge%20Polciies.png" width="900">

##### Nudge (1.x)
###### Options
- **General**
	- Display Name: Nudge (1.x)
	- Trigger: Recurring Check-in
	- Execution Frequency: Ongoing
- **Packages**
	- Nudge-1.x.pkg
- **Maintenance**
	- Update Inventory 
- **Files and Processes**
	- Execute Command: `/usr/bin/chflags hidden "/Applications/Utilities/Nudge.app" ; loggedInUser=$( /bin/echo "show State:/Users/ConsoleUser" | /usr/sbin/scutil | /usr/bin/awk '/Name :/ && ! /loginwindow/ { print $3 }' ) ; /usr/bin/sqlite3 $(/usr/bin/sudo find /private/var/folders \( -name com.apple.dock.launchpad -a -user ${loggedInUser} \) 2> /dev/null)/db/db "DELETE FROM apps WHERE title='Nudge';" ; /usr/bin/killall Dock`
###### Scope
- **Targets:** Update Smart: Nudge
- **Limitations:** No Limitations
- **Exclusions:** No Exclusions

<hr width="33%">

##### Nudge Configuration for General Workforce
###### Options
- **General**
	- Display Name: Nudge Configuration for General Workforce
	- Trigger: Recurring Check-in
	- Execution Frequency: Once per computer
- **Scripts**
	- Nudge Post-install (0.0.4)
		- Priority: After
		- Authorization Key: `PurpleMonkeyDishwasher`
		- Reverse Domain Name Notation: `org.churchofjesuschrist`
		- Required Minimum OS Version: `11.5.2`
		- Required Installation Date & Time: `2021-08-18T23:00:00Z`
		- Configuration Files to Reset: `All`
###### Scope
- **Targets:** Nudge
- **Limitations:** No Limitations
- **Exclusions:**
	- Testing: Alpha Group
	- Testing: Beta Group
	- Testing: Gamma Group

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge%20Configuration%20General%20Workforce.png" width="900">

<hr width="33%">

##### Nudge Configuration for [Opt-in Beta Testers](https://github.com/dan-snelson/Internal-Beta-Test-Program/blob/master/README.md)
###### Options
- **General**
	- Display Name: Nudge Configuration for Opt-in Beta Testers
	- Trigger: Recurring Check-in
	- Execution Frequency: Once per computer
- **Scripts**
	- Nudge Post-install (0.0.4)
		- Priority: After
		- Authorization Key: `PurpleMonkeyDishwasher`
		- Reverse Domain Name Notation: `org.churchofjesuschrist`
		- Required Minimum OS Version: `11.4`
		- Required Installation Date & Time: `2021-05-20T23:00:00Z`
		- Configuration Files to Reset: `JSON`
###### Scope
- **Targets:** Nudge
- **Limitations:** No Limitations
- **Exclusions:**
	- Testing: None

<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Nudge%20Configuration%20Opt-in%20Beta%20Testers%20JSON.png" width="900">

---

## General Resources

- [Feature Requests & Technical Issues](https://github.com/macadmins/nudge/issues)
- [MacAdmin's Slack](https://www.macadmins.org) #nudge
- [Creating Launch Daemons and Agents](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html)
  - [Timed Jobs Using launchd](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/ScheduledJobs.html#//apple_ref/doc/uid/10000172i-CH1-SW1)

### Reference Images

Nudge's `userInterface : updateElements` Field Names (before deadline)
<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Field%20Names.png" width="900">

Nudge's `userInterface : updateElements` Field Names (deferral options disabled after deadline)
<img src="https://raw.githubusercontent.com/dan-snelson/Nudge-Post-install/main/images/Field%20Names%20(deadline%20past).png" width="900">

- [Examples of the User Interface](https://github.com/macadmins/nudge/blob/main/README.md#examples-of-the-user-interface)


### Presentations

- JNUC 2021: [“Nudge” users to keep macOS up-to-date with Jamf Pro (1111)](https://reg.jamf.com/flow/jamf/jnuc2021/sessioncatalog/page/sessioncatalog/session/1616180609550001SuD8)
  - Tuesday, 19-Oct-2021, 1:00 PM - 1:30 PM MDT