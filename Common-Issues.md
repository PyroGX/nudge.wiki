Here are some common issues that admins experience weekly.

### Help, my paragraph and text changes are not showing up in the UI.
Nudge is a multi-linguistic application. Nudge needs to understand what language you are targeting, through the use of the [_language](https://github.com/macadmins/nudge/wiki/updateElements#_language---type-string-default-value-) key. Please ensure you are deploying this key in either your mobile configuration file or JSON.

### Help, the settings in my config profile are not applied to Nudge at all.
Ensure your config profile is properly formatted by running `plutil -lint /path/to/profile`