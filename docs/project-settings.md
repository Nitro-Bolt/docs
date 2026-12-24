# Project Settings

This page provides a brief overview of all project settings and a "Learn More" link for applicable entries.

## Runtime

|Name|Internal ID|Default value|Description|
|-|-|-|-|
|Custom FPS|`framerate`|`30`|Projects will run at a custom FPS.<br>[Learn More](https://docs.turbowarp.org/custom-fps)|
|Interpolation|`interpolation`|`false`|Makes projects appear smoother by interpolating sprite motion.<br>[Learn More](https://docs.turbowarp.org/interpolation)|
|High quality pen|`hq`|`false`|Allows pen projects to render at higher resolutions and disables some coordinate rounding in the editor.<br>[Learn More](https://docs.turbowarp.org/high-quality-pen)|
|Warp timer|`packagerOptions.compilerWarpTimer`|`true` in editor, `false` elsewhere|Makes scripts check if they are stuck in a long or infinite loop and run at a low framerate instead of getting stuck until the loop finishes.<br>[Learn More](https://docs.turbowarp.org/warp-timer)|
|Username|`packagerOptions.username`|`"player####"`|The value of the "username" block in packaged projects. Each `#` is replaced with a random number.|
|Max clones (Infinite clones)|`runtimeOptions.maxClones`|`300`|A value of `0` disables the limit and allows for infinite clones.<br>[Learn More](https://docs.turbowarp.org/warp-timer)|
|Remove fencing|`runtimeOptions.fencing`|`true`|If enabled (`false` internally), sprites will be able to move offscreen, become as large or small as they want, and makes touching blocks work offscreen.<br>[Learn More](https://docs.turbowarp.org/remove-fencing)|
|Remove miscellaneous limits|`runtimeOptions.miscLimits`|`true`|If enabled (`false` internally), Removes sound effect limits and pen size limits.<br>[Learn More](https://docs.turbowarp.org/remove-misc-limits)|
|Custom stage size (X)|`width`|`480`|The dimensions of the stage.<br>[Learn More](https://docs.turbowarp.org/custom-stage-size)|
|Custom stage size (Y)|`height`|`360`|The dimensions of the stage.<br>[Learn More](https://docs.turbowarp.org/custom-stage-size)|
|Disable error catching|`compilerOptions.catchErrors`|`true`|If enabled (`false` internally), this disables the error handling added by the compiler and interpreter. Errors will remain uncaught instead of stopping the script and displaying an error bubble.<br>[Learn More](disable-error-catching.md)|
|Disable compiler|`packagerOptions.compilerEnabled`|`true`|Disables the compiler if `false` and uses the slower interpreter. Useful for live script editing.<br>[Learn More](https://docs.turbowarp.org/disable-compiler)|

## Application

|Name|Internal ID|Default value|Description|
|-|-|-|-|
|Package name|`packagerOptions.appPackageName`|`"project"`|This should be a unique name used only by your application. The same project should always have the same package name.|
|Package version|`packagerOptions.appVersion`|`"1.0.0"`|The version of the project. Should be formatted as X.Y.Z.|
|Escape behavior|`packagerOptions.appEscapeBehavior`|`"unfullscreen-only"`|Controls what happens when the escape key is pressed while the project window is focused. Possible values are `"unfullscreen-only"`, `"exit-only"`, `"unfullscreen-or-exit"`, and `"nothing"`.|
|Background throttling|`packagerOptions.appBackgroundThrottling`|`false`|Allows the project to be throttled when minimized or hidden.|
|Close window when project stops|`packagerOptions.closeWhenStopped`|`false`|Closes the project window when the project finishes running.|
|Resize mode|`packagerOptions.resizeMode`|`"preserve-ratio"`|Controls the behavior of the stage when the project window is resized. Possible values are `"preserve-ratio"`, `"integer-scale"`, `"integer-scale-extend"`, `"stretch"`, and `"dynamic-resize"`.|
|Initial window size|`packagerOptions.appWindowMode`|`"window"`|Controls the initial size of the project window. Possible values are `"window"`, `"maximize"`, and `"fullscreen"`.|
|Frameless window|`packagerOptions.appWindowControls`|`"default"`|If enabled (`frameless` internally), the window will not have a header bar or frame.|

## Player

|Name|Internal ID|Default value|Description|
|-|-|-|-|
|Page title|`packagerOptions.appWindowTitle`|`""`|The title of the window of the packaged project. If left blank, the project title will be used.|
|Show progress bar|`packagerOptions.loadingScreenProgressBar`|`true`|Shows a progress bar in the center of the screen while the project loads.|
|Loading screen text|`packagerOptions.loadingScreenText`|`""`|Text that displays while the project loads.|
|Make image fill screen|`packagerOptions.loadingScreenImageMode`|`"normal"`|If enabled (`"stretch"` internally), the loading screen image will fill the window instead of displaying at regular size.|
|Start project automatically|`packagerOptions.autoplay`|`false`|If enabled, the project will start immediately upon loading. Otherwise, a big green flag will appear.|
|Show green flag button in controls|`packagerOptions.controlsGreenFlag`|`false`|If enabled, the green flag button will show in the project controls.|
|Show pause button in controls|`packagerOptions.controlsPause`|`false`|If enabled, the pause button will show in the project controls.|
|Show stop button in controls|`packagerOptions.controlsStopAll`|`false`|If enabled, the stop button will show in the project controls.|
|Show full screen button in controls|`packagerOptions.controlsFullscreen`|`false`|If enabled, the full screen button will show in the project controls.|
|Background color|`packagerOptions.appearanceBackground`|`"#000000"`|The color of the background behind the stage and project controls.|
|Foreground color|`packagerOptions.appearanceForeground`|`"#ffffff"`|The color of the progress bar, some icons, and some text.|
|Accent color|`packagerOptions.appearanceAccent`|`"#ff5726"`|The color of active/hovered controls, the ask prompt, and context menus.|
|Editable lists|`packagerOptions.monitorsEditableLists`|`false`|Allows users of the project to add, edit, and remove list items via their monitors.|
|Variable color|`packagerOptions.monitorsVariableColor`|`"#ff8c1a"`|The color of variable monitors.|
|List color|`packagerOptions.monitorsListColor`|`"#fc662c"`|The color of list monitors.|

## Input

|Name|Internal ID|Default value|Description|
|-|-|-|-|
|Cursor type|`packagerOptions.cursorType`|`"auto"`|The type of cursor users will have in the project. Possible values are `"auto"`, `"none"`, and `"custom"`.|
|Cursor center (X)|`packagerOptions.cursorCenterX`|`0`|The center coordinates of a custom cursor|
|Cursor center (Y)|`packagerOptions.cursorCenterY`|`0`|The center coordinates of a custom cursor|
|Lock mouse cursor|`packagerOptions.chunksPointerlock`|`false`|If enabled, the mouse cursor will always be locked. Use the Pointerlock extension to use the mechanic ephemerally.|
|Support USB or Bluetooth gamepads/controllers|`packagerOptions.chunksGamepad`|`false`|Allows users to connect gamepads/controllers and use them with your project.|

## Cloud

|Name|Internal ID|Default value|Description|
|-|-|-|-|
|Cloud mode|`packagerOptions.cloudMode`|`"ws"`|Controls how NitroBolt handles [cloud variables](./cloud/variables.md) in the project. Possible values are `"ws"`, `"local"`, `""`, and `"custom"`.|
|Cloud host|`packagerOptions.cloudHost`|`"wss://clouddata.turbowarp.org"`|The WebSocket URL for the [cloud variable server](./cloud/servers.md) the project uses.|
|Special cloud behaviors|`packagerOptions.specialCloudBehaviors`|`false`|Enables [special cloud behaviors](./cloud/special.md) for the project.|
|Unsafe cloud behaviors|`packagerOptions.unsafwCloudBehaviors`|`false`|Enables [unsafe cloud behaviors](./cloud/special.md#eval) for the project.|

## Advanced

|Name|Internal ID|Default value|Description|
|-|-|-|-|
|Extension permissions|`packagerOptions.extensionPermissions`|`"all"`|Whether to allow all extensions immediately or ask for permission from the user first. Possible values are `"all"` and `"ask"`.|
|Bake extensions|`packagerOptions.bakeExtensions`|`true`|If enabled, NitroBolt will try to embed a cached copy of custom extensions inside the project file instead of downloading them every time the project is run.|
|Custom CSS|`packagerOptions.customCSS`|`""`|Custom CSS on the project window.|
|Custom JS|`packagerOptions.customJS`|`""`|Custom JS on the project window.|
|Project ID|`packagerOptions.projectId`|`""`|Used when connecting to a cloud variable server and storing local cloud variables.|
|Packaged runtime|`packagerOptions.packagedRuntime`|`true`|Removes raw asset data after loading to save RAM.|
|Maximum texture dimension (Increase maximum vector costume resolution)|`packagerOptions.maxTextureDimension`|`2048`|If enabled (`4096` internally), the maximum costume resolution will be doubled. This may increase memory usage and cause crashes.|

## Steamworks

|Name|Internal ID|Default value|Description|
|-|-|-|-|
|Steamworks App ID|`packagerOptions.steamworksAppId`|`480`|The ID of the Steamworks app the project is connected to.|
|If there is an error initializing Steamworks...|`packagerOptions.steamworksOnError`|`"warning"`|Controls what happens if Steamworks fails to initialize. Possible values are `"ignore"`, `"warning"`, and `"error"`.|

## Rich Presence

|Name|Internal ID|Default value|Description|
|-|-|-|-|
|If there is an error initializing Rich Presence...|`packagerOptions.richPresenceOnError`|`"warning"`|Controls what happens if Rich Presence fails to initialize. Possible values are `"ignore"`, `"warning"`, and `"error"`.|
