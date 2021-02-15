* [_language](aboutUpdateURLs#_language---type-string-default-value-)
* [aboutUpdateURL](aboutUpdateURLs#aboutupdateurl---type-string-url-default-value-)
* [Example (JSON)](aboutUpdateURLs#example-json)
* [Example (Mobile Configuration) - not currently implemented](aboutUpdateURLs#example-mobile-configuration)

#### _language - Type: String, Default Value: ""
The targeted language locale for the user interface.

**Note**: For a list of locales, please run the following command in Terminal: `/usr/bin/locale -a`

#### aboutUpdateURL - Type: String (URL), Default Value: ""
The URL for the `More Info` button. While this accepts a String, it **must** be a valid URL (http://, https://, file://).

### Example (JSON)
```json
{
    "osVersionRequirements": [
        {
            "aboutUpdateURLs": [
                {
                    "_language": "en",
                    "aboutUpdateURL": "https://support.apple.com/en-us/HT211896#macos1121"
                },
                {
                    "_language": "es",
                    "aboutUpdateURL": "https://support.apple.com/es-es/HT211896"
                },
                {
                    "_language": "fr",
                    "aboutUpdateURL": "https://support.apple.com/fr-fr/HT211896"
                }
            ],
        }
    ]
}
```

### Example (Mobile Configuration)
TODO: