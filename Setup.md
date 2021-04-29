# Setting Up
DesktopRPC runs on Node.JS, so that's what you'll need to install first. 

## Installing Node.JS

You can get Node.JS for Windows [here](https://nodejs.org/en/).
NOTE: Make sure Node.JS is added to your PATH.

## Launching App

Download the latest release from [here](https://github.com/200Tigersbloxed/DesktopRPC/releases)
(You want the source code if you're on Linux or Mac [Not Verified to Work])

Extract it to any location (inside a directory would be optimal)

Windows: Launch `start.bat`
Any Other OS: Open Terminal, cd to where `start.js` is located, and run `node start.js`.

# Config
For when you need things a certain way

## How the Config Works

The config is setup with JSON code, and the file being called `config.json`. The config should be in the same working directory as `start.js`, otherwise you will get a `File not Found` Error.

## Config Values

`debugmode (bool)` - Outputs debug in the console
`privatemode (bool)` - Hides description for apps
`customclientid (string)` - Discord Application Client ID
`customapps (object)` - JSON Object for all custom apps
`passthrough (object)` - JSON Object for all passthrough apps

## Custom Apps

Custom Apps allow a user to create their own presence for apps

WARNING: `customclientid` cannot be null! You need a `customclientid` for Custom Apps to function.
(Images for supported Apps can be found [here](https://github.com/200Tigersbloxed/DesktopRPC/tree/master/images))

### Custom App Values

`customappname (string)` - Can be set to whatever, just make it different than all the others `{`
`app (string)` - EXACT name of the application (EXAMPLE: explorer.exe) [Caps Sensitive]
`apptitle (string)` - The Title of the App to show in the Presence
`appdesc (string)` - The Description of the App to show in the Presence
`largeimagename (string)` - The name of the image to display [Caps Sensitive] [asset examples](https://github.com/200Tigersbloxed/DesktopRPC/tree/master/images)
`}`

### Custom App Fields

These values can be set to the `apptitle` and `appdesc`.

`$windowtitle` - Gets the title of the selected application

### Example Custom App Config

```
"customapps":{
        "coolapp1":{
            "app": "explorer.exe",
            "apptitle": "File Explorer",
            "appdesc": "Looking for files...",
            "largeimagename": "file"
        },
        "coolapp2":{
            "app": "fortnite.exe",
            "apptitle": "Playing Fortnite",
            "appdesc": "$windowtitle",
            "largeimagename": "unknown"
        }
}
```

## PassThrough

PassThrough allows apps to bypass the DesktopRPC; an example use case is an application that already has rich presence.

### PassThrough App Values

`app (string)` - Can be set to whatever, just make it different than all the others `{`
`appname (string)` - EXACT name of the application (EXAMPLE: explorer.exe) [Caps Sensitive]
`}`

### Example PassThrough Config

```
"passthrough":{
        "app1": "App1.exe",
        "app2": "App2.app"
}
```

# Troubleshooting
Well that sucks 😾

## Package is Missing

Open Terminal/Command Prompt, Navigate to your working Directory (where `start.js` is), and then run the following commands:
`npm install active-win`
`npm install discord-rpc`
Then try again.

## An Error was Returned

Report it on the [issues page](https://github.com/200Tigersbloxed/DesktopRPC/issues). (Please check for the same issue before submitting)