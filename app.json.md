app.json . is a settings for your app. these settings are read during the app init process . They are not intended to b changed during the tim an app is enabled. An app also has user settings which can be programmed in the app.js file.

you can access these properties of the app   with the code eg  `Homey.manifest.signals[frequency][signalId]['sof'] 