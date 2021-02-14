
* [Example (JSON)](updateElements#example-json)
* [Example (Mobile Configuration) - not currently implemented](updateElements#example-mobile-configuration)

#### _language - Type: String, Default Value: ""
The targeted language locale for the user interface.

/usr/bin/locale -a
#### actionButtonText - Type: String, Default Value: ""
#### informationButtonText - Type: String, Default Value: ""
#### mainContentHeader - Type: String, Default Value: ""
#### mainContentNote - Type: String, Default Value: ""
#### mainContentSubHeader - Type: String, Default Value: ""
#### mainContentText - Type: String, Default Value: ""
#### mainHeader - Type: String, Default Value: ""
#### primaryQuitButtonText - Type: String, Default Value: ""
#### secondaryQuitButtonText - Type: String, Default Value: ""
#### subHeader - Type: String, Default Value: ""

### Example (JSON)
```json
{
    "userInterface": {
        "updateElements": [
            {
                "_language": "es",
                "actionButtonText": "Actualizar dispositivo",
                "informationButtonText": "Más información",
                "mainContentHeader": "Su dispositivo se reiniciará durante esta actualización",
                "mainContentNote": "Notas importantes",
                "mainContentSubHeader": "Las actualizaciones pueden tardar unos 30 minutos en completarse",
                "mainContentText": "Se requiere un dispositivo completamente actualizado para garantizar que IT pueda proteger su dispositivo con precisión.\n\nSi no actualiza su dispositivo, es posible que pierda el acceso a algunos elementos necesarios para sus tareas diarias.\n\nPara comenzar la actualización, simplemente haga clic en el botón de abajo y siga los pasos proporcionados.",
                "mainHeader": "Tu dispositivo requiere una actualización de seguridad",
                "primaryQuitButtonText": "Más tarde",
                "secondaryQuitButtonText": "Entiendo",
                "subHeader": "Un recordatorio amistoso de su equipo de IT local"
            }
        ]
    }
}
```

### Example (Mobile Configuration)
TODO: