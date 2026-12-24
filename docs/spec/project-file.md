# Project File
NitroBolt's project format (`.sb3`) is a [ZIP archive](https://en.wikipedia.org/wiki/Zip_(file_format)). The MIME type of project files is `application/x.scratch.sb3`.

Here is a list of files you may find inside the ZIP archive:
- `project.json` - Contains all project data, including sprites, extensions, and the stage. This is the only required component.
- `icon.*` - The icon of the project, set in Project Settings > Player.
- `loading.*` - The image on the loading screen project, set in Project Settings > Player.
- `cursor.*` - The custom cursor of the project, set in Project Settings > Input.
- The rest of the files are either costumes/backdrops, sounds, or assets. Their name will correspond to their respective [MD5](https://en.wikipedia.org/wiki/MD5) checksum, followed by the appropriate file extension.

`icon`, `loading`, and `cursor` can be any of the following formats: `png`, `jpg`, `jpeg`, `bmp`, `svg`, `ico`.

## `project.json`

`project.json` is the core file of all NitroBolt projects. It is the only required file inside the project ZIP and stores all project data. Inside is a JSON object with the following properties:

- `targets` - An array of [target objects](./target-json.md), ordered as viewed in the editor. The stage usually comes first.
- `monitors` - A list of [monitor objects](#monitors).
- `extensions` - An array of extension IDs used in the project.

### Optional Properties
These additional properties may not be present.
- `folders` - An array of [folder objects](#folders).
- `extensionURLs` - An object where the keys are extension IDs and their respective values are data URLs for the extension's code.
- `projectOptions` - A [project options object](#project-options).
- `meta` - A [metadata object](#metadata).

### Folders
Folder objects have the following properties:
- `id` - The folder ID.
- `name` - The display name of the folder.
- `kind` - `"sprite"`, `"costume"`, `"sound"`, or `"asset"`.
- `color` - The folder color.
- `scopeId` - The target ID for target-owned assets, otherwise `null`.
- `parentId` - The parent folder ID, or `null` if top-level.
- `isOpen` - Whether the folder is open or not.

### Monitors
A monitor is a variable, list, or table which is displayed on the stage. Each monitor object has the following properties:
- `id` - The ID of the variable the monitor represents.
- `mode` - Can be either `default`, `list`, or `table`.
- `opcode` - Can be either `data_variable`, `data_listcontents`, or `data_tablecontents`.
- `params` - Parameters for the monitor.
- `spriteName` - The name of the sprite containing the variable. `null` if the variable is global.
- `value` - Seems to always be `[]`.
- `width`
- `height`
- `x` - The X position from the top-left of the stage to the top-left of the monitor.
- `y` - The Y position from the top-left of the stage to the top-left of the monitor.
- `visible`

```json example
{
  "monitors": [
    {
      "id": "{b)rl)bhgCQ2riCR^Ixx",
      "mode": "table",
      "opcode": "data_tablecontents",
      "params": {
        "TABLE": "My Table"
      },
      "spriteName": null,
      "value": [],
      "width": 0,
      "height": 0,
      "x": 155,
      "y": 121,
      "visible": true
    }
  ]
}
```

### Project Options
There are too options to list in detail here, but here is an example with all fields present as well as their default values.

```json example
{
  "projectOptions": {
    "framerate": 30,
    "runtimeOptions": {
      "maxClones": 300,
      "miscLimits": true,
      "fencing": true
    },
    "packagerOptions": {
      "resizeMode": "preserve-ratio",
      "autoplay": false,
      "username": "player####",
      "closeWhenStopped": false,
      "customCSS": "",
      "customJS": "",
      "appearanceBackground": "#000000",
      "appearanceForeground": "#ffffff",
      "appearanceAccent": "#ff5726",
      "loadingScreenProgressBar": true,
      "loadingScreenText": "",
      "loadingScreenImageMode": "normal",
      "loadingScreenImage": null,
      "controlsGreenFlag": false,
      "controlsPause": false,
      "controlsStopAll": false,
      "controlsFullscreen": false,
      "monitorsEditableLists": false,
      "monitorsVariableColor": "#ff8c1a",
      "monitorsListColor": "#fc662c",
      "compilerEnabled": true,
      "compilerWarpTimer": false,
      "packagedRuntime": true,
      "target": "html",
      "appIcon": null,
      "appPackageName": "project",
      "appWindowTitle": "",
      "appWindowMode": "window",
      "appVersion": "1.0.0",
      "appEscapeBehavior": "unfullscreen-only",
      "appWindowControls": "default",
      "appBackgroundThrottling": false,
      "chunksGamepad": false,
      "chunksPointerlock": false,
      "cloudMode": "ws",
      "cloudHost": "wss://clouddata.turbowarp.org",
      "specialCloudBehaviors": false,
      "unsafeCloudBehaviors": false,
      "cursorType": "auto",
      "cursorCustom": null,
      "cursorCenterX": 0,
      "cursorCenterY": 0,
      "steamworksAppId": "480",
      "steamworksOnError": "warning",
      "richPresenceOnError": "warning",
      "extensionPermissions": "all",
      "bakeExtensions": true,
      "maxTextureDimension": 2048
    },
    "compilerOptions": {
      "catchErrors": false
    },
    "interpolation": false,
    "hq": false,
    "width": 480,
    "height": 360
  }
}
```

## Metadata
This field will likely be the same across all project created in NitroBolt.

- `semver` - Always `3.0.0`.
- `vm` - The version of the VM that the project was created with.
- `agent` - The user agent of the last client to edit the project. NitroBolt does not store this and instead stores an empty string.
- `platform` - An object containing a `name` and `url` property corresponding to the platform used to edit the project last. This field is present so other Scratch mods can verify compatibility with a project and notify users of the intended platform for the project.

```json example
{
  "meta": {
    "semver": "3.0.0",
    "vm": "0.2.0",
    "agent": "",
    "platform": {
      "name": "NitroBolt",
      "url": "https://nitrobolt.org/"
    }
  }
}
```
