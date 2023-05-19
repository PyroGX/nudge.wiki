# Summary
Using Jamf Configuration Profiles, Extension Attributes, and Smart Groups it is possible to have Nudge automatically prompt the user as soon as their device sees an update is available. This setup is similar to Update Rings that you may see in tools like Intune.

This method automatically adjusts values when new updates are released, and is intended to _only_ prompt the user if the update is minor.

This method only requires 2 Jamf policies:
- A policy to install Nudge
     - This policy only installs the Nudge Suite PKG: `Nudge_Suite-1.1.10.81462.pkg`
- A policy that fixes Extension Attribute variables that might not align correctly.
     - This policy runs a single line command to kill the softwareupdate plists and kickstart the `softwareupdate -l` command to retrieve the latest available software update.
     - This single line is as follows:
          - `/usr/bin/defaults delete /Library/Preferences/com.apple.SoftwareUpdate.plist && /bin/rm -rf /Library/Preferences/com.apple.SoftwareUpdate.plist; /bin/launchctl kickstart -k system/com.apple.softwareupdated && softwareupdate -l`


You may create as many Configuration Profiles as you desire for your update rings. You only need to adjust the Extension Attributes that set the `requiredInstallationDate`.


## Necessary Extension Attributes
### MacOS Recommended Updates Available
This script checks for recommended updates available in the softwareupdate plist. It first verifies the existence of a specified plist file. If the file exists, it reads the "RecommendedUpdates" section from the plist file. If the section is present, it prints the recommended updates. Then, it checks for Rapid Security Responses in the updates. If any Rapid Security Responses are found, it extracts and outputs the latest macOS version along with any Rapid Security Response additions. If no updates are found, it outputs "No Updates Found."

### Nudge Configuration Profile Parameters
This script retrieves the minimum required macOS version from the configuration profile managed by Nudge. It reads the `osVersionRequirements` key from the `com.github.macadmins.Nudge.plist` file and performs several text manipulation operations to extract the targeted OS versions.If no minimum OS version is found, it outputs "No Nudge config profile found, device is likely up-to-date." Otherwise, it outputs the extracted minimum OS version.

### Date Required to Update
This script places a file "updateDiscovered-EarlyAdopter" on your system in your specified path and updates the file with a future date specified by you.

## Configuration Profile Parameters
The only values that matter with this setup are **requiredInstallationDate** and **requiredMinimumOSVersion**

