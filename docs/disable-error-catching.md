# Disable Error Catching

By default, NitroBolt catches errors raised while a script is running. The script that caused the error stops, and the editor displays an error bubble on the affected block. This applies to scripts run by both the [compiler](https://docs.turbowarp.org/how) and interpreter.

Enabling **Disable Error Catching** lets those errors remain uncaught. This is useful when debugging NitroBolt itself, testing whether a project behaves differently in the compiler and interpreter, or using browser developer tools to inspect the original error and stack trace.

Most projects should leave this setting disabled. When error catching is disabled, one project error can interrupt more of the runtime, and users may only see a message in the browser's developer console instead of an error bubble in the project.

You can find this option under **Project Settings > Runtime > Danger Zone**. It is saved with the project's runtime settings when you choose **Store settings in project**.
